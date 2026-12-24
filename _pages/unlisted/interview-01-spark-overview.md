---
title:  "[DE/면접] Q1. Spark를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-spark-overview/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 1
excerpt_text: "분산 처리 엔진으로서의 구조, 지연 평가, 파티션, 메모리 사용"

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
[Spark Cluster Mode](https://spark.apache.org/docs/latest/cluster-overview.html) · [RDD Programming Guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html) · [Tuning Spark](https://spark.apache.org/docs/latest/tuning.html)
{: .notice--warning}

# 한 줄로

Spark는 **큰 데이터를 여러 대의 컴퓨터에 나눠서 처리하는 엔진**입니다.

# 1. 왜 필요한가

데이터가 한 대의 메모리와 디스크로 감당이 안 되면 나눠야 합니다. 나누면 "어떻게 나눌지, 누가 어떤 조각을 처리할지, 중간에 한 대가 죽으면 어떻게 할지"를 누군가 관리해야 합니다. Spark가 그 관리를 해 줍니다. 개발자는 표를 다루듯 코드를 쓰면 됩니다.

비유하면 **드라이버는 작업 반장**, **익스큐터는 작업자**, **파티션은 나눠 놓은 일감**입니다.

# 2. 꼭 알아야 하는 용어

| 용어 | 뜻 |
|---|---|
| Driver | 코드를 실행하고 계획을 세워 일을 나눠 주는 프로세스 |
| Executor | 실제로 계산하고 데이터를 보관하는 프로세스 |
| Partition | 데이터를 나눈 조각. 태스크 하나가 파티션 하나를 처리 |
| DAG | 연산들이 어떤 순서로 이어지는지 나타낸 그래프 |
| Shuffle | 데이터를 파티션 사이에서 다시 섞는 일. 비싼 작업 |

# 3. 동작 흐름

```
코드 작성 → (action 호출) → 논리 계획 → 최적화 → 물리 계획
→ Job → 셔플 경계로 Stage 분할 → 파티션 수만큼 Task → 익스큐터에서 실행
```

```python
df = spark.table("SALES.ORDERS")          # 아직 안 읽음
daily = (df.filter("order_dt >= '2026-01-01'")
           .groupBy("order_dt").count())  # 아직 계획만
daily.show()                              # 여기서 실제 실행
```

- DataFrame과 SQL은 같은 엔진(Catalyst 옵티마이저)을 거치므로 성능 차이가 거의 없습니다. (일반적으로 알려진 설명)
- 장애가 나면 Spark는 **어떤 연산으로 만들었는지(lineage)** 를 알기 때문에 잃어버린 파티션을 다시 계산할 수 있습니다.

# 4. 구성 요소

| 구성 | 하는 일 |
|---|---|
| Spark SQL, DataFrame | 정형 데이터 처리 |
| Structured Streaming | 계속 들어오는 데이터를 같은 API로 처리 |
| MLlib | 분산 머신러닝 |
| pandas API on Spark | pandas 문법을 분산으로 |
| Spark Connect | 클라이언트와 서버를 분리해 원격에서 접속 |

# 5. 메모리를 쓰는 방식

"Spark는 인메모리라서 빠르다"는 말은 절반만 맞습니다.

- 힙에서 300MB를 뺀 영역의 `spark.memory.fraction`(기본 0.6)을 **실행(셔플, 조인, 정렬)과 저장(캐시)** 이 함께 씁니다.
- 모자라면 **디스크로 내려 씁니다(spill).** 느려지지만 실패하지 않는 경우가 많습니다.
- 그래도 한 태스크의 작업 집합이 너무 크면 OOM이 납니다. 처방은 대개 **병렬도를 늘려 태스크당 데이터를 줄이는 것**입니다.

# 6. 답변 예시

**30초**

> Spark는 대용량 데이터를 여러 노드에 나눠 처리하는 분산 처리 엔진입니다. 드라이버가 실행 계획을 만들고 익스큐터가 파티션 단위 태스크를 병렬로 실행합니다. 변환은 지연 평가되어 실행 시점에 전체 계획을 최적화할 수 있습니다.

**2분 (이어서)**

> action이 호출되면 job이 만들어지고, 셔플이 필요한 지점에서 stage가 나뉩니다. stage 안에서는 파티션 수만큼 태스크가 돌기 때문에 파티션 설계가 성능에 직접 영향을 줍니다. SQL, 배치, 스트리밍을 같은 API로 다룰 수 있고, 메모리를 활용하되 모자라면 디스크에 spill합니다. 실무에서는 셔플 크기와 태스크 시간 편차를 Spark UI에서 확인하며 튜닝합니다.

# 7. 꼬리 질문

**Q. MapReduce와 차이는?**
MapReduce는 map과 reduce 단계마다 결과를 디스크에 쓰고 다음 작업이 다시 읽습니다. Spark는 여러 연산을 DAG로 묶어 중간 결과를 메모리에서 이어 처리할 수 있어 반복 작업에 유리합니다. (일반적인 설명)

**Q. RDD, DataFrame, Dataset 차이는?**
RDD는 낮은 수준의 분산 컬렉션이라 옵티마이저 도움을 못 받습니다. DataFrame은 스키마가 있는 표이며 옵티마이저가 최적화합니다. Dataset은 타입 안전성을 더한 것으로 Scala/Java에서 씁니다. Python에서는 DataFrame을 씁니다.

**Q. 파티션이 너무 많거나 적으면?**
많으면 작은 태스크가 많아져 스케줄링 비용이 커지고, 적으면 태스크 하나가 커져 OOM이나 spill이 납니다. 셔플 파티션 기본값은 200(`spark.sql.shuffle.partitions`)이고 AQE가 작은 것들을 합쳐 줍니다.

# 8. 스스로 점검

- 드라이버와 익스큐터의 역할을 말로 설명할 수 있나
- 왜 `filter`만 해서는 아무 일도 안 일어나는지 설명할 수 있나
- "Spark는 메모리에서만 처리한다"가 왜 틀렸는지 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

다음: [Q2. Hadoop에서 Databricks로 마이그레이션한다면](/dataengineering/interview-hadoop-migration/)
