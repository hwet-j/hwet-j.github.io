---
title:  "[DE/Databricks] Auto Loader _rescued_data 운영 가이드: 발생 원인, 스키마 진화 모드, 후속 처리 3가지"
excerpt: "_rescued_data가 무엇이고 왜 생기는지, 로그 유형별로 어떤 schemaEvolutionMode를 쓸지, 발생했을 때 UPDATE·파일 재업로드·silver 가공 중 무엇을 고를지를 공식 문서와 대조해 정리"

categories:
  - Databricks
tags:
  - [Auto Loader, Rescued Data, Schema Evolution, Bronze, Silver]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-autoloader-rescued-data-operations/

date: 2026-07-09
last_modified_at: 2026-12-28
---

업무에서 정한 운영 방안을 일반화해서 정리했습니다.    
공식 문서(AWS 기준)를 참고하여 정리하였습니다. (확인일: 2026-11-20)    
이 글은 **운영 설계 문서**이며, 직접 테스트한 결과는 포함하지 않습니다. 근거는 10장에 구분했습니다.    
[Schema inference and evolution](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) ·
[JSON 파일 읽기(rescued data column)](https://docs.databricks.com/aws/en/query/formats/json) ·
[Auto Loader options](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/options) ·
[Auto Loader FAQ](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/faq) ·
[File metadata column](https://docs.databricks.com/aws/en/ingestion/file-metadata-column) ·
[Delta column mapping](https://docs.databricks.com/aws/en/delta/delta-column-mapping) ·
[Medallion architecture](https://docs.databricks.com/aws/en/lakehouse/medallion)
{: .notice--warning}

# 1. 상황

클라우드 스토리지로 들어오는 **로그 파일(JSON)** 을 Auto Loader로 **bronze 테이블**에 적재하고, 그 뒤 **silver 단계**에서 정제합니다. 로그는 성격이 다른 두 종류입니다.

| 구분 | 특징 | 운영 관점 |
|---|---|---|
| **API 기반 이벤트 로그** | API 업데이트가 아니면 **스키마가 바뀌지 않고**, 바뀌어도 **사전에 확인 가능**. 다만 파일 생성 중 **깨진 문자열이나 예외 상황**이 가끔 생길 수 있음 | 데이터를 **정확하게** 유지하고 이상 시 **수동 대응** |
| **가공된 원천 로그** | **스키마 변경을 사전에 알기 어려운** 경우가 많음. 대부분 1차 가공을 거친 데이터라 파일이 깨질 가능성은 작음 | 새 필드를 **유연하게 받아들임** |

핵심 고민은 **적재 Job이 실패해서 지연되는 것**(가용성)과 **이상 데이터가 조용히 섞이는 것**(정확성) 사이의 균형입니다. 한 번 지연되면 **다운스트림까지 영향**이 번지기 때문에, 적재는 계속 돌리고 이상 데이터는 따로 모아 두는 방식이 필요했습니다.

# 2. 한눈에 보는 요약

| 항목 | 내용 |
|---|---|
| `_rescued_data`란 | Auto Loader가 **스키마에 맞지 않아 파싱하지 못한 데이터**를 **JSON 문자열**로 보존하는 컬럼 (**원본 컬럼 + 원본 파일 경로**가 들어 있음) |
| 생기는 이유(공식) | ① 스키마에 **없는 컬럼** ② **타입 불일치** ③ **대소문자 불일치** (+ 빈 struct 레코드) |
| 로그 유형별 모드 | 변경을 사전에 아는 로그 → **`rescue`** / 변경을 알기 어려운 로그 → **`addNewColumns`** |
| 후속 처리 | ① 행 단위 **UPDATE** ② **원천 파일 수정 후 재업로드** ③ **silver에서 가공** |
| 우선순위 제안 | 반복되면 **③ silver 가공**, 일회성 행 오류는 **①**, 파일 단위 문제는 **②** |
| 주의 | **`addSchema`는 유효한 모드 값이 아님**(`addNewColumns`), **깨진 행은 `_rescued_data`가 아니라 별도 처리**, 5·6장 참고 |

# 3. `_rescued_data` 정의와 발생 원인

## 3-1. 정의 (공식 문서)

- Auto Loader가 **스키마를 추론할 때** 스키마에 **`_rescued_data`** 컬럼을 **자동으로 추가**합니다. 이름은 `rescuedDataColumn` 옵션으로 바꾸거나, 스키마를 직접 줄 때 포함시킬 수 있습니다.
- **스키마에 맞지 않는 컬럼을 버리지 않고 보존**하는 장치입니다. "데이터를 유실하지 않는다"는 것이 목적입니다.
- 내용은 **JSON 문자열(blob)** 이며 **구제된 컬럼들과 해당 레코드의 원본 파일 경로**를 담습니다.

```json
{"new_field": "abc", "amount": "12x", "_file_path": "s3://example-bucket/landing/events/2026/07/09/part-0001.json"}
```

- 원본 파일 경로를 뺄 수도 있습니다: `spark.databricks.sql.rescuedDataColumn.filePath.enabled = false`. (JSON 읽기 문서)

## 3-2. 발생 원인 (공식 문서의 목록)

| # | 원인 | 예 |
|---|---|---|
| 1 | 컬럼이 **스키마에 없음** | 신규 필드가 유입되었는데 스키마가 진화하지 않는 경우 |
| 2 | **타입 불일치** | 정수 컬럼에 `"12x"` 같은 문자열이 온 경우 |
| 3 | **대소문자 불일치** | 스키마는 `userId`인데 파일에는 `userid`가 있는 경우. `readerCaseSensitive=false`로 바꾸면 대소문자 구분 없이 읽음 |
| 4 | **빈 struct 레코드** | Avro/JSON에서 필드가 0개인 객체(`{}`). Parquet은 빈 struct를 금지해서 `_rescued_data`로 보냄 |

## 3-3. 원인별로 정확히 알아둘 점

| 항목 | 공식 문서 기준 내용 |
|---|---|
| 신규 스키마 유입 | `rescue` 모드에서는 **스키마를 진화시키지 않고** 새 컬럼을 `_rescued_data`에 기록 `addNewColumns`에서는 신규 컬럼이 **스키마에 추가**되므로 보통 `_rescued_data`로 가지 않음 |
| 원본 파일의 특정 행이 깨진 경우 | **깨진 레코드(불완전/잘못된 JSON·CSV)는 `_rescued_data`의 대상이 아님.** 파서 모드(`PERMISSIVE`/`DROPMALFORMED`/`FAILFAST`)에 따라 처리되고, `rescuedDataColumn`을 쓰면 **타입 불일치는 레코드를 버리거나 오류를 내지 않지만, 깨진 레코드만 오류·드롭**. `badRecordsPath`에는 **불완전·잘못된 JSON/CSV만** 저장 → ⚠️ **구분 필요** |
| Delta 테이블이 허용하지 않는 필드명 | 문서의 `_rescued_data` 원인 목록에 **없음**. Delta는 **column mapping을 켜면 공백과 `,;{}()\n\t=`** 같은 문자를 컬럼명에 허용 이 경우의 정확한 동작은 **직접 테스트 필요** (7장) |

> 깨진 행이 생기면 **`_rescued_data`를 모니터링하는 것만으로는 놓칠 수 있습니다.** 파서 모드와 `badRecordsPath` 같은 **별도 경로**도 함께 설계하세요.
{: .notice--warning}

# 4. 스키마 진화 모드 선택

## 4-1. 모드별 동작 (공식 문서)

| 모드 | 새 컬럼을 만났을 때 |
|---|---|
| **`addNewColumns`** (스키마를 주지 않으면 기본값) | 새 컬럼을 스키마에 추가한 뒤 **스트림이 `UnknownFieldException`으로 실패**. **재시작하면 갱신된 스키마로 이어서 처리**. **기존 컬럼의 타입은 진화하지 않음**. Lakeflow Jobs로 **자동 재시작**을 구성하라고 권장 |
| `addNewColumnsWithTypeWidening` | `addNewColumns`와 같고, **지원되는 타입 확장(int→long)** 도 처리. 지원하지 않는 변경은 `_rescued_data`로 |
| **`rescue`** | **스키마를 절대 진화시키지 않고**, 스키마 변경으로 **스트림이 실패하지 않음**. 새 컬럼은 **모두 `_rescued_data`에 기록** |
| `failOnNewColumns` | 스트림이 **실패하고**, 제공한 스키마를 갱신하거나 문제의 파일을 제거하기 전에는 **재시작되지 않음**. 스키마는 자동 갱신 안 됨 |
| `none` | 스키마를 진화시키지 않고 **새 컬럼은 무시**. `rescuedDataColumn`을 설정하지 않으면 **데이터를 구제하지도 않음**. 스트림은 실패하지 않음 |

> **`addSchema`라는 모드 값은 없습니다.** "새 컬럼을 스키마에 추가하는 유연한 모드"를 뜻한다면 **`addNewColumns`** 입니다. 잘못된 값을 쓰면 옵션 오류가 나거나 의도와 다르게 동작할 수 있으니 확인하세요.
{: .notice--info}

## 4-2. 로그 유형별 운영 방안

| 로그 유형 | 선택 | 이유 | 감수할 점 |
|---|---|---|---|
| **API 기반 이벤트 로그** (변경을 사전에 확인 가능, 가끔 깨짐) | **`rescue`** | 적재가 **실패하지 않아** 이후 행의 지연과 다운스트림 영향을 막음. 이상 데이터는 **`_rescued_data`로 격리** | `_rescued_data` 발생 시 **수동 후속 대응** 필요 |
| **가공된 원천 로그** (변경을 사전에 알기 어려움, 깨질 가능성 작음) | **`addNewColumns`** + Jobs **자동 재시작** | 새 필드를 **자동으로 스키마에 편입**해서 유연하게 확보 | 스키마가 바뀔 때 **스트림이 1회 실패**(재시작으로 해결), **기존 컬럼 타입은 진화하지 않음** |

- "에러가 나면 **지속적으로** 잡이 실패해 지연된다"는 우려는 **모드에 따라 다릅니다.** `addNewColumns`의 실패는 **스키마 변경 시 1회**이고 **재시작하면 이어서 진행**합니다. 계속 실패하는 경우는 **깨진 레코드(FAILFAST 등)** 처럼 **스키마 진화와 무관한 원인**일 수 있습니다. (자동 재시작이 구성되어 있지 않으면 사람이 재시작하기 전까지 지연되므로, **Jobs 재시도 구성**이 중요)
- `rescue`는 **스키마가 영원히 고정**됩니다. 새 필드를 **정식 컬럼으로 도입**하려면 별도 절차가 필요합니다. (6장)

## 4-3. 설정 예

```python
# API 기반 이벤트 로그: rescue 모드
df = (spark.readStream.format("cloudFiles")
      .option("cloudFiles.format", "json")
      .option("cloudFiles.schemaLocation", "/Volumes/main/landing/_schemas/events")
      .option("cloudFiles.schemaEvolutionMode", "rescue")
      .option("cloudFiles.inferColumnTypes", "true")
      .load("s3://example-bucket/landing/events/"))

# 가공된 원천 로그: addNewColumns (기본값). Jobs 에서 자동 재시작 구성
df = (spark.readStream.format("cloudFiles")
      .option("cloudFiles.format", "json")
      .option("cloudFiles.schemaLocation", "/Volumes/main/landing/_schemas/metrics")
      .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
      .load("s3://example-bucket/landing/metrics/"))
```

Auto Loader는 JSON의 모든 컬럼을 기본으로 **STRING으로 추론**합니다. 타입 불일치까지 `_rescued_data`로 걸러내려면 `cloudFiles.inferColumnTypes`를 켜거나 `cloudFiles.schemaHints`로 타입을 정해야 합니다.

# 5. 발생 여부 모니터링

`_rescued_data`가 **NULL이 아닌 행**이 곧 확인 대상입니다.

```sql
-- 일자별 rescued 비율
SELECT date(ingest_ts)                                         AS dt,
       COUNT(*)                                                AS total_rows,
       COUNT_IF(_rescued_data IS NOT NULL)                     AS rescued_rows,
       ROUND(100.0 * COUNT_IF(_rescued_data IS NOT NULL) / COUNT(*), 3) AS rescued_pct
FROM main.bronze.events_raw
GROUP BY 1 ORDER BY 1 DESC;

-- 어떤 파일에서 발생했는지 (rescued JSON 안의 _file_path)
SELECT get_json_object(_rescued_data, '$._file_path') AS source_file, COUNT(*) AS rows
FROM main.bronze.events_raw
WHERE _rescued_data IS NOT NULL
GROUP BY 1 ORDER BY rows DESC;
```

- 일 단위 작업 마지막에 **건수가 0보다 크면 알림**을 보내면 "수동 후속 대응이 유리"하다는 운영 방침을 지킬 수 있습니다.
- 처리가 끝난 행은 `_rescued_data`를 **NULL로 되돌리거나 해결 여부 컬럼**을 두어 **미해결 건만** 남게 합니다. (감사 이력을 위해 해결 로그를 따로 기록)
- 위 예시의 `ingest_ts`는 **직접 만든 적재 시각 컬럼**이라는 가정입니다.

> **원본 파일 경로**는 `_rescued_data` JSON의 `_file_path` 키로 얻을 수 있지만, **정상 행에는 없습니다.** 모든 행에서 원본 파일로 데이터를 추적하려면 적재할 때 **`_metadata.file_path`를 별도 컬럼에 저장**해 두세요. (`_metadata`는 숨겨진 컬럼이라 **명시적으로 선택**해야 하고, 필요한 필드만 선택하라고 권장됨)
{: .notice--info}

```python
from pyspark.sql import functions as F
df = df.select("*", F.col("_metadata.file_path").alias("source_file"))   # 파일 단위 후속 처리를 위한 컬럼
```

# 6. 후속 처리 방안 3가지

## 6-1. 방안 1 — UPDATE로 바로 수정 (특정 행)

| 항목 | 내용 |
|---|---|
| **확인** | **특정 행**에서만 `_rescued_data`가 발생 |
| **조치** | **행마다 고유하게 부여된 값**(예: 행 해시 `row_hash`)을 기준으로 `UPDATE` |
| 적합 | 소수의 행, 일회성 오류 |

```sql
UPDATE main.bronze.events_raw
SET amount        = CAST(get_json_object(_rescued_data, '$.amount') AS DECIMAL(18,2)),
    _rescued_data = NULL
WHERE row_hash = 'a1b2c3d4';
```

주의할 점
- 행 단위로 수동 보정하는 방식이라 **건수가 많아지면 비현실적**입니다. 많으면 `MERGE`로 보정 테이블과 합치는 방법이 있습니다.
- **bronze는 "원본 그대로"** 를 보존하는 계층입니다(medallion 문서: bronze = raw data ingestion). 값을 고치면 **원천과 달라져서** 파일을 재적재할 때 다시 덮어쓰이거나 이력 추적이 어려워질 수 있습니다. 수정 내용과 사유를 **로그로 남기세요.**
- **`UPDATE`/`DELETE`로 bronze가 바뀌면, bronze를 스트림으로 읽는 다운스트림이 실패합니다.** Delta 스트리밍 소스는 기본적으로 업데이트·삭제 커밋을 처리하지 않습니다. `skipChangeCommits`로 건너뛰거나 변경 데이터 피드를 씁니다. (공식 문서)
- 동시에 적재 Job이 같은 파일 집합을 쓰고 있으면 **쓰기 충돌**이 날 수 있습니다. (→ Row-level concurrency 글)

## 6-2. 방안 2 — 원천 파일을 고쳐서 재업로드 (특정 파일)

| 항목 | 내용 |
|---|---|
| **확인** | **특정 파일 단위**로 `_rescued_data`가 발생 |
| 적합 | 파일 전체에 같은 문제가 있고, 원천 파일을 직접 고칠 수 있을 때 |

### 케이스 A. `rescue` 모드이고, **정상적인 신규 필드**인 경우

```
① 신규 필드를 정식 컬럼으로 추가:  ALTER TABLE main.bronze.events_raw ADD COLUMNS (new_field STRING);
② (중요) Auto Loader의 읽기 스키마에도 반영 — 아래 설명 참고
③ 파일 기준으로 기존 행 삭제:    DELETE FROM main.bronze.events_raw WHERE source_file = 's3://.../part-0001.json';
④ 원본 파일을 내려받아 이름을 바꾼 뒤 같은 경로에 업로드
```

- **②에 주의**: `rescue` 모드는 **스키마를 절대 진화시키지 않으므로**, 테이블에 `ADD COLUMNS`를 해도 **Auto Loader가 읽는 스키마(`schemaLocation`에 저장된 추론 결과)** 에는 반영되지 않는 것으로 보입니다. 공식 문서는 **`cloudFiles.schemaHints`로 스트림 시작 시점에 없던 컬럼을 추론 스키마에 추가**할 수 있다고 안내합니다.

```python
.option("cloudFiles.schemaHints", "new_field STRING")   # 스트림 시작 시 적용되므로 재시작이 필요할 것으로 보임(확인 필요)
```

  → "`ADD COLUMNS`만으로 재업로드한 파일의 새 컬럼이 채워진다"는 것은 **문서로 확인하지 못했고**, 위 해석은 **추정**입니다. 반드시 **소량 파일로 직접 테스트**하세요.
- **④에서 이름을 바꾸는 이유**: Auto Loader는 기본적으로 **파일 경로를 기준으로 한 번만** 수집합니다(FAQ). **같은 이름으로 덮어쓴 파일은 다시 처리되지 않습니다.** (`cloudFiles.allowOverwrites=true`는 **불변 파일만 수집**하라는 권고와 맞지 않아 권장되지 않음)
- **③의 파일 경로**는 적재 시 저장한 컬럼(`source_file`)과 **형식이 정확히 일치**해야 합니다. 경로 접두사(`s3://` 등) 표기가 다를 수 있으니 확인하세요.

### 케이스 B. `addNewColumns` 모드이고, **허용되지 않은 필드명이거나 데이터가 깨진** 경우

```
① 해당 파일을 내려받아 내용을 수정
② 파일 기준으로 기존 행 삭제:  DELETE FROM ... WHERE source_file = '...'
③ 수정한 파일을 이름을 바꿔 같은 경로에 업로드
```

- **필드명 문제는 파일을 고치지 않고도 해결할 수 있습니다.** Delta 테이블에 **column mapping을 켜면 컬럼명에 공백과 `,;{}()\n\t=`를 허용**합니다. 단, column mapping은 **프로토콜을 올리는 기능**(reader 2 / writer 5)이므로 외부 클라이언트와의 호환성을 확인해야 합니다. (→ Delta 프로토콜 글)
- **깨진(불완전한) 레코드**는 `_rescued_data` 대상이 아니므로 파서 모드와 `badRecordsPath` 설정을 먼저 점검하세요. (3-3)

### 재업로드 시 공통 확인

- 재적재가 끝난 뒤 `cloud_files_state`로 **새 파일이 `INGESTED`+`commit_time` 기록**됐는지 확인합니다. (→ cloud_files_state 글)
- `cleanSource`/`maxFileAge`를 쓴다면 **이전 파일의 보존·만료**와 충돌하지 않는지 확인합니다. (→ cleanSource, maxFileAge 글)
- 삭제 + 재적재 구조는 **중복을 만들지 않도록 멱등하게** 설계해야 합니다. (→ 멱등성 글)

## 6-3. 방안 3 — silver 단계에서 가공 (반복 발생)

| 항목 | 내용 |
|---|---|
| **확인** | **지속적으로** 발생하며 **silver에서 가공해 제공할 수 있는** 경우 |
| 조치 | silver로 만드는 **공통 explode(펼치기) 모듈**에 **예외 처리 로직**을 추가 |
| 장점 | **bronze는 원본 그대로** 두고 정제 규칙을 **한 곳에서 관리**. 재처리·검증이 쉬움 |

예외 처리를 두 종류로 나눕니다.

| 함수 | 역할 | 언제 |
|---|---|---|
| `fix_rescued_json(df)` | **`_rescued_data`의 JSON 문자열 자체**를 보정 (키 이름 정규화, 잘못된 값 치환 등) | 원본 데이터의 `_rescued_data` JSON에 예외 처리가 필요할 때 |
| `standardize_columns(df)` | **원본 테이블의 컬럼 자체**를 표준화 (이름·타입·병합) | 원본 컬럼에 예외 처리가 필요할 때, 의도적으로 추가한 필드를 **explode 테이블에서 병합·변환**해야 할 때 |

```python
from pyspark.sql import functions as F

def fix_rescued_json(df):
    # 예: rescued JSON 의 키를 표준 이름으로 바꿔 파싱 가능하게 만든다
    fixed = F.regexp_replace("_rescued_data", '"userid"', '"userId"')
    return df.withColumn("_rescued_data", fixed)

def standardize_columns(df):
    rescued = F.from_json("_rescued_data", "new_field STRING, amount STRING")   # _file_path 키는 무시됨
    return (df
        .withColumn("new_field", F.coalesce(F.col("new_field"), rescued.new_field))
        .withColumn("amount", F.coalesce(F.col("amount"),
                                         rescued.amount.cast("decimal(18,2)"))))

silver_df = standardize_columns(fix_rescued_json(bronze_df))
```

- 새 필드를 **정식으로 도입**할 때는 (a) `addNewColumns` 모드로 운영하거나, (b) 의도적으로 추가한 필드를 **silver explode 단계에서 병합·변환**합니다.
- 기타(가공) 로그는 **케이스별로 가공 단계를 추가**해야 합니다.

# 7. 어떤 방안을 고를까

| 증상 | 권장 |
|---|---|
| **한두 행**만 이상, 이번 한 번만 | 방안 1 (**UPDATE**, 변경 로그 기록) |
| **특정 파일 전체**가 문제, 원천 수정 가능 | 방안 2 (**파일 수정 후 재업로드**, 이름 변경) |
| **같은 유형이 계속** 발생 | 방안 3 (**silver 가공**) — 근본적이고 재현 가능 |
| 신규 필드를 **정식으로 도입**하려 함 | 방안 2 케이스 A + `schemaHints`, 또는 `addNewColumns` 모드로 전환 |
| 필드명에 **공백·특수문자** | **column mapping** 검토 (방안 2 케이스 B보다 먼저) |
| **깨진 JSON** 행 | `_rescued_data`가 아니라 **파서 모드/`badRecordsPath`** |

# 8. 헷갈리기 쉬운 점 정리

| # | 항목 | 내용 |
|---|---|---|
| 1 | 모드 이름 | `addSchema` → **`addNewColumns`** (유효한 값: `addNewColumns`, `addNewColumnsWithTypeWidening`, `rescue`, `failOnNewColumns`, `none`) |
| 2 | "지속적인 잡 실패" | `addNewColumns`는 **스키마 변경 시 1회 실패 후 재시작하면 진행**. 지속 실패는 **깨진 레코드 등 다른 원인** 점검 |
| 3 | "깨진 행 → `_rescued_data`" | **깨진 레코드는 rescue 대상이 아님** (파서 모드, `badRecordsPath`) |
| 4 | "허용되지 않는 필드명" | **column mapping**으로 허용 가능 (프로토콜 상승 주의) |
| 5 | 파일 경로 | `_rescued_data` JSON의 `_file_path` 키 vs 테이블 컬럼. 모든 행 추적은 **`_metadata.file_path` 저장** |
| 6 | 파일명 변경 이유 | Auto Loader는 **경로 기준 1회 처리**라 같은 이름으로는 재처리되지 않음 |
| 7 | `ADD COLUMNS` | 테이블 스키마와 **Auto Loader 읽기 스키마는 별개**일 수 있어 `schemaHints` 등이 필요할 수 있음 (**추정, 테스트 필요**) |
| 8 | bronze 수정 | **원본 보존 원칙**과 다운스트림 영향 고려. 반복 건은 silver에서 처리 |

# 9. 체크리스트

- [ ] `schemaEvolutionMode` 값이 **유효한 값**인가? (`addSchema` 아님)
- [ ] 로그 유형별로 **rescue / addNewColumns**를 의도에 맞게 골랐는가? `addNewColumns`는 **Jobs 자동 재시작**이 있는가?
- [ ] `_rescued_data` **일별 건수 모니터링과 알림**이 있는가? **깨진 레코드 경로**(파서 모드, `badRecordsPath`)도 있는가?
- [ ] 적재 시 **`_metadata.file_path`** 를 컬럼으로 저장해서 파일 단위 후속 처리가 가능한가?
- [ ] UPDATE/DELETE 후 **다운스트림 스트림 읽기**와 **쓰기 충돌**을 확인했는가?
- [ ] 재업로드는 **이름을 바꿨고**, 삭제 + 재적재가 **중복 없이** 끝났는지 `cloud_files_state`로 확인했는가?
- [ ] 신규 컬럼 도입 절차(`ALTER TABLE` + `schemaHints`)를 **소량 파일로 테스트**했는가?
- [ ] 필드명 문제는 **column mapping**과 파일 수정 중 무엇이 맞는지 비교했는가?

# 10. 이 글의 근거 (무엇이 정책·문서·추정인가)

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 로그 유형별 운영 방침(사전 인지 가능 → `rescue`, 어려움 → `addNewColumns`)과 후속 처리 3가지 | **직접 정한 운영 정책** | 직접 테스트·측정 결과는 포함되어 있지 않음 |
| 2 | `_rescued_data`의 정의와 발생 원인 3가지(+빈 struct) | **공식 문서** | Auto Loader schema inference and evolution, JSON 읽기 문서 |
| 3 | 스키마 진화 모드 5가지와 동작 | **공식 문서** | 같은 문서의 모드 표 |
| 4 | `addSchema`는 유효한 값이 아니다 | **공식 문서** | 모드 목록에 없음 |
| 5 | 깨진 레코드는 rescue 대상이 아니다 | **공식 문서** | 파서 모드와 `rescuedDataColumn` 관계 설명 |
| 6 | column mapping으로 특수문자 컬럼명 허용 | **공식 문서** | Delta column mapping |
| 7 | 같은 경로 파일은 재처리되지 않는다 | **공식 문서** | Auto Loader FAQ |
| 8 | `schemaHints`로 시작 시점에 없는 컬럼을 추가할 수 있다 | **공식 문서** | schema inference 문서 |
| 9 | `rescue` 모드에서 `ADD COLUMNS`만으로는 읽기 스키마가 바뀌지 않는다 | **추정** | 문서에 직접 설명 없음. **직접 테스트 필요** |
| 10 | UPDATE/DELETE가 bronze 스트림 다운스트림에 영향을 준다 | **공식 문서** | Delta Lake 스트리밍 문서 (직접 테스트 아님) |
| 11 | 위 SQL·Python 코드 | **예시** | 실행해서 검증하지 않음 |

- 이 주제는 **직접 테스트 결과가 없어서** 포트폴리오 자료는 만들지 않았습니다. (필요한 정보는 `portfolio/README.md`의 보류 표 참고)

# 11. 한 줄 정리

- `_rescued_data` = **스키마에 맞지 않아 파싱하지 못한 데이터(없는 컬럼, 타입·대소문자 불일치)를 JSON으로 보존**하는 컬럼. 원본 파일 경로가 함께 들어간다.
- **사전에 변경을 아는 로그는 `rescue`**(적재 지속, 수동 후속), **알기 어려운 로그는 `addNewColumns`**(자동 편입, 스키마 변경 시 1회 실패 후 재시작). **`addSchema`는 없는 값**이다.
- 후속 처리는 **UPDATE(행) / 파일 재업로드(파일) / silver 가공(반복)** 이고, 반복되는 문제는 **silver에서 규칙으로** 해결하는 편이 좋다.
- **깨진 레코드는 `_rescued_data`의 대상이 아니고**, `ADD COLUMNS`와 **Auto Loader 읽기 스키마는 별개**일 수 있으니 **소량으로 직접 테스트**한다.

# 관련 용어 글
`_rescued_data`(rescued data column) · Auto Loader 스키마 진화 모드 · 메달리온 아키텍처(bronze/silver/gold) · Auto Loader 파일 추적과 체크포인트 · cloud_files_state · 멱등성

## 🔗 참고
- [Configure schema inference and evolution in Auto Loader](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema)
- [Read JSON files (rescued data column)](https://docs.databricks.com/aws/en/query/formats/json)
- [Auto Loader options](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/options)
- [Auto Loader FAQ](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/faq)
- [File metadata column](https://docs.databricks.com/aws/en/ingestion/file-metadata-column)
- [Delta Lake column mapping](https://docs.databricks.com/aws/en/delta/delta-column-mapping)
- [What is the medallion lakehouse architecture?](https://docs.databricks.com/aws/en/lakehouse/medallion)
