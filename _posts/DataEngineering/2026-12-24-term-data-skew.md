---
title: "[DE/용어] Data Skew"
categories:
  - Spark
permalink: /dataengineering/term-data-skew/
tags:
  - Glossary
  - Performance
toc: true
toc_sticky: true
last_modified_at: 2026-12-31
---

확인일: 2026-12-24    
[SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html) · [Spark Web UI](https://spark.apache.org/docs/latest/web-ui.html)
{: .notice--warning}

# 한 줄 정의

**Skew**는 특정 키에 데이터가 몰려 일부 파티션만 매우 커지는 현상입니다.

# 증상

- stage의 태스크 대부분은 끝났는데 몇 개만 오래 걸림
- Spark UI에서 태스크 시간과 읽은 크기의 **최댓값이 중앙값보다 훨씬 큼**

```python
df.groupBy("customer_id").count().orderBy("count", ascending=False).show(10)
```

# AQE의 skew join 처리

`spark.sql.adaptive.skewJoin.enabled`(기본 true)는 큰 파티션을 나눠 처리합니다. 파티션이 **중앙값의 5배**(`skewedPartitionFactor`)보다 크고 **256MB**(`skewedPartitionThresholdInBytes`)보다 클 때 skew로 봅니다.

# 그 밖의 방법

| 방법 | 내용 |
|---|---|
| NULL·기본값 키 분리 | 의미 없는 키가 몰리는 경우가 흔함 |
| broadcast join | 상대 테이블이 작을 때 |
| salting | 키에 임의 값을 붙여 분산 |

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Shuffle](/dataengineering/term-shuffle/) | skew가 드러나는 단계 |
| [Spill](/dataengineering/term-spill/) | 큰 파티션의 spill |
| [Job·Stage·Task](/dataengineering/term-job-stage-task/) | 태스크 시간 편차 |
| [OOM](/dataengineering/term-oom/) | 한 태스크의 메모리 초과 |

# 로컬에서 직접 테스트한 결과

8,000,000행 중 80%가 같은 `store_id`인 데이터를 sort-merge join으로 조인했습니다. 데이터가 작아서 skew 판정 기준(기본 256MB)과 목표 파티션 크기를 4MB로 낮췄습니다.

| AQE | 전체 시간 | 조인 태스크 | 가장 큰 태스크의 행 수 | 행 수 중앙값 | 가장 긴 태스크 | 시간 중앙값 |
|---|---|---|---|---|---|---|
| 끔 | 6.75초 (6.5~6.8) | 8개 | 6,584,246 | 209,534 | 5.15초 (4.9~5.4) | 0.3초 |
| 켬 | **3.4초** (3.2~3.7) | 11개 | 1,646,531 | 217,753 | 1.7초 (1.5~1.7) | 0.3초 |

![AQE를 껐을 때와 켰을 때의 조인 태스크](/assets/images/local-tests/skew.png)

- 끄면 태스크 하나가 전체의 80% 넘게 맡았습니다. 태스크 시간의 최댓값(5.15초)이 중앙값(0.3초)의 약 17배입니다.
- 켜면 큰 파티션이 4개로 나뉘어 태스크가 11개가 됐고, 전체 시간은 절반이 됐습니다.
- 4개로 나뉜 것은 **앞 단계의 태스크가 4개**였기 때문입니다. 앞 단계를 16개로 늘리니 16개로 나뉘어 조인 태스크가 23개가 됐고, 가장 큰 태스크는 412,175행으로 줄었습니다. AQE가 켜져 있어도 앞 단계 태스크가 적으면 목표 크기보다 크게 나뉠 수 있습니다.
- 기본값에서는 파티션이 256MB를 넘고, 동시에 중앙값의 5배보다 커야 나뉩니다. 켜져 있는데도 효과가 없다면 이 두 기준부터 확인합니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 시간은 Spark를 새로 띄워 시험 전체를 4번 반복한 값의 중앙값이고, 괄호는 최소~최대입니다. 이미지는 그중 한 번의 출력입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
| AQE 유무에 따른 태스크별 행 수와 시간 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |
