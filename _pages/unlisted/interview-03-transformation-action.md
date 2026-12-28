---
title:  "[DE/면접] Q3. Spark transformation과 action"
layout: single
permalink: /dataengineering/interview-transformation-action/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 3
excerpt_text: "지연 평가, narrow와 wide, stage, 캐시"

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
[RDD Programming Guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html)
{: .notice--warning}

# 한 줄로

**transformation은 할 일을 적어 두는 것이고, action은 그 일을 실제로 시키는 것**입니다.

# 1. 지연 평가(lazy evaluation)

Spark는 transformation을 만나도 바로 계산하지 않습니다. "이런 연산을 적용할 것"이라고 기억만 해 둡니다. action이 호출되면 그때 전체를 보고 최적화해서 실행합니다.

식당 비유로, 주문을 하나씩 받자마자 요리하지 않고 **주문서를 다 받은 뒤 한 번에 효율적인 순서로 요리**하는 것입니다.

```python
df = spark.table("SALES.ORDERS")                 # transformation
a = df.filter("status = 'DONE'")                 # transformation
b = a.select("order_id", "amount")               # transformation
b.count()                                        # action: 여기서 실행
```

덕분에 `select` 컬럼만 읽고(column pruning), `filter`를 파일 읽기 단계로 당기는(predicate pushdown) 최적화가 가능합니다.

# 2. 대표 연산

| transformation | action |
|---|---|
| `select`, `filter`, `withColumn` | `show`, `take`, `first` |
| `join`, `union`, `distinct` | `count` |
| `groupBy(...).agg(...)` | `collect`, `toPandas` |
| `orderBy`, `repartition`, `coalesce` | `write.save`, `saveAsTable` |
| `map`, `flatMap` (RDD) | `reduce`, `foreach` |

# 3. narrow와 wide

| 구분 | 의미 | 셔플 | 예 |
|---|---|---|---|
| narrow | 입력 파티션 하나가 출력 하나에 대응 | 없음 | `filter`, `select`, `map`, `union` |
| wide | 여러 파티션의 데이터를 모아야 함 | 있음 | `groupBy`, `join`, `distinct`, `orderBy`, `repartition` |

wide 연산에서 **stage가 나뉩니다.** 성능 문제는 대개 여기서 생깁니다.

```
stage 1: 읽기 → filter → select      (narrow, 파이프라인으로 한 번에)
   ↓ 셔플
stage 2: groupBy 집계 → 저장
```

예외: 작은 테이블을 broadcast하는 조인은 셔플 없이 처리될 수 있습니다. `coalesce`는 파티션을 줄일 때 셔플을 피할 수 있습니다.

# 4. 캐시

action을 두 번 호출하면 기본적으로 **처음부터 다시 계산**할 수 있습니다.

```python
x = df.filter("status = 'DONE'").cache()
x.count()     # 첫 action에서 캐시가 채워짐
x.show()      # 캐시 사용
x.unpersist()
```

- `cache()`도 지연 평가라서 action이 있어야 채워집니다.
- 여러 번 재사용하고 만드는 비용이 큰 경우에만 씁니다. 메모리를 차지합니다.

# 5. 실행 계획 보기

```python
b.explain()
```

`Exchange`라는 노드가 보이면 셔플이 일어나는 지점입니다.

# 6. 답변 예시

> Spark 연산은 transformation과 action으로 나뉩니다. transformation은 새로운 DataFrame을 정의할 뿐 지연 평가되고, action이 호출될 때 전체 계획이 최적화되어 실행됩니다. transformation은 셔플이 없는 narrow와 셔플이 생기는 wide로 나뉘는데, wide에서 stage가 분리되므로 성능 튜닝 때 먼저 확인합니다.

# 7. 꼬리 질문

**Q. 지연 평가의 장점은?** 전체 흐름을 보고 필요 없는 컬럼과 행을 일찍 버리는 최적화가 가능합니다.

**Q. 단점은?** 값 변환이나 UDF처럼 실행 중에 나는 오류는 action 시점에야 드러나 어느 줄 문제인지 찾기 어려울 수 있습니다. 없는 컬럼 같은 분석 오류는 classic PySpark에서 바로 납니다.

**Q. `collect`는 왜 위험한가?** 결과 전체가 드라이버 메모리로 옵니다. `spark.driver.maxResultSize`(기본 1g)를 넘으면 작업이 중단되고, 크면 드라이버 OOM이 납니다. `limit`이나 `take`를 씁니다.

# 8. 스스로 점검

- `filter`, `count`, `join`, `write`를 각각 분류할 수 있나
- stage가 어디서 나뉘는지 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q2. Hadoop에서 Databricks로 마이그레이션한다면](/dataengineering/interview-hadoop-migration/)    
다음: [Q4. 비용 최적화는 어떻게 하겠습니까](/dataengineering/interview-cost-optimization/)
