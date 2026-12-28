---
title:  "[DE/면접] Q20. Spark 작업이 느리거나 OOM이 나면"
layout: single
permalink: /dataengineering/interview-slow-job/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 20
excerpt_text: "Spark UI로 원인 좁히기, skew와 spill, salting, OOM"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-25
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-25)    
[Spark UI guide](https://docs.databricks.com/aws/en/optimizations/spark-ui-guide/) · [Skew and spill](https://docs.databricks.com/aws/en/optimizations/spark-ui-guide/long-spark-stage-page) · [SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
{: .notice--warning}

# 한 줄로

**추측으로 설정을 바꾸지 않고**, 어느 단계가 느린지 찾고 원인을 확인한 뒤 하나씩 고칩니다.

# 1. 먼저 확인할 것

| 질문 | 의미 |
|---|---|
| 원래 느렸나, 갑자기 느려졌나 | 갑자기라면 데이터량, 코드, 런타임, 소스의 변화부터 |
| 실행이 느린가, 대기가 긴가 | 클러스터 시작이나 자원 대기일 수 있음 |
| 입력이 늘었나 | 전날과 건수·크기 비교 |

# 2. Spark UI로 좁히기

문서가 안내하는 순서입니다.

```
Jobs Timeline → 가장 긴 stage → skew·spill 확인 → I/O 문제인지 확인
```

| 보이는 것 | 원인 후보 | 대응 |
|---|---|---|
| Summary Metrics의 Max가 75th percentile보다 50% 이상 큼 | **skew**(쏠림) | 아래 3절 |
| Spill 수치가 있음 | 실행 메모리 부족 | 파티션을 늘림, 읽는 컬럼·행 축소, 메모리 큰 노드 |
| 태스크가 1개뿐인 stage | 나눠 처리하지 못함 | gzip 파일 하나, 단일 연결 JDBC, `PARTITION BY` 없는 윈도우 함수, `repartition(1)` |
| 태스크가 아주 많고 각각 짧음 | 작은 파일 | 파일 합치기(`OPTIMIZE`) |
| GC 시간이 김 | 메모리 압박 | 캐시 정리, 큰 객체·UDF 확인 |

# 3. skew 고치기

특정 값에 데이터가 몰려 태스크 하나만 오래 도는 상황입니다.

먼저 몰린 키를 찾습니다.

```sql
SELECT customer_id, count(*) AS cnt
FROM SALES.ORDERS
GROUP BY customer_id
ORDER BY cnt DESC
LIMIT 20;
```

| 순서 | 방법 | 설명 |
|---|---|---|
| 1 | 의미 없는 키 제거 | `NULL`, `'UNKNOWN'`, `-1`이 몰려 있으면 따로 처리 |
| 2 | 브로드캐스트 조인 | 한쪽이 작으면 셔플을 없앰 |
| 3 | AQE | 큰 파티션을 자동으로 나눔 |
| 4 | salting | 키에 임의 번호를 붙여 분산 |

AQE는 파티션이 **중앙값의 5배보다 크고, 동시에 256MB보다 클 때** 쏠림으로 봅니다(Spark 기본값). 둘 중 하나라도 못 미치면 나누지 않습니다.

salting 예: 큰 쪽에는 0~9를 임의로, 작은 쪽은 10배로 복제합니다.

```python
from pyspark.sql import functions as F

N = 10
big   = orders.withColumn("salt", (F.rand() * N).cast("int"))
small = customers.withColumn("salt", F.explode(F.sequence(F.lit(0), F.lit(N - 1))))
result = big.join(small, ["customer_id", "salt"]).drop("salt")
```

# 4. OOM이 나면

| 어디서 | 흔한 원인 | 대응 |
|---|---|---|
| 드라이버 | `collect()`, `toPandas()`, 너무 큰 브로드캐스트 | 결과를 테이블로 저장, 브로드캐스트 해제 |
| 익스큐터 | skew, 큰 파티션, 큰 컬럼, Python UDF | 쏠림 해소, 파티션 늘리기 |

메모리를 늘리는 것은 원인을 확인한 뒤의 선택입니다. 쏠림이 원인이면 메모리를 두 배로 해도 데이터가 늘 때 다시 납니다.

# 5. 답변 예시

> 먼저 언제부터 느려졌는지와 입력 건수를 비교합니다. 그다음 Spark UI에서 가장 긴 stage를 찾아 태스크 시간의 최댓값과 75퍼센타일을 비교하고 spill을 봅니다. 최댓값만 크면 쏠림이므로 몰린 키를 확인합니다. NULL이면 분리하고, 작은 테이블이면 브로드캐스트로 바꾸고, 그래도 안 되면 salting을 씁니다. 바꿀 때는 한 번에 하나씩 바꾸고 전후 시간을 비교합니다.

# 6. 꼬리 질문

**Q. 클러스터를 키우면 안 되나?** 쏠림이면 태스크 하나가 문제라 노드를 늘려도 빨라지지 않습니다.

**Q. `repartition`과 `coalesce` 차이는?** `repartition`은 셔플해서 고르게 나누고, `coalesce`는 셔플 없이 합쳐서 줄이기만 합니다. 고르지 않을 수 있습니다.

**Q. AQE가 있는데 왜 여전히 쏠리나?** 두 기준을 모두 넘지 못했거나, 조인이 아닌 집계이거나, 조인 종류상 나눌 수 없는 쪽일 수 있습니다.

# 7. 스스로 점검

- 설정값을 말하기 전에 원인을 확인하는 방법을 말하고 있나
- 쏠림일 때 노드 추가가 효과 없는 이유를 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q19. 데이터 모델링은 어떻게 합니까](/dataengineering/interview-data-modeling/)    
다음: [Q21. SQL 문제: 윈도우 함수](/dataengineering/interview-sql-window/)
