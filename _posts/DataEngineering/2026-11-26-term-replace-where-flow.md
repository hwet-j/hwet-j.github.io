---
title:  "[DE/용어] REPLACE WHERE 플로우 (Lakeflow 파이프라인)"
excerpt: "파이프라인에서 조건에 맞는 구간만 지우고 소스 쿼리로 다시 채우는 플로우. 롤링 윈도우에서 이력을 보존"

categories:
  - Databricks
tags:
  - [Glossary, Lakeflow, Streaming Table, Incremental Refresh]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-replace-where-flow/

date: 2026-11-26
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-26)    
[Databricks: REPLACE WHERE flows](https://docs.databricks.com/aws/en/ldp/flows-replace-where)
{: .notice--warning}

> Delta `replaceWhere` 옵션(DataFrame 쓰기)과는 **다른 기능**입니다. 그쪽은 용어 글 "replaceWhere"를 참고하세요. 확인일 2026-11-26.

# 1. 한 줄 정의

**REPLACE WHERE 플로우**는 Lakeflow 파이프라인에서 스트리밍 테이블의 **일부 구간**을 **조건(predicate)에 맞는 행을 지우고 소스 쿼리를 같은 구간으로 다시 평가해 채우는** 플로우입니다. **조건 밖의 행은 건드리지 않습니다.**

```sql
CREATE STREAMING TABLE SALES.DAILY_REVENUE
FLOW REPLACE WHERE order_dt >= date_add(current_date(), -7) BY NAME
SELECT customer_id, order_dt, SUM(amount) AS revenue
FROM SALES.ORDERS GROUP BY customer_id, order_dt;
```

# 2. 왜 쓰나

- MV에서 `current_date()`를 SELECT·집계에 쓰면 **전체 재계산**되는데, 문서는 롤링 윈도우에는 **이 플로우를 권장**합니다.
- 타깃 **보존 기간이 소스보다 길어야** 할 때, 차원 변경 때 **오래된 행을 다시 계산하지 않으려 할 때** 유용합니다.

# 3. 핵심 규칙

| 항목 | 내용 |
|---|---|
| 조건 적용 | 소스를 읽을 때 **자동 적용** (쿼리에 따로 넣지 않음) |
| 증분 | 가능하면 변경분만, 아니면 **현재 윈도우만 전체 재계산**. **첫 갱신은 항상 전체** |
| 이동 조건 | **하한 이동**은 증분 유지. **상한도 이동**(`BETWEEN ... AND current_date()`)은 1회 전체 재계산 가능 |
| 조건 요건 | **소스의 기본 컬럼 참조 + 결정적**. `rand()`는 증분 비활성 |
| 모범 사례 | **조건 컬럼을 GROUP BY와 조인 키에 포함** (아니면 전체 스캔) |
| 제한 | 타깃은 파이프라인 안에서 생성, **타깃당 플로우 1개**, 다른 플로우와 타깃 공유 불가, **expectations 미지원** |
| 컴퓨트 | 증분은 **서버리스**에서만 |
| full refresh | **현재 조건 범위만 남기고 나머지 영구 삭제** → `pipelines.reset.allowed=false` 권장 |

# 4. 폴백 사유 (이벤트 로그 `planning_information`)

`EXTERNAL_CHANGE_IN_REPLACE_WINDOW`, `REPLACE_WHERE_NOT_DETERMINISTIC`, `PRIOR_REPLACE_WHERE_NOT_DETERMINISTIC`, `PRIOR_REPLACE_WHERE_PREDICATE_MISSING`, `STALE_TARGET_DATA_IN_WINDOW`, `CANNOT_PUSH_PREDICATE`, `REPLACE_WHERE_BACKFILL`

# 5. 백필

1. **`replace_where_overrides`**: 파이프라인 업데이트 API로 **1회성 조건**을 지정 (정의는 바뀌지 않음)
2. **DML 직접 삽입**: 플로우를 우회. 이후 갱신 범위 밖이면 유지됨

# 6. 한 줄 정리
- **조건 구간만 지우고 다시 채운다.** 롤링 윈도우에서 이력을 유지하는 문서 권장 방식이며, **full refresh로 윈도우 밖이 사라지는 위험**을 막아야 한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 조건 범위만 다시 계산하는 플로우의 규칙 | 공식 문서 | REPLACE WHERE flows (직접 테스트 아님) |
| 폴백 사유와 백필 방법 | 공식 문서 | REPLACE WHERE flows (직접 테스트 아님) |

# 관련 용어
[replaceWhere](/dataengineering/term-replacewhere/), [MV 증분 갱신과 비결정적 함수](/dataengineering/term-mv-incremental-refresh/), [Streaming Table full refresh](/dataengineering/term-streaming-table-full-refresh/)

## 🔗 참고
- [Databricks: REPLACE WHERE flows](https://docs.databricks.com/aws/en/ldp/flows-replace-where)
