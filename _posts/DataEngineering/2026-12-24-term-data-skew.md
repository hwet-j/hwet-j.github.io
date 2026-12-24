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
last_modified_at: 2026-12-24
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

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
