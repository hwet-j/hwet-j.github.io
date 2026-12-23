---
title:  "[DE/Databricks] TASK_WRITE_FAILED: partNumber must be between 1 and 10000 (LOB 컬럼이 큰 테이블을 S3에 쓸 때)"
excerpt: "Oracle에서 Databricks로 마이그레이션하다 만난 S3 멀티파트 업로드 10,000개 한도 에러. 원인은 테이블 크기가 아니라 파일 하나의 크기이고, maxRecordsPerFile이 왜 통했는지와 다른 해결 방법을 정리"

categories:
  - Databricks
tags:
  - [Amazon S3, Parquet, Multipart Upload, maxRecordsPerFile, Troubleshooting]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-s3-write-part-number-limit-maxrecordsperfile/

date: 2026-12-23
last_modified_at: 2026-12-23
---

공식 문서와 Databricks KB를 확인해 정리했습니다. (확인일: 2026-12-23) 해결 자체는 제가 직접 적용했지만, 그 밖의 대안은 직접 테스트하지 않았습니다.    
[Amazon S3 multipart upload limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html) · [Databricks: Control data file size](https://docs.databricks.com/aws/en/delta/tune-file-size) · [Spark configuration](https://spark.apache.org/docs/latest/configuration.html) · [KB: S3 part number must be between 1 and 10000](https://kb.databricks.com/cloud/s3-part-number-limit)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- 원본(Oracle)에서 읽는 쪽의 병렬도는 [JDBC 읽기 파티션](/dataengineering/term-jdbc-read-partition/) 글에 정리해 두었습니다. 이 글은 **쓰는 쪽**에서 난 에러입니다.
- 큰 파일을 테이블 컬럼에 넣지 않고 파일로 두는 방법은 [UC Volume](/dataengineering/term-uc-volume/) 글을 먼저 보면 읽기 쉽습니다.

# 1. 상황

Oracle 테이블을 Databricks의 Unity Catalog 관리형 Delta 테이블로 옮기는 마이그레이션 중이었습니다.

- 한 테이블에 **CLOB, BLOB 컬럼이 2개** 있었습니다.
- 제 판단으로는 이 테이블이 **500GB를 넘는** 큰 테이블이었습니다. (정확한 크기는 따로 기록해 두지 않았습니다)
- 적재하던 중 쓰기 태스크가 실패했습니다.

# 2. 에러

로그에서 식별자(S3 버킷, 카탈로그·테이블 ID, 파일 이름)는 바꿔서 적습니다.

```
org.apache.spark.SparkException: [TASK_WRITE_FAILED] Task failed while writing rows to
s3://<bucket>/__unitystorage/catalogs/<catalog-id>/tables/<table-id>/part-00000-<uuid>-c000.zstd.parquet.
SQLSTATE: 58030
  ...
  Suppressed: org.apache.spark.SparkException: [TASK_WRITE_FAILED] ...
    Caused by: java.io.IOException: The file being written is in an invalid state.
      Probably caused by an error thrown previously. Current state: COLUMN
        at org.apache.parquet.hadoop.ParquetFileWriter$STATE.error(...)
        ...
  Caused by: java.lang.IllegalArgumentException: partNumber must be between 1 and 10000 inclusive, but is 10001
    at com.google.common.base.Preconditions.checkArgument(...)
    at shaded.databricks.org.apache.hadoop.fs.s3a.WriteOperationHelper.newUploadPartRequest(...)
    at shaded.databricks.org.apache.hadoop.fs.s3a.S3ABlockOutputStream.uploadCurrentBlock(...)
    at org.apache.parquet.hadoop.ParquetFileWriter.writeColumnChunk(...)
    at org.apache.parquet.hadoop.InternalParquetRecordWriter.flushRowGroupToStore(...)
```

## 2-1. 로그 읽는 순서

| 위치 | 의미 |
|---|---|
| 맨 위 `TASK_WRITE_FAILED` (SQLSTATE 58030) | 쓰기 태스크가 실패했다는 **포장 에러**. 원인은 아님 |
| `Suppressed ... invalid state: COLUMN` | 첫 에러 뒤에 정리(abort)하다 난 **후속 에러**. 메시지에도 "이전에 던져진 에러 때문일 것"이라고 적혀 있음 |
| 가장 아래 `partNumber must be between 1 and 10000 ..., but is 10001` | **진짜 원인**. S3 멀티파트 업로드의 파트 번호가 10,001번째가 됨 |

스택에서 `S3ABlockOutputStream.uploadCurrentBlock`, `ParquetFileWriter.writeColumnChunk`가 보이는 것으로 볼 때, 하나의 Parquet 파일을 S3에 스트리밍으로 쓰다가 파트 수가 한도를 넘은 것입니다. 파일 이름이 `part-00000`인 것은 그 태스크의 첫 번째 파일이라는 뜻입니다.

# 3. 원인

## 3-1. S3 한도

AWS 문서의 멀티파트 업로드 한도입니다.

| 항목 | 값 |
|---|---|
| 업로드당 최대 파트 수 | 10,000 (파트 번호 1~10,000) |
| 파트 크기 | 5 MiB ~ 5 GiB (마지막 파트는 최소 크기 제한 없음) |
| 최대 객체 크기 | 48.8 TiB |

그래서 **파일 하나의 최대 크기 ≈ 파트 크기 × 10,000**입니다. 파트 크기는 `fs.s3a.multipart.size` 설정이 정합니다. (Databricks KB의 설명) 이 클러스터에서 실제 파트 크기 기본값이 얼마였는지는 확인하지 못했습니다. (확인 필요)

## 3-2. 테이블이 커서가 아니라 파일 하나가 커서

처음에는 "테이블이 500GB가 넘어서 S3에 쓰다 실패했다"고 생각했는데, 정확히는 다릅니다.

- 한도는 **객체(파일) 하나**에 걸립니다. 테이블 전체 크기와는 직접 관계가 없습니다.
- 테이블이 아무리 커도 파일이 여러 개로 나뉘어 쓰이면 이 에러는 나지 않습니다.
- 에러가 났다는 것은 **한 태스크가 하나의 파일에 너무 많은 데이터를 계속 이어서 썼다**는 뜻입니다.

Spark 설정 문서에서 쓰기 시 파일을 **바이트 크기 기준으로** 나누는 설정은 찾지 못했습니다. 문서에 있는 것은 행 수 기준의 `spark.sql.files.maxRecordsPerFile`뿐이고 기본값은 0(제한 없음)입니다. (확인 필요: 이는 문서에서 못 찾았다는 뜻이며, 없다고 단정하는 것은 아닙니다) 제한이 없으면 한 태스크가 받은 행은 모두 한 파일로 이어서 쓰입니다.

## 3-3. 왜 LOB 컬럼이 있는 테이블에서 났을까

- CLOB, BLOB은 행 하나가 매우 클 수 있어서, **행 수는 적어도 바이트는 큰** 파일이 만들어지기 쉽습니다.
- 위 설정이 없으면 태스크 하나가 받은 행이 많을수록 파일이 커집니다. 그런데 그 태스크로 몰린 데이터가 많은 이유(읽는 쪽 병렬도가 낮았는지, 특정 파티션에 몰렸는지)는 확인하지 못했습니다. (확인 필요)
- 이 부분은 제 추정입니다. LOB 때문에 파일이 커졌다는 직접적인 크기 측정은 하지 못했습니다.

# 4. 제가 적용한 해결: `spark.sql.files.maxRecordsPerFile`

```python
spark.conf.set("spark.sql.files.maxRecordsPerFile", 3000000)
```

적용하고 나서 적재가 성공했습니다. (직접 확인, 환경과 런타임 버전은 따로 기록해 두지 않았습니다)

## 4-1. 왜 통했나

- 한 파일에 쓰는 행이 3,000,000건을 넘으면 새 파일을 시작하므로, **파일 하나의 크기에 상한이 생겨** 파트 수가 10,000을 넘지 않게 됩니다.
- 즉 이 설정은 S3 한도를 직접 다루는 것이 아니라, 파일 크기를 **행 수로 간접 제한**해서 문제를 피한 것입니다.

## 4-2. 그대로 믿으면 안 되는 점

| 확인 사항 | 내용 |
|---|---|
| 바이트가 아니라 행 수 | 행당 크기가 평균보다 훨씬 큰 구간(큰 BLOB이 몰린 구간)에서는 같은 3,000,000건이라도 파일이 훨씬 커져서 다시 실패할 수 있음 |
| 공식 문서의 용도 | Databricks 문서는 이 설정을 "행이 매우 좁은(narrow) 테이블에서 한 파일의 행 수가 Parquet 형식의 한도를 넘는 에러"를 피하는 용도로 설명하고, **꼭 필요하지 않으면 쓰지 말라**고 합니다. 이번 에러(S3 파트 한도)를 위한 공식 처방으로 안내된 것은 아님 |
| 적용 범위 | 세션 설정은 그 세션의 모든 쓰기에 적용됨. 특정 쓰기만 제한하려면 DataFrame 쓰기 옵션 `maxRecordsPerFile`을 쓸 수 있고, 이 옵션이 있으면 세션 설정은 무시됨 (Databricks 문서) |
| 값 정하기 | `파일 크기 상한 ≈ 행 수 × 행당 평균 압축 바이트`. 목표 파일 크기를 정하고 거꾸로 계산해야 함 |

# 5. 추가로 가능한 해결 방법

## 5-1. 한 태스크가 받는 데이터를 줄이기

원인이 "한 태스크가 너무 많이 쓴다"이므로 가장 근본적인 방법입니다.

```python
# 변경 전: 파티션 수가 적어 태스크 하나가 많은 행을 쓴다
df.write.mode("append").saveAsTable("SALES.ORDERS_DOC")

# 변경 후: 쓰기 전에 파티션을 늘려 태스크당 데이터를 줄인다
df.repartition(200).write.mode("append").saveAsTable("SALES.ORDERS_DOC")
```

- 숫자 200은 설명용이며, 전체 용량을 목표 파일 크기로 나눈 값에서 출발해야 합니다.
- Oracle에서 JDBC로 읽는다면 읽는 쪽의 `numPartitions`와 파티션 컬럼을 같이 봐야 합니다. ([JDBC 읽기 파티션](/dataengineering/term-jdbc-read-partition/))
- Optimized writes를 켠 경우 Databricks는 쓰기 직전에 `coalesce(n)`/`repartition(n)`을 쓰지 말라고 안내합니다.

## 5-2. Optimized writes

```sql
ALTER TABLE SALES.ORDERS_DOC SET TBLPROPERTIES ('delta.autoOptimize.optimizeWrite' = 'true');
```

- 켜면 쓰기 전에 셔플해서 **128MB를 목표 파일 크기**로 파일을 만듭니다. (Databricks 문서) 세션 설정은 `spark.databricks.delta.optimizeWrite.enabled`입니다.
- 쓰기 전에 셔플이 들어가서 **쓰기 지연이 늘 수 있고**, LOB가 큰 테이블에서는 셔플 비용이 클 수 있습니다. 이 영향은 직접 측정하지 않았습니다.
- 문서에 따르면 Unity Catalog 테이블에서 자동으로 켜지는 경우는 CTAS와 INSERT(파티션 테이블, DBR 13.3 LTS 이상 등)로 한정됩니다. DataFrame `append`에는 직접 켜야 할 수 있습니다. (확인 필요)

## 5-3. S3A 파트 크기 키우기

```
spark.hadoop.fs.s3a.multipart.size 104857600
```

- Databricks KB는 이 에러에 대해 클러스터 Spark 설정에 위 값(100MB)을 넣고 **클러스터를 재시작**하라고 안내하고, 그래도 나면 더 키우라고 합니다.
- 이 KB는 로컬 파일을 DBFS(S3)로 복사할 때 난 에러를 다룬 문서입니다. **Unity Catalog 관리형 테이블에 Parquet을 쓰는 경로에서도 같은 설정이 먹는지는 직접 확인하지 못했습니다.** (확인 필요)
- 파트 하나의 상한은 5 GiB이고 파트 수 한도는 그대로이므로, 한 파일이 커지는 구조 자체를 고치는 방법은 아닙니다.

## 5-4. 큰 LOB를 테이블 밖으로

- BLOB처럼 개별 크기가 큰 값은 테이블 컬럼에 넣지 않고 **UC Volume에 파일로 저장**하고, 테이블에는 경로나 키만 두는 설계가 있습니다. ([UC Volume](/dataengineering/term-uc-volume/))
- 행당 크기가 줄어서 파일 크기, 셔플, 메모리 부담이 모두 줄어드는 방식입니다. 일반적인 설계 권고이고 이번 에러에 대한 공식 안내는 아닙니다. (확인 필요)
- 이 방법은 읽는 쪽 애플리케이션 변경이 필요해서 마이그레이션 범위에서 정해야 합니다.

## 5-5. 사후 정리

- 적재 후 `OPTIMIZE`로 작은 파일을 합치고 목표 크기에 맞출 수 있습니다. ([OPTIMIZE](/dataengineering/term-optimize/))
- Unity Catalog 관리형 테이블과 DBR 11.3 LTS 이상에서는 `delta.targetFileSize` 속성을 **OPTIMIZE만** 따른다고 문서에 나와 있어서, 쓰는 중 발생하는 이 에러를 막는 용도는 아닙니다.

# 6. 상황별 선택

| 상황 | 선택 |
|---|---|
| 지금 당장 적재를 통과시켜야 함 | `maxRecordsPerFile`(제가 쓴 방법). 값은 행당 크기로 계산 |
| 행 크기 편차가 큼 | 파티션 늘리기 + Optimized writes로 바이트 기준에 가깝게 |
| 같은 에러가 반복 | 읽는 쪽 병렬도와 쏠림을 확인해 태스크당 데이터를 줄임 |
| BLOB 개별 크기가 큼 | UC Volume 파일 + 경로 컬럼 설계 검토 |
| 설정을 바꿀 수 있는 클러스터 | S3A 파트 크기 상향은 보조 수단으로만 (적용 여부 확인 필요) |

# 7. 확인해 볼 것

| 항목 | 방법 |
|---|---|
| 평균 파일 크기 | `DESCRIBE DETAIL SALES.ORDERS_DOC`의 `sizeInBytes ÷ numFiles` |
| 파일 수와 크기 편차 | `numFiles`와 함께 Spark UI 쓰기 스테이지의 태스크별 출력 크기 |
| 태스크 쏠림 | Spark UI에서 쓰기 스테이지 태스크별 입력 행 수와 소요 시간 |
| 설정 적용 여부 | 세션에서 `spark.conf.get("spark.sql.files.maxRecordsPerFile")` |

# 8. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 업로드당 파트 10,000개, 파트 5MiB~5GiB | 공식 문서 | AWS S3 multipart upload limits |
| 파트 크기를 키우라는 안내(`fs.s3a.multipart.size`) | 공식 KB (DBFS 복사 사례) | Databricks KB, UC 관리형 테이블 쓰기에서의 적용은 확인 필요 |
| `maxRecordsPerFile`의 기본값 0, 행 수 기준 | 공식 문서 | Spark configuration |
| `maxRecordsPerFile`의 Databricks 공식 용도와 비권장 | 공식 문서 | Control data file size |
| Optimized writes 128MB 목표, `repartition` 비권장 | 공식 문서 | Control data file size |
| `targetFileSize`는 UC 관리형 테이블에서 OPTIMIZE만 따름 | 공식 문서 | Control data file size |
| `maxRecordsPerFile=3000000` 적용 후 적재 성공 | 직접 확인(업무 경험) | 환경, 런타임 버전, 행 수, 파일 크기는 따로 기록해 두지 않았습니다 |
| 테이블이 500GB를 넘고 LOB 컬럼이 2개라는 점 | 제 판단과 업무 경험 | 정확한 크기는 측정 기록 없음 |
| LOB 때문에 단일 파일이 커졌다는 인과 | 추정 | 파일 크기를 직접 측정하지 못함 (확인 필요) |
| 파트 크기 기본값, Spark에 바이트 기준 분할 설정이 없다는 점 | 확인하지 못함 | 문서에서 찾지 못했을 뿐이며 단정하지 않음 (확인 필요) |

# 9. 한 줄 정리

이 에러는 테이블이 커서가 아니라 **한 태스크가 쓰는 Parquet 파일 하나가 S3 멀티파트 한도(파트 10,000개)를 넘어서** 난 것이고, `maxRecordsPerFile`은 파일 크기를 행 수로 간접 제한해 피한 방법이므로 LOB처럼 행 크기가 들쭉날쭉한 테이블에서는 태스크당 데이터를 줄이는 방법(파티션 늘리기, Optimized writes)을 함께 보는 편이 안전합니다.
