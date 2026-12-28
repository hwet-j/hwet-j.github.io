---
title:  "[DE/Spark] 스트리밍 조인과 워터마크: 증분 처리가 깨지는 경우 정리"
excerpt: "워터마크, 정적 테이블·동적 테이블 조인, 스트림-스트림 조인, 비결정적 함수와 증분 갱신(SELECT vs WHERE), outer join에서 매칭을 못 찾아 타겟이 갱신되지 않는 경우를 공식 문서 기준으로 정리"

categories:
  - Spark
tags:
  - [Structured Streaming, Watermark, Stream Join, Materialized View, Databricks]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/spark-streaming-join-watermark-incremental/

date: 2026-11-25
last_modified_at: 2026-12-28
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-25, 원문 재확인: 2026-11-30)    
[Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html) ·
[Databricks: Apply watermarks](https://docs.databricks.com/aws/en/structured-streaming/watermarks) ·
[Databricks: Work with joins](https://docs.databricks.com/aws/en/transform/join) ·
[Databricks: Optimize stateful processing with watermarks](https://docs.databricks.com/aws/en/ldp/stateful-processing) ·
[Databricks: Transform data with pipelines](https://docs.databricks.com/aws/en/ldp/transform) ·
[Databricks: Incremental refresh for materialized views](https://docs.databricks.com/aws/en/optimizations/incremental-refresh)
{: .notice--warning}

> 이 글은 **공식 문서를 대조해 정리한 것**이며, **직접 실행·측정한 테스트 결과가 아닙니다.** 설계 해석이 들어간 부분은 "추정"으로 표시했습니다. (10장 근거 표 참고)

# 1. 상황

스트리밍(증분) 파이프라인을 만들다 보면 다음 질문이 연달아 나옵니다.

- 주문(스트림)에 **고객 마스터(정적 테이블)** 를 붙였는데, 마스터가 **나중에 들어오면** 결과는 어떻게 되나?
- 주문 스트림과 결제 스트림처럼 **둘 다 계속 들어오는 테이블**끼리는 어떻게 조인하나? 워터마크는 왜 필요한가?
- 어떤 쿼리는 증분으로 갱신되는데, 어떤 쿼리는 **매번 전체를 다시 계산**한다. 무엇이 증분을 깨뜨리나? (`current_timestamp()`를 SELECT에 썼는지 WHERE에 썼는지에 따라 달라진다는 이야기를 들었다)
- **LEFT/FULL OUTER JOIN**을 썼는데 **매칭이 나중에 도착해도 타겟 테이블이 갱신되지 않는다.**

이 글은 이 질문들을 **"어떤 엔진 기능이 어떤 조건에서 어떻게 동작하는가"** 순서로 정리합니다.

# 2. 먼저 구분: 세 가지 "증분" 엔진

같은 "증분"이라도 **엔진이 다르면 규칙이 다릅니다.** 이 글의 규칙이 어느 쪽에 해당하는지 항상 확인해야 합니다.

| 구분 | 무엇 | 이 글에서 다루는 규칙 |
|---|---|---|
| **Structured Streaming** (`readStream`) | 스트림을 마이크로배치로 처리. **상태(state)** 를 들고 있을 수 있음 | 워터마크, 스트림-정적 조인, 스트림-스트림 조인 (3~6장) |
| **스트리밍 테이블 (Lakeflow 파이프라인)** | Structured Streaming 위에서 선언형으로 정의. 조인 규칙은 위와 같음 | 정적 테이블 변경 시 재계산 없음 (4장) |
| **Materialized View (MV)** | **쿼리 결과를 증분 갱신**하되, 못 하면 **전체 재계산으로 폴백**. 상태가 아니라 **변경분(changeset) 계산** 방식 | 증분 지원/미지원 함수, SELECT vs WHERE, outer join (7~8장) |

핵심 차이: **스트림은 "한 번 처리한 입력을 다시 보지 않는다."** MV는 **"못 하겠으면 처음부터 다시 계산한다."** 그래서 같은 outer join이라도 문제의 모양이 다릅니다. (9장에서 비교)

# 3. 워터마크 (Watermark)

## 3-1. 무엇인가

워터마크는 **"이벤트 시간(event time) 기준으로 데이터가 최대 얼마나 늦게 올 수 있다고 볼 것인가"** 를 엔진에 알려 주는 임계값입니다.

```python
from pyspark.sql.functions import window

counts = (events
    .withWatermark("event_dt", "10 minutes")     # 이벤트 시간 컬럼 + 허용 지연
    .groupBy(window("event_dt", "5 minutes"), "order_id")
    .count())
```

## 3-2. 어떻게 계산되나

- 엔진이 본 **최대 이벤트 시간(max event time)** 에서 지연 임계값을 뺀 값이 워터마크입니다.
- 워터마크는 **각 트리거(마이크로배치) 시작 시점에** 갱신됩니다. 예: `12:14` 데이터를 보면 다음 트리거의 워터마크는 `12:04`(임계값 10분).
- 윈도우 종료 시각 `T`에 대해 `(max event time - 임계값) > T`가 되면, 그 윈도우의 **상태를 지우고 이후 늦은 데이터는 무시**합니다.

## 3-3. 보장은 한쪽 방향만

| 상황 | 공식 문서의 보장 |
|---|---|
| 지연이 임계값 **이내** | **버리지 않음을 보장** |
| 지연이 임계값 **초과** | **버려질 수도, 집계될 수도 있음** (보장 없음) |

- 임계값이 짧으면 **지연 낮음 + 상태 작음**, 대신 **늦은 데이터를 덜 받아 줌**. 길면 반대입니다.

## 3-4. 출력 모드와 상태 정리

| 출력 모드 | 동작 | 워터마크로 상태 정리 |
|---|---|---|
| **Append** | 워터마크가 윈도우를 넘은 뒤에야 **최종 행을 한 번** 기록 | 됨 |
| **Update** | 윈도우가 워터마크보다 오래될 때까지 **계속 갱신** | 됨 |
| **Complete** | 결과 전체를 매번 다시 기록 | **안 됨** (모든 상태 보존) |

## 3-5. 워터마크가 "먹지 않는" 흔한 실수 (공식 문서의 조건)

```python
# (X) 집계 컬럼과 워터마크 컬럼이 다름 - Append 모드에서는 오류, 그 밖의 모드에서는 상태가 정리되지 않음
df.withWatermark("time", "1 min").groupBy("time2").count()

# (X) 워터마크를 집계 '뒤'에 선언 - Append 모드에서는 오류
df.groupBy("time").count().withWatermark("time", "1 min")

# (O) 같은 컬럼, 집계 '앞'에서 선언
df.withWatermark("time", "1 min").groupBy(window("time", "5 min")).count()
```

- 워터마크는 집계에 **이벤트 시간 컬럼(또는 그 컬럼의 window)** 이 들어 있어야 효과가 있습니다.
- **정적(배치) DataFrame에 `withWatermark`를 써도 아무 일도 일어나지 않습니다.**

## 3-6. 입력이 여러 개일 때

- 스트림마다 **각자의 최대 이벤트 시간**을 추적하고, 상태 연산에는 **하나의 전역 워터마크**를 씁니다.
- 기본은 **최솟값(min)** — 느린 쪽 스트림 때문에 데이터가 부당하게 늦은 것으로 처리되는 것을 막습니다.
- `spark.sql.streaming.multipleWatermarkPolicy = max`로 바꾸면 **느린 스트림의 데이터를 공격적으로 버립니다.** 신중히 써야 합니다.

# 4. 정적 테이블 ↔ 동적(스트림) 테이블 조인 (Stream-static join)

## 4-1. 동작

```python
stream_df = spark.readStream.table("SALES.ORDERS")
static_df = spark.read.table("SALES.CUSTOMERS").select("customer_id", "grade")

joined = stream_df.join(static_df, "customer_id", "left")
```

| 항목 | 내용 |
|---|---|
| 상태 | **없음(stateless)**. 워터마크 필요 없음 |
| 매칭 대상 | **새로 도착한 스트림 행**만, **그 시점의 정적 테이블 최신 버전**과 매칭 |
| 지연 | 낮음 |
| 조건 | 정적 Delta 테이블은 **느리게 변하는(slowly-changing)** 것을 권장 |

## 4-2. 정적 쪽이 바뀌면? (가장 헷갈리는 부분)

- **출력이 결정적이지 않습니다.** 정적 쪽이 변하면 마이크로배치마다 다른 버전과 조인되므로, 같은 입력도 **재처리 시 결과가 달라질 수 있습니다.**
- **이미 처리한 스트림 행은 다시 조인되지 않습니다.** Lakeflow 파이프라인 문서: 스트림 데이터가 처리된 뒤 정적 테이블에 행이 추가·수정돼도 **전체 새로 고침(full refresh)을 하기 전에는 결과가 재계산되지 않습니다.**
- 파이프라인에서 정적 테이블을 읽는 시점:
  - **Triggered**: **업데이트가 시작된 시점**의 정적 테이블
  - **Continuous**: 업데이트를 처리할 때마다 **그때의 최신 버전**

## 4-3. 지원되는 조인 유형

| 스트림 위치 | 지원 | 미지원 |
|---|---|---|
| 스트림 JOIN 정적 | Inner, **Left Outer**, Left Semi | Right Outer, Full Outer |
| 정적 JOIN 스트림 | Inner, **Right Outer** | Left Outer, Full Outer, Left Semi |

- 즉 **스트림이 "보존되는 쪽(outer 쪽)"** 이어야 합니다. 정적 쪽 행을 보존하는 outer join은 지원하지 않습니다.

## 4-4. 운영에서 문제가 되는 모양 (설계 해석, 추정)

```
10:00 주문(고객 C9) 도착  → 고객 마스터에 C9 없음 → LEFT JOIN 결과 grade = NULL 로 타겟 기록
10:05 고객 마스터에 C9 적재
10:10 주문(고객 C9) 재전송 없음 → 10:00 행은 grade = NULL 로 영구 남음
```

- 이 현상은 문서가 말하는 **"이미 처리한 행은 재계산되지 않는다"의 직접적인 결과**입니다. (해석은 추정)
- 대응 선택지 (추정, 상황별):
  1. **조인 순서 보장**: 마스터 적재가 끝난 뒤 스트림을 처리하도록 파이프라인 의존성을 설계
  2. **보정 배치**: `grade IS NULL`인 행만 주기적으로 다시 조인해 `MERGE`로 갱신
  3. **전체 새로 고침**: 데이터가 작고 비용이 허용될 때
  4. **마스터를 스트림으로 바꿔 스트림-스트림 조인** — 단, 5장의 워터마크·상태 비용을 감수

# 5. 동적 ↔ 동적 테이블 조인 (Stream-stream join)

## 5-1. 왜 상태가 필요한가

두 입력 모두 **불완전한 뷰**입니다. 한쪽 행이 도착했을 때 상대편 짝이 **이미 왔을 수도, 앞으로 올 수도** 있어서, **양쪽 입력을 모두 상태로 버퍼링**해 두고 새 입력을 과거 입력과 매칭합니다.

## 5-2. 상태가 무한히 커지지 않게 하는 두 가지

공식 문서: 상태를 제한하려면 **둘 다** 필요합니다.

1. **양쪽 입력에 워터마크**
2. **두 입력 사이의 이벤트 시간 제약** (시간 범위 조건 또는 같은 윈도우 조인)

```python
from pyspark.sql.functions import expr

orders = spark.readStream.table("SALES.ORDERS").withWatermark("order_dt", "2 hours")
pays   = spark.readStream.table("SALES.PAYMENTS").withWatermark("pay_dt", "3 hours")

joined = orders.join(
    pays,
    expr("""
      order_id = pay_order_id AND
      pay_dt >= order_dt AND
      pay_dt <= order_dt + interval 1 hour
    """),
    "inner")
```

- 시간 범위 조건은 **워터마크를 건 컬럼과 같은 컬럼**을 써야 엔진이 "더 이상 매칭이 없다"를 판단할 수 있습니다. (Lakeflow 문서)
- **워터마크 없이 inner join**도 되지만, 키 전체를 매번 비교하고 **상태가 계속 커져** 성능에 영향을 줍니다.

## 5-3. 조인 유형별 요구사항

| 조인 | 필수 | 선택 |
|---|---|---|
| Inner | (없음, 상태 정리를 원하면 양쪽 워터마크 + 시간 제약) | 양쪽 워터마크 |
| **Left Outer** | **오른쪽 워터마크 + 시간 제약** | 왼쪽 워터마크 (상태 정리) |
| **Right Outer** | **왼쪽 워터마크 + 시간 제약** | 오른쪽 워터마크 |
| **Full Outer** | **한쪽 워터마크 + 시간 제약** | 반대쪽 워터마크 |
| Left Semi | 오른쪽 워터마크 + 시간 제약 | 왼쪽 워터마크 |

- **Outer join은 워터마크가 필수**입니다. 이유: NULL 결과를 만들려면 **"이 행은 앞으로도 매칭되지 않는다"** 는 것을 엔진이 알아야 하기 때문입니다.
- 스트림-스트림 조인은 마이크로배치에서 **Append 모드만** 지원합니다. (Databricks 실시간 모드는 Update 모드만 쓰므로 조건이 다릅니다)
- 조인 전후에 `mapGroupsWithState`/`flatMapGroupsWithState`는 쓸 수 없습니다.

## 5-4. Outer join 결과가 "늦게" 나오는 이유

- Outer NULL 행은 **워터마크 지연 + 시간 범위**만큼 기다린 뒤에야 나옵니다.
- 워터마크는 **마이크로배치가 끝날 때** 전진하고, **다음 배치**가 그 값으로 상태를 정리하고 outer 결과를 냅니다.
- 워터마크는 **새 데이터가 들어와야 전진**하므로, 한쪽 스트림에 **데이터가 한동안 안 들어오면 outer 결과가 더 늦어집니다.** 전진한 뒤에는 데이터 없는 배치가 한 번 더 돌아 상태를 정리합니다(`spark.sql.streaming.noDataMicroBatches.enabled` 기본 `true`).

## 5-5. 매칭을 못 찾아 타겟이 갱신되지 않는 경우 (스트림-스트림 Outer)

```
10:00 주문 O1 도착 → 결제 아직 없음 → 상태에 보관
(워터마크 + 시간 범위가 지나도록 결제가 안 옴)
10:30 엔진이 "O1은 매칭 없음" 확정 → (O1, NULL) 을 Append 로 타겟에 기록
10:45 결제 P1(O1) 뒤늦게 도착 → O1 상태는 이미 정리됨 → 매칭 불가
```

- **Append 모드에서는 한 번 기록한 `(O1, NULL)` 행을 엔진이 나중에 고쳐 쓰지 않습니다.** (공식: 조인은 Append만 지원하고, 매칭되지 않은 행은 임계값이 지나야 기록됨)
- 임계값을 넘겨 늦게 온 데이터는 **버려질 수 있고 보장이 없습니다.** → 결과적으로 타겟은 영구히 NULL 상태. (결합 해석은 추정)
- 반대로 **NULL이 확정되기 전에는** 타겟에 **아무것도 안 보입니다.** "행이 안 들어온다"처럼 보이는 것도 이 때문입니다.

대응 (상황별):

| 원인 | 대응 |
|---|---|
| 지연이 워터마크보다 큼 | **워터마크를 늘림** (상태 비용·지연 증가와 교환) |
| 시간 범위 조건이 실제 지연보다 좁음 | 조건 범위 확대, 또는 이벤트 시간 컬럼이 올바른지 확인 |
| 한쪽 스트림이 오래 비어 NULL이 안 나옴 | 데이터가 없는 동안 워터마크가 전진하지 않음 → 트리거/하트비트 설계 확인 |
| 워터마크 이후 지연이 불가피 | 내장 조인 한계 → 문서가 안내하는 **`transformWithState` 기반 커스텀 조인**, 또는 **보정 배치 `MERGE`** (선택) |
| 멀티 워터마크 | 기본 min. **max로 바꾸면 느린 쪽 데이터가 버려짐** |

## 5-6. 운영 제약

- **RocksDB 상태 저장소 + changelog 체크포인팅** 권장.
- 셔플 파티션 수는 **체크포인트를 만들 때 정해지고**, `spark.sql.shuffle.partitions`를 바꿔도 기존 체크포인트에는 적용되지 않습니다. 단, **DBR 18 LTS 이상에서 RocksDB 상태 저장소**를 쓰면 `spark.sql.streaming.stateStore.partitions`를 바꾸고 재시작해 상태를 유지한 채 조정할 수 있습니다.
- 상태 관리 방식(state store)을 바꾸려면 **새 체크포인트 위치**가 필요합니다.
- Spark 문서("Recovery Semantics after Changes in a Streaming Query")에 따르면 스트림-스트림 조인은 **스키마나 동등 조인 컬럼 변경이 허용되지 않고, 조인 유형(outer ↔ inner) 변경도 허용되지 않으며, 그 밖의 조인 조건 변경은 결과가 정의되지 않습니다.** 허용되지 않는 변경은 재시작한 쿼리가 **예측하기 어려운 오류로 실패할 가능성**이 큽니다. 집계의 그룹 키·집계 함수, 중복 제거 컬럼의 개수·타입 변경도 마찬가지입니다. (원문 확인, 2026-11-30)

# 6. 스트리밍에서 지원하지 않는 연산

공식 문서의 "Unsupported Operations"(Spark):

| 연산 | 상태 |
|---|---|
| `limit` / `take(n)` | 스트리밍 Dataset에서 미지원 |
| `distinct` | Spark 문서는 미지원으로 적지만 **Databricks 문서는 지원**. 상태가 무한히 커지지 않게 워터마크와 함께 사용. 대안은 `dropDuplicates`/`dropDuplicatesWithinWatermark` |
| 정렬 | **집계 이후 + Complete 모드**에서만 |
| 일부 outer join | 4·5장의 지원 표 참고 |
| 상태 연산 여러 개 연쇄 | **Update/Complete 모드에서 미지원**. Append에서도 `mapGroupsWithState` 뒤 다른 상태 연산 미지원. → 상태 연산 하나당 쿼리 하나로 분리 |
| `count()`, `show()`, `foreach()` | 직접 호출 불가 → `groupBy().count()`, 콘솔 sink, `writeStream.foreach` |

# 7. Materialized View의 증분 갱신: 되는 것과 안 되는 것

> MV는 **"증분 갱신을 시도하고, 안 되면 전체 재계산으로 폴백"** 합니다. 폴백은 **오류가 아니므로 조용히** 일어납니다. 그래서 **의도치 않은 전체 재계산**을 막으려면 이벤트 로그를 확인해야 합니다.

## 7-1. 선행 조건

- **서버리스 컴퓨트**에서만 증분 갱신 가능 (아니면 항상 전체 재계산)
- 소스 테이블에 **Row tracking**과 **Deletion vectors** 권장:
  ```sql
  ALTER TABLE SALES.ORDERS SET TBLPROPERTIES (
    delta.enableRowTracking = true,
    delta.enableDeletionVectors = true);
  ```
- 소스 지원: Delta, UC 관리형 Iceberg, MV, 스트리밍 테이블. **Volume, 외부 위치(external location), 외부 카탈로그(foreign catalog)는 증분 불가**

## 7-2. 연산별 지원 (공식 표 요약)

| 연산 | 증분 지원 | 비고 |
|---|---|---|
| SELECT 표현식 | O | **결정적 내장 함수 + 불변(immutable) UDF**만. Row tracking 필요 |
| GROUP BY, WITH(CTE), QUALIFY | O | |
| UNION ALL | O | Row tracking 필요 |
| WHERE, HAVING | O | HAVING은 **더 느린 집계 기법** 사용 |
| INNER / LEFT / RIGHT / FULL OUTER JOIN | O | Row tracking 필요 |
| LEFT SEMI | O (조건부) | **조인 조건이 동등(=)만** 일 때. **비동등 조건이면 전체 재계산** |
| LEFT ANTI, NOT EXISTS, NOT IN | O | |
| LEFT SEMI, EXISTS, IN | O (조건부) | 조인 조건이 **동등(=)만**일 때. 비동등이면 전체 재계산 |
| 윈도우 함수 (OVER) | O (조건부) | **PARTITION BY 컬럼을 명시**해야 증분화 |
| 재귀 CTE (`WITH RECURSIVE`) | **X** | 전체 재계산 |
| 기대조건(expectation) | 대체로 O | **expectation이 든 뷰를 읽거나, DROP expectation + NOT NULL 컬럼**이면 예외 |

## 7-3. 증분을 깨뜨리는 것들

| 원인 | 설명 |
|---|---|
| **비결정적 함수** | 아래 7-4 |
| **FLOAT/DOUBLE의 SUM·AVG·공분산** | 비결정적 결과가 나올 수 있어 **전체 새로 고침 강제**. `DECIMAL`로 캐스팅 (`SUM(CAST(revenue AS DECIMAL(18,2)))`) |
| **UDF** | 동작 변경을 감지해 전체 새로 고침을 시도하지만, 다른 함수/라이브러리를 호출하는 UDF는 **감지 못 할 수 있음** → 사용자가 직접 full refresh |
| **소스 테이블 교체** | `CREATE OR REPLACE TABLE`은 새 테이블 정체성 → 다음 갱신은 전체 재계산 (`QUERY_FINGERPRINT_CHANGED`) |
| **소스 재작성형 쓰기** | `INSERT OVERWRITE`, `replaceWhere`, 동적 파티션 덮어쓰기는 행을 다시 씀. `MERGE`/`UPDATE`는 row ID 유지 |
| **파일 액션 과다** | `TOO_MANY_FILE_ACTIONS` → 전체 재계산 |
| **비용 모델 거부** | 변경분이 너무 크거나(`CHANGESET_SIZE_THRESHOLD_EXCEEDED`), 테이블/스캔/조인 수/중첩 임계 초과 |
| **Row tracking 미설정** | `ROW_TRACKING_NOT_ENABLED` |

## 7-4. 비결정적 함수 — SELECT vs WHERE

공식 문서 원문 요지:

> 시간 함수(`current_date()`, `current_timestamp()`, `now()`)는 **하나의 입력 테이블에 직접 적용할 수 있는 WHERE 조건**에서 지원된다. **같은 함수를 SELECT 목록, 조인 조건, 집계에 쓰면 전체 재계산**을 강제한다. **그 밖의 비결정적 함수는 지원되지 않는다.**

```sql
-- (O) WHERE 의 시간 함수: 증분 가능 (단일 입력 테이블에 직접 적용)
CREATE MATERIALIZED VIEW SALES.RECENT_ORDERS AS
SELECT order_id, customer_id, amount, order_dt
FROM SALES.ORDERS
WHERE order_dt >= date_add(current_date(), -7);

-- (X) SELECT 목록의 시간 함수: 매 갱신마다 전체 재계산
CREATE MATERIALIZED VIEW SALES.ORDER_AGE AS
SELECT order_id, datediff(current_date(), order_dt) AS age_days
FROM SALES.ORDERS;
```

| 위치 | 증분 | 이유(문서) |
|---|---|---|
| WHERE (단일 입력 테이블에 직접 적용) | 가능 | 필터는 입력 변경분에 그대로 적용 가능. 뷰가 그 입력을 다른 테이블과 **조인하는 것은 가능** |
| SELECT 목록 | **불가** | 출력 값이 시간에 따라 바뀌어 **쿼리가 비결정적**이 됨 |
| 조인 조건 | **불가** | 위와 같음 |
| 집계 | **불가** | 위와 같음 |
| `rand()`, `uuid()` 등 | **불가** | 문서는 "그 밖의 비결정적 함수는 미지원"이라고만 서술. **개별 함수명·WHERE 내 동작은 문서에 없음** → 미지원으로 간주 |

- 문서가 제시하는 **롤링 윈도우 대안**: `REPLACE WHERE` 플로우 (`FLOW REPLACE WHERE order_dt >= date_add(current_date(), -7)`).
- 해결 방향 (추정): SELECT에서 쓰던 `current_date()`는 **조회하는 쪽(뷰 위의 쿼리)** 으로 옮기고, MV에는 **날짜 컬럼 원본**을 담는다.

## 7-5. 증분이 되고 있는지 확인

```sql
SELECT timestamp, message
FROM event_log(TABLE(<catalog>.<schema>.<mv_name>))
WHERE event_type = 'planning_information'
ORDER BY timestamp DESC;
```

- 메시지 예: "Flow ... has been planned to be executed as ROW_BASED."
- 갱신 기법: **COMPLETE_RECOMPUTE**(증분 아님) / **NO_OP**(변경 없음) / 증분(**ROW_BASED, PARTITION_OVERWRITE, WINDOW_FUNCTION, APPEND_ONLY, GROUP_AGGREGATE, GENERIC_AGGREGATE** 중 하나)
- 이유는 `incrementalization_issues`(예: `PLAN_NOT_INCREMENTALIZABLE`, `INCREMENTAL_PLAN_REJECTED_BY_COST_MODEL`)에 나옵니다.
- 생성 전에는 `EXPLAIN CREATE MATERIALIZED VIEW`로 **증분 가능 여부**를 볼 수 있습니다.
- 갱신 정책(`REFRESH POLICY`): `AUTO`(기본, 폴백 허용) / `INCREMENTAL` / **`INCREMENTAL STRICT`(증분 불가면 실패)** / `FULL`. 전체 재계산 폴백을 **오류로 잡고 싶으면 STRICT**를 씁니다.

# 8. MV에서 Outer join + WHERE 함정

MV 공식 문서: **outer join의 outer 쪽 소스에 대한 필터는 ON 절이나 서브쿼리에 두라.** WHERE에서 그 소스를 걸러 내면 **매칭되지 않은 행(NULL)이 제거되어 결과가 달라집니다.**

```sql
-- (X) LEFT JOIN 인데 WHERE 로 오른쪽 소스를 필터 → NULL 행이 사라져 사실상 INNER JOIN
SELECT o.order_id, c.grade
FROM SALES.ORDERS o
LEFT JOIN SALES.CUSTOMERS c ON o.customer_id = c.customer_id
WHERE c.grade = 'GOLD';

-- (O) 오른쪽 소스 필터를 ON 절로 이동 → 매칭 없는 주문은 NULL 로 유지
SELECT o.order_id, c.grade
FROM SALES.ORDERS o
LEFT JOIN SALES.CUSTOMERS c
  ON o.customer_id = c.customer_id AND c.grade = 'GOLD';
```

- 옵티마이저가 조인 아래로 내린 필터는 변경분에도 적용되지만, **조인 조건에서 반대쪽 필터를 추론하지는 않습니다.** 한쪽에만 건 필터는 다른 쪽 변경분을 줄이지 못하므로 **각 입력에 직접 필터**를 거는 것이 낫습니다.
- 범위 조인(`BETWEEN`, `<`, `>`)은 증분 성능에 위험 요소입니다. (설계 권고 수준, 하드 제한 아님)

# 9. "매칭을 못 찾아 타겟이 안 바뀐다" — 엔진별 비교

| 엔진 | NULL(미매칭) 행의 운명 | 나중에 매칭이 오면 | 선택지 |
|---|---|---|---|
| **스트림-정적** (LEFT) | 처리 시점에 정적 쪽에 없으면 **NULL로 기록** | **재계산 안 됨** (full refresh 전까지) | 의존성 순서 보장, 보정 배치 `MERGE`, full refresh |
| **스트림-스트림** (Outer, Append) | 워터마크 + 시간 범위가 지난 뒤 **NULL 확정 기록** | 이미 기록된 NULL은 **엔진이 고치지 않음**, 임계값 이후 도착분은 **버려질 수 있음** | 워터마크·범위 확대, `transformWithState`, 보정 배치 |
| **MV** (Outer join) | **다음 갱신에서 증분 또는 전체 재계산으로 결과가 다시 맞춰짐** | **자동 반영** (갱신 시) | 오히려 **WHERE로 NULL 행이 사라지는 쿼리 실수**, 전체 재계산 폴백을 점검 |

- 요점: **"타겟이 영구히 NULL"** 문제는 **스트림 쪽의 설계 특성**이고, MV는 **쿼리 정의(ON vs WHERE)와 폴백 여부**가 쟁점입니다.

# 10. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 워터마크 정의·계산·출력 모드·정리 조건·다중 워터마크 | **공식 문서** | Spark Structured Streaming Guide, Databricks 워터마크 페이지 |
| 스트림-정적 조인 stateless, 조인 유형 표 | **공식 문서** | Spark Guide의 지원 표 |
| 스트림-정적: 정적 최신 버전, 비결정적, 재계산 없음, triggered/continuous | **공식 문서** | Databricks "Work with joins", "Transform data with pipelines" |
| 스트림-스트림 조인 요구사항·outer 지연·Append 전용 | **공식 문서** | Spark Guide, Databricks stateful-processing |
| MV 증분 지원 표, 비결정적 함수 SELECT vs WHERE, outer join ON 규칙, 폴백·정책 | **공식 문서** | Databricks Incremental refresh 페이지 (2026-11-24 갱신본) |
| rand/uuid의 개별 동작, WHERE 내 동작 | **문서에 없음** | "그 밖의 비결정적 함수는 미지원"까지만 확인 → 미지원 간주 |
| 조인 유형 변경이 체크포인트에서 불가 | **공식 문서(원문 확인)** | Spark Structured Streaming Guide의 "Recovery Semantics after Changes in a Streaming Query": stream-stream join의 스키마·동등 조인 컬럼·조인 유형 변경은 허용되지 않음 |
| 4-4, 5-5의 "NULL이 영구히 남는다"는 시나리오와 대응 선택지 | **추정** | 공식 문서의 서술(재계산 없음, Append, 임계값 초과 데이터 보장 없음)을 결합한 해석. **직접 테스트 아님** |
| 8장 ON vs WHERE 예제 SQL | **공식 문서 + 추정** | 규칙은 문서, 예제 쿼리는 글쓴이가 작성한 예시 (실행 검증 없음) |
| 직접 테스트·실측 결과 | **없음** | 이 글에는 직접 테스트가 포함되지 않았습니다. 런타임 버전: 기록해 두지 않았습니다 |

# 11. 한 줄 정리

- **워터마크** = "이벤트가 최대 이만큼 늦는다"는 약속. 임계값 이내만 **보장**, 초과분은 **버려질 수 있음**.
- **스트림-정적**: 상태 없음, **처리한 행은 재계산 안 됨** → 정적 쪽이 늦으면 **NULL이 남는다**.
- **스트림-스트림**: **양쪽 워터마크 + 시간 제약**, outer는 **필수**. NULL은 **임계값 뒤에 확정**되고 **Append라 나중에 고쳐지지 않는다**.
- **MV 증분**: **결정적 함수만**, 시간 함수는 **WHERE(단일 입력 테이블)** 에서만 OK, SELECT·조인·집계에 쓰면 **전체 재계산**. outer 쪽 필터는 **ON 절**에.
- 확인은 **이벤트 로그**, 강제는 **`INCREMENTAL STRICT`**.

# 관련 용어
[워터마크(Watermark)](/dataengineering/term-watermark/), [스트림-정적 조인(Stream-static join)](/dataengineering/term-stream-static-join/), [스트림-스트림 조인(Stream-stream join)](/dataengineering/term-stream-stream-join/), [MV 증분 갱신과 비결정적 함수](/dataengineering/term-mv-incremental-refresh/)

## 🔗 참고
- [Spark: Structured Streaming APIs on DataFrames and Datasets](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)
- [Databricks: Apply watermarks](https://docs.databricks.com/aws/en/structured-streaming/watermarks)
- [Databricks: Work with joins](https://docs.databricks.com/aws/en/transform/join)
- [Databricks: Optimize stateful processing with watermarks](https://docs.databricks.com/aws/en/ldp/stateful-processing)
- [Databricks: What is stateful streaming?](https://docs.databricks.com/aws/en/structured-streaming/stateful-streaming)
- [Databricks: Transform data with pipelines](https://docs.databricks.com/aws/en/ldp/transform)
- [Databricks: Delta Lake table streaming reads and writes](https://docs.databricks.com/aws/en/structured-streaming/delta-lake)
- [Databricks: Incremental refresh for materialized views](https://docs.databricks.com/aws/en/optimizations/incremental-refresh)
