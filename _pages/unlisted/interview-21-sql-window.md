---
title:  "[DE/면접] Q21. SQL 문제: 윈도우 함수"
layout: single
permalink: /dataengineering/interview-sql-window/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 21
excerpt_text: "최신 한 건, 상위 N, 누적, 세션, 연속 일수, 자주 틀리는 것"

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
[Window Functions](https://spark.apache.org/docs/latest/sql-ref-syntax-qry-select-window.html) · [QUALIFY](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-qry-select-qualify)
{: .notice--warning}

# 한 줄로

경력 면접의 SQL은 대부분 **윈도우 함수**로 풀립니다. 그룹으로 묶되 **행을 없애지 않고** 순위, 이전 값, 누적을 계산합니다.

# 1. 기본

```sql
함수() OVER (PARTITION BY 묶을_기준 ORDER BY 순서 [범위])
```

| 함수 | 동점일 때 (100, 100, 90) |
|---|---|
| `ROW_NUMBER` | 1, 2, 3 |
| `RANK` | 1, 1, 3 |
| `DENSE_RANK` | 1, 1, 2 |

# 2. 자주 나오는 문제

## 2-1. 키마다 최신 한 건만 남기기

```sql
SELECT *
FROM SALES.ORDERS
QUALIFY ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY updated_at DESC, ingest_id DESC) = 1;
```

`updated_at`이 같은 행이 있으면 실행할 때마다 다른 행이 남을 수 있습니다. **정렬 기준을 하나 더** 넣어 결과를 고정합니다. `QUALIFY`가 없는 DB(오픈소스 Spark는 4.2 미만)는 서브쿼리로 감싸 `WHERE rn = 1`로 거릅니다.

## 2-2. 부서별 상위 3명

```sql
SELECT *
FROM HR.EMPLOYEES
QUALIFY DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) <= 3;
```

"3명"인지 "급여 상위 3단계"인지 먼저 확인합니다. 3명이면 `ROW_NUMBER`입니다.

## 2-3. 누적 합계

```sql
SELECT order_dt, amount,
       SUM(amount) OVER (ORDER BY order_dt
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM SALES.ORDERS_DAILY;
```

범위를 생략하면 보통 `RANGE` 기준이라 **같은 날짜의 행이 한꺼번에 더해집니다.** 행 단위로 쌓으려면 `ROWS`를 적습니다.

## 2-4. 전날과 비교

```sql
SELECT order_dt, amount,
       amount - LAG(amount) OVER (ORDER BY order_dt) AS diff
FROM SALES.ORDERS_DAILY;
```

`LAG`는 **전날이 아니라 이전 행**입니다. 빠진 날짜가 있으면 날짜 테이블과 먼저 조인합니다.

## 2-5. 세션 나누기: 30분 이상 쉬면 새 세션

```sql
WITH t AS (
  SELECT user_id, event_ts,
         CASE WHEN LAG(event_ts) OVER (PARTITION BY user_id ORDER BY event_ts) IS NULL
                OR event_ts - LAG(event_ts) OVER (PARTITION BY user_id ORDER BY event_ts) >= INTERVAL 30 MINUTES
              THEN 1 ELSE 0 END AS is_new
  FROM WEB.EVENTS
)
SELECT user_id, event_ts,
       SUM(is_new) OVER (PARTITION BY user_id ORDER BY event_ts
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS session_no
FROM t;
```

**새로 시작하는 곳에 1을 표시하고 누적해서 더하는** 방식입니다.

## 2-6. 연속 로그인 일수

```sql
WITH d AS (SELECT DISTINCT user_id, login_dt FROM WEB.LOGINS),
g AS (
  SELECT user_id, login_dt,
         date_sub(login_dt, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_dt)) AS grp
  FROM d
)
SELECT user_id, min(login_dt) AS start_dt, count(*) AS days
FROM g
GROUP BY user_id, grp;
```

날짜가 하루씩 늘 때 순번도 1씩 늘어, **연속이면 뺀 값이 같습니다.** 하루에 여러 번 로그인할 수 있으므로 `DISTINCT`가 먼저입니다.

# 3. 자주 틀리는 것

| 함정 | 설명 |
|---|---|
| `NOT IN`과 NULL | 목록에 NULL이 있으면 결과가 0건. `NOT EXISTS`를 씀 |
| LEFT JOIN 뒤 `WHERE` | 오른쪽 컬럼에 값 조건을 `WHERE`로 걸면 짝이 없는 행이 빠져 INNER JOIN처럼 됨. `ON`에 적음. 짝이 없는 행을 찾는 `IS NULL`은 `WHERE`에 씀 |
| 조인 후 합계가 커짐 | 상대 테이블의 키가 중복. 먼저 집계한 뒤 조인 |
| `count(컬럼)` | NULL을 세지 않음 |

# 4. 답변 예시

> 최신 한 건을 고르는 문제라 키로 나누고 수정 시각 내림차순으로 ROW_NUMBER를 매겨 1번만 남기겠습니다. 수정 시각이 같을 수 있으니 적재 순번을 두 번째 기준으로 넣어 결과가 항상 같게 합니다. 순번을 매기려면 키 기준 셔플과 정렬이 생기므로, 기간을 줄일 수 있으면 먼저 거르겠습니다.

# 5. 꼬리 질문

**Q. `GROUP BY`와 `max`로도 되지 않나?** 최신 시각만 필요하면 됩니다. 그 행의 다른 컬럼까지 필요하면 다시 조인해야 해서 윈도우 함수가 간단합니다.

**Q. `PARTITION BY` 없이 쓰면?** 전체가 한 파티션으로 모여 태스크 하나가 모두 처리합니다. 큰 데이터에서는 피합니다.

# 6. 스스로 점검

- 쿼리를 쓰기 전에 동점, NULL, 중복을 어떻게 할지 물어봤나
- 세션 나누기를 보지 않고 쓸 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q20. Spark 작업이 느리거나 OOM이 나면](/dataengineering/interview-slow-job/)    
다음: [Q22. 운영 DB의 변경을 어떻게 가져옵니까 (CDC)](/dataengineering/interview-cdc/)
