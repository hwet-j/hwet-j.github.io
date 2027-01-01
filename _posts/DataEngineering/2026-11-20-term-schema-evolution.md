---
title:  "[DE/용어] 스키마 진화(Schema evolution, mergeSchema)"
excerpt: "들어오는 데이터에 맞춰 테이블 스키마를 자동으로 바꾸는 기능: 무엇을 해 주고 무엇은 해 주지 않는가"

categories:
  - Databricks
tags:
  - [Glossary, Delta Lake, Schema, Schema Evolution]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-schema-evolution/

date: 2026-11-20
last_modified_at: 2027-01-01
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-20)    
[Update table schemas with schema evolution](https://docs.databricks.com/aws/en/delta/update-schema)    
[Schema enforcement](https://docs.databricks.com/aws/en/tables/schema-enforcement)    
[Type widening](https://docs.databricks.com/aws/en/tables/features/type-widening)
{: .notice--warning}

# 0. 이 글을 읽기 전에

**[스키마 강제](/dataengineering/term-schema-enforcement/)(Schema enforcement)** 글에서 "Delta는 스키마가 안 맞으면 쓰기를 거부한다"를 설명했습니다. 이 글은 그 반대편, **"스키마를 필요에 따라 바꿔 가며 쓰고 싶을 때"** 를 다룹니다.

# 1. 한 줄 정의

**스키마 진화**는 데이터 요구사항이 바뀔 때 **테이블 구조를 변경하는 것** 전반을 뜻하고, 특히 **쓰기(INSERT/MERGE) 시점에 들어오는 데이터에 맞춰 테이블 스키마를 자동으로 바꾸는** 기능을 가리킵니다.

# 2. 어떤 변경을 지원하나 (공식 문서)

- 새 컬럼 **추가** (원하는 위치에)
- 기존 컬럼 **순서 변경**
- 기존 컬럼 **이름 변경** (컬럼 매핑 필요)
- 기존 컬럼의 **타입 넓히기** (type widening)

이 변경을 **명시적으로(DDL)** 하거나 **암묵적으로(DML 쓰기 중)** 할 수 있습니다.

> ⚠️ 공식 문서: **스키마 업데이트는 모든 동시 쓰기와 충돌**합니다. 변경을 조율하세요. 또한 스키마를 바꾸면 그 테이블을 읽던 **스트림이 종료**되어 다시 시작해야 합니다.
{: .notice--warning}

# 3. 명시적 변경 (ALTER TABLE)

데이터를 쓰지 않고 구조만 바꿉니다.

```sql
-- 컬럼 추가 (위치/설명 지정 가능)
ALTER TABLE main.l0.orders ADD COLUMNS (channel_cd STRING COMMENT '판매 채널');

-- 컬럼 이름 변경 (데이터 재작성 없이 하려면 column mapping 필요)
ALTER TABLE main.l0.orders RENAME COLUMN old_name TO new_name;

-- 컬럼 삭제 (메타데이터만 바꾸려면 column mapping 필요)
ALTER TABLE main.l0.orders DROP COLUMN legacy_col;
```

- 이름 변경·삭제를 **데이터 파일 재작성 없이** 하려면 테이블에 **column mapping**이 켜져 있어야 합니다.

# 4. 쓰기 중 자동 변경 (암묵적 스키마 진화)

## 4-1. 켜는 방법

| 방법 | 대상 | 비고 |
|---|---|---|
| `INSERT WITH SCHEMA EVOLUTION INTO ...` | SQL INSERT | DBR **18.1 이상** |
| `MERGE WITH SCHEMA EVOLUTION INTO ...` / `.withSchemaEvolution()` | MERGE | SQL 또는 API |
| `.option("mergeSchema", "true")` | 배치·스트리밍 DataFrame 쓰기 | 쓰기 작업 단위로 지정 |
| `spark.databricks.delta.schema.autoMerge.enabled = true` | SparkSession 전체 | **레거시** 방식 |

- 공식 문서는 **세션 전체 설정 대신, 쓰기마다 `WITH SCHEMA EVOLUTION` 또는 `mergeSchema`로 지정**하라고 권장합니다. 쓰기 단위의 옵션/구문이 **Spark 설정보다 우선**합니다.
- DBR 18.0 이하에서는 INSERT의 스키마 진화를 `mergeSchema` 옵션으로 켭니다.

## 4-2. 새 컬럼이 자동으로 추가된다

```python
# 소스에 channel_cd 컬럼이 있는데 대상 테이블에는 없는 경우
(df.write
   .option("mergeSchema", "true")
   .mode("append")
   .saveAsTable("main.l0.orders"))
```

- 소스에는 있고 대상에는 없는 컬럼이 **자동으로 대상 스키마에 추가**됩니다. 기존 행의 새 컬럼 값은 **NULL**입니다.
- **새 컬럼은 테이블 스키마의 맨 끝에 추가**됩니다. struct 안의 새 필드는 해당 struct의 끝에 추가됩니다.
- 컬럼 추가 시 **대소문자가 유지**됩니다.
- `WITH SCHEMA EVOLUTION`은 `INSERT INTO`, `INSERT OVERWRITE`, `INSERT INTO ... REPLACE` 형태를 지원하고, **대상은 Delta/Iceberg 테이블**이어야 합니다. (Hive 등 비-Delta 테이블에는 오류)

## 4-3. MERGE에서의 스키마 진화

MERGE는 소스와 대상 스키마 불일치를 다음 경우에 해결합니다.

- **소스에는 있고 대상에는 없는 컬럼**이 INSERT/UPDATE 액션에서 **이름으로 지정**되었거나, `UPDATE SET *` / `INSERT *`가 있을 때 → 그 컬럼이 대상에 추가되고 값이 채워집니다.
- 이는 **컬럼 이름과 구조가 소스와 대상 할당에서 정확히 일치**할 때만 적용됩니다. 액션에서 새 컬럼을 할당한다고 해서 컬럼이 "정의"되지는 않으며, **새 컬럼은 소스 스키마에 존재**해야 합니다.

```sql
-- newcol 이 소스에만 있으면 대상에 추가됨
UPDATE SET target.newcol = source.newcol
-- 소스에 있으나 대상에 없는 모든 컬럼/중첩 필드를 추가
UPDATE SET *
INSERT *
```

# 5. 스키마 진화가 "해 주지 않는 것" (오해 주의)

| 기대 | 실제 |
|---|---|
| "타입 불일치를 알아서 맞춰 준다" | 기본은 **아니다**. 타입 확장은 **type widening** 조건이 맞을 때만 |
| "테이블이 더 넓은 타입일 때 좁은 DataFrame을 받아 준다" | **스키마 진화의 대상이 아님**. 일반 스키마 강제 규칙을 따름 |
| "컬럼 삭제/이름 변경도 자동" | 자동 진화는 **컬럼 추가**가 중심. 이름 변경·삭제는 명시적 DDL |
| "mergeSchema를 켜면 안전하다" | 의도치 않은 **컬럼 추가**가 조용히 일어날 수 있음 |

## 타입 확장과의 관계 (공식 문서)

스키마 진화로 타입을 자동으로 넓히려면 다음을 **모두** 만족해야 합니다.

1. 쓰기가 **스키마 진화가 켜진 상태**로 실행
2. **대상 테이블에 type widening이 켜져** 있음
3. **소스 컬럼 타입이 대상 컬럼 타입보다 넓음**
4. type widening이 **그 변경을 지원**

이 조건에 맞지 않는 타입 불일치는 **일반 스키마 강제 규칙**을 따릅니다. 그리고 **type widening이 꺼져 있으면, 스키마 진화는 대상 테이블 타입에 맞게 downcast를 시도**합니다.

→ 예를 들어 **대상이 BIGINT, 소스가 INT**인 경우는 조건 3("소스가 더 넓다")을 만족하지 않아서 이 경로로 해결되지 않습니다. (→ INT DataFrame을 BIGINT 테이블에 쓸 때 사례 글)

# 6. 언제 켜고, 언제 끄는가

| 상황 | 권장 |
|---|---|
| 원천 스키마가 **자주 바뀌는** 수집 파이프라인(JSON 로그 등) | 쓰기 단위로 `mergeSchema` 사용 고려 |
| **엄격한 스키마**가 중요한 정제/마트 테이블 | 켜지 않고 **스키마 강제**로 막는다 |
| 일회성 마이그레이션 | 명시적 `ALTER TABLE`로 변경 |
| 여러 Job이 같은 테이블에 동시에 쓴다 | 스키마 변경은 **모든 동시 쓰기와 충돌**하므로 조율 |

# 7. 타입이나 이름을 임의로 바꾸려면: `overwriteSchema`

타입 변경·이름 변경·컬럼 삭제를 **테이블을 다시 쓰면서** 하려면 `overwriteSchema`를 사용합니다. (공식 문서 예시)

```python
(spark.read.table("main.l0.orders")
   .withColumn("order_dt", F.col("order_dt").cast("date"))
   .write
   .mode("overwrite")
   .option("overwriteSchema", "true")
   .saveAsTable("main.l0.orders"))
```

- **전체 데이터를 다시 쓰므로** 큰 테이블에서는 비용이 큽니다. 작은 테이블(예: 이력·코드 테이블)에서 현실적입니다.

# 8. 자주 하는 오해

| 오해 | 실제 |
|---|---|
| "`mergeSchema`는 만능 스키마 맞춤 옵션" | 주로 **새 컬럼 추가**. 타입은 조건부 |
| "세션 설정으로 켜 두면 편하다" | 공식 문서는 **쓰기 단위 지정을 권장**, 세션 설정은 레거시 |
| "스키마를 바꾸면 기존 작업은 그대로 돈다" | 동시 쓰기 **충돌**, 읽던 **스트림 종료** |

# 9. 한 줄 정리

- 스키마 진화 = **쓰기 중 또는 DDL로 테이블 스키마를 바꾸는 것**. 쓰기 중 자동 변경은 `mergeSchema` / `WITH SCHEMA EVOLUTION`.
- 자동 변경의 중심은 **새 컬럼 추가**이며, 새 컬럼은 **끝에 추가**되고 기존 행은 **NULL**.
- **타입 확장은 type widening 조건**(대상 켜짐 + 소스가 더 넓음)이 맞아야 하고, 그렇지 않으면 **스키마 강제 규칙**을 따른다.
- 스키마 변경은 **동시 쓰기와 충돌**하고 **스트림을 종료**시킨다.

# 로컬에서 직접 테스트한 결과

`id INT, name STRING` 테이블에 여러 모양의 DataFrame을 `append`로 써 봤습니다.

| 쓰는 데이터 | 옵션 | 결과 |
|---|---|---|
| 새 컬럼 `email` | 없음 | 실패 (schema mismatch) |
| 새 컬럼 `email` | `mergeSchema` | 성공, 컬럼 추가 |
| `email` 컬럼이 빠짐 | 없음 | 성공, `NULL`로 채움 |
| `id`가 STRING | 없음 | 실패 (`DELTA_FAILED_TO_MERGE_FIELDS`) |
| `id`가 BIGINT | 없음 | 실패 (`DELTA_FAILED_TO_MERGE_FIELDS`) |
| `id`가 BIGINT | `mergeSchema` | 실패 (`DELTA_FAILED_TO_MERGE_FIELDS`) |
| `id`가 BIGINT | type widening으로 `id`를 BIGINT로 바꾼 뒤 | 성공 |

![스키마가 다른 데이터를 append한 결과](/assets/images/local-tests/schema.png)

- `mergeSchema`는 **컬럼을 추가**해 주지만, type widening을 켜지 않은 테이블의 INT를 BIGINT로 바꿔 주지는 않았습니다.
- 컬럼이 빠진 데이터는 오류 없이 들어갑니다. 원천에서 컬럼이 사라져도 적재는 성공하므로 따로 점검해야 합니다.
- type widening을 켜고 `ALTER COLUMN id TYPE BIGINT`를 실행했을 때 다시 쓴 데이터 파일은 **0개**였습니다.

type widening을 켠 테이블과 끈 테이블(`id INT`)에 BIGINT 값을 넣는 시험도 따로 했습니다. 작은 값(7)과 INT 범위를 넘는 값(5,000,000,000)을 모두 넣어 봤습니다.

| type widening | 쓰기 방법 | 7 | 5,000,000,000 | 쓴 뒤 컬럼 타입 |
|---|---|---|---|---|
| 끔 | DataFrame append (`saveAsTable`) | 실패 | 실패 | INT |
| 끔 | DataFrame append + `mergeSchema` | 실패 | 실패 | INT |
| 끔 | SQL `INSERT` | 성공 | 실패 (범위 초과) | INT |
| 끔 | SQL `INSERT` + 스키마 진화 설정 | 성공 | 실패 (범위 초과) | INT |
| 켬 | DataFrame append | 실패 | 실패 | INT |
| 켬 | DataFrame append + `mergeSchema` | 성공 | 성공 | **BIGINT** |
| 켬 | SQL `INSERT` | 성공 | 실패 (범위 초과) | INT |
| 켬 | SQL `INSERT` + 스키마 진화 설정 | 성공 | 성공 | **BIGINT** |

![type widening 설정과 쓰기 방법별 결과](/assets/images/local-tests/type-widening.png)

- 자동으로 넓어지려면 **type widening과 스키마 진화가 둘 다** 켜져 있어야 했습니다.
- type widening이 꺼져 있을 때 SQL `INSERT`는 스키마 진화 설정과 관계없이 값을 INT로 변환했고, 범위를 넘으면 실패했습니다. "꺼져 있으면 대상 타입에 맞게 downcast를 시도한다"는 공식 문서 설명과 맞는 결과지만, 일반 `INSERT`의 변환 규칙과 구분되지는 않습니다. 반면 `mergeSchema`를 켠 `saveAsTable`은 값이 INT에 들어가는 크기여도 실패했습니다. 같은 DataFrame이라도 쓰는 방법에 따라 달라서, `writeTo().append()`는 실패했고 `insertInto`는 SQL `INSERT`처럼 변환했습니다. 오픈소스 Delta 4.0.0에서 본 결과이고, Databricks에서는 다를 수 있습니다.
- 자동으로 넓힐 때는 작은 값 하나(7)만 들어와도 컬럼이 BIGINT로 바뀌었습니다. 값이 아니라 **들어오는 데이터의 타입**을 보기 때문입니다.
- 스키마 진화 설정은 세션 설정 `spark.databricks.delta.schema.autoMerge.enabled`로 켰습니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 지원하는 변경, `mergeSchema`와 `overwriteSchema` | 공식 문서 | Update table schemas with schema evolution, Schema enforcement, Type widening (직접 테스트 아님) |
| MERGE의 스키마 진화 | 공식 문서 | Update table schemas with schema evolution, Schema enforcement, Type widening (직접 테스트 아님) |
| 언제 켜고 끄나 | 추정/해석 | 문서 규칙을 바탕으로 한 판단 |
| 스키마가 다른 데이터의 append 결과, 타입 변경 시 다시 쓴 파일 수, type widening 설정별 결과 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 관련 용어
[스키마 강제(Schema enforcement)](/dataengineering/term-schema-enforcement/), [Type widening](/dataengineering/term-type-widening/), [Delta 프로토콜과 Table feature](/dataengineering/term-delta-protocol/)

## 🔗 참고
- [Update table schemas with schema evolution](https://docs.databricks.com/aws/en/delta/update-schema)
- [Schema enforcement](https://docs.databricks.com/aws/en/tables/schema-enforcement)
- [Type widening](https://docs.databricks.com/aws/en/tables/features/type-widening)
