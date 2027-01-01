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
last_modified_at: 2026-12-31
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

# 로컬에서 직접 테스트한 결과

100,000행 대상 테이블에, 원천에서 1,000행 삭제·2,000행 수정·500행 추가가 일어난 상황을 만들어 `MERGE`했습니다.

| MERGE | 원천 | 대상 | 추가 | 수정 | 삭제 | 원천에 없는데 남은 행 |
|---|---|---|---|---|---|---|
| 절 없음 | 99,500 | 100,500 | 500 | 2,000 | 0 | **1,000** |
| `WHEN NOT MATCHED BY SOURCE THEN DELETE` | 99,500 | 99,500 | 500 | 2,000 | 1,000 | 0 |

![NOT MATCHED BY SOURCE 유무에 따른 MERGE 결과](/assets/images/local-tests/merge-delete.png)

- 절이 없으면 추가와 수정은 맞게 됐지만, 원천에서 지운 1,000행이 대상에 남았습니다.
- 절을 넣으면 행 수까지 원천과 같아졌습니다. 이 시험은 원천 **전체**를 읽었습니다. 일부만 읽은 원천으로 실행하면 나머지가 모두 삭제됩니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| `WHEN NOT MATCHED BY SOURCE`의 문법과 규칙 | 공식 문서 | MERGE INTO (직접 테스트 아님) |
| 소스와 삭제 범위를 맞춰야 한다 | 추정/해석 | 절의 동작에서 도출 |
| 절 유무에 따른 MERGE 결과 행 수 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 관련 용어
[CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [멱등성](/dataengineering/term-idempotency/)

## 🔗 참고
- [Databricks: MERGE INTO](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into)
