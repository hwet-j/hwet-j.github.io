---
title:  "[DE/용어] _rescued_data (Rescued data column)"
excerpt: "스키마에 맞지 않아 파싱하지 못한 데이터를 버리지 않고 JSON으로 보존하는 컬럼"

categories:
  - Databricks
tags:
  - [Glossary, Auto Loader, Rescued Data, Schema]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-rescued-data-column/

date: 2026-11-20
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-20)    
[Schema inference and evolution](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema)    
[Read JSON files](https://docs.databricks.com/aws/en/query/formats/json)
{: .notice--warning}

# 0. 이 글을 읽기 전에

로그 파일에 **예상하지 못한 필드나 값**이 들어와도, 데이터를 **버리지 않고 일단 저장해 두는** 장치가 필요합니다. 그 역할을 하는 것이 **rescued data column**입니다.

# 1. 한 줄 정의

**Rescued data column**(기본 이름 **`_rescued_data`**)은 **스키마에 맞지 않아 파싱되지 않은 데이터를 JSON 문자열로 보존**하는 컬럼입니다. 보존되는 JSON에는 **구제된 컬럼들과 해당 레코드의 원본 파일 경로**가 들어갑니다. "ETL에서 데이터를 잃어버리지 않게" 하는 것이 목적입니다.

# 2. 언제 만들어지나

- Auto Loader가 **스키마를 추론할 때** 스키마에 `_rescued_data`가 **자동으로 추가**됩니다.
- 이름을 바꾸거나, 스키마를 직접 줄 때 포함시키려면 **`rescuedDataColumn`** 옵션을 사용합니다.
- 일반 Spark JSON 읽기에서는 `rescuedDataColumn` 옵션을 줄 때 활성화됩니다.

```python
# Auto Loader: 스키마 추론 시 자동 추가
df = spark.readStream.format("cloudFiles").option("cloudFiles.format", "json") \
        .option("cloudFiles.schemaLocation", "/Volumes/main/landing/_schemas/events") \
        .load("s3://example-bucket/landing/events/")

# 일반 JSON 읽기: 옵션으로 활성화
df = spark.read.option("rescuedDataColumn", "_rescued_data").format("json").load("/Volumes/main/landing/events")
```

# 3. 어떤 데이터가 들어가나 (공식 문서)

| 원인 | 설명 |
|---|---|
| 컬럼이 **스키마에 없음** | 신규 필드 등. (`rescue` 모드에서는 **새 컬럼이 모두 여기에 기록**됨) |
| **타입 불일치** | 정수 컬럼에 문자열이 온 경우 등 |
| **대소문자 불일치** | 스키마와 다른 대소문자의 필드. `readerCaseSensitive=false`로 바꾸면 구분 없이 읽음 |
| **빈 struct 레코드** | Avro/JSON의 필드 0개 객체(`{}`). Parquet은 빈 struct를 금지해서 `_rescued_data`로 보냄 |
| (모드에 따라) 지원하지 않는 타입 변경 | `addNewColumnsWithTypeWidening`에서 지원하지 않는 변경(예: int → string) |

## 내용 예시

```json
{"new_field": "abc", "amount": "12x", "_file_path": "s3://example-bucket/landing/events/2026/07/09/part-0001.json"}
```

- 원본 파일 경로(`_file_path`)를 빼려면 `spark.databricks.sql.rescuedDataColumn.filePath.enabled`를 `false`로 설정합니다.

# 4. 들어가지 않는 것: 깨진 레코드

**깨진(불완전하거나 잘못된) JSON·CSV 레코드는 rescue 대상이 아닙니다.**

- JSON/CSV 파서에는 `PERMISSIVE`, `DROPMALFORMED`, `FAILFAST` 모드가 있습니다.
- `rescuedDataColumn`과 함께 쓰면 **타입 불일치는 레코드를 버리거나 오류를 내지 않지만**, **깨진 레코드만** 모드에 따라 드롭되거나 오류가 납니다.
- `badRecordsPath`에는 **불완전·잘못된 JSON/CSV만** 저장됩니다. (타입 불일치는 저장되지 않음)

# 5. 읽는 방법

```sql
-- 발생 건수
SELECT COUNT(*) FROM main.bronze.events_raw WHERE _rescued_data IS NOT NULL;

-- JSON 안의 값 꺼내기
SELECT get_json_object(_rescued_data, '$.new_field') AS new_field,
       get_json_object(_rescued_data, '$._file_path') AS source_file
FROM main.bronze.events_raw WHERE _rescued_data IS NOT NULL;
```

```python
from pyspark.sql import functions as F
parsed = F.from_json("_rescued_data", "new_field STRING, amount STRING")   # 스키마에 없는 키(_file_path)는 무시됨
```

- 문서는 보존된 JSON을 **반정형 데이터 접근 API**로 나중에 조회할 수 있다고 안내합니다.

# 6. 운영 팁

- `_rescued_data IS NOT NULL` **건수를 모니터링**하고 알림을 겁니다.
- 모든 행의 원본 파일을 추적하려면 적재 시 **`_metadata.file_path`를 별도 컬럼**으로 저장합니다. `_rescued_data`의 `_file_path`는 **구제된 레코드에만** 있습니다.
- 처리가 끝난 행은 `_rescued_data`를 NULL로 되돌리거나 **해결 여부 컬럼**으로 구분합니다.

# 7. 자주 하는 오해

| 오해 | 실제 |
|---|---|
| "깨진 행도 `_rescued_data`로 간다" | **깨진 레코드는 별개.** 파서 모드·`badRecordsPath` |
| "`_rescued_data`는 항상 생긴다" | 스키마 **추론 시 자동 추가**되거나 `rescuedDataColumn`으로 활성화 |
| "모든 행에 원본 파일 경로가 있다" | **구제된 레코드에만** (`_file_path`) |
| "컬럼이 있으면 값도 항상 있다" | 정상 행은 **NULL** |

# 8. 한 줄 정리

- `_rescued_data` = **스키마에 맞지 않은 데이터(없는 컬럼, 타입·대소문자 불일치)를 JSON으로 보존**하는 컬럼. **원본 파일 경로**가 함께 들어간다.
- **깨진 레코드는 대상이 아니다.** 건수를 모니터링하고 후속 처리 방안을 정해 둔다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 만들어지는 조건과 담기는 데이터 | 공식 문서 | Schema inference and evolution, Read JSON files (직접 테스트 아님) |
| 깨진 레코드는 들어가지 않음 | 공식 문서 | Schema inference and evolution, Read JSON files (직접 테스트 아님) |
| 운영 팁 | 추정/해석 | 문서 규칙을 바탕으로 한 제안 |

# 관련 용어
[Auto Loader 스키마 진화 모드](/dataengineering/term-auto-loader-schema-evolution-mode/), [메달리온 아키텍처](/dataengineering/term-medallion-architecture/), [Auto Loader](/dataengineering/term-auto-loader/)

## 🔗 참고
- [Schema inference and evolution](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema)
- [Read JSON files](https://docs.databricks.com/aws/en/query/formats/json)
