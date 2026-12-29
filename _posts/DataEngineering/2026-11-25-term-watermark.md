---
title:  "[DE/용어] 워터마크 (Watermark)"
excerpt: "이벤트 시간 기준으로 데이터가 최대 얼마나 늦을 수 있는지 엔진에 알려 상태를 정리하게 하는 임계값"

categories:
  - Spark
tags:
  - [Glossary, Structured Streaming, Watermark]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-watermark/

date: 2026-11-25
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-25)    
[Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)    
[Databricks: Apply watermarks](https://docs.databricks.com/aws/en/structured-streaming/watermarks)
{: .notice--warning}

# 1. 한 줄 정의

**워터마크**는 **이벤트 시간(event time) 컬럼**과 **허용 지연 임계값**을 지정해, 엔진이 **"이보다 늦은 데이터는 더 이상 기다리지 않아도 된다"** 고 판단하고 **상태(state)를 정리**하게 하는 설정입니다.

```python
from pyspark.sql.functions import window
counts = (events.withWatermark("event_dt", "10 minutes")
          .groupBy(window("event_dt", "5 minutes"), "order_id").count())
```

# 2. 왜 필요한가

- 집계·조인·중복 제거는 **상태를 들고** 있습니다. 워터마크가 없으면 **상태가 무한히 커집니다.**
- **Outer join**에서는 "이 행은 앞으로 매칭되지 않는다"를 알아야 NULL 결과를 낼 수 있어 **워터마크가 필수**입니다.

# 3. 핵심 규칙

| 항목 | 내용 |
|---|---|
| 계산 | `(본 최대 이벤트 시간) - (임계값)`. 트리거 시작 시점에 갱신 |
| 보장 | 지연이 임계값 **이내**면 버리지 않음을 보장. **초과분은 버려질 수도, 집계될 수도 있음** |
| Append 모드 | 워터마크가 윈도우를 넘은 뒤 최종 결과를 한 번 기록, 상태 정리됨 |
| Update 모드 | 윈도우가 워터마크보다 오래될 때까지 갱신, 상태 정리됨 |
| Complete 모드 | 상태를 지우지 못함 |
| 선언 위치 | 집계에 쓰는 **같은 이벤트 시간 컬럼**에, **집계보다 앞**에서 선언 |
| 정적 DataFrame | `withWatermark`를 써도 **아무 효과 없음** |
| 입력이 여러 개 | 전역 워터마크는 기본 **min** (`spark.sql.streaming.multipleWatermarkPolicy=max`로 바꾸면 느린 쪽이 버려짐) |

# 4. 임계값 트레이드오프

| 임계값 | 지연 | 상태 크기 | 늦은 데이터 허용 |
|---|---|---|---|
| 짧게 | 낮음 | 작음 | 적음 |
| 길게 | 높음 | 큼 | 많음 |

# 5. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "임계값을 넘은 데이터는 반드시 버려진다" | **보장은 한쪽 방향뿐.** 버려질 수도, 처리될 수도 있음 |
| "워터마크는 처리 시간 기준이다" | **이벤트 시간** 기준 |
| "워터마크만 있으면 outer join이 된다" | **양쪽 입력 간 이벤트 시간 제약**도 함께 필요 |
| "집계 뒤에 선언해도 된다" | 집계 뒤 선언은 **상태 정리에 쓰이지 않음** |

# 6. 한 줄 정리
- 워터마크 = **이벤트 시간 + 허용 지연**. 임계값 이내만 **보장**, 이후는 **보장 없음**. 상태 정리와 outer join의 NULL 확정에 쓰인다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 워터마크 계산과 늦은 데이터 처리 규칙 | 공식 문서 | Spark Structured Streaming Guide, Apply watermarks (직접 테스트 아님) |
| 임계값 트레이드오프 | 추정/해석 | 규칙에서 도출한 설명 |

# 관련 용어
[스트림-스트림 조인](/dataengineering/term-stream-stream-join/), [스트림-정적 조인](/dataengineering/term-stream-static-join/), [멱등성](/dataengineering/term-idempotency/)

## 🔗 참고
- [Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)
- [Databricks: Apply watermarks](https://docs.databricks.com/aws/en/structured-streaming/watermarks)
