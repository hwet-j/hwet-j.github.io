---
title:  "[DE/용어] 스트림-스트림 조인 (Stream-stream join)"
excerpt: "양쪽 스트림을 상태로 버퍼링해 매칭하는 조인. 워터마크와 이벤트 시간 제약으로 상태를 제한"

categories:
  - Spark
tags:
  - [Glossary, Structured Streaming, Stream Join, Watermark]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-stream-stream-join/

date: 2026-11-25
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-25)    
[Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)    
[Databricks: Optimize stateful processing with watermarks](https://docs.databricks.com/aws/en/ldp/stateful-processing)    
[Databricks: Work with joins](https://docs.databricks.com/aws/en/transform/join)
{: .notice--warning}

# 1. 한 줄 정의

**스트림-스트림 조인**은 **두 스트리밍 입력**을 조인합니다. 한쪽 행의 짝이 **이미 왔거나 앞으로 올** 수 있으므로 **양쪽 입력을 상태로 버퍼링**합니다. (stateful)

# 2. 상태를 제한하는 두 조건

1. **양쪽 입력에 워터마크**
2. **두 입력 사이의 이벤트 시간 제약** (시간 범위 조건 또는 같은 윈도우)

```python
orders.withWatermark("order_dt", "2 hours").join(
  pays.withWatermark("pay_dt", "3 hours"),
  expr("order_id = pay_order_id AND pay_dt >= order_dt AND pay_dt <= order_dt + interval 1 hour"),
  "leftOuter")
```

# 3. 조인 유형별 요구사항

| 유형 | 필수 |
|---|---|
| Inner | 없음 (상태 정리를 원하면 양쪽 워터마크 + 시간 제약) |
| Left Outer | **오른쪽 워터마크 + 시간 제약** |
| Right Outer | **왼쪽 워터마크 + 시간 제약** |
| Full Outer | **한쪽 워터마크 + 시간 제약** |
| Left Semi | 오른쪽 워터마크 + 시간 제약 |

# 4. 알아둘 동작

- 마이크로배치에서는 **Append 모드만** 지원. 조인 전후에 `mapGroupsWithState`/`flatMapGroupsWithState` 사용 불가.
- Outer NULL 행은 **워터마크 지연 + 시간 범위**가 지난 뒤에야 기록되고, **한쪽 스트림에 데이터가 안 오면 더 늦어짐**.
- 기록된 NULL 행은 **나중에 매칭이 와도 엔진이 고치지 않음.** 임계값 초과 지연분은 **버려질 수 있음**.
- 셔플 파티션 수는 **체크포인트를 만들 때 정해지고**, `spark.sql.shuffle.partitions`를 바꿔도 기존 체크포인트에는 적용되지 않습니다. 단, **DBR 18 LTS 이상에서 RocksDB 상태 저장소**를 쓰면 `spark.sql.streaming.stateStore.partitions`를 바꾸고 재시작해 상태를 유지한 채 조정할 수 있습니다. 상태 저장소 방식 변경은 **새 체크포인트** 필요.
- 권장: **RocksDB + changelog checkpointing**.

# 5. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "워터마크는 inner join에도 필수" | inner는 **선택**(상태 정리용), **outer는 필수** |
| "Update 모드로 NULL을 나중에 갱신" | 조인은 **Append만** 지원 |
| "워터마크만 걸면 된다" | **시간 범위 조건**도 필요하고, 워터마크 걸린 **같은 컬럼**을 써야 함 |

# 6. 한 줄 정리
- **양쪽 워터마크 + 시간 제약**으로 상태를 제한하고, **outer는 임계값 이후에 NULL이 확정**되며 **Append 전용**이다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 워터마크와 시간 제약, 조인 유형별 요구사항 | 공식 문서 | Spark Structured Streaming Guide, Optimize stateful processing with watermarks, Work with joins (직접 테스트 아님) |
| outer 결과의 NULL 확정 시점, 상태 파티션 조정(DBR 18 LTS 이상) | 공식 문서 | Spark Structured Streaming Guide, State repartitioning (직접 테스트 아님) |

# 관련 용어
[워터마크](/dataengineering/term-watermark/), [스트림-정적 조인](/dataengineering/term-stream-static-join/)

## 🔗 참고
- [Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)
- [Databricks: Optimize stateful processing with watermarks](https://docs.databricks.com/aws/en/ldp/stateful-processing)
- [Databricks: Work with joins](https://docs.databricks.com/aws/en/transform/join)
