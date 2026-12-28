---
title:  "[DE/Databricks] Materialized View와 Streaming Table이 풀적재로 돌아가는 문제: 비결정적 함수와 조인 대응 전략"
excerpt: "MV가 전체 재계산으로 폴백하는 원인(비결정적 함수, 조인), WHERE 절 활용, 시간 정보를 담은 정적 테이블 조인, REPLACE WHERE 플로우, Streaming Table의 full refresh 회피 전략을 공식 문서 기준으로 정리"

categories:
  - Databricks
tags:
  - [Materialized View, Streaming Table, Incremental Refresh, Lakeflow]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-mv-st-full-recompute-avoidance/

date: 2026-11-26
last_modified_at: 2026-12-28
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-26)    
[Incremental refresh for materialized views](https://docs.databricks.com/aws/en/optimizations/incremental-refresh) ·
[Materialized views](https://docs.databricks.com/aws/en/ldp/materialized-views) ·
[Streaming tables](https://docs.databricks.com/aws/en/ldp/streaming-tables) ·
[REPLACE WHERE flows](https://docs.databricks.com/aws/en/ldp/flows-replace-where) ·
[Full refresh of streaming tables](https://docs.databricks.com/aws/en/ldp/full-refresh-st) ·
[Transform data with pipelines](https://docs.databricks.com/aws/en/ldp/transform)
{: .notice--warning}

> 이 글은 **공식 문서를 대조해 정리한 것**이며 **직접 실행·측정한 테스트 결과가 아닙니다.** 문서에 없는 설계 아이디어는 **"추정(설계 제안)"** 으로 표시했고, **적용 전에 이벤트 로그로 검증**해야 합니다. (11장 근거 표)    
> 앞 글 [스트리밍 조인·워터마크·MV 증분 갱신 정리](/dataengineering/spark-streaming-join-watermark-incremental/)의 7~9장을 **해결 전략 중심**으로 확장한 글입니다.

# 1. 상황

- 롤링 윈도우("최근 7일")를 `current_date()`로 구현한 MV가 **갱신할 때마다 처음부터 다시 계산**된다.
- 조인이 들어간 MV·ST에서 **풀적재(전체 재계산 / full refresh)** 가 반복되거나, 반대로 **ST에서는 조인 결과가 안 고쳐진다.**
- 해결 아이디어로 다음이 거론된다.
  1. 비결정적 함수를 **WHERE 절에서만** 써서 조회·조인한다.
  2. **미래 시간 정보까지 들어 있는 정적 테이블**을 만들어 거기서 가져와 조인한다.

이 글은 두 아이디어가 공식 문서로 **어디까지 뒷받침되는지**와, 문서가 **직접 권하는 대안**을 정리합니다.

# 2. 먼저: "풀적재"의 두 종류

| 구분 | 무엇 | 언제 생기나 | 영향 |
|---|---|---|---|
| **MV 전체 재계산(COMPLETE_RECOMPUTE)** | 갱신 때 **증분이 불가능해** 쿼리를 처음부터 다시 계산 | 비결정적 함수, 서버리스 아님, 비용 모델 거부 등 | **오류 없이 조용히** 폴백. 비용·시간 증가 |
| **ST full refresh** | **테이블을 비우고 체크포인트를 초기화**해 스트림을 처음부터 재처리 | **명시적으로** 실행하거나, 호환 안 되는 변경 후 필요 | 소스 보존 기간을 넘긴 데이터는 **복구 불가**일 수 있음 |

- MV는 **"항상 올바른 결과"** 를 위해 필요하면 전체 재계산합니다. 반대로 **ST는 "처리한 행은 다시 안 본다"** 가 원칙이라 같은 조인도 거동이 다릅니다. (3·7장)

# 3. MV가 풀적재로 가는 원인과 점검

공식 문서 기준으로 증분을 깨는 요인:

| 원인 | 문서 내용 |
|---|---|
| 서버리스 아님 | 증분 갱신은 **서버리스에서만**. 아니면 **매번 전체 재계산** |
| **비결정적 함수** | 시간 함수는 **WHERE에서만**, 그 밖은 전체 재계산 (4장) |
| 그 밖의 비결정적 함수 | `rand()` 등은 **미지원** |
| FLOAT/DOUBLE 합계·평균 | 비결정적 결과 가능 → 전체 새로 고침. **`DECIMAL`로 캐스팅** |
| 비동등 조건 Left Semi | 전체 재계산 |
| 재귀 CTE | 전체 재계산 |
| UDF 변경 | 감지 못 하면 사용자가 full refresh |
| 소스 교체/재작성 | `CREATE OR REPLACE TABLE`은 새 정체성 → `QUERY_FINGERPRINT_CHANGED`. `INSERT OVERWRITE`, `replaceWhere`, 동적 파티션 덮어쓰기는 **모든 행을 다시 씀** |
| 비용 모델 | 변경분이 너무 큼, 조인 수 초과, 연산자 중첩 과다 |
| Row tracking 미설정 | `ROW_TRACKING_NOT_ENABLED` |

점검·방어 수단:

```sql
-- 증분인지 전체 재계산인지, 이유가 무엇인지
SELECT timestamp, message
FROM event_log(TABLE(<catalog>.<schema>.<mv_name>))
WHERE event_type = 'planning_information'
ORDER BY timestamp DESC;

-- 만들기 전에 증분 가능한지
EXPLAIN CREATE MATERIALIZED VIEW ...;
```

- `REFRESH POLICY INCREMENTAL STRICT`는 **증분이 불가능하면 실패**시켜 "조용한 풀적재"를 오류로 바꿉니다.
- 소스에 `delta.enableRowTracking = true`, `delta.enableDeletionVectors = true` 설정.

# 4. 아이디어 ① 비결정적 함수는 WHERE에서만, 그리고 "단일 입력 테이블에 직접"

## 4-1. 공식 문서가 허용하는 범위

> 시간 함수(`current_date()`, `current_timestamp()`, `now()`)는 **하나의 입력 테이블에 직접 적용할 수 있는 WHERE 조건**에서 지원된다. **뷰가 그 입력을 다른 테이블과 조인하는 것은 가능하다.** 같은 함수를 **SELECT 목록, 조인 조건, 집계**에 쓰면 **전체 재계산**이다. 그 밖의 비결정적 함수는 지원되지 않는다.

즉 **"WHERE에서 쓰고 조인한다"는 방향은 맞지만, 조건이 "한 입력 테이블에 직접 적용"되어야** 합니다.

## 4-2. 패턴 비교 (SQL)

```sql
-- (O) 단일 입력 테이블(ORDERS)에 직접 적용되는 WHERE + 이후 조인
CREATE MATERIALIZED VIEW SALES.RECENT_ORDERS_ENRICHED AS
SELECT o.order_id, o.order_dt, c.customer_name, o.amount
FROM SALES.ORDERS o
JOIN SALES.CUSTOMERS c ON o.customer_id = c.customer_id
WHERE o.order_dt >= date_add(current_date(), -7);          -- ORDERS 한 테이블에만 걸리는 조건

-- (X) SELECT 목록의 시간 함수
SELECT order_id, datediff(current_date(), order_dt) AS age_days FROM SALES.ORDERS;

-- (X) 조인 조건의 시간 함수
... FROM SALES.ORDERS o JOIN SALES.PROMOS p
      ON o.order_dt BETWEEN p.start_dt AND current_date();

-- (X) 집계 안의 시간 함수
SELECT customer_id, SUM(CASE WHEN order_dt >= current_date() - 7 THEN amount END) FROM ...;
```

| 위치 | 증분 | 비고 |
|---|---|---|
| 한 입력 테이블에 직접 적용되는 `WHERE` | 가능 | 뷰가 그 입력을 다른 테이블과 조인해도 가능 |
| `SELECT` 목록 | 전체 재계산 | 문서의 `datediff(current_date(), order_date)` 예 |
| 조인 조건 | 전체 재계산 | |
| 집계 | 전체 재계산 | `CASE WHEN`으로 우회해도 집계 안이면 해당 (추정: 문서는 "집계"라고만 서술) |
| `rand()`, `uuid()` 등 | 미지원 | 문서에 WHERE 내 동작 서술 없음 |

## 4-3. 함정 ① 두 테이블에 걸친 WHERE

```sql
-- 한쪽 테이블이 아니라 조인 결과에 걸리는 조건: "단일 입력 테이블에 직접 적용" 요건 밖일 수 있음 (추정)
WHERE o.order_dt >= date_add(current_date(), -7) OR c.updated_dt >= date_add(current_date(), -7)
```

- **OR로 두 테이블을 묶는 조건**은 한 입력에 푸시다운할 수 없습니다. 문서는 **필터가 조인을 넘어 다른 쪽 변경분을 줄이지 않는다**고도 말합니다. → **각 입력에 따로 조건을 거는** 구조로 바꿉니다. (해석은 추정)

## 4-4. 함정 ② Outer join + WHERE

문서: **outer join의 outer 쪽 소스 필터는 ON 절이나 서브쿼리에** 두세요. WHERE에서 그 소스를 걸러내면 **매칭 안 된 행이 사라져 결과가 달라집니다.**

```sql
-- (O) 오른쪽 소스(PAYMENTS)의 시간 조건을 서브쿼리로 이동 (시간 함수가 서브쿼리 WHERE에서 증분이 되는지는 EXPLAIN/이벤트 로그로 확인 필요, 추정)
SELECT o.order_id, p.pay_id
FROM SALES.ORDERS o
LEFT JOIN (SELECT * FROM SALES.PAYMENTS WHERE pay_dt >= date_add(current_date(), -7)) p
  ON o.order_id = p.order_id;
```

## 4-5. 이 방식의 한계

- **윈도우 밖으로 나간 행은 결과에서 사라집니다.** (MV는 항상 "정의 시점의 결과"를 보여 주므로) → **이력을 오래 보존해야** 하면 MV가 맞지 않습니다. 그때는 **6장의 REPLACE WHERE**가 문서의 권장입니다.

# 5. 아이디어 ② "미래 시간 정보를 가진 정적 테이블"을 조인

> **공식 문서에 이 패턴을 직접 다룬 페이지는 이번 확인 범위에 없었습니다.** 이하는 문서의 **개별 규칙을 조합한 설계 제안(추정)** 이며, 적용 전 **이벤트 로그 검증**이 필요합니다.

## 5-1. 두 가지 서로 다른 목적

| 목적 | 아이디어 | 적용 대상 |
|---|---|---|
| **A. 시간 함수를 없애기** | **"기준 시각"을 데이터로** 만든다. 예: 날짜 차원 테이블 `DIM.CALENDAR(cal_dt, is_current_week, is_last_7d ...)`을 **배치로 갱신**하고, 팩트는 이 테이블과 **동등 조인** | MV |
| **B. 조인 NULL 방지** | 시간/키 차원을 **미래 구간까지 미리 채워** 두어, 스트림 행이 도착했을 때 **항상 매칭**되게 한다 | Streaming Table(스트림-정적 조인) |

## 5-2. A. 시간 플래그 테이블로 `current_date()` 대체 (MV, 추정)

```sql
-- DIM.CALENDAR : 매일 1회 배치(MERGE)로 플래그를 갱신
-- cal_dt | is_last_7d
-- 2026-11-26 | true
-- 2026-11-18 | false

CREATE MATERIALIZED VIEW SALES.RECENT_ORDERS AS
SELECT o.order_id, o.order_dt, o.amount
FROM SALES.ORDERS o
JOIN DIM.CALENDAR d ON o.order_dt = d.cal_dt      -- 동등 조인(안정 키)
WHERE d.is_last_7d = true;                       -- 결정적 조건 (시간 함수 없음)
```

- 쿼리 자체는 **결정적**이므로 시간 함수 때문에 풀적재되지 않습니다.
- 달력 테이블에서 **어제 플래그가 바뀐 행만** 변경분이 되고, 문서가 권하는 **안정 키 동등 조인**이라 증분 대상이 될 수 있습니다. (추정)
- **주의**:
  - 달력 테이블 갱신은 **`MERGE`로 바뀐 행만** 쓰고, `INSERT OVERWRITE`/`CREATE OR REPLACE`는 **전체 행 재작성 / 새 정체성**이라 **풀적재 원인**이 됩니다. (문서)
  - 플래그를 매일 바꿔야 하므로 **갱신 Job이 MV 갱신보다 먼저** 끝나야 합니다. (운영 설계)
  - 조인이 있으니 **조인 수·연산자 중첩 임계**(비용 모델)에 걸릴 수 있습니다.
  - 윈도우를 벗어난 행은 여전히 MV에서 사라집니다. (4-5)

## 5-3. B. 미래 구간까지 채운 차원 테이블 (ST, 추정)

스트림-정적 조인의 문서 규칙:

- 정적 테이블은 **업데이트 시작 시점(triggered)** 또는 **매 업데이트 때의 최신 버전(continuous)** 을 읽는다.
- 스트림 데이터가 **처리된 뒤** 정적 테이블이 바뀌어도 **full refresh 전에는 재계산되지 않는다.**

```
문제: 주문(고객 C9) 도착 → 고객 차원에 C9 없음 → LEFT JOIN 결과 NULL이 영구 기록
```

- **시간/기간 차원**이라면 **미래 날짜·기간 키를 미리 적재**해 두어 "아직 없음"으로 인한 NULL을 없앨 수 있습니다. (설계 제안)
- **고객·상품 같은 마스터**는 **미래 키를 미리 알 수 없으므로** 이 방식이 안 됩니다. 이 경우는 **마스터 적재 후 ST 실행**, **보정 배치 `MERGE`**, 또는 **조인을 MV로 옮기기**가 대안입니다. (7장)
- **주의**: 미리 채운 행의 **속성이 나중에 바뀌면**, 이미 처리된 행에는 **반영되지 않습니다.** (문서: 재계산 없음)

# 6. 문서가 직접 권하는 대안: REPLACE WHERE 플로우

문서(MV 페이지)는 **롤링 윈도우에는 `current_date()`로 필터한 MV 대신 REPLACE WHERE 플로우를 쓰라**고 안내합니다.

```sql
CREATE STREAMING TABLE SALES.DAILY_CUSTOMER_REVENUE
FLOW REPLACE WHERE order_dt >= date_add(current_date(), -7) BY NAME
SELECT customer_id, order_dt, SUM(amount) AS revenue, COUNT(*) AS orders
FROM SALES.ORDERS
GROUP BY customer_id, order_dt;
```

```python
from pyspark import pipelines as dp
from pyspark.sql import functions as F
from pyspark.sql.functions import col

@dp.table(replace_where=col("order_dt") >= F.date_sub(F.current_date(), 7))
def daily_customer_revenue():
    orders = spark.read.table("SALES.ORDERS").select("customer_id", "order_dt", "amount")
    return orders.groupBy("customer_id", "order_dt").agg(F.sum("amount").alias("revenue"))
```

## 6-1. 동작

- 매 업데이트에서 **조건에 맞는 행을 지우고**, **같은 범위로 소스 쿼리를 다시 평가해 채웁니다.** **윈도우 밖의 행은 건드리지 않습니다.** (이력 보존)
- 조건은 **소스를 읽을 때 자동 적용**되므로 쿼리에 따로 넣지 않습니다.
- 가능하면 **증분**(마지막 갱신 이후 바뀐 소스 데이터만 재처리), 아니면 **현재 윈도우만 전체 재계산**합니다. **첫 갱신은 항상 전체 계산**입니다.
- **하한이 이동하는 조건**(`date >= date_add(current_date(), -7)`)은 계속 증분 대상. **상한도 이동하는 조건**(`BETWEEN ... AND current_date()`)은 **이전에 제외된 행을 끌어들여 1회 전체 재계산**이 될 수 있습니다.
- 서버리스에서만 증분(Unity Catalog + 서버리스 권장).

## 6-2. 증분이 유지되는 조건과 깨지는 이유

| 조건 / 폴백 사유 | 설명 |
|---|---|
| 조건이 **소스 테이블의 기본 컬럼**을 참조 | 집계·윈도우 결과 컬럼에 대한 조건은 푸시다운 불가 → `CANNOT_PUSH_PREDICATE` |
| 조건이 **결정적** | `rand()` 등은 증분 비활성 → `REPLACE_WHERE_NOT_DETERMINISTIC` |
| 윈도우 안에서 **외부 DML 없음** | 있으면 `EXTERNAL_CHANGE_IN_REPLACE_WINDOW` |
| 조건 **확장 시** | 1회 전체 재계산 (`STALE_TARGET_DATA_IN_WINDOW`) |
| **조건 컬럼을 GROUP BY에 포함** | 안 넣으면 소스를 **전체 스캔** |
| **조건 컬럼을 조인 키에 포함** | 안 넣으면 그 조인 테이블이 **매 갱신 전체 스캔** |

## 6-3. 제한사항과 위험

- **타깃 테이블은 파이프라인 안에서 생성**해야 하고, **REPLACE WHERE 플로우는 타깃당 1개**, 다른 플로우(AUTO CDC, append)와 **같은 타깃 공유 불가**.
- **Expectations 미지원.**
- **full refresh를 하면 현재 조건 범위만 남고 나머지는 영구 삭제**됩니다. (1년 데이터 + 7일 조건 → full refresh 후 7일만 남음) → **`pipelines.reset.allowed = false`** 로 막습니다.
- **백필**: 파이프라인 업데이트 API의 `replace_where_overrides`(1회성 조건), 또는 **DML로 직접 삽입**(이 행은 이후 갱신 범위 밖이면 유지됨).
- 문서는 소스에서 **윈도우 밖 행이 삭제·수정되는 경우의 처리**를 명시하지 않습니다. (미확인)

## 6-4. 언제 MV 대신 이걸 쓰나 (문서의 시나리오)

- **타깃 보존 기간이 소스보다 길어야** 할 때 (소스는 3일만 보관, 집계는 계속 보관)
- **차원이 바뀌어도 오래된 행은 다시 계산하고 싶지 않을 때**
- **스키마 진화 시 전체 이력을 재계산하지 않고** 최근 구간만 백필

# 7. Streaming Table의 조인과 풀적재(full refresh)

## 7-1. ST의 원칙

- ST는 **append 전용 소스**용이고 **입력을 한 번만 처리**합니다. 이미 처리한 행은 다시 조회하지 않습니다.
- 문서: **"ST의 조인은 차원이 바뀌어도 재계산하지 않는다."** 결과가 항상 정확해야 하면 **MV**를 권합니다.
- 소스가 **갱신·삭제**되는 경우는 AUTO CDC를 쓰고, 스트리밍 소스에 **UPDATE/DELETE가 있으면 기본적으로 지원되지 않아** `skipChangeCommits`로 변경 커밋을 무시합니다. (삭제는 다운스트림에 전파되지 않음)

## 7-2. full refresh가 필요한 변경 (문서 목록)

| 구분 | 예 |
|---|---|
| 스키마 | 컬럼 이름 변경(컬럼 매핑 없이), 중복 제거 컬럼 변경, 타입 축소/호환 불가 변경(BIGINT→INT, STRING→INT), 컬럼 하드 삭제 |
| 물리 레이아웃 | 레거시 파티셔닝 → 새 클러스터링 전환 |
| 업스트림 소스 | 읽는 소스 테이블 변경, 소스 유형 전환, 위치 변경, **소스 Delta 테이블 DROP 후 재생성** |
| 상태 연산 | 집계 키/함수 변경, 집계·조인·중복 제거 추가/삭제 |
| 연속성 | CDC 로그 만료, 체크포인트·스키마 추적 파일 손상 |

- **컬럼 추가는 대체로 안전**합니다.
- 쿼리 정의를 바꿔도 전체 재계산이 강제되지는 않지만, **"새 쿼리는 새 행에만 적용"** 됩니다. (예: `LOWER(name)` → `UPPER(name)`은 기존 행에 소급 적용 안 됨)

## 7-3. 풀적재를 피하는 전략

| 전략 | 내용 |
|---|---|
| **`pipelines.reset.allowed = false`** | 해당 테이블의 full refresh 차단(증분 쓰기는 가능) |
| **소스 보존 기간 확인** | full refresh는 **소스 보존 기간을 넘은 데이터를 복구하지 못할 수** 있음 |
| **새 ST + 뷰로 합치기** | 호환 안 되는 변경은 **새 ST를 만들어 옛 것과 UNION 뷰**로 합치는 방법이 문서의 대안 (옛 데이터 재처리 회피) |
| **다운스트림 주의** | ST를 full refresh하면 이를 읽는 테이블은 **같이 full refresh하지 않으면 파이프라인이 실패**(`skipChangeCommits` 설정 시 예외). 다운스트림 MV도 full refresh 필요 |
| **새 플로우/체크포인트 재설정** | **데이터 중복 위험**이 있어 신중히 |
| **대용량 지양** | full refresh는 **대용량·재생 불가 소스에서는 권장되지 않음** |

# 8. 전략 선택표

| 상황 | 권장 | 근거 |
|---|---|---|
| "최근 N일"만 필요, 이력 불필요 | **MV + 단일 테이블 `WHERE current_date() ...`** | 4장 |
| "최근 N일" 재계산 + **이력 유지** 필요 | **REPLACE WHERE 플로우** | 6장 (문서 권장) |
| 조회 시점 기준 계산값(나이, 경과일) | **MV는 날짜 원본만 저장**, 계산은 **MV를 읽는 쿼리/뷰**에서 | 문서의 안내 |
| 기준일이 SQL 안에서 필요하지만 시간 함수는 피하고 싶음 | **달력/플래그 테이블 + 동등 조인** | 5-2 (추정, 검증 필요) |
| 스트림에 마스터 조인, 마스터가 **늦게** 옴 | 마스터 적재 후 ST 실행 / 보정 `MERGE` / **조인을 MV로** | 7장, 앞 글 |
| 시간/기간 차원 조인에서 NULL 방지 | **미래 구간까지 사전 적재** | 5-3 (추정) |
| 소스가 FLOAT 합계 | **`DECIMAL` 캐스팅** | 3장 |
| 풀적재 사고 방지 | **`INCREMENTAL STRICT`**, 이벤트 로그 모니터링, `pipelines.reset.allowed=false` | 3·7장 |

# 9. 파라미터로 날짜 주입은 괜찮을까? (미검증, 추정)

- `current_date()` 대신 **파이프라인 설정값(문자열)을 SQL에 주입**하면 쿼리는 결정적이 됩니다. 그러나 **값이 바뀔 때마다 쿼리 정의가 바뀌는 것**이므로 `QUERY_FINGERPRINT_CHANGED` 등 **전체 재계산을 부를 가능성**이 있습니다. 문서에서 이 경우를 확인하지 못했으므로 **채택하기 전에 이벤트 로그로 확인**하세요.

# 10. 적용 전 체크리스트

- [ ] 서버리스 컴퓨트인가? (아니면 항상 전체 재계산)
- [ ] 소스에 **Row tracking, Deletion vectors**를 켰는가?
- [ ] 시간 함수가 **SELECT·조인·집계에 없는가?** (WHERE, 단일 입력 테이블에만)
- [ ] outer 쪽 소스 필터를 **ON/서브쿼리**에 두었는가?
- [ ] FLOAT/DOUBLE 합계에 **DECIMAL 캐스팅**을 했는가?
- [ ] 소스 갱신 방식이 **`MERGE`(row ID 유지)** 이고, `INSERT OVERWRITE`/`CREATE OR REPLACE`가 아닌가?
- [ ] `EXPLAIN CREATE MATERIALIZED VIEW`와 **이벤트 로그(`planning_information`)** 로 확인했는가?
- [ ] 폴백을 **실패로 보고 싶다면 `INCREMENTAL STRICT`** 를 썼는가?
- [ ] REPLACE WHERE: 조건이 **기본 컬럼 + 결정적 + 하한만 이동**, 조건 컬럼이 **GROUP BY·조인 키에 포함**되는가?
- [ ] `pipelines.reset.allowed = false` 로 **우발적 full refresh**를 막았는가?

# 11. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 시간 함수는 단일 입력 테이블에 직접 적용되는 WHERE에서만 증분, 조인 가능, SELECT/조인조건/집계는 전체 재계산 | **공식 문서** | Incremental refresh 페이지 |
| MV 풀적재 원인 목록(서버리스, FLOAT, 재귀 CTE, 비동등 semi join, 소스 교체, 비용 모델), 폴백 사유 코드, `INCREMENTAL STRICT`, 이벤트 로그 | **공식 문서** | Incremental refresh, Materialized views 페이지 |
| outer join 소스 필터는 ON/서브쿼리, 필터는 조인을 넘어 푸시다운되지 않음 | **공식 문서** | Incremental refresh 페이지 |
| 롤링 윈도우에는 REPLACE WHERE 플로우, 동작·조건·폴백 사유·제한·full refresh 영구 삭제·`pipelines.reset.allowed` | **공식 문서** | REPLACE WHERE flows, Materialized views 페이지 |
| ST는 append 전용, 조인은 차원 변경 시 재계산 없음, 정적 테이블 읽는 시점 | **공식 문서** | Streaming tables, Transform data with pipelines 페이지 |
| full refresh가 필요한 변경 목록, 대안(새 ST + UNION 뷰), 다운스트림 영향 | **공식 문서** | Full refresh of streaming tables 페이지 |
| 서브쿼리 안 시간 함수가 증분이 되는지 | **추정** | 문서는 "ON 절 또는 서브쿼리"와 "단일 입력 테이블 WHERE"를 각각 서술 → 결합은 **검증 필요** |
| 달력/플래그 테이블 조인으로 시간 함수 대체 (5-2) | **추정(설계 제안)** | 문서에 직접 서술 없음. 개별 규칙(결정적 쿼리, 안정 키 동등 조인, MERGE 유지)의 조합 |
| 미래 구간 사전 적재로 ST 조인 NULL 방지 (5-3) | **추정(설계 제안)** | 스트림-정적 조인 규칙(처리한 행 재계산 없음)의 결과를 활용 |
| 파라미터 주입 시 재계산 가능성 (9장) | **추정** | 문서 확인 못 함 |
| 직접 테스트·실측 결과 | **없음** | 환경·런타임 버전: 기록해 두지 않았습니다 |

# 12. 한 줄 정리

- MV의 풀적재는 **조용한 폴백**이다. **시간 함수는 "한 입력 테이블의 WHERE"에만**, 이력이 필요한 롤링 윈도우는 **REPLACE WHERE 플로우**가 문서의 권장이다.
- "시간 정보를 담은 정적 테이블 조인"은 **문서에 없는 설계 제안**이다. 시간 함수를 없애는 용도(MV)와 NULL을 막는 용도(ST)를 **구분**하고, **이벤트 로그로 검증**한다.
- ST는 **처리한 행을 다시 안 본다.** 정확성이 필요하면 MV, 풀적재 사고는 **`pipelines.reset.allowed=false`** 로 막는다.

# 관련 용어
[MV 증분 갱신과 비결정적 함수](/dataengineering/term-mv-incremental-refresh/), [REPLACE WHERE 플로우](/dataengineering/term-replace-where-flow/), [Streaming Table full refresh](/dataengineering/term-streaming-table-full-refresh/), [스트림-정적 조인](/dataengineering/term-stream-static-join/), [replaceWhere](/dataengineering/term-replacewhere/), [Deletion vectors](/dataengineering/term-deletion-vectors/)

## 🔗 참고
- [Databricks: Incremental refresh for materialized views](https://docs.databricks.com/aws/en/optimizations/incremental-refresh)
- [Databricks: Materialized views](https://docs.databricks.com/aws/en/ldp/materialized-views)
- [Databricks: Streaming tables](https://docs.databricks.com/aws/en/ldp/streaming-tables)
- [Databricks: REPLACE WHERE flows](https://docs.databricks.com/aws/en/ldp/flows-replace-where)
- [Databricks: Full refresh of streaming tables](https://docs.databricks.com/aws/en/ldp/full-refresh-st)
- [Databricks: Transform data with pipelines](https://docs.databricks.com/aws/en/ldp/transform)
- [Databricks: REFRESH POLICY clause](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view-refresh-policy)
