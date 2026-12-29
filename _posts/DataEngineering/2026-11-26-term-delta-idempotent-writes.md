---
title:  "[DE/용어] Delta Idempotent writes (txnAppId / txnVersion)"
excerpt: "같은 (txnAppId, txnVersion) 쓰기를 한 번만 반영해 재시도 시 중복을 막는 Delta 쓰기 옵션"

categories:
  - Databricks
tags:
  - [Glossary, Delta Lake, Idempotency, Structured Streaming]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-delta-idempotent-writes/

date: 2026-11-26
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-26)    
[Databricks: Use foreachBatch to write to arbitrary data sinks](https://docs.databricks.com/aws/en/structured-streaming/foreach)
{: .notice--warning}

> Delta Lake 공식 문서(`docs.delta.io`)의 "Idempotent table writes in foreachBatch"와 "Idempotent writes"를 **원문 확인**했습니다. 확인일 2026-11-30. (Databricks 런타임에서의 동작은 별도 확인하지 않음)

# 1. 한 줄 정의

**Idempotent writes**는 Delta 쓰기에 **`txnAppId`(쓰는 쪽을 식별하는 고유 문자열)** 와 **`txnVersion`(증가하는 번호)** 를 붙여, **같은 조합의 쓰기가 다시 오면 무시**하게 하는 기능입니다.

```python
def write_batch(batch_df, batch_id):
    (batch_df.write.format("delta")
        .option("txnAppId", "orders_loader")
        .option("txnVersion", batch_id)
        .mode("append").saveAsTable("SALES.ORDERS"))

(spark.readStream.table("SALES.ORDERS_RAW")
    .writeStream.foreachBatch(write_batch)
    .option("checkpointLocation", "<checkpoint-path>").start())
```

# 2. 왜 필요한가

- `foreachBatch`는 **재시도 시 같은 배치를 다시 실행**할 수 있는데, 쓰기 자체는 **이 배치가 재실행인지 모릅니다.** 그대로면 **중복 적재**됩니다.
- `txnVersion`에 **`batch_id`를 묶으면** 재실행된 배치의 쓰기는 무시됩니다.

# 3. 핵심 규칙 (Delta Lake 공식 문서)

| 항목 | 내용 |
|---|---|
| `txnAppId` | 쓰는 애플리케이션/쿼리를 구분하는 **고유 문자열** |
| `txnVersion` | **단조 증가**하는 번호. 같은 `txnAppId`의 **마지막 기록값 이하는 무시**됨(예: 마지막 23423이면 23424 이상만 반영). 재시도는 **같은 값** (보통 `batch_id`) |
| 세션 설정 | `spark.databricks.delta.write.txnAppId`, `...txnVersion`, `...txnVersion.autoReset.enabled`. **쓰기 옵션이 우선** |
| 주의 | 재시도 때 **다른 데이터를 같은 옵션으로** 쓰면 **무시됨**. 데이터가 같다는 가정 필요 |
| 체크포인트를 지우고 새로 시작 | **`txnAppId`를 바꿔야 함** (그대로면 배치 ID가 0부터 시작해 새 쿼리의 쓰기가 무시됨) |
| 여러 테이블에 쓸 때 | 이미 반영된 테이블 쓰기는 무시되고 **반영 안 된 테이블만** 쓰임 |
| 외부 sink(JDBC 등) | **at-least-once로 취급**, 별도 중복 제거 필요 |

# 4. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "`foreachBatch`면 자동으로 멱등" | **아님.** 옵션을 붙여야 함 |
| "외부 DB에도 적용된다" | **Delta 쓰기에만** 해당 |
| "예외를 잡아서 다시 쓰면 안전" | 공식 안내는 **로컬 재시도를 권하지 않음** |

# 5. 한 줄 정리
- `txnAppId` + `txnVersion`(=`batch_id`)로 **같은 배치의 Delta 쓰기를 한 번만 반영**한다. 외부 JDBC에는 효과가 없다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| `txnAppId`와 `txnVersion`의 동작, `batchId`와 묶는 규칙 | 공식 문서 | Use foreachBatch to write to arbitrary data sinks (직접 테스트 아님) |
| 새 체크포인트를 쓸 때 `txnAppId`를 바꿔야 함 | 공식 문서 | Use foreachBatch to write to arbitrary data sinks (직접 테스트 아님) |

# 관련 용어
[멱등성](/dataengineering/term-idempotency/), [replaceWhere](/dataengineering/term-replacewhere/), [Delta 트랜잭션과 원자성(ACID)](/dataengineering/term-delta-transaction-acid/)

## 🔗 참고
- [Databricks: Use foreachBatch to write to arbitrary data sinks](https://docs.databricks.com/aws/en/structured-streaming/foreach)
