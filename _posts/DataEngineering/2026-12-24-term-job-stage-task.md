---
title: "[DE/용어] Job, Stage, Task, Partition"
categories:
  - Spark
permalink: /dataengineering/term-job-stage-task/
tags:
  - Glossary
  - Performance
toc: true
toc_sticky: true
last_modified_at: 2027-01-01
---

확인일: 2026-12-24    
[Cluster Mode Overview](https://spark.apache.org/docs/latest/cluster-overview.html) · [RDD Programming Guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html) · [Spark Web UI](https://spark.apache.org/docs/latest/web-ui.html) · [SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
{: .notice--warning}

# 한 줄 정의

action 하나가 **Job**, job을 셔플 경계로 나눈 것이 **Stage**, stage에서 파티션 하나를 처리하는 것이 **Task**입니다.

```
action (count, write ...)
 └─ Job
     ├─ Stage 1 : 읽기 → 필터           태스크 = 파티션 수
     │      ── 셔플 ──
     └─ Stage 2 : 집계 → 저장           태스크 = 셔플 파티션 수
```

# 파티션 수와 병렬도

| 상황 | 결과 |
|---|---|
| 파티션이 코어보다 적음 | 코어가 놂 |
| 파티션이 지나치게 많음 | 작은 태스크의 관리 비용 |
| 파티션 하나가 큼 | spill, OOM |

셔플 파티션 기본값은 `spark.sql.shuffle.partitions=200`이고, AQE가 실행 중에 작은 파티션을 합칩니다.

# Spark UI에서 보는 순서

Jobs → 오래 걸린 Stage → Tasks의 최소·중앙값·최대 시간.

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Driver와 Executor](/dataengineering/term-driver-executor/) | 누가 나누고 누가 실행하는가 |
| [Shuffle](/dataengineering/term-shuffle/) | stage가 갈리는 지점 |
| [Data Skew](/dataengineering/term-data-skew/) | 태스크 시간이 벌어지는 이유 |

# 로컬에서 직접 테스트한 결과

339MB Parquet 파일 4개를 읽으면서 쿼리와 설정을 바꾸고, 이벤트 로그에서 stage별 태스크 수를 셌습니다. 숫자가 그대로 보이도록 AQE는 껐습니다.

| 쿼리 | `maxPartitionBytes` | `shuffle.partitions` | stage별 태스크 수 |
|---|---|---|---|
| 읽기만 | 128MB | 8 | 4 |
| 읽기만 | 16MB | 8 | 21 |
| `groupBy` | 16MB | 8 | 21 → 8 |
| `groupBy` | 16MB | 200 | 21 → 200 |
| `groupBy` + `orderBy` | 16MB | 8 | 21 → 8 → 8 → 8 |

![쿼리와 설정에 따른 stage별 태스크 수](/assets/images/local-tests/job-stage-task.png)

- 읽기 stage의 태스크 수는 `maxPartitionBytes`와 파일 크기, **코어 수**가 함께 정합니다. 128MB일 때 4개인 것은 **파일이 4개이고 하나(약 85MB)가 분할 상한보다 작았기 때문**입니다. 코어를 1개나 2개로 줄여도 4개였습니다.
- 코어를 8개로 늘리면 8개가 됐습니다. Spark는 코어당 데이터 양이 `maxPartitionBytes`보다 작으면 분할 상한을 그만큼 낮추는데, 이때 상한이 약 44MB가 되어 파일이 둘씩 나뉩니다. ([소스](https://github.com/apache/spark/blob/v4.0.1/sql/core/src/main/scala/org/apache/spark/sql/execution/datasources/FilePartition.scala)) 16MB일 때는 코어 수와 관계없이 21~22개였습니다.
- 셔플 뒤 stage의 태스크 수는 `shuffle.partitions`가 정했습니다.
- `orderBy`를 더하면 stage가 둘 늘었습니다. 셔플 하나와, 정렬 범위를 정하려고 값을 미리 살펴보는 작업 때문입니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
| 쿼리와 설정별 태스크 수 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |
