---
title:  "[DE/용어] SCD Type 1 / Type 2 (Slowly Changing Dimension)"
excerpt: "값이 바뀔 때 기존 값을 덮어쓸지(Type 1), 이력을 남길지(Type 2)를 정하는 방식"

categories:
  - DataEngineering
tags:
  - [Glossary, SCD, Data Modeling, CDC, Databricks]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-scd-type-1-2/

date: 2026-11-30
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Databricks: The AUTO CDC APIs](https://docs.databricks.com/aws/en/ldp/cdc)
{: .notice--warning}

> **SCD라는 분류 자체는 데이터 모델링 일반 개념**이고, 아래 "Databricks에서는" 부분만 공식 문서(AUTO CDC 페이지) 기준입니다. 확인일 2026-11-30.

# 1. 한 줄 정의

**SCD(Slowly Changing Dimension)** 는 **천천히 바뀌는 속성**(고객 등급, 주소 등)이 바뀔 때 **기존 값을 어떻게 처리할지**를 정하는 방식입니다.

| 구분 | 처리 | 이력 |
|---|---|---|
| **Type 1** | 기존 값을 **덮어씀** | **남지 않음** (현재 값만) |
| **Type 2** | 기존 행을 **닫고 새 행을 추가** | **남음** (바뀐 시점별 행) |

Databricks 문서의 표현:
- Type 1: "Update records directly. **History is not retained** for updated records."
- Type 2: "**Retain a history of records**, either on all updates or on updates to a specified set of columns."

# 2. 같은 변경, 다른 결과 (예시)

고객 C1의 등급이 `SILVER` → `GOLD`로 바뀌고, 이후 고객 C2가 삭제되었다고 합니다.

**원천 변경 이벤트**

| customer_id | grade | 이벤트 | seq |
|---|---|---|---|
| C1 | SILVER | INSERT | 1 |
| C1 | GOLD | UPDATE | 2 |
| C2 | SILVER | INSERT | 1 |
| C2 | - | DELETE | 3 |

**Type 1 결과** (현재 상태만)

| customer_id | grade |
|---|---|
| C1 | GOLD |

- C1은 `GOLD`로 **덮어써졌고**, C2는 **삭제되어 결과에서 사라집니다.**

**Type 2 결과** (이력 유지, Databricks 컬럼 `__START_AT`/`__END_AT`)

| customer_id | grade | __START_AT | __END_AT |
|---|---|---|---|
| C1 | SILVER | 1 | 2 |
| C1 | GOLD | 2 | null |
| C2 | SILVER | 1 | 3 |

- **`__END_AT = null`** 이 **현재 유효한 행**입니다.
- 삭제된 C2는 지워지지 않고 **`__END_AT`이 삭제 시점으로 채워집니다.** (문서 예시: 삭제 시 `__END_AT`이 해당 sequence 값으로 설정됨)

# 3. 어떤 걸 고르나

| 필요 | 선택 |
|---|---|
| **현재 값만** 있으면 됨, 저장량을 줄이고 싶음 | **Type 1** |
| **"그 당시 값"으로 과거 분석**(예: 등급 변경 전 매출을 당시 등급으로) | **Type 2** |
| 감사·추적 필요 | **Type 2** |
| 오타 정정처럼 **이력이 의미 없는 컬럼** | 그 컬럼은 Type 1처럼 덮어쓰기 (아래 4장) |

- Type 2는 **행이 늘어나고**, 조회 시 **`__END_AT IS NULL`** 조건(현재 값) 또는 시점 조건을 써야 합니다. (일반 개념)

# 4. Databricks에서는 (AUTO CDC, 공식 문서)

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import expr

dp.create_streaming_table("customers_dim")

dp.create_auto_cdc_flow(
    target="customers_dim",
    source="customers_cdc",
    keys=["customer_id"],
    sequence_by="seq",
    apply_as_deletes=expr("operation = 'DELETE'"),
    stored_as_scd_type=2)          # 1 이면 Type 1
```

| 항목 | 내용 |
|---|---|
| 타깃 컬럼 | Type 1은 **`__START_AT`/`__END_AT` 없음**. Type 2는 두 컬럼이 **추가**됨 |
| 순서 어긋남 | **`sequence_by`** 로 처리. 정렬 가능한 타입이어야 하고 **NULL 불가**. 여러 기준은 `STRUCT(...)`로 묶음 |
| 일부 컬럼만 이력 제외 | `track_history_except_column_list` (SQL: `TRACK HISTORY ON * EXCEPT (...)`)에 적은 컬럼은 **새 버전을 만들지 않고 현재 행을 덮어씀** |
| 삭제 | `apply_as_deletes` (SQL: `APPLY AS DELETE WHEN`). Type 1은 키가 사라지고, Type 2는 `__END_AT`이 채워짐 |
| 전체 비우기 | `apply_as_truncates` (**SCD Type 1만 지원**. Type 2와 bitemporal은 미지원) |

- `AUTO CDC`는 기존 `APPLY CHANGES`를 대체하는 이름이며 **문법이 같습니다.**

# 5. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "Type 2면 삭제도 행이 지워진다" | **지워지지 않고 `__END_AT`이 닫힘** |
| "SCD는 Databricks 기능이다" | **모델링 개념**. AUTO CDC가 이를 **구현하는 옵션**을 제공 |
| "Type 1이 항상 단순해서 좋다" | 이력이 필요해지면 **되돌릴 수 없음** (이미 덮어쓴 값은 복구 불가) |
| "Lakeflow MySQL 커넥터는 Type 2만 된다" | **둘 다 지원**. `scd_type` 기본값은 `SCD_TYPE_1` |

# 6. 그 밖의 Type (참고, 공식 문서 아님)

- 일반 데이터 모델링에는 Type 0(고정), Type 3(이전 값 컬럼 1개 보관), Type 6(혼합) 등도 있으나, Databricks 문서가 다루는 것은 **Type 1/2**입니다.

# 7. 한 줄 정리
- **Type 1 = 덮어쓰기(이력 없음), Type 2 = 행 추가로 이력 보존(`__END_AT IS NULL`이 현재 행).** AUTO CDC의 `stored_as_scd_type`으로 선택한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| AUTO CDC의 SCD Type 1/2와 `__START_AT`/`__END_AT` | 공식 문서 | The AUTO CDC APIs (직접 테스트 아님) |
| `apply_as_truncates`는 Type 1만 지원 | 공식 문서 | The AUTO CDC APIs (직접 테스트 아님) |
| 어떤 걸 고르나 | 일반적인 설명 | 일반적인 선택 기준 |

# 관련 용어
[CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [MERGE의 NOT MATCHED BY SOURCE](/dataengineering/term-merge-not-matched-by-source/), [멱등성](/dataengineering/term-idempotency/)

## 🔗 참고
- [Databricks: The AUTO CDC APIs](https://docs.databricks.com/aws/en/ldp/cdc)
