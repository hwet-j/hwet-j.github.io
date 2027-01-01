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
last_modified_at: 2026-12-31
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

# 로컬에서 직접 테스트한 결과

10분 단위로 개수를 세는 스트림에 이벤트를 차례로 넣었습니다. 10:21이 들어온 뒤에 넣은 10:04와 10:10은 둘 다 10분보다 더 늦은 데이터입니다.

| 넣은 이벤트 | 워터마크 | 상태 행 수 (워터마크 10분) | 버린 행 | 상태 행 수 (워터마크 없음) |
|---|---|---|---|---|
| 10:01, 10:03 | 09:53 | 1 | 0 | 1 |
| 10:21 | 10:11 | 1 | 0 | 2 |
| 10:04 | 10:11 | 1 | **1** | 2 |
| 10:10 | 10:11 | 2 | 0 | 3 |
| 10:41 | 10:31 | 1 | 0 | 4 |
| 10:42 | 10:32 | 1 | 0 | 4 |

![워터마크 유무에 따른 상태 크기와 늦은 데이터](/assets/images/local-tests/watermark.png)

- 워터마크가 10:11이 되면서 10:00~10:10 윈도우가 닫혔고, 10:04는 버려졌습니다. 최종 개수도 이 윈도우만 3이 아니라 2입니다.
- 10:10은 워터마크(10:11)보다 이른데도 집계됐습니다. 10:10~10:20 윈도우가 아직 열려 있었기 때문입니다. 이 집계에서는 이벤트 시각이 워터마크보다 늦은지가 아니라 **윈도우의 끝이 워터마크를 지났는지**가 갈랐습니다.
- 공식 문서가 보장하는 것은 "임계값 이내로 늦은 데이터는 버리지 않는다"는 한 방향뿐입니다. 임계값을 넘긴 데이터가 **반드시 버려진다고 기대하면 안 됩니다.** 10:04가 버려진 것은 이 시험의 결과입니다.
- 워터마크가 없으면 상태가 1 → 4로 계속 늘고 줄지 않았습니다. 오래 도는 스트림에서 메모리가 차는 이유입니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 워터마크 계산과 늦은 데이터 처리 규칙 | 공식 문서 | Spark Structured Streaming Guide, Apply watermarks (직접 테스트 아님) |
| 임계값 트레이드오프 | 추정/해석 | 규칙에서 도출한 설명 |
| 워터마크 유무에 따른 상태 행 수와 버린 행 수 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 관련 용어
[스트림-스트림 조인](/dataengineering/term-stream-stream-join/), [스트림-정적 조인](/dataengineering/term-stream-static-join/), [멱등성](/dataengineering/term-idempotency/)

## 🔗 참고
- [Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)
- [Databricks: Apply watermarks](https://docs.databricks.com/aws/en/structured-streaming/watermarks)
