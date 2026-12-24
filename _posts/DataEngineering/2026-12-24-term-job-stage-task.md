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
last_modified_at: 2026-12-24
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

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
