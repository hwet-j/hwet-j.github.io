---
title:  "[DE/레퍼런스] MERGE의 WHEN NOT MATCHED BY SOURCE"
excerpt: "소스에 대응 행이 없는 타깃 행을 삭제하거나 갱신하는 MERGE 절. 삭제 반영에 사용"

categories:
  - Databricks
tags:
  - [Reference, Delta Lake, MERGE, CDC]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-merge-not-matched-by-source/

date: 2026-11-30
last_modified_at: 2026-12-29
---

레퍼런스 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Databricks: MERGE INTO](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into)
{: .notice--warning}

# 1. 한 줄 정의

**`WHEN NOT MATCHED BY SOURCE`** 는 `MERGE`에서 **소스에 대응하는 행이 없는 타깃 행**에 적용되는 절입니다.

```sql
MERGE INTO sales_dw.orders t
USING stg.orders_keys s            -- 소스는 PK '전체'
ON t.order_id = s.order_id
WHEN NOT MATCHED BY SOURCE THEN DELETE
```

# 2. 규칙 (Databricks MERGE INTO 문서 원문 확인, 2026-11-30)

| 항목 | 내용 |
|---|---|
| 동작 | **`DELETE`** 또는 **`UPDATE SET`** 만 가능 (`INSERT` 불가) |
| 추가 조건 | **타깃 컬럼만** 참조 가능 |
| 여러 절 | 순서대로 평가, 마지막 절을 제외하고 조건 필요 |
| 권장 | 변경되는 행 수를 **조건으로 제한** |
| 버전 | **Runtime 12.2 LTS 이상** |

# 3. 위험

- **소스가 증분이면** 소스에 없는 기존 행이 **대량 삭제**됩니다. 소스는 **전체 키**여야 합니다.
- 소스가 **비었거나 부분 적재**된 상태면 잘못된 삭제가 납니다. → **키 개수와 삭제 비율 임계치 검사**를 먼저 합니다. (설계 권고)
- 삭제 범위 조건(`AND t.created_at >= ...`)을 쓰면 **소스도 같은 범위**여야 합니다. (추정)

# 4. 한 줄 정리
- **"소스에 없는 타깃 행"을 지우는 MERGE 절**이다. 소스가 전체 키 집합일 때만 안전하다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| `WHEN NOT MATCHED BY SOURCE`의 문법과 규칙 | 공식 문서 | MERGE INTO (직접 테스트 아님) |
| 소스와 삭제 범위를 맞춰야 한다 | 추정/해석 | 절의 동작에서 도출 |

# 관련 용어
[CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [멱등성](/dataengineering/term-idempotency/)

## 🔗 참고
- [Databricks: MERGE INTO](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into)
