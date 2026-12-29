---
title:  "[DE/용어] MV 증분 갱신과 비결정적 함수"
excerpt: "Materialized View가 변경분만 계산하는 증분 갱신의 조건과, 시간 함수 등 증분을 깨뜨리는 요소"

categories:
  - Databricks
tags:
  - [Glossary, Materialized View, Incremental Refresh, Non-deterministic]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-mv-incremental-refresh/

date: 2026-11-25
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-25)    
[Databricks: Incremental refresh for materialized views](https://docs.databricks.com/aws/en/optimizations/incremental-refresh)
{: .notice--warning}

# 1. 한 줄 정의

**MV 증분 갱신**은 Materialized View가 **소스의 변경분만 계산해 결과를 갱신**하는 방식입니다. **증분이 불가능하면 오류 없이 전체 재계산으로 폴백**합니다.

# 2. 핵심 조건

| 항목 | 내용 |
|---|---|
| 컴퓨트 | **서버리스**에서만 증분 가능 |
| 소스 | Delta, UC 관리형 Iceberg, MV, 스트리밍 테이블 (Volume, 외부 위치, 외부 카탈로그 불가) |
| 권장 | 소스에 **Row tracking + Deletion vectors** |
| SELECT | **결정적 내장 함수 + 불변 UDF**만 |
| 재귀 CTE | 증분 불가 |

# 3. 비결정적 함수 — SELECT와 WHERE의 차이

| 위치 | 증분 |
|---|---|
| WHERE (단일 입력 테이블에 직접 적용) `current_date()`, `current_timestamp()`, `now()` | 가능 |
| SELECT 목록 / 조인 조건 / 집계 | **전체 재계산** |
| 그 밖의 비결정적 함수(`rand`, `uuid` 등) | 미지원 (개별 동작은 문서에 서술 없음) |

```sql
-- 가능
SELECT order_id, amount FROM SALES.ORDERS WHERE order_dt >= date_add(current_date(), -7);
-- 전체 재계산
SELECT order_id, datediff(current_date(), order_dt) AS age_days FROM SALES.ORDERS;
```

# 4. 그 밖에 전체 재계산을 부르는 것

- FLOAT/DOUBLE의 SUM/AVG/공분산 (→ `DECIMAL` 캐스팅)
- 동작이 바뀐 UDF를 감지하지 못한 경우
- `CREATE OR REPLACE TABLE`로 소스가 교체된 경우
- 비동등 조건의 Left Semi Join, 비용 모델 거부(변경분·테이블 크기·조인 수 초과)

# 5. 확인 방법

```sql
SELECT timestamp, message
FROM event_log(TABLE(<catalog>.<schema>.<mv_name>))
WHERE event_type = 'planning_information' ORDER BY timestamp DESC;
```
- 갱신 기법: COMPLETE_RECOMPUTE / NO_OP / ROW_BASED, PARTITION_OVERWRITE, WINDOW_FUNCTION, APPEND_ONLY, GROUP_AGGREGATE, GENERIC_AGGREGATE
- `REFRESH POLICY INCREMENTAL STRICT`: 증분이 불가능하면 **실패**시킴.

# 6. 한 줄 정리
- MV는 **결정적 쿼리만 증분**, 시간 함수는 **WHERE**에서만 허용된다. 폴백은 조용히 일어나므로 **이벤트 로그**로 확인한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 증분 조건, 비결정적 함수 규칙, 갱신 기법 이름 | 공식 문서 | Incremental refresh for materialized views (직접 테스트 아님) |

# 관련 용어
[Deletion vectors](/dataengineering/term-deletion-vectors/), [스트림-정적 조인](/dataengineering/term-stream-static-join/)

## 🔗 참고
- [Databricks: Incremental refresh for materialized views](https://docs.databricks.com/aws/en/optimizations/incremental-refresh)
