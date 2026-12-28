---
title:  "[DE/면접] Q5. 실시간 데이터 처리는 어떻게 하겠습니까"
layout: single
permalink: /dataengineering/interview-realtime-processing/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 5
excerpt_text: "지연 요구별 선택, watermark, 중복, 출력 모드, real-time mode"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-24
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-24)    
[Triggers](https://docs.databricks.com/aws/en/structured-streaming/triggers) · [Watermarks](https://docs.databricks.com/aws/en/structured-streaming/watermarks) · [Output mode](https://docs.databricks.com/aws/en/structured-streaming/output-mode) · [foreachBatch](https://docs.databricks.com/aws/en/structured-streaming/foreach) · [Real-time mode 설정](https://docs.databricks.com/aws/en/structured-streaming/real-time/setup)
{: .notice--warning}

# 한 줄로

**"실시간"이 몇 초를 뜻하는지 먼저 묻고**, 그 지연에 맞는 방식을 고릅니다.

# 1. 지연 요구별 선택

| 필요한 지연 | 방식 | 설정 |
|---|---|---|
| 시간, 일 | 스케줄 증분 배치 | `trigger(availableNow=True)` |
| 수 초 ~ 수 분 | 마이크로배치 | 기본 트리거 또는 `processingTime` |
| 1초 미만 | Real-time mode | `trigger(realTime='5 minutes')` |

`availableNow`는 지금 쌓인 데이터를 모두 처리하고 종료합니다. 스트리밍 코드를 쓰면서 클러스터를 상시 켜지 않아도 됩니다.

# 2. 마이크로배치란

들어오는 데이터를 짧은 묶음으로 잘라 작은 배치를 반복 실행합니다. Structured Streaming은 스트림을 **계속 행이 추가되는 표**로 보고 같은 DataFrame 코드를 씁니다.

```python
(spark.readStream.format("cloudFiles")            # Auto Loader
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "/Volumes/main/etl/schema/orders")
    .load("/Volumes/main/landing/orders")
  .writeStream
    .option("checkpointLocation", "/Volumes/main/etl/ckpt/orders_bronze")
    .trigger(availableNow=True)
    .toTable("main.sales.orders_bronze"))
```

# 3. 전체 구조 예

```
Kafka·Kinesis / 파일
  → Bronze: 원본 그대로 적재 (재처리의 기준)
  → Silver: 타입 정리, 중복 제거, 품질 검사, watermark
  → Gold : 집계, 서빙용
```

선언형으로 만들면 Lakeflow Spark Declarative Pipelines(streaming table, materialized view)를 씁니다.

# 4. 반드시 설계해야 하는 것

## 4-1. 늦게 오는 데이터: watermark

"이벤트 시각 기준으로 이만큼까지만 기다린다"는 선언입니다. 이 선이 있어야 상태가 무한히 커지지 않습니다.

```python
from pyspark.sql.functions import window
(df.withWatermark("event_time", "10 minutes")
   .groupBy(window("event_time", "5 minutes"), "product_id")
   .count())
```

watermark보다 늦게 온 데이터는 집계에서 **버려질 수 있습니다.** 허용 지연을 업무와 합의해야 합니다.

## 4-2. 중복

소스가 재전송하면 중복이 생깁니다. 키 기준 `dropDuplicatesWithinWatermark`, 또는 `foreachBatch`에서 `MERGE`로 멱등하게 씁니다.

```python
from pyspark.sql import Window, functions as F

def upsert(batch_df, batch_id):
    # 같은 키가 한 배치에 여러 번 오면 가장 최신 변경만 남긴다
    w = Window.partitionBy("order_id").orderBy(F.col("updated_at").desc())
    (batch_df.withColumn("rn", F.row_number().over(w))
        .filter("rn = 1").drop("rn").createOrReplaceTempView("u"))
    batch_df.sparkSession.sql("""
      MERGE INTO main.sales.orders t USING u ON t.order_id = u.order_id
      WHEN MATCHED AND u.updated_at > t.updated_at THEN UPDATE SET *
      WHEN NOT MATCHED THEN INSERT *""")
```

`foreachBatch`는 재시도될 수 있으므로 **같은 배치가 두 번 와도 결과가 같게** 써야 합니다. `updated_at` 비교를 넣으면 늦게 도착한 옛 변경이 최신 값을 덮지 않습니다.

## 4-3. 출력 모드

| 모드 | 내보내는 것 |
|---|---|
| append | 더 바뀌지 않는 행만 |
| update | 이번에 바뀐 행 |
| complete | 상태 전체 |

## 4-4. 운영

- checkpoint는 쿼리마다 따로
- 지연(입력 대비 처리 속도, Kafka lag) 모니터링과 알림
- 실패 시 자동 재시작(Job 재시도)
- 스키마 변화와 불량 데이터는 rescued data, 별도 격리 테이블

# 5. Real-time mode

Databricks 문서는 마이크로배치보다 **최대 100배 빠를 수 있는** 트리거 유형으로 설명합니다(최댓값). 직접 쿼리로 쓸 때 조건은 다음과 같습니다.

| 조건 |
|---|
| classic compute, DBR 16.4 LTS 이상 |
| autoscaling 끔, Photon 끔, spot 끔 |
| `spark.databricks.streaming.realTimeMode.enabled=true` |
| 출력 모드는 update |

사기 탐지처럼 즉시 반응이 필요한 경우에 씁니다. 조건이 많아 지원되는 소스·싱크·연산을 먼저 확인해야 합니다.

# 6. 답변 예시

> 먼저 결과가 몇 초 안에 필요한지와 데이터 양, 허용 가능한 지연 데이터를 확인합니다. 분 단위라면 Structured Streaming 마이크로배치로 Bronze, Silver, Gold를 구성하고, 주기 실행으로 충분하면 availableNow로 비용을 줄입니다. 늦은 데이터는 watermark, 중복은 MERGE로 멱등 처리하고, checkpoint와 lag 모니터링을 둡니다. 1초 미만이 꼭 필요할 때만 real-time mode를 검토합니다.

# 7. 꼬리 질문

**Q. exactly-once는 어떻게?** 다시 읽을 수 있는 소스, checkpoint, 그리고 Delta처럼 트랜잭션을 지원하거나 멱등한 sink의 조합입니다. 외부 시스템에 쓰면 키 기반 upsert로 중복을 흡수해야 합니다.

**Q. Kafka와 Spark의 역할은?** Kafka는 메시지를 보관하고 전달하며, Spark는 읽어서 변환·적재합니다.

**Q. 처리가 입력보다 느리면?** 파티션 수, 클러스터 크기, `maxOffsetsPerTrigger`, 상태 크기, skew를 봅니다.

# 8. 스스로 점검

- watermark가 없으면 왜 문제인지 말할 수 있나
- `availableNow`가 어떤 상황에 좋은지 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q4. 비용 최적화는 어떻게 하겠습니까](/dataengineering/interview-cost-optimization/)    
다음: [Q6. checkpoint를 설명해 주세요](/dataengineering/interview-checkpoint/)
