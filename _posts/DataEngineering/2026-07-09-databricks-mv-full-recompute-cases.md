---
title:  "[DE/Databricks] MV가 매번 Full Recompute 되는 사례: 조인 대상 변경, 소스 Overwrite, current_date 위치"
excerpt: "Streaming Table과 Dimension의 LEFT JOIN, 소스 테이블 Overwrite, SELECT 안의 current_date()로 MV가 전체 재계산되는 원인과 EXPLAIN, 이벤트 로그, REFRESH POLICY 검증 방법"

categories:
  - Databricks
tags:
  - [Materialized View, Incremental Refresh, Streaming Table, Lakeflow, Event Log]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-mv-full-recompute-cases/

date: 2026-07-09
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Incremental refresh for materialized views](https://learn.microsoft.com/en-us/azure/databricks/optimizations/incremental-refresh)    
[Materialized views](https://learn.microsoft.com/en-us/azure/databricks/ldp/materialized-views)    
[EXPLAIN CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view)    
[CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view)    
[Streaming tables](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-tables)    
[Delta Lake: Row tracking](https://docs.delta.io/latest/delta-row-tracking.html)    
[Delta Lake: Deletion vectors](https://docs.delta.io/latest/delta-deletion-vectors.html)    
[Databricks: Deletion vectors](https://learn.microsoft.com/en-us/azure/databricks/delta/deletion-vectors)    
[Spark SQL 내장 함수](https://spark.apache.org/docs/latest/sql-ref-functions-builtin.html)    
[Spark Structured Streaming 조인](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html)    
[Spark SQL 마이그레이션 가이드](https://spark.apache.org/docs/latest/sql-migration-guide.html)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- 일반 원리(비결정적 함수, REPLACE WHERE, ST full refresh)는 [MV와 Streaming Table 풀적재 대응 전략](/dataengineering/databricks-mv-st-full-recompute-avoidance/) 글에 있습니다. 이 글은 **현장에서 겪은 3가지 사례**와 점검 방법을 정리합니다.
- 용어: [Materialized View](/dataengineering/term-materialized-view/), [MV 증분 갱신](/dataengineering/term-mv-incremental-refresh/), [Streaming Table](/dataengineering/term-streaming-table/), [ST full refresh](/dataengineering/term-streaming-table-full-refresh/)

# 1. 상황

Lakeflow 파이프라인(SDP)에서 Streaming Table(ST)을 Bronze, Materialized View(MV)를 Silver·Gold로 쌓았는데 다음 증상이 반복됩니다.

| # | 증상 | 의심 원인 |
|---|---|---|
| 1 | Serverless Continuous 파이프라인에서 MV가 refresh마다 전체 재계산되고 다운스트림 전체로 번짐 | ST와 Dimension의 LEFT OUTER JOIN에서 Dimension이 주기적으로 바뀜 |
| 2 | 파이프라인이 간헐적으로 실패하거나 전체 재계산됨 | 소스 테이블이 Overwrite 방식으로 갱신됨 |
| 3 | MV를 만들었는데 매번 전체 재계산됨 | `current_date()` 같은 비결정적 함수를 잘못된 위치에 사용 |

이후 "증분이 되는지 쿼리를 쓴 뒤에야 알게 되는" 문제를 막기 위해 사전 검증과 사후 확인 절차도 정리했습니다.

# 2. 먼저: 증분 "가능"과 증분 "실행"은 다르다

공식 문서는 두 결정을 나눕니다.

| 결정 | 의미 | 확인 방법 |
|---|---|---|
| 적격성(Eligibility) | 쿼리 구조가 증분 갱신을 지원하는가 | `EXPLAIN CREATE MATERIALIZED VIEW` |
| 선택(Choice) | 매 refresh마다 비용 모델이 증분과 전체 재계산 중 싼 쪽을 고름 | 이벤트 로그 `planning_information` |

- 적격이어도 변경량이 크면 비용 모델이 `COMPLETE_RECOMPUTE`를 고를 수 있습니다. 반대로 `EXPLAIN`에서 **증분 불가**로 나오면 AUTO 정책에서는 항상 전체 재계산입니다.
- 서버리스가 아닌 컴퓨트에서는 증분 갱신 자체가 없고 매번 전체 재계산입니다. (공식 문서)

# 3. 사례 1: Dimension이 바뀌는 LEFT OUTER JOIN

## 3-1. 구조

```
Source (Streaming Table) --LEFT OUTER JOIN--> MV (Silver) --> downstream tables
                                  ^
        Dimension Table (10분마다 MERGE, 약 300행 INSERT)
```

- 왼쪽: Streaming Table (수십억 행, 지속 append)
- 오른쪽: Dimension 테이블 (주기적으로 새 매핑 추가)
- 증상: 매 refresh가 전체 재계산이고 다운스트림 전체로 cascade (직접 관찰한 내용이며 수치는 기억하는 대로 적음)

## 3-2. 원인에 대한 정리

제 분석은 다음과 같습니다.

1. 오른쪽에 새 행이 들어오면, 이전에 NULL이던 왼쪽 행이 이제 매칭될 수 있다.
2. 시스템이 기존 결과가 무효화될 수 있다고 본다.
3. 증분 대신 전체 재계산이 선택된다. 증분 요건(Row Tracking, Deletion Vectors, 서버리스)은 모두 충족한 상태였다.

공식 문서와 대조하면:

| 항목 | 공식 문서 | 판단 |
|---|---|---|
| LEFT OUTER JOIN 증분 지원 | 지원 (Row tracking 필요) | 구조상 적격 |
| 바뀌는 조인 키 | "자주 바뀌는 컬럼의 조인은 양쪽에서 변경분이 커진다", "한쪽 변경이 다른 쪽의 많은 행에 매칭될 수 있다" | 변경분 폭증 가능성의 근거 |
| 적격이어도 전체 재계산 | 비용 모델이 `CHANGESET_SIZE_THRESHOLD_EXCEEDED`, `NUM_JOINS_THRESHOLD_EXCEEDED` 등으로 거절 | 선택 단계의 결정 |
| "오른쪽 변경이면 항상 전체 재계산" | 문서에 이 규칙은 없음 | **직접 관찰이며 일반 규칙이 아님 (확인 필요)** |

- 즉 "LEFT OUTER JOIN + 오른쪽 변경 = 무조건 Full Recompute"는 문서에 없는 표현입니다. 실제 이유는 **이벤트 로그의 `incrementalization_issues`와 `cost_model_rejection_subtype`** 으로 확인해야 정확합니다. (4-3)

## 3-3. 해결 방안 비교

| 방안 | 방법 | 장점 | 단점 |
|---|---|---|---|
| 1. MV 유지, Dimension 갱신 주기 축소 | MERGE 주기 10분 → 1일 1회 | 구조 변경 없음 | 하루 1회 전체 재계산은 남음. 전체 재계산 144회/일 → 1회/일 (직접 계산) |
| 2. Streaming Table로 전환 (Stream-Static Join) | `STREAM(source) LEFT JOIN dimension` | cascade 차단, 새 행만 처리 | 이미 처리된 행은 소급 갱신 안 됨 |
| 3. Stream-Stream Join | 양쪽 STREAM | 소급 가능성 | 워터마크 기반 시간 범위 필수, Dimension lookup 패턴에는 부적합 |
| 4. 하이브리드 | 메인은 ST, NULL 행만 주기적 보정 배치 | cascade 차단과 정합성 | 구조 복잡, 보정 로직 별도 관리 |

- 방안 2의 동작: 새 source 행이 도착하면 그 시점의 Dimension 스냅샷으로 조인해 결과를 확정하고, 이후 Dimension이 바뀌어도 과거 행은 바뀌지 않습니다. (공식 문서: ST의 조인은 차원이 바뀌어도 재계산하지 않음)
- Spark 공식 문서 기준 조인 지원 범위(방안 2, 3의 근거):

| 왼쪽 | 오른쪽 | 조인 | Spark 문서 |
|---|---|---|---|
| Stream | Static | Inner, Left Outer, Left Semi | 지원, **stateful 아님** |
| Stream | Static | Right Outer, Full Outer | 미지원 |
| Stream | Stream | Left Outer 등 outer | **워터마크와 이벤트 시간 조건 필수** (조건부 지원) |

  - stream-static 조인은 상태를 보관하지 않아 상태 관리가 필요 없습니다. (Spark 문서) 방안 2가 가벼운 이유입니다.
  - stream-stream outer 조인은 "더 이상 매칭될 행이 없음"을 알아야 NULL 결과를 내보낼 수 있어 워터마크가 필수입니다. (Spark 문서) 방안 3이 Dimension lookup에 맞지 않는 이유입니다.
- **소급 반영과 Full Recompute 방지는 동시에 달성할 수 없습니다.** 도착 순서가 선택 기준입니다.

| 요구사항 | 권장 |
|---|---|
| 소급 반영 필수, 빠른 적용 | 방안 1 |
| cascade 차단 최우선, Dimension이 항상 먼저 존재 | 방안 2 |
| cascade 차단과 소급 반영 모두 필요 | 방안 4 |

## 3-4. 공식 문서가 추가로 권하는 방법

- **조인 MV를 분리**합니다: 변경이 잦은 조인을 별도 MV로 격리해 나머지 체인이 증분을 유지하게 합니다. 여러 조인과 중첩은 `NUM_JOINS_THRESHOLD_EXCEEDED`, `EXCESSIVE_OPERATOR_NESTING`으로 거절될 수 있으니 팩트-차원 조인 MV와 집계 MV로 나눕니다.
- **집계는 가장 바깥에** 두고, 동등 조인(equality)을 안정적인 키에 사용합니다.
- 전체 재계산을 조용히 두지 않으려면 **`REFRESH POLICY INCREMENTAL STRICT`** 로 증분 불가 시 실패하게 만듭니다. (4-4)

# 4. 사례 2: 소스 테이블을 Overwrite로 갱신

## 4-1. 증상과 확인

파이프라인이 간헐적으로 실패하거나 전체 재계산됩니다. 소스의 쓰기 방식을 Delta 이력으로 확인합니다.

```sql
SELECT version, timestamp, operation,
       operationParameters,
       operationMetrics.numOutputRows AS rows_written
FROM (DESCRIBE HISTORY prod.sales_log)
ORDER BY version DESC
LIMIT 20;
```

- `INSERT OVERWRITE`와 경로에 쓰는 overwrite는 `operation = WRITE`에 `mode=Overwrite`로 남습니다. DataFrame `saveAsTable`의 overwrite는 `CREATE OR REPLACE TABLE AS SELECT`로 남으므로 `WRITE`만 찾으면 놓칩니다. (로컬 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0. Databricks에서는 시험하지 않음)

## 4-2. 공식 문서 기준 쓰기 방식별 영향

| 소스 쓰기 방식 | 문서 설명 | MV 영향 |
|---|---|---|
| `INSERT INTO` (append) | 새 행만 변경분 | 증분 가능 |
| `MERGE`, `UPDATE` | **row ID 유지**, 건드리지 않은 행은 변경분에 포함되지 않음 | 증분에 유리 |
| `INSERT OVERWRITE`, `replaceWhere`, 동적 파티션 Overwrite | 영향받는 파티션·테이블의 **모든 행을 다시 씀**. 값이 같아도 새 row ID를 받아 전부 변경분이 됨 | 변경분이 커서 비용 모델이 전체 재계산을 택하기 쉬움 |
| `CREATE OR REPLACE TABLE` | 소스가 **새 테이블 정체성**을 받음 | 다음 refresh는 변경 행 수와 무관하게 전체 재계산(`QUERY_FINGERPRINT_CHANGED`) |

- **원인**: 공식 문서 기준으로 **`INSERT OVERWRITE`는 행이 전부 다시 쓰여 전체가 변경분이 되는 것**이고, **`CREATE OR REPLACE`는 테이블이 새 정체성을 갖는 것**입니다. 흔히 "Delta log가 초기화되어 연속성이 끊긴다"고 설명하지만 이런 설명은 문서에서 찾지 못했습니다.
- **Shallow Clone은 MV 증분 갱신 문서(2026-12-23 확인)에 직접 언급이 없습니다.** 다만 Row tracking 문서에 "테이블을 복제하면 별도의 이력이 생겨 복제본의 행 ID와 행 커밋 버전이 원본과 일치하지 않는다"고 적혀 있습니다. 소스를 Shallow Clone으로 다시 만들어 갈아 끼우면 새 테이블이므로 `CREATE OR REPLACE`나 `DROP` 후 `CREATE`와 같은 계열(새 테이블 정체성, 행 ID 불일치)이 되어 다음 refresh가 전체 재계산이 될 가능성이 높다고 판단합니다. 이는 문서 두 곳을 이어 붙인 **추정**이며, 직접 테스트하지 않았습니다. (확인 필요)
- `DROP` 후 `CREATE`도 문서에 직접 서술은 없고 같은 계열이라는 추정입니다. (확인 필요)
- **Overwrite의 경우**: `INSERT OVERWRITE`, `replaceWhere`, 동적 파티션 Overwrite는 값이 같아도 행을 새 ID로 다시 써서 전부 변경분이 됩니다. 이때 **항상 전체 재계산을 한다는 서술은 문서에 없고**, 변경분이 커져서 비용 모델이 전체 재계산을 택하기 쉽다는 의미입니다. 반면 `CREATE OR REPLACE TABLE`은 문서가 "다음 refresh는 변경 행 수와 상관없이 전체 재계산(`QUERY_FINGERPRINT_CHANGED`)"이라고 명시합니다.
- 정리하면 "전체 재계산 확정"보다는 **"변경분이 커져 비용 모델이 전체 재계산을 택할 가능성이 매우 높다"** 로 이해하는 편이 문서와 맞습니다.
- Streaming Table이 Overwrite되는 소스를 읽을 때는 업데이트·삭제 커밋 때문에 스트림이 실패합니다(앞 글의 `skipChangeCommits` 설명 참조). (공식 문서)

## 4-3. 대응

| 현재 패턴 | 대안 | 효과 |
|---|---|---|
| `INSERT OVERWRITE` (전체) | `MERGE INTO` | 변경 행만 upsert |
| `CREATE OR REPLACE TABLE` | `MERGE` 또는 `DELETE` + `INSERT` | 정체성 유지 |
| 파티션 단위 Overwrite | 허용 가능하나 해당 파티션 전체가 변경분 | 변경분이 파티션 크기로 한정 |

공식 문서의 MERGE 권장 규칙:

- **안정적인 키**로 MERGE하고, 누락된 행을 지워야 하면 `WHEN NOT MATCHED BY SOURCE ... THEN DELETE`를 **같은 파티션·윈도우로 제한**해서 씁니다.
- `WHEN MATCHED`에 **값이 바뀐 경우만** 조건을 걸어 불필요한 재작성을 막습니다. 비교는 **null-safe**(`<=>`)로 합니다.

## 4-4. upstream을 바꿀 수 없을 때: MERGE 격리 테이블

원본이 전체 Overwrite라 바꿀 수 없으면, 선행 Task에서 변경된 행만 안정 테이블에 MERGE하고 파이프라인은 그 테이블을 읽습니다.

변경 전:

```sql
MERGE INTO staging.sales_stable AS t
USING prod.sales_log AS s
ON t.event_date = s.event_date AND t.customer_id = s.customer_id
WHEN MATCHED AND hash(t.amount) != hash(s.amount) THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *
WHEN NOT MATCHED BY SOURCE THEN DELETE
```

변경 후(공식 문서 권장):

```sql
MERGE INTO staging.sales_stable AS t
USING prod.sales_log AS s
ON t.event_date = s.event_date AND t.customer_id = s.customer_id
WHEN MATCHED AND NOT (t.amount <=> s.amount) THEN UPDATE SET *   -- null-safe 비교
WHEN NOT MATCHED THEN INSERT *
WHEN NOT MATCHED BY SOURCE THEN DELETE   -- 소스가 전체 스냅샷일 때만. 일부 구간이면 같은 구간으로 제한
```

- 공식 문서는 `hash`, `xxhash64`, `concat_ws`가 NULL을 건너뛰어 서로 다른 행이 같은 값이 될 수 있다고 경고합니다. 컬럼을 직접 null-safe 비교하거나 `sha2(to_json(struct(...)), 256)`을 쓰라고 안내합니다.
- 소스가 전체 Overwrite라도 MERGE에서 **실제 바뀐 행만** 안정 테이블에 기록되므로 다운스트림이 증분 처리를 이어갑니다. (제 설계, 문서의 MERGE 권장과 일치)

```sql
-- Pipeline은 안정 테이블을 소스로 사용
CREATE OR REFRESH MATERIALIZED VIEW bronze_sales
AS SELECT event_date, customer_id, amount
FROM staging.sales_stable;
```

- 안정 테이블은 MERGE로 행이 수정·삭제되므로 **Streaming Table의 일반 소스로는 쓸 수 없습니다.** 스트림은 수정·삭제 커밋을 만나면 실패합니다. Streaming Table을 유지해야 한다면 변경 데이터 피드를 켜고 AUTO CDC로 받습니다. `skipChangeCommits`는 실패를 막지만 수정된 내용이 전달되지 않습니다.

## 4-5. 단순화: ST를 빼고 MV-only

Overwrite가 하루 1회처럼 정기적이고 그 사이에 INSERT가 있으면, ST를 빼고 MV만 둡니다. Overwrite 때의 전체 재계산은 받아들이고, 그 사이 INSERT에서는 증분 이점을 얻습니다.

```sql
CREATE OR REFRESH MATERIALIZED VIEW silver_sales
AS SELECT event_date, customer_id, amount
FROM prod.sales_log
WHERE customer_id IS NOT NULL AND event_date IS NOT NULL;
```

- 문서의 주의: 소스를 처리 후 삭제·아카이브하거나 이력이 없는 소스(Kafka, Auto Loader 수집)는 **MV가 아니라 Streaming Table** 대상입니다. MV는 전체 재계산에도 견디는 소스여야 합니다.
- 파이프라인이 뷰를 참조하고 그 뷰의 원본 테이블이 Overwrite되면 같은 문제가 생기므로 MERGE 격리를 씁니다. Unity Catalog에 등록된 뷰는 DBR 14.3 LTS 이상에서 스트림으로 읽을 수 있지만(원본은 Delta, `SELECT`·`WHERE`·`UNION ALL`만 가능), 원본이 Overwrite되면 스트림이 실패하는 점은 같습니다.

# 5. 사례 3: current_date()의 위치

## 5-1. 공식 문서 규칙

> 시간 함수(`current_date()`, `current_timestamp()`, `now()`)는 **하나의 입력 테이블에 직접 적용할 수 있는 WHERE 조건**에서 증분이 지원된다. 뷰가 그 입력을 다른 테이블과 조인하는 것은 가능하다. **SELECT 목록, 조인 조건, 집계**에서 쓰면 전체 재계산이다. 그 밖의 비결정적 함수는 지원되지 않는다.

| 위치 | 증분 | 비고 |
|---|---|---|
| `WHERE event_date >= date_sub(current_date(), 29)` (한 입력 테이블) | 지원 | |
| `SELECT current_date() AS as_of_date` | 전체 재계산 | SELECT 목록 |
| `SUM(CASE WHEN event_date >= date_sub(current_date(), 6) ...)` | 전체 재계산 | 집계 안 |
| `CASE WHEN d.event_date >= date_sub(c.as_of_date, 6) ...` | 지원 | 컬럼 참조(결정적) |

## 5-2. 변경 전/후

변경 전 (SELECT에서 사용):

```sql
CREATE OR REFRESH MATERIALIZED VIEW gold.sales_7d AS
SELECT current_date() AS as_of_date,
       customer_id,
       SUM(amount) AS amount_7d
FROM silver_sales
WHERE event_date >= date_sub(current_date(), 6)
GROUP BY customer_id;
```

변경 후 (기준일을 컬럼으로, `current_date()`는 WHERE에만):

```sql
CREATE OR REFRESH MATERIALIZED VIEW gold.sales_rolling AS
SELECT c.as_of_date,
       d.customer_id,
       SUM(CASE WHEN d.event_date >= date_sub(c.as_of_date, 6)
                THEN d.amount_day ELSE 0 END) AS amount_7d
FROM calendar_dates c
INNER JOIN daily_sales d
  ON d.event_date BETWEEN date_sub(c.as_of_date, 29) AND c.as_of_date
WHERE c.as_of_date BETWEEN date_sub(current_date(), 89) AND current_date()
GROUP BY c.as_of_date, d.customer_id;
```

- `WHERE`의 시간 함수가 `calendar_dates` 한 테이블에만 걸려 있어 규칙에 맞습니다.
- **주의(문서)**: 위 쿼리의 `BETWEEN` 조인은 **범위 조인**으로, 문서는 "비동등 조인은 증분 성능의 위험 요소"라고 안내합니다. 가능하면 **날짜당 한 행으로 펼쳐 동등 조인**으로 바꾸거나 별도 MV로 격리합니다.
- **문서의 1순위 권장**: 롤링 윈도우는 `current_date()`로 필터하는 MV 대신 **REPLACE WHERE 플로우**를 쓰는 것입니다. (앞 글 6장 참고)
- 현재 날짜에 의존하는 값(나이, 경과일)은 MV가 아니라 **MV를 읽는 쿼리나 뷰**에서 계산합니다. (공식 문서)
- "WHERE로 범위를 제한하면 전체 재계산이 나도 비용이 bounded"라는 설계 의견은 합리적이지만 문서에 직접 서술은 없습니다. (추정)

## 5-3. Spark 문서로 본 `current_date()`: WHERE 규칙은 Spark가 아니라 MV의 규칙

먼저 정리하면, **"WHERE 절의 비결정적 시간 함수는 증분이 가능하다"** 는 내용은 5-1과 위 표에 들어 있습니다. 다만 조건이 있습니다. **WHERE라면 어디든 되는 것이 아니라 "한 입력 테이블에 직접 적용할 수 있는 WHERE"** 여야 합니다. (공식 문서)

Spark 공식 문서(내장 함수)에서 확인한 사실:

| 항목 | Spark 문서 내용 |
|---|---|
| `current_date()`, `current_timestamp()`, `now()` | **쿼리 평가 시작 시점의 값**을 반환하고, **같은 쿼리 안의 모든 호출은 같은 값**을 반환 |
| `rand()`, `uuid()` | 호출마다 달라지는 난수·UUID를 반환 |
| 용어 | Spark의 이 함수 설명 페이지는 시간 함수를 "non-deterministic"이라고 적지 않음 |

- 따라서 **"시간 함수는 비결정적이라 증분 불가, 단 WHERE만 예외"** 라는 규칙은 Spark 엔진의 규칙이 아니라 **Databricks MV 증분 갱신 엔진의 규칙**입니다. Spark 문서만으로는 이 규칙을 확인할 수 없습니다.
- 해석(추정): 시간 함수 값이 **한 번의 refresh 안에서는 고정**이므로, 한 테이블에 대한 필터로 쓰이면 "그 시점의 필터 경계"로 취급할 수 있습니다. 반면 SELECT 목록·조인 조건·집계 안에서는 결과 값 자체가 refresh마다 달라져 이전 결과를 재사용할 수 없습니다. 이 이유 설명은 문서에 없는 해석입니다. (확인 필요)
- `rand()`, `uuid()`는 호출마다 값이 달라지므로 MV 문서가 "그 밖의 비결정적 함수는 미지원"이라 한 범위에 해당합니다. WHERE에서의 동작은 서술이 없습니다. (확인 필요)

Spark 마이그레이션 가이드에서 확인한 필터 관련 사실:

| 내용 | 비고 |
|---|---|
| Spark 2.3부터 Join/Filter에서 **비결정적 조건 뒤에 오는 결정적 조건도** 푸시다운 가능 | 이전 버전은 불가 |
| Spark 4.3부터 **비결정적 필터(예: `rand()` 조건)는 DataSource V2 소스로 푸시다운하지 않고** Spark가 스캔 후 평가 | 소스가 조건을 다른 횟수로 평가하거나 프루닝에 쓰는 것을 막기 위함 |

- 위 두 항목은 **Spark 일반 쿼리 최적화** 설명입니다. MV 증분 갱신에서 Delta 소스에 필터가 어떻게 적용되는지, Databricks Runtime의 Spark 버전과 어떻게 대응되는지는 확인하지 못했습니다. MV 문서는 필터를 소스로 푸시다운하고 가능하면 변경분에도 적용한다고 별도로 설명합니다. (확인 필요)

## 5-4. 워터마크 ST 조인 쿼리의 경우

예를 들어 워터마크로 조인하는 경우(ST 두 개를 워터마크로 LEFT JOIN)는 **Streaming Table**이므로 MV 증분 갱신이 아니라 **ST의 체크포인트 기반 증분 처리**가 적용됩니다. `WHERE _partition_date >= '2026-04-01'`처럼 **문자열 리터럴 비교**는 결정적이라 문제가 없고, 이 ST 위에 MV 집계를 얹을 때 `current_date()` 위치만 주의하면 됩니다.

# 6. 증분 설계 패턴: ST → MV 체인

```
Source Delta table
  -> Bronze: Streaming Table   (체크포인트 기반 증분 수집, append-only)
  -> Silver: MV                (정제, 행 기반 증분)
  -> Gold:   MV 일별 집계      (GROUP BY, 변경된 그룹만 재집계)
  -> Gold:   MV Rolling 집계   (JOIN + GROUP BY, WHERE로 범위 제한)
```

| 레이어 | 기법 | 동작 |
|---|---|---|
| Bronze (ST) | 체크포인트 | 마지막 offset 이후 새 데이터만 읽음 |
| Silver (MV) | `ROW_BASED` | 추가·변경된 행만 반영 |
| Gold 일별 (MV) | `GROUP_AGGREGATE` | 변경된 그룹만 부분 집계 후 병합 |
| Gold Rolling (MV) | `ROW_BASED` 또는 `COMPLETE_RECOMPUTE` | 비용 모델이 판단 |

설계 원칙:

1. raw fact를 곧바로 rolling 집계하지 않고 **일별 집계를 먼저** 만듭니다.
2. ST로 변경분을 수집하고 MV 체인으로 단계별 집계합니다.
3. 기준일은 실행일이 아니라 **데이터 컬럼**(`event_date`, `as_of_date`)으로 모델링합니다.
4. `current_date()`는 **WHERE에만** 씁니다.
5. 롤링 윈도우는 calendar(date spine) 테이블과 조인으로 만들 수 있습니다. 단 범위 조인 위험(5-2)과 REPLACE WHERE 대안을 함께 비교합니다.
6. 문서의 권장: 복잡한 MV는 **여러 MV로 쪼개** 각 계층이 따로 증분되게 합니다.

# 7. 사전 검증과 사후 확인

## 7-1. 쿼리 작성 단계: EXPLAIN

```sql
EXPLAIN CREATE MATERIALIZED VIEW gold.daily_sales AS
SELECT event_date, customer_id,
       SUM(CAST(amount AS DECIMAL(18,2))) AS amount_day, COUNT(*) AS order_cnt_day
FROM silver_sales
GROUP BY event_date, customer_id;
```

| 출력 | 의미 | 조치 |
|---|---|---|
| "can be incrementally refreshed" | 구조상 증분 가능 | 사용 가능. 실제 선택은 런타임 |
| "cannot be incrementally refreshed" + 상세 | 구조상 증분 불가 | 쿼리 수정 |

- Databricks SQL, DBR 17.3 이상에서 사용합니다. 파이프라인 SQL은 expectation을 제거하고 소스를 카탈로그·스키마까지 지정해야 할 수 있습니다. (문서)
- 파이프라인 실행 없이 확인할 수 있습니다.

## 7-2. 운영 단계: 이벤트 로그

```sql
SELECT timestamp, message
FROM event_log(TABLE(gold.daily_sales))
WHERE event_type = 'planning_information'
ORDER BY timestamp DESC
LIMIT 10;
```

문서의 refresh 기법 목록:

| 기법 | 증분 여부 |
|---|---|
| `COMPLETE_RECOMPUTE` | 아님 |
| `NO_OP` | 변경 없음, 갱신 안 함 |
| `ROW_BASED`, `PARTITION_OVERWRITE`, `WINDOW_FUNCTION`, `APPEND_ONLY`, `GROUP_AGGREGATE`, `GENERIC_AGGREGATE` | 증분 |

- 각 이벤트에는 고려된 기법별 `is_applicable`, `is_chosen`, `incrementalization_issues`가 있습니다. 전체 재계산이면 `INCREMENTAL_PLAN_REJECTED_BY_COST_MODEL`과 `cost_model_rejection_subtype`(`CHANGESET_SIZE_THRESHOLD_EXCEEDED`, `TABLE_SIZE_THRESHOLD_EXCEEDED`, `SCAN_SELECTIVITY_THRESHOLD_EXCEEDED`, `NUM_JOINS_THRESHOLD_EXCEEDED`, `EXCESSIVE_OPERATOR_NESTING`)을 볼 수 있습니다.
- 파이프라인 UI의 Tables 패널 **Incrementalization** 열(Incremental, Full recompute, No change)과 인사이트도 같은 정보를 보여 줍니다.

## 7-3. 증분을 강제하거나 실패시키기

`ALTER MATERIALIZED VIEW ... SET TBLPROPERTIES ('pipelines.autoOptimize.managed' = 'true')` 형태의 설정은 공식 문서에서 **찾지 못했습니다.** 문서가 제공하는 방법은 `REFRESH POLICY`입니다.

| 정책 | 동작 |
|---|---|
| `AUTO` (기본) | 비용 기반 선택 (대부분 권장) |
| `INCREMENTAL` | 비용 모델이 전체가 싸다고 봐도 증분을 선호. 쿼리가 부적격이면 실패 |
| `INCREMENTAL STRICT` | 증분이 불가능하면 refresh·생성이 실패 |
| `FULL` | 항상 전체 refresh |

```sql
CREATE OR REFRESH MATERIALIZED VIEW gold.daily_sales
REFRESH POLICY INCREMENTAL
AS SELECT ...;
```

- 문서의 경고: 비용 모델의 거절은 오류가 아니라 판단입니다. 큰 변경분에서의 증분이 전체 재계산보다 비쌀 수 있으니 **측정한 뒤** 강제합니다.

# 8. 소스 테이블 설정: Row tracking과 Deletion Vectors (Delta 문서 대조)

용어: [Row tracking](/dataengineering/term-row-tracking/), [Deletion Vectors](/dataengineering/term-deletion-vectors/)

| 항목 | Delta Lake 공식 문서 | Databricks 문서 | MV 문서 연결 |
|---|---|---|---|
| Row tracking 역할 | 행 ID는 MERGE·UPDATE에도 유지, 행 커밋 버전은 수정 때 갱신 | 같음. Runtime 14.0 이상 | 일부 증분 연산에 필요. MERGE·UPDATE는 ID 유지, Overwrite는 새 ID |
| Row tracking 켜기 | `delta.enableRowTracking`, 기존 테이블은 Delta 3.3 이상 | 기존 테이블에 켜면 새 버전이 여러 개 생기고 오래 걸림 | 소스에 켜도록 권장 |
| 켤 때 주의 | writer protocol 7, 되돌릴 수 없음 | **연속 쓰기 중 ALTER는 동시 쓰기를 `MetadataChangedException`으로 실패**시킴 | Continuous 파이프라인이 쓰는 테이블이면 중지 후 적용 |
| Deletion vectors 역할 | 행 삭제 때 파일 전체 재작성 대신 삭제 표시. DELETE(2.4), UPDATE(3.0), MERGE(3.1)에서 지원 | DELETE, UPDATE, MERGE 가속. 쓰기 최적화는 Runtime 14.3 LTS 이상, 읽기는 12.2 LTS 이상 | 행 단위 변경이 적게 재작성되어 변경분이 작아짐 |
| DV 켜기 | `delta.enableDeletionVectors`, 프로토콜 업그레이드 | 신규 테이블 자동 활성화는 워크스페이스 설정(리전별 기본값 상이). **MV·ST에는 ALTER로 켜거나 끌 수 없고 CREATE 때 지정** | |
| 물리 적용 | OPTIMIZE, REORG ... APPLY (PURGE), DV 없는 DML이 파일을 재작성. UPDATE·MERGE·OPTIMIZE는 DV 해소를 보장하지 않음 | auto compaction도 재작성을 유발. 다 지우려면 PURGE 후 VACUUM | |

- **MERGE가 항상 DV를 쓰는 것은 아닙니다.** Databricks 문서: 파티션 테이블에서 MERGE는 건드린 파일이 작으면 DV 대신 **파일을 다시 쓰는** 쪽을 고를 수 있습니다(임계값 비공개). 파일이 작으면 변경이 적어도 많이 재작성됩니다. 비파티션 테이블(리퀴드 클러스터링 포함)에서는 DV를 씁니다. 확인은 `DESCRIBE HISTORY`의 MERGE 행에서 `numTargetDeletionVectorsAdded`, `numTargetFilesRemoved`, `numTargetRowsCopied`를 비교합니다.
- 제가 쓴 `ALTER TABLE prod.sales_log SET TBLPROPERTIES (delta.enableDeletionVectors = true, delta.enableRowTracking = true, ...)`는 일반 Delta 테이블에는 맞는 방법입니다. 다만 **Bronze ST나 중간 MV에는 `ALTER`로 DV를 켤 수 없고** CREATE 때 지정해야 합니다.
- **Row tracking은 만든 방법에 따라 기본값이 다릅니다.** DBR 17.2 이상에서 새로 만든 Unity Catalog 관리형 Delta 테이블과 Unity Catalog 파이프라인이 만든 MV·ST에는 기본으로 켜집니다. 그 밖의 Delta 테이블(이전 런타임에서 만든 테이블, 외부 테이블 등)은 `delta.enableRowTracking = true`로 직접 켜야 하고, 제 업무 환경도 이 경우였습니다. 기존 관리형 테이블은 자동 업그레이드로 켜질 수도 있으니 `SHOW TBLPROPERTIES`로 확인합니다. MV 문서는 **모든 MV 소스 테이블**에 켜도록 권장합니다. ST·MV에는 **CREATE 때 지정해도 되고, 생성 후에 적용하는 것도 가능**한 것으로 알고 있고, 업무에서도 그렇게 썼습니다. 다만 생성 후 적용하는 명령이 `ALTER`인지는 정확히 기억나지 않고, 문서에서도 확인하지 못했습니다. DV는 ST·MV에 `ALTER`가 안 된다고 문서에 명시돼 있어 둘이 다르다는 점에 주의합니다. (명령어는 확인 필요)
- 사례 1의 Dimension처럼 **MERGE로 갱신하는 테이블**은 row tracking으로 행 ID가 유지되어 변경분이 "변경된 행"으로 정확히 잡힙니다. 반대로 `INSERT OVERWRITE`는 같은 값이어도 전 행이 새 ID를 받습니다. (Delta 문서는 MERGE·UPDATE 때의 ID 유지만 서술)
- 서버리스 파이프라인과 Runtime 요건: row tracking은 Runtime 14.0 이상, DV 쓰기 최적화는 14.3 LTS 이상입니다. 이 사례의 실제 런타임 버전은 기록이 없습니다.

# 9. 점검 체크리스트

| # | 확인 항목 | 확인 방법 |
|---|---|---|
| 1 | 서버리스 컴퓨트인가 | 파이프라인 설정 |
| 2 | 시간 함수가 한 입력 테이블의 WHERE에만 있는가 | MV 정의 SQL 검토 |
| 3 | 소스가 Overwrite·`CREATE OR REPLACE`로 갱신되지 않는가 | `DESCRIBE HISTORY` |
| 4 | 소스에 row tracking, deletion vectors가 켜져 있는가 (연속 쓰기 테이블은 중지 후 적용) | `SHOW TBLPROPERTIES`, `DESCRIBE DETAIL` |
| 5 | FLOAT/DOUBLE 합계·평균에 `DECIMAL` 캐스팅을 했는가 | MV 정의 SQL 검토 |
| 6 | `EXPLAIN CREATE MATERIALIZED VIEW`가 증분 가능으로 나오는가 | 배포 전 |
| 7 | 배포 후 `planning_information`에서 증분 기법이 선택되는가 | 이벤트 로그 |
| 8 | 소스가 MV에 적합한가 (Kafka, 파일 수집, 처리 후 삭제 소스가 아닌가) | 설계 검토 |

- 5번은 `amount DOUBLE` 컬럼에 `SUM(amount)`를 쓰는 경우에 해당합니다. 공식 문서는 FLOAT/DOUBLE 합계가 비결정적이라 **전체 재계산을 유발**하므로 `DECIMAL`로 캐스팅하라고 안내합니다.

# 10. 헷갈리기 쉬운 점 (공식 문서 기준)

| 항목 | 공식 문서 기준 내용 |
|---|---|
| 소스의 Change Data Feed | **레거시 CDF(`delta.enableChangeDataFeed`)는 켤 필요가 없습니다.** 권장은 row tracking, deletion vectors이고, CDF를 켜도 오류는 아닙니다 |
| `UNION`, `EXCEPT`, `INTERSECT` | `UNION ALL`은 **지원**(row tracking 필요). 나머지 셋은 지원 표에 없어 **확인 필요** |
| Window 함수 | `PARTITION_BY` 컬럼을 지정해야 증분이 가능합니다 |
| `INSERT OVERWRITE`와 `CREATE OR REPLACE` | 전자는 전체 행이 다시 써져 변경분이 되고, 후자는 새 정체성을 갖습니다 (3-2, 4-2) |
| `pipelines.autoOptimize.managed` | 문서에 없습니다. 갱신 방식은 `REFRESH POLICY`로 지정합니다 (7-3) |
| 소스 Overwrite와 증분 | 변경분이 커서 비용 모델이 전체 재계산을 택할 **가능성이 높은** 것이지 확정이 아닙니다 |
| MV 기본 개념 | Silver/Gold MV, Bronze ST, `SCHEDULE EVERY n DAY` 구문은 문서와 일치합니다 |

# 11. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 증분 지원 연산(JOIN 종류, UNION ALL, WINDOW, GROUP BY), 시간 함수 위치 규칙, FLOAT/DOUBLE 합계, 소스 쓰기 방식별 영향, 비용 모델 거절 사유, refresh 기법 목록, REFRESH POLICY, 이벤트 로그, EXPLAIN | 공식 문서 | Incremental refresh, EXPLAIN, CREATE MATERIALIZED VIEW (직접 테스트 아님) |
| MV는 서버리스에서만 증분, 소스는 전체 재계산에 견뎌야 함, MV 대상이 아닌 소스 | 공식 문서 | Incremental refresh, Materialized views |
| ST 조인은 차원 변경 시 재계산 없음 | 공식 문서 | Streaming tables (앞 글에서 확인) |
| 시간 함수는 쿼리 평가 시작 시점 값이며 같은 쿼리 안에서는 같은 값 | 공식 문서 | Spark 내장 함수 문서 (직접 테스트 아님) |
| stream-static 조인은 stateful 아님, stream-stream outer 조인은 워터마크·시간 조건 필요, Spark의 비결정적 필터 푸시다운 변경 | 공식 문서 | Spark Structured Streaming 가이드, SQL 마이그레이션 가이드 (직접 테스트 아님) |
| WHERE 예외 규칙이 Spark가 아닌 MV 엔진의 규칙이라는 구분, 그 이유 설명 | 추정 | Spark 문서에는 해당 규칙이 없음 (확인 필요) |
| Row tracking 행 ID 유지·버전·활성화 조건, 프로토콜·크기·Clone·CDF 제한, DV 동작·지원 버전·물리 적용·MERGE의 DV 선택 | 공식 문서 | Delta Lake 문서, Databricks 문서 (직접 테스트 아님) |
| Row tracking 기본값(DBR 17.2 이상의 새 UC 관리형 테이블, UC 파이프라인의 MV·ST는 켜짐, 그 밖은 명시 설정) | 공식 문서 + 업무 경험 | Databricks Row tracking 문서 (직접 테스트 아님) |
| ST·MV에 row tracking은 CREATE 때 지정하거나 생성 후에도 적용 가능 | 업무 경험 | 생성 후 적용 명령, 환경, 런타임 버전은 기록 없음 |
| row tracking 제거는 Databricks에서 `DROP FEATURE`로 가능하고 오픈소스 Delta 4.0.0에서는 실패 | 공식 문서 + 직접 테스트 | Drop table features 문서, 로컬 테스트 |
| 사례 1의 구조, 증상, 수치(수십억 행, 10분, 약 300행, 144회/일), 4가지 방안 | 업무 경험 | 작업 중 관찰한 내용. 실측 로그와 런타임 버전은 기록 없음 |
| 사례 1 원인이 "오른쪽 변경이면 항상 전체 재계산" | 추정 | 문서에 없음. 이벤트 로그로 확인 필요 |
| 사례 2, 3의 증상과 설계 의견 | 업무 경험 | 재현 테스트 결과 기록 없음 |
| 복제본의 행 ID 불일치(Clone은 별도 이력) | 공식 문서 | Databricks Row tracking 문서 (직접 테스트 아님) |
| `DROP`+`CREATE`, Shallow Clone 재생성의 영향 | 추정 | 직접 확인하지 못함 (확인 필요) |
| 뷰를 스트림으로 읽는 조건, 소스가 수정·삭제·Overwrite될 때 스트림 실패 | 공식 문서 | Unity Catalog 스트리밍, Delta 스트리밍 문서 (직접 테스트 아님) |
| `operation` 표기 값 | 직접 테스트 | 로컬 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0 |
| calendar MV의 `NO_OP` 동작 | 추정 | 확인하지 못함 (확인 필요) |

# 12. 한 줄 정리

MV의 전체 재계산은 조용한 폴백이며, 구조상 적격인지는 `EXPLAIN`으로, 실제 선택과 거절 사유는 이벤트 로그로 확인하고, 소스는 `MERGE`로 갱신하며 시간 함수는 한 입력 테이블의 WHERE에만 둡니다.

# 관련 용어
[Materialized View](/dataengineering/term-materialized-view/), [MV 증분 갱신](/dataengineering/term-mv-incremental-refresh/), [Streaming Table](/dataengineering/term-streaming-table/), [Streaming Table full refresh](/dataengineering/term-streaming-table-full-refresh/), [Row tracking](/dataengineering/term-row-tracking/), [Deletion Vectors](/dataengineering/term-deletion-vectors/)

# 🔗 참고
- [Incremental refresh for materialized views](https://learn.microsoft.com/en-us/azure/databricks/optimizations/incremental-refresh)
- [Materialized views](https://learn.microsoft.com/en-us/azure/databricks/ldp/materialized-views)
- [EXPLAIN CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view)
- [CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view)
- [Streaming tables](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-tables)
