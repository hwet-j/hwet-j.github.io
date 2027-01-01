---
title:  "[DE/용어] Type widening (컬럼 타입 넓히기)"
excerpt: "데이터 파일을 다시 쓰지 않고 컬럼 타입을 INT→BIGINT처럼 넓히는 기능"

categories:
  - Databricks
tags:
  - [Glossary, Delta Lake, Schema, Type Widening]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-type-widening/

date: 2026-11-20
last_modified_at: 2027-01-01
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-20)    
[Type widening](https://docs.databricks.com/aws/en/tables/features/type-widening)    
[Delta Lake feature compatibility and protocols](https://docs.databricks.com/aws/en/delta/feature-compatibility)
{: .notice--warning}

# 0. 이 글을 읽기 전에

"기존 테이블의 컬럼 타입을 INT에서 BIGINT로 바꾸고 싶은데 데이터를 전부 다시 써야 하나?"에 대한 답입니다. **[스키마 강제](/dataengineering/term-schema-enforcement/)**, **[스키마 진화](/dataengineering/term-schema-evolution/)** 글을 보시면 좋습니다.

# 1. 한 줄 정의

**Type widening**은 Delta 테이블에서 컬럼 타입을 **더 넓은 타입으로 바꾸는 것을, 데이터 파일을 다시 쓰지 않고** 할 수 있게 해 주는 기능입니다. **Databricks Runtime 15.4 LTS 이상**의 Delta 테이블에서 사용할 수 있습니다.

# 2. 왜 필요한가

- 처음에 `row_cnt INT`로 만들었는데 데이터가 커져서 `BIGINT`가 필요해졌습니다.
- 기존 방식은 **테이블을 통째로 다시 쓰기**(`overwriteSchema`)였습니다. 큰 테이블에서는 비용이 큽니다.
- Type widening은 **메타데이터만 바꿔서** 같은 일을 합니다. (데이터 파일은 그대로)

# 3. 어떤 변경이 가능한가 (공식 문서)

| 원래 타입 | 넓힐 수 있는 타입 |
|---|---|
| BYTE | SHORT, INT, BIGINT, DECIMAL, DOUBLE |
| SHORT | INT, BIGINT, DECIMAL, DOUBLE |
| **INT** | **BIGINT**, DECIMAL, DOUBLE |
| BIGINT | DECIMAL |
| FLOAT | DOUBLE |
| DECIMAL | 정밀도·스케일이 더 큰 DECIMAL |
| DATE | TIMESTAMP_NTZ |
| VOID | 모든 타입 |

- 정수 타입을 DECIMAL로 넓힐 때 최소 크기는 BYTE·SHORT·INT가 `decimal(10,0)`, BIGINT가 `decimal(20,0)`입니다.
- 최상위 컬럼뿐 아니라 **struct, map, array 안의 필드**도 지원합니다.
- DECIMAL: 전체 정밀도는 **시작 정밀도 이상**이어야 하고, 스케일을 늘리면 정밀도도 그만큼 늘려야 합니다. 예: `decimal(10,1)`에 소수 두 자리를 더하려면 최소 `decimal(12,3)`.
- VOID → 임의 타입은 type widening을 켜지 않아도 되고, DBR 18.2 이상에서 사용 가능합니다.

# 4. 사용 방법

## 4-1. 켜기

```sql
-- 기존 테이블
ALTER TABLE main.l0.job_hist SET TBLPROPERTIES ('delta.enableTypeWidening' = 'true');

-- 생성 시
CREATE TABLE t (c1 INT) TBLPROPERTIES ('delta.enableTypeWidening' = 'true');
```

## 4-2. 수동으로 타입 변경

```sql
ALTER TABLE main.l0.job_hist ALTER COLUMN row_cnt TYPE BIGINT;
```

- 데이터 파일을 **다시 쓰지 않고** 스키마만 업데이트합니다.

## 4-3. 쓰기 중 자동으로 넓히기 (스키마 진화와 함께)

```python
# 대상 테이블: id INT (type widening 켜짐), 소스: id BIGINT
spark.table("source_table").write.mode("append").option("mergeSchema", "true").saveAsTable("target_table")
```

```sql
INSERT WITH SCHEMA EVOLUTION INTO target_table SELECT * FROM source_table;
```

자동으로 넓히려면 **모두** 만족해야 합니다.

1. 쓰기가 **스키마 진화가 켜진 상태**로 실행
2. **대상 테이블에 type widening이 켜져** 있음
3. **소스 컬럼 타입이 대상보다 넓음**
4. type widening이 그 변경을 지원

조건에 맞지 않으면 **일반 스키마 강제 규칙**을 따릅니다. 또한 **type widening이 꺼져 있으면 스키마 진화는 대상 타입에 맞게 downcast를 시도**하므로, 타입을 자동으로 넓히고 싶지 않으면 스키마 진화를 켠 워크로드 전에 type widening을 끄라고 안내합니다.

# 5. 방향 정리 (가장 많이 헷갈리는 부분)

```
[type widening 이 해 주는 일]   테이블 INT(좁음)  ← 데이터 BIGINT(넓음)   → 테이블 타입을 BIGINT 로 넓힘
[해 주지 않는 일]              테이블 BIGINT(넓음) ← 데이터 INT(좁음)     → 이미 테이블이 넓으므로 대상 아님
```

- Type widening은 **테이블 컬럼의 타입을 넓히는** 기능입니다. 이미 BIGINT인 테이블에 INT DataFrame을 쓸 때 생기는 불일치를 풀어 주는 기능이 **아닙니다.** (→ INT DataFrame을 BIGINT 테이블에 쓸 때 사례 글)

# 6. 중요한 제약: 프로토콜과 호환성

> 공식 문서: type widening을 켜면 **reader/writer 프로토콜이 업그레이드**됩니다. 외부 Delta Lake 클라이언트와의 **호환성에 영향**이 있을 수 있고, type widening이 켜진 테이블은 **Databricks Runtime 15.4 LTS 이상에서만 읽을 수 있습니다.**
{: .notice--warning}

- 테이블을 읽는 **BI 도구, 오래된 클러스터, 외부 시스템**이 있다면 켜기 전에 확인해야 합니다. (→ Delta 프로토콜 글)
- **DBR 15.4 LTS에서 켠 테이블**은 `typeWidening-preview` 기능을 쓰므로, 제거할 때 `DROP FEATURE`의 대상이 다릅니다.

# 7. 끄기와 제거

```sql
-- 앞으로의 타입 변경 방지 (기능이 제거되거나 이전 변경이 취소되지는 않음)
ALTER TABLE main.l0.job_hist SET TBLPROPERTIES ('delta.enableTypeWidening' = 'false');

-- 기능 자체를 프로토콜에서 제거
ALTER TABLE main.l0.job_hist DROP FEATURE 'typeWidening' [TRUNCATE HISTORY];
```

- **끄는 것(false)** 은 "이후 변경을 막는 것"일 뿐 **프로토콜을 내리지 않습니다.** 완전히 제거하려면 `DROP FEATURE`가 필요합니다.
- `DROP FEATURE` 시 Databricks는 **현재 테이블 스키마에 맞지 않는 모든 데이터 파일을 다시 씁니다.**

# 8. 스트리밍·Auto Loader

- Structured Streaming에서의 type widening은 **DBR 16.4 LTS 이상**에서 지원됩니다. 소스 Delta 테이블에서 스트리밍할 때 **대상 테이블에 스키마 진화(`mergeSchema`)와 type widening**이 모두 켜져 있어야 합니다.
- **Auto Loader**의 type widening 지원은 **Public Preview**입니다.

# 9. 선택 가이드: 컬럼 타입을 바꾸고 싶다면

| 상황 | 방법 |
|---|---|
| 큰 테이블, INT→BIGINT처럼 **넓히기**, DBR 15.4 LTS+ 환경 | **Type widening** (`ALTER COLUMN TYPE`) |
| **프로토콜 상승 불가**(외부 시스템 호환 문제) | 테이블 재생성 또는 `overwriteSchema` (전체 재작성) |
| 좁히거나 임의 변환 | `overwriteSchema` 로 재작성 |
| **들어오는 데이터에 맞춰 자동으로** 넓히고 싶음 | 스키마 진화 + type widening (조건 4가지) |
| 단지 **쓰기 오류를 피하고** 싶음 (테이블은 그대로) | DataFrame을 **대상 타입으로 cast** |

# 10. 자주 하는 오해

| 오해 | 실제 |
|---|---|
| "type widening을 켜면 INT/BIGINT 불일치 쓰기 오류가 사라진다" | 방향이 다름. **테이블이 더 넓은 경우는 해당 없음** |
| "켜는 건 부작용이 없다" | **프로토콜이 올라가** DBR 15.4 LTS 미만에서 읽지 못함 |
| "false로 끄면 원래대로 돌아간다" | 이전 변경·프로토콜은 그대로. 제거는 `DROP FEATURE` |
| "모든 숫자 타입 변환이 가능" | 지원 표에 있는 방향만 가능. 예: BIGINT→DOUBLE은 지원 대상이 아님 |

# 11. 한 줄 정리

- Type widening = **데이터 파일을 다시 쓰지 않고 컬럼 타입을 더 넓은 타입으로 바꾸는** 기능 (DBR 15.4 LTS+).
- `delta.enableTypeWidening`을 켜고 `ALTER COLUMN ... TYPE`으로 변경하거나, **스키마 진화와 함께** 들어오는 넓은 데이터에 맞춰 자동 확장한다.
- **테이블이 좁고 데이터가 넓은** 방향에만 해당한다.
- 켜면 **프로토콜이 올라가** 호환성에 영향. 제거는 `DROP FEATURE`.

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
| 지원하는 타입 변경 표, 프로토콜과 호환성 | 공식 문서 | Type widening, Delta Lake feature compatibility and protocols (직접 테스트 아님) |
| 끄기와 제거 | 공식 문서 | Type widening, Delta Lake feature compatibility and protocols (직접 테스트 아님) |
| INT→DECIMAL(10,0)·DOUBLE, BIGINT→DECIMAL(20,0) 성공, BIGINT→DOUBLE 실패 | 직접 테스트 | 오픈소스 Spark 4.0.1, Delta 4.0.0 (로컬). Databricks에서는 시험하지 않음 |
| 스키마가 다른 데이터의 append 결과, 타입 변경 시 다시 쓴 파일 수, type widening 설정별 결과 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 관련 용어
[스키마 강제(Schema enforcement)](/dataengineering/term-schema-enforcement/), [스키마 진화(Schema evolution)](/dataengineering/term-schema-evolution/), [Delta 프로토콜과 Table feature](/dataengineering/term-delta-protocol/)

## 🔗 참고
- [Type widening](https://docs.databricks.com/aws/en/tables/features/type-widening)
- [Delta Lake feature compatibility and protocols](https://docs.databricks.com/aws/en/delta/feature-compatibility)
