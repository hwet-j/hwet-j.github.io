---
title:  "[DE/Databricks] INT/BIGINT 타입 불일치로 DELTA_FAILED_TO_MERGE_FIELDS: saveAsTable append는 실패하고 INSERT는 되는 이유"
excerpt: "INT 테이블에 BIGINT가 들어와도, BIGINT 테이블에 INT가 들어와도 같은 오류. 쓰기 방법별 차이와 해결, 재발 방지"

categories:
  - Databricks
tags:
  - [Delta Lake, Schema Enforcement, saveAsTable, cast, Type Widening]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-int-bigint-append-mismatch/

date: 2026-11-20
last_modified_at: 2026-12-29
---

업무에서 겪은 상황을 일반화해서 정리했습니다.    
공식 문서(AWS 기준)를 참고하여 정리하였습니다. (확인일: 2026-11-20, Type widening 지원 범위는 2026-12-04 재확인)    
[Schema enforcement](https://docs.databricks.com/aws/en/tables/schema-enforcement) ·
[Update table schemas](https://docs.databricks.com/aws/en/delta/update-schema) ·
[Type widening](https://docs.databricks.com/aws/en/tables/features/type-widening)
{: .notice--warning}

# 1. 한눈에 보는 요약

| 항목 | 내용 |
|---|---|
| 현상 | `INT` ↔ `BIGINT`가 서로 다른 DataFrame과 Delta 테이블을 `saveAsTable`(`append`)로 쓰면 `DELTA_FAILED_TO_MERGE_FIELDS`로 **실패** |
| 방향 | **테이블이 INT인데 BIGINT가 들어올 때도, 테이블이 BIGINT인데 INT가 들어올 때도** 같은 오류 메시지 |
| 원인 | **값이 아니라 타입의 불일치.** 값이 INT 범위 안이어도 실패 |
| 같은 상황에서 | 그냥 `insert`로 쓰면 오류가 없었음 (직접 확인) |
| 해결 | DataFrame 컬럼을 **대상 테이블의 실제 타입으로 `cast`** 한 뒤 쓰기, 근본적으로는 **컬럼 타입을 BIGINT로 통일** |

# 2. 상황: 실제로 겪은 경과

일반화한 순서입니다. (직접 겪은 내용)

| 단계 | 상황 | 결과 |
|---|---|---|
| ① | 초기 테이블의 숫자 컬럼이 **INT**. 건수가 **10억대**로 커지면서 **BIGINT 값이 들어옴** | `DELTA_FAILED_TO_MERGE_FIELDS` |
| ② | "타입이 안 맞는다"고 보고 테이블 컬럼을 **BIGINT로 수정** | 테이블이 BIGINT가 됨 |
| ③ | 그런데 **INT DataFrame**을 계속 `saveAsTable` append | **같은 오류가 다시 발생.** "INT는 BIGINT에 들어갈 수 있는데?" |
| ④ | 그냥 `insert`로 쓰면 | **오류 없음** |
| ⑤ | `spark.table(t).schema["A"].dataType`으로 **대상 타입에 cast** 후 쓰기 | 해결 |
| ⑥ | BIGINT → INT로는 되돌릴 수 없으므로 **모든 테이블의 해당 컬럼을 BIGINT로 통일** | 혼재 자체를 제거 |

```
[DELTA_FAILED_TO_MERGE_FIELDS] Failed to merge fields 'A' and 'A'
SQLSTATE: 22005
```

- **테스트 환경**: Databricks on AWS, Unity Catalog, **DBR 16.4 LTS (Apache Spark 3.5.2, Scala 2.12)**
- 메시지에는 **두 필드의 타입이 표시되지 않습니다.** "같은 이름의 필드를 병합하지 못했다"만 알려 줍니다.
- ①과 ③은 **방향이 반대인데 오류 메시지는 같습니다.** 메시지만 봐서는 어느 쪽이 좁은지 알 수 없으므로, **DataFrame 스키마와 테이블 스키마를 나란히 비교**해야 합니다.
- 값의 크기와도 무관합니다. 건수가 `0`일 때도, 약 14억일 때도 같은 오류였습니다. (INT 최댓값은 2,147,483,647 이라 14억은 INT 범위 안입니다.)

> 단계 ①에서 값이 BIGINT로 들어온 이유(예: `count()` 같은 BIGINT 결과, 값이 커지며 추론 타입이 바뀜)는 **기록이 없어 확정하지 못했습니다.** 재발 시 `printSchema()` 결과를 남겨 두세요.
{: .notice--info}

# 3. 원인: "넣을 수 있는가"와 "쓰기 경로가 타입을 맞춰 주는가"는 다른 문제

값의 범위로 보면 INT는 BIGINT에 들어갑니다. 그러나 DataFrame `saveAsTable` append는 **컬럼 타입 선언이 다르면** 병합 단계에서 실패했습니다.

```
대상 테이블   main.demo.target_tbl ( id STRING, row_cnt BIGINT )
쓸 DataFrame  ( id STRING, row_cnt INT )     ← lit(정수) 등으로 만든 경우
```

```python
df.write.mode("append").saveAsTable("main.demo.target_tbl")   # 실패
```

## 왜 쓰기 방법마다 다를까 (추정)

공식 문서에는 이 차이를 설명하는 부분이 없습니다. 다음은 **단서에 기반한 추정**입니다.

- SQL `INSERT`는 문서에 **"대상 컬럼 타입에 맞게 안전하게 cast를 시도한다"** 고 되어 있고, 이 단계에서 타입이 맞춰지는 것으로 보입니다.
- DataFrame `saveAsTable` append는 오류 이름이 **"필드 병합 실패"** 인 점으로 보아, **DataFrame 스키마와 테이블 스키마를 병합하는 단계에서 같은 이름의 필드 타입이 다르면 실패**하는 것으로 보입니다.

> 위 설명은 **오류 이름과 재현 결과에서 추정한 것**이며 내부 동작을 공식 문서가 확인해 주지는 않습니다.
{: .notice--warning}

# 4. 쓰기 방법별 결과

| 쓰기 방법 | 결과 | 근거 |
|---|---|---|
| **DataFrame `saveAsTable` + `mode("append")`** | ❌ `DELTA_FAILED_TO_MERGE_FIELDS` | **직접 테스트** |
| **그냥 `insert`** | ✅ 오류 없음 | **직접 확인** (정확한 구문 형태는 기록 없음) + 공식 문서의 `INSERT` 예시(정수 `42` → `BIGINT`) |
| `MERGE INTO` | 안전하게 cast를 시도 | **공식 문서** |
| DataFrame `insertInto` | 양방향 모두 **성공**. 컬럼을 이름이 아니라 **위치**로 맞추고, INT 범위를 넘는 값은 `CAST_OVERFLOW_IN_TABLE_INSERT`로 실패 | 로컬 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0 |
| `saveAsTable` + `mergeSchema` | 같은 오류로 **실패**. INT 테이블에 type widening을 켜 두면 BIGINT로 넓어지며 성공 | 로컬 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0 |
| **cast 후 `saveAsTable` append** | ✅ 성공 | **직접 테스트** |

> **DataFrame `saveAsTable` append의 INT→BIGINT 동작은 공식 문서에 직접 나와 있지 않습니다.** 위 표의 ❌ 행은 문서가 아니라 **재현 실험**에 근거합니다.
{: .notice--info}

## 직접 재현하고 비교하기

```python
tbl = "main.demo.type_check"
spark.sql(f"CREATE OR REPLACE TABLE {tbl} (id STRING, row_cnt BIGINT)")

df_int = spark.createDataFrame([("a", 1)], "id STRING, row_cnt INT")
df_int.createOrReplaceTempView("v_int")

def attempt(name, fn):
    try:
        fn(); print(f"[OK ] {name}")
    except Exception as e:
        print(f"[ERR] {name}: {str(e)[:120]}")

attempt("① saveAsTable append",          lambda: df_int.write.mode("append").saveAsTable(tbl))
attempt("② insertInto",                  lambda: df_int.write.insertInto(tbl))
attempt("③ SQL INSERT ... SELECT",       lambda: spark.sql(f"INSERT INTO {tbl} (id, row_cnt) SELECT id, row_cnt FROM v_int"))
attempt("④ SQL INSERT ... VALUES",       lambda: spark.sql(f"INSERT INTO {tbl} VALUES ('b', 2)"))
attempt("⑤ saveAsTable + mergeSchema",   lambda: df_int.write.mode("append").option("mergeSchema","true").saveAsTable(tbl))
attempt("⑥ cast 후 saveAsTable append",  lambda: df_int.withColumn("row_cnt", df_int.row_cnt.cast("bigint"))
                                                   .write.mode("append").saveAsTable(tbl))

spark.sql(f"DROP TABLE IF EXISTS {tbl}")     # 정리
```

- 확인된 것은 **① 실패, ⑥ 성공, 그냥 insert 성공**입니다. ②·⑤는 위 표의 외부 근거와 같은지 직접 실행해 확인하세요. (`insertInto`는 컬럼을 **이름이 아닌 위치 기준**으로 맞추는 것으로 알려져 있어 컬럼 순서를 확인해야 합니다.)

# 5. type widening / mergeSchema와 혼동하지 말 것

```
[③ 이번 문제]    테이블 BIGINT(넓음) ← DataFrame INT(좁음)    → 불일치로 실패
[① type widening] 테이블 INT(좁음)    ← 데이터 BIGINT(넓음)    → 조건이 맞으면 테이블 타입을 "넓혀 주는" 기능
```

## 공식 문서에서 확인한 것 (2026-12-04)

- 자동으로 타입을 넓히려면 **스키마 진화가 켜져 있고, 대상 테이블에 type widening이 켜져 있고, 소스 타입이 더 넓고, 그 변경이 지원**되어야 합니다.
- **type widening이 꺼져 있으면 스키마 진화는 대상 컬럼 타입에 맞게 downcast를 시도**합니다.
- **지원되는 변경은 넓히는 방향뿐**입니다(`INT → BIGINT`, `FLOAT → DOUBLE`, `DECIMAL` 정밀도 확대 등). **`BIGINT → INT`로 좁히는 변경은 목록에 없습니다.** 그래서 한 번 BIGINT로 바꾸면 되돌릴 수 없다는 판단이 맞습니다.
- 켜면 **DBR 15.4 LTS 이상**에서 사용하고, **reader/writer 프로토콜이 올라가며**, 켜진 테이블은 **DBR 15.4 LTS 이상에서만 읽을 수 있고**, Delta Sharing(OpenSharing) 공유는 **DBR 16.1 이상**끼리, 오픈소스 수신자는 **OpenSharing Spark 커넥터 3.3 이상**에서 지원합니다. (→ Type widening, Delta 프로토콜 글)

## 조합별 정리

| 테이블 | DataFrame | 방향 | 결과 |
|---|---|---|---|
| BIGINT | **INT** | 데이터가 좁음 | `saveAsTable` append **실패** (단계 ③) — type widening의 대상이 **아님** |
| **INT** | **BIGINT** | 데이터가 넓음 | 실패 (단계 ①). **type widening과 스키마 진화를 켜 두었다면** 테이블이 넓혀질 수 있었던 방향 |
| BIGINT | BIGINT | 동일 | 성공 |
| INT | INT | 동일 | 성공 |

- 따라서 단계 ③은 **`mergeSchema`나 type widening 옵션이 빠져서 생긴 문제가 아닙니다.**

# 6. INT/BIGINT는 이렇게 섞여 들어온다

아래는 PySpark에서 **알려진 동작(추정)** 이며, 반드시 `printSchema()`로 직접 확인하세요.

| 만드는 방법 | 흔히 추론되는 타입 |
|---|---|
| `lit(5)`처럼 **작은 파이썬 정수 리터럴** | **INT** |
| `spark.createDataFrame([(1,)])`처럼 파이썬 값으로 만들 때의 정수 추론 | **BIGINT** |
| `spark.range(n)`의 `id`, `count()` 결과 | **BIGINT** |
| 계산한 정수를 `lit()`에 전달 | 값 범위에 따라 INT 또는 BIGINT (큰 값은 BIGINT로 추론되는 것으로 알려짐) |

```python
from pyspark.sql.functions import lit
spark.range(1).select(lit(5).alias("lit_small"), lit(2**40).alias("lit_large")).printSchema()
spark.createDataFrame([(1,)], ["x"]).printSchema()
spark.range(1).printSchema()
```

> 같은 파이프라인에서도 **값이 작을 땐 INT, 커지면 BIGINT**로 추론이 바뀌면 어제까지 되던 쓰기가 갑자기 실패할 수 있습니다. **추론에 의존하지 말고 명시적으로 cast**하는 편이 안전합니다.
{: .notice--info}

# 7. 해결

## 7-1. 변경 전/후 코드 (컬럼 하나)

```python
# 변경 전: 타입을 지정하지 않음 → 파이썬 int 가 IntegerType 으로 들어감
df = spark.range(1).withColumn("row_cnt", lit(total_rows))
df.write.mode("append").saveAsTable("main.demo.target_tbl")          # 대상 BIGINT 면 실패
```

```python
# 변경 후: 대상 테이블의 '실제' 컬럼 타입으로 cast
target_type = spark.table("main.demo.target_tbl").schema["row_cnt"].dataType
df = spark.range(1).withColumn("row_cnt", lit(total_rows).cast(target_type))
df.write.mode("append").saveAsTable("main.demo.target_tbl")
```

- **`cast("bigint")`로 고정하지 않고 대상 테이블의 타입을 읽어 맞추는** 이유: 같은 코드가 `INT` 테이블과 `BIGINT` 테이블에 모두 쓰일 때, 고정하면 **반대쪽 테이블이 깨집니다.**

## 7-2. DataFrame 전체를 테이블 스키마에 맞추기

```python
from pyspark.sql import functions as F

def align_to_table_schema(spark, df, table):
    """DataFrame 컬럼을 대상 테이블의 컬럼 타입으로 cast (이름 기준, 테이블 컬럼 순서로 정렬)."""
    target = spark.table(table).schema
    missing = [f.name for f in target.fields if f.name not in df.columns]
    if missing:
        raise ValueError(f"DataFrame 에 없는 컬럼: {missing}")
    return df.select([F.col(f.name).cast(f.dataType).alias(f.name) for f in target.fields])

align_to_table_schema(spark, df, "main.demo.target_tbl") \
    .write.mode("append").saveAsTable("main.demo.target_tbl")
```

## 7-3. 더 좁은 타입으로 cast할 때: 값 범위 검증

대상이 **INT**인데 값이 BIGINT로 들어올 때(좁히는 방향)는 **오버플로**가 날 수 있습니다. 오버플로 시 동작은 ANSI 설정 등에 따라 다를 수 있으니 명시적으로 검증하세요.

```python
INT_MAX = 2_147_483_647

def check_fits_int(value):
    if value > INT_MAX or value < -INT_MAX - 1:
        raise ValueError(f"값 {value} 가 INT 범위를 초과합니다. 대상 컬럼을 BIGINT로 변경하세요.")
```

## 7-4. 빠른 진단 코드

```python
src = {f.name: f.dataType for f in df.schema.fields}
for f in spark.table("main.demo.target_tbl").schema.fields:
    if src.get(f.name) != f.dataType:
        print(f"[타입 불일치] {f.name}: DataFrame={src.get(f.name)}, Table={f.dataType}")
```

# 8. 상황별 선택

| 방법 | 설명 | 적합한 경우 | 주의 |
|---|---|---|---|
| **A. 대상 타입으로 cast 후 `saveAsTable`** | 7장 방식 | 가장 일반적, 즉시 적용 | 좁히는 cast는 오버플로 검증 |
| **B. SQL `INSERT`로 쓰기** | `createOrReplaceTempView` 후 `INSERT INTO ... SELECT` | DataFrame 코드를 바꾸기 어려울 때 | **컬럼 목록을 명시**(`INSERT INTO t (c1, c2) SELECT ...`) |
| C. `insertInto` | 이슈상 성공 보고 | 간단히 쓰고 싶을 때 | **위치 기준**일 수 있어 컬럼 순서 확인, 직접 테스트 필요 |
| **D. 컬럼 타입 통일 (BIGINT)** | 건수·ID처럼 커질 수 있는 컬럼은 처음부터 BIGINT | **근본 해결**(이번 사례의 최종 조치) | `CREATE TABLE IF NOT EXISTS`는 **기존 테이블에 영향 없음** |
| E. Type widening | **테이블이 INT이고** BIGINT로 넓히고 싶을 때 | 기존 INT 테이블 | DBR 15.4 LTS+, 프로토콜 상승, 읽기 호환성 제한 |
| F. `overwriteSchema` | 테이블을 다시 쓰며 타입 변경 | 작은 테이블 | 전체 재작성 |
| ✗ `mergeSchema` | — | **단계 ③ 방향에는 효과 없음** | 5장 |

## 8-1. SQL INSERT 경유 예시

```python
df.createOrReplaceTempView("v_src")
spark.sql("""
    INSERT INTO main.demo.target_tbl (id, row_cnt)
    SELECT id, row_cnt FROM v_src
""")
```

## 8-2. 기존 INT 테이블을 BIGINT로 넓히기 (type widening)

```sql
ALTER TABLE main.demo.target_tbl SET TBLPROPERTIES ('delta.enableTypeWidening' = 'true');
ALTER TABLE main.demo.target_tbl ALTER COLUMN row_cnt TYPE BIGINT;
```

- 데이터 파일을 다시 쓰지 않고 스키마만 바꾸지만, 5장의 **호환성 제약(DBR 15.4 LTS+, 프로토콜 상승)** 을 먼저 확인하세요.

# 9. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | INT DataFrame을 BIGINT 테이블에 `saveAsTable` append하면 `DELTA_FAILED_TO_MERGE_FIELDS`로 실패한다 | **직접 테스트** | 운영 적재 Job에서 실제 발생 → 임시 테이블(`BIGINT` 컬럼)에 INT DataFrame을 append해 같은 오류를 재현 |
| 2 | 값의 크기와 무관하다 | **직접 확인(실제 로그)** | 같은 Job에서 SUCCESS 이력(건수 약 14억)과 `except`의 FAIL 이력(건수 `0`) 모두 같은 오류 |
| 3 | 오버플로가 원인이 아니다 | **직접 확인(실측)** | 적재 건수가 INT 최댓값(2,147,483,647) 이내 |
| 4 | 건수 컬럼을 대상 테이블 타입으로 cast하면 해결된다 | **직접 테스트** | cast 적용 후 같은 오류가 발생하지 않음 |
| 5 | 건수 컬럼에 cast가 없었고 파이썬 int가 `IntegerType`이 되었다 | **직접 코드 확인** | 해당 컬럼만 `lit(값)`에 cast가 없었고 다른 컬럼에는 cast가 있었음 |
| 6 | INT 테이블에 BIGINT가 들어올 때(①)와 BIGINT 테이블에 INT가 들어올 때(③) 오류 메시지가 같다 | **직접 확인** | `[DELTA_FAILED_TO_MERGE_FIELDS] Failed to merge fields 'A' and 'A' SQLSTATE: 22005`, DBR 16.4 LTS / Spark 3.5.2 / Scala 2.12 |
| 7 | 그냥 `insert`로 쓰면 오류가 없다 | **직접 확인** | 직접 확인. `INSERT` 구문의 정확한 형태(`INSERT ... VALUES/SELECT` 또는 `insertInto`)는 기록 없음 |
| 8 | SQL `INSERT`는 정수를 BIGINT 컬럼에 안전하게 cast한다 | **공식 문서** | Schema enforcement 문서의 `INSERT` 예시(`42` → `BIGINT`) |
| 9 | BIGINT → INT로 좁히는 변경은 type widening으로 불가하고 INT → BIGINT는 가능하다 | **공식 문서** | Type widening 문서 "Supported type changes" 표 (확인일 2026-12-04). 직접 테스트 아님 |
| 10 | type widening이 꺼져 있으면 스키마 진화는 대상 타입으로 downcast를 시도한다 | **공식 문서** | 같은 문서의 note. 직접 테스트 아님 |
| 11 | 모든 테이블 컬럼을 BIGINT로 통일해 혼재를 제거했다 | **직접 확인(적용한 조치)** | 적용 범위·일자는 기록 없음 |
| 12 | `insertInto`는 성공하고 `mergeSchema`는 type widening 없이는 실패한다 | **직접 테스트** | 로컬 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0. Databricks에서는 시험하지 않음 |
| 13 | `lit()`은 2,147,483,647까지 INT, 2,147,483,648부터 BIGINT로 추론된다 | **직접 테스트** | 로컬 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0 |
| 14 | 오류 이름이 "필드 병합 실패"이므로 스키마 병합 단계에서 실패하는 것 같다 | **추정** | 내부 동작은 문서에 없음 |
| 15 | ①에서 값이 BIGINT로 들어온 이유 | **추정(기록 없음)** | `count()` 결과 또는 추론 타입 변화 가능성. 확정 불가 |

- 결론 중 **직접 테스트·확인으로 뒷받침되는 것은 1~7, 11번**이고, 8~10번은 공식 문서, 12~15번은 외부 보고 또는 추정입니다.
- 이 사례는 포트폴리오 자료로도 정리했습니다. (`portfolio/` 폴더)

# 10. 체크리스트

- [ ] `DELTA_FAILED_TO_MERGE_FIELDS`를 보면 **컬럼 타입**(INT/BIGINT, DECIMAL 정밀도, TIMESTAMP/TIMESTAMP_NTZ)부터 비교하는가? (오류 메시지에 타입이 안 나옴)
- [ ] 쓰기 전에 **DataFrame 스키마와 테이블 스키마를 나란히 출력**해 비교하는가?
- [ ] 숫자를 **추론에 맡기지 않고 명시적으로 cast**하는가?
- [ ] 같은 코드가 **여러 테이블**(INT/BIGINT 혼재)에 쓰인다면 **대상 타입을 읽어서 맞추는가**?
- [ ] 좁히는 cast에는 **값 범위 검증**이 있는가?
- [ ] 건수·ID 같은 컬럼을 신규 DDL에서 **처음부터 BIGINT**로 정했는가? (좁히는 변경은 불가)

# 11. 한 줄 정리

- INT 테이블에 BIGINT가 들어와도, BIGINT 테이블에 INT가 들어와도 **`saveAsTable` append는 같은 `DELTA_FAILED_TO_MERGE_FIELDS`로 실패**한다. 값이 아니라 **타입 선언**을 비교한다.
- 같은 데이터를 그냥 `insert`로 쓰면 오류가 없었다. 공식 문서는 INSERT/MERGE가 safe cast를 시도한다고 설명하지만, DataFrame append의 이 동작은 문서에 직접 없다.
- **type widening / `mergeSchema`는 BIGINT 테이블에 INT가 들어오는 방향의 해결책이 아니다.** 또한 BIGINT → INT로 좁힐 수 없으니 **처음부터 BIGINT**가 안전하다.
- 해결은 **대상 테이블의 실제 타입으로 cast**(고정 `bigint` 금지)하고, 근본적으로 **컬럼 타입을 통일**하는 것이다.

# 관련 용어 글
스키마 강제(Schema enforcement) · 스키마 진화(Schema evolution, mergeSchema) · Type widening · Delta 프로토콜과 Table feature

## 🔗 참고
- [Schema enforcement](https://docs.databricks.com/aws/en/tables/schema-enforcement)
- [Update table schemas with schema evolution](https://docs.databricks.com/aws/en/delta/update-schema)
- [Type widening](https://docs.databricks.com/aws/en/tables/features/type-widening)
- (공식 아님) [Delta Lake 이슈 #2988](https://www.github.com/delta-io/delta/issues/2988)
- (공식 아님) [Databricks 커뮤니티: mergeSchema와 INT/BIGINT](https://community.databricks.com/t5/data-engineering/can-t-mergeschema-handle-int-and-bigint/m-p/135518)
