---
title:  "[DE/용어] 스트림-정적 조인 (Stream-static join)"
excerpt: "스트리밍 입력의 새 행을 정적(배치) 테이블의 최신 버전과 매칭하는 상태 없는 조인"

categories:
  - Spark
tags:
  - [Glossary, Structured Streaming, Stream Join, Delta Lake]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-stream-static-join/

date: 2026-11-25
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-25)    
[Databricks: Work with joins](https://docs.databricks.com/aws/en/transform/join)    
[Databricks: Transform data with pipelines](https://docs.databricks.com/aws/en/ldp/transform)
{: .notice--warning}

# 1. 한 줄 정의

**스트림-정적 조인**은 **스트리밍 DataFrame의 새로 도착한 행**을 **정적(배치) 테이블의 현재 버전**과 매칭하는 조인입니다. **상태가 없어(stateless)** 워터마크가 필요 없습니다.

```python
stream_df.join(static_df, "customer_id", "left")
```

# 2. 핵심 동작

| 항목 | 내용 |
|---|---|
| 상태/워터마크 | 없음 / 필요 없음 |
| 매칭 | 새 스트림 행 × **그 시점의 정적 테이블 최신 버전** |
| 정적 쪽 변경 | **결정적이지 않음** (배치마다 다른 버전과 조인될 수 있음). 정적 테이블은 **느리게 변하는 것**을 권장 |
| 이미 처리한 행 | **재계산되지 않음.** 파이프라인에서는 **full refresh** 전까지 반영 안 됨 |
| 파이프라인 읽기 시점 | Triggered: 업데이트 **시작 시점**. Continuous: 처리할 때마다 **최신 버전** |

# 3. 지원되는 조인 유형 (Spark 문서)

| 위치 | 지원 | 미지원 |
|---|---|---|
| 스트림 JOIN 정적 | Inner, Left Outer, Left Semi | Right Outer, Full Outer |
| 정적 JOIN 스트림 | Inner, Right Outer | Left Outer, Full Outer, Left Semi |

# 4. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "정적 쪽에 나중에 데이터가 들어오면 결과가 고쳐진다" | **이미 처리한 행은 고쳐지지 않음** (LEFT JOIN의 NULL이 남을 수 있음) |
| "정적 테이블이면 값이 안 변한다" | 정적 Delta 테이블도 **변할 수 있고**, 그때마다 결과가 달라질 수 있음 |
| "스트림-정적도 상태가 있다" | **상태 없음** (Databricks 문서가 stateful 연산 목록에 포함하지 않음) |

# 5. 한 줄 정리
- 상태 없는 저지연 조인. **처리한 행은 정적 쪽이 바뀌어도 다시 계산되지 않으므로**, 정적 데이터가 늦게 오는 경우는 순서 보장·보정 배치·full refresh로 대응한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 마이크로배치마다 static 쪽을 읽음, 지원 조인 유형 | 공식 문서 | Work with joins, Transform data with pipelines (직접 테스트 아님) |
| static 쪽 변경은 이미 처리한 결과에 소급되지 않음 | 공식 문서 | Work with joins, Transform data with pipelines (직접 테스트 아님) |

# 관련 용어
[스트림-스트림 조인](/dataengineering/term-stream-stream-join/), [워터마크](/dataengineering/term-watermark/)

## 🔗 참고
- [Databricks: Work with joins](https://docs.databricks.com/aws/en/transform/join)
- [Databricks: Transform data with pipelines](https://docs.databricks.com/aws/en/ldp/transform)
- [Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)
