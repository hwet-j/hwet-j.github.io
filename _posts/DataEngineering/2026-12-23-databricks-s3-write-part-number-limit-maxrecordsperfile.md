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
last_modified_at: 2026-12-28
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

실행 환경은 사례 1, 사례 2 모두 같았습니다. (직접 확인)

| 항목 | 값 |
|---|---|
| 런타임 | Databricks Runtime 16.4 (Apache Spark 3.5.2 기반) |
| 클러스터 | **싱글 노드** |
| 노드 타입 | `m5d.4xlarge` (AWS 문서 기준 vCPU 16개, 메모리 64GiB, NVMe SSD 2 x 300GB) |
| 병렬도 | 싱글 노드는 논리 코어 수에서 1개를 뺀 수만큼 익스큐터 스레드를 돌리므로 쓰기 태스크가 **동시에 최대 15개** 돈다고 볼 수 있음 (Databricks 문서의 설명에서 계산, 확인 필요) |

- 사례 2 지표의 노드 메모리 한도 57.39GB는 인스턴스 메모리 64GiB보다 작은데, 그 차이(운영체제와 Databricks 구성요소 몫 등)가 어떻게 정해지는지는 확인하지 못했습니다.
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

스택에서 `S3ABlockOutputStream.uploadCurrentBlock`, `ParquetFileWriter.writeColumnChunk`가 보이는 것으로 볼 때, 하나의 Parquet 파일을 S3에 스트리밍으로 쓰다가 파트 수가 한도를 넘은 것입니다. 파일 이름의 `part-00000`은 **0번 태스크**가 쓴 파일, `c000`은 그 태스크가 쓴 **첫 번째 파일**이라는 뜻입니다.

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

적용하고 나서 적재가 성공했습니다. (직접 확인, 환경은 위 표와 같고 파일 크기와 행 수는 따로 기록해 두지 않았습니다)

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

## 4-3. 별개 사례: 다른 테이블에서 난 OOM (repartition 제거, 멀티 노드 전환)

위 에러와는 **다른 테이블, 다른 에러**입니다. 마이그레이션 중 다른 대용량 테이블(500GB보다 작았습니다)을 S3에 저장하다가 이번에는 **OOM**이 났습니다.

| 구분 | 사례 1 (이 글의 본문) | 사례 2 |
|---|---|---|
| 테이블 | LOB 컬럼 2개, 500GB 이상 | 대용량 테이블, 500GB보다 작음 |
| 에러 | `partNumber must be between 1 and 10000` (S3 파트 한도) | "The driver has been killed unexpectedly and is restarting" (드라이버 OOM 계열) |
| 원인 | 파일 하나가 너무 커서 | 확인하지 못함 (아래 가설) |
| 클러스터 | 싱글 노드, DBR 16.4, `m5d.4xlarge` | 싱글 노드, DBR 16.4, `m5d.4xlarge` (직접 확인) |
| 해결 | `maxRecordsPerFile 3000000` | `repartition(n)` 줄을 주석 처리, 클러스터를 싱글 노드에서 멀티 노드(worker 2대)로 변경 |

- 사례 2는 쓰기 코드가 `repartition(n)` 뒤에 S3로 저장하는 형태였습니다. `n` 값, 드라이버 로그의 GC 경고 여부는 따로 기록해 두지 않았습니다. 에러 메시지는 아래 박스처럼 드라이버를 지목했습니다.
- 두 가지를 **동시에** 바꿔서 어느 쪽이 결정적이었는지는 분리하지 못했습니다.
- 두 사례는 에러가 달라서 **같은 원인의 반복으로 보면 안 됩니다.** 사례 1은 "파일이 너무 큼"(파트 한도), 사례 2는 "메모리 부족"입니다.

사례 2의 에러 메시지는 아래와 같았습니다. (Job 실행 결과)

```
Run failed with error message
The driver has been killed unexpectedly and is restarting.
this is likely because it ran out memory exhausted other resources.
```

- 메시지가 **드라이버**를 지목하므로, OOM이 드라이버에서 났다는 단서입니다. 다만 이 한 줄만으로 원인 연산(셔플, collect, 쓰기 등)까지 특정할 수는 없습니다. (확인 필요)
- Databricks KB는 비슷한 메시지("The spark driver has stopped unexpectedly and is restarting")의 일반 원인으로 **드라이버 메모리 병목**(OOM 또는 잦은 Full GC로 응답 불가)을 들고, 그 이유로 드라이버 인스턴스 타입이 부하에 맞지 않음, 드라이버에서 도는 메모리 집약 연산, 같은 클러스터에서 병렬로 도는 많은 노트북·Job, 드라이버에서만 도는 Python 로직 등을 나열합니다. 가장 쉬운 해결은 드라이버 메모리를 늘리는 것이라고 안내합니다.
- 또 다른 KB는 메모리를 늘려도 같은 메시지가 반복되면 **GC 문제**일 수 있다고 설명하고, 한 번에 메모리를 덜 쓰도록 코드를 고치거나 Spark 병렬 처리로 노드에 부하를 분산하라고 안내합니다.
- 싱글 노드는 드라이버가 워커를 겸하므로, 셔플과 쓰기 같은 분산 작업의 메모리 부담도 **같은 드라이버 노드**에 걸립니다. 그래서 멀티 노드로 바꾸면 그 부담이 워커로 나뉘는 것이 이 해결의 한 설명이 됩니다.
- 확인해 보려면 드라이버의 log4j에서 GC 경고(`paused the JVM process ... because of GC`)와 클러스터 이벤트 로그의 `Driver_Not_Responding`, 드라이버 노드 메트릭을 보면 됩니다. 이번 건에서는 이를 확인하지 못했습니다.

에러 직전의 클러스터 메트릭은 다음과 같았습니다. (직접 확인, 시각은 기록해 두지 않았습니다. 싱글 노드이므로 이 값은 한 머신의 값입니다)

| 지표 | 값 | 사용률 |
|---|---|---|
| JVM heap usage | 한도 44.91GB 중 약 30GB 사용 | 약 67% |
| Memory usage 한도 | 57.39GB | |
| Memory usage 사용 | 51.61GB | 약 90% |
| 그중 file cache | 4.85GB | 약 8% |

- 메모리 그래프에서는 사용량이 약 15GB에서 시작해 **지속적으로 올라** 54GB 근처까지 간 뒤 에러가 났습니다.
- 위 표의 수치는 에러 직전 시점의 값이라 그래프의 최고치(54GB 근처)와 약간 다를 수 있습니다.

이 수치에서 계산으로 알 수 있는 것과 아닌 것은 다음과 같습니다.

| 구분 | 내용 |
|---|---|
| 계산으로 알 수 있는 것 | 사용 51.61GB + file cache 4.85GB = 56.46GB로 한도 57.39GB의 약 98%입니다. (두 값이 서로 겹치지 않는 항목이라는 가정, 확인 필요) 노드 메모리는 사실상 한도에 닿아 있었습니다 |
| 계산으로 알 수 있는 것 | JVM 힙은 한도(44.91GB)의 약 67%만 쓰고 있었습니다. 에러 직전 값으로는 **힙이 가득 찬 상태가 아니었습니다** |
| 계산으로 알 수 있는 것 | 노드 사용 51.61GB에서 힙 사용 약 30GB를 빼면 **약 21~22GB는 힙 밖**입니다. (두 지표의 측정 시점과 기준이 같다는 가정, 확인 필요) |
| 추정 | 힙이 한도에 차지 않았는데 종료된 것은 Java 힙 OOM보다 **노드(컨테이너) 메모리 한도 초과**와 맞는 해석입니다. 다만 아래 이벤트 로그의 exit code가 1이라 OS의 강제 종료(흔히 137로 알려진 코드)로 단정하기는 어렵습니다. 힙 밖 21~22GB가 무엇인지(Parquet 쓰기 버퍼, 네이티브·direct 메모리, Python 프로세스, 셔플 관련 off-heap 등)도 이 지표로 특정하지 못했습니다 (확인 필요) |
| 알 수 없는 것 | 힙 밖 메모리를 누가 썼는지, 종료를 일으킨 것이 OS의 메모리 부족 종료인지 JVM 오류인지 (드라이버 로그를 확인하지 못했습니다) |

- 위 KB는 드라이버 메모리 병목으로 이 메시지가 나온다고 설명하므로 관찰과 모순되지 않습니다. 다만 KB는 힙 OOM과 Full GC 위주로 설명하고, 이번 건처럼 힙이 한도에 못 미친 경우를 직접 다루지는 않습니다.
- 반대로 이 관찰만으로 `repartition` 셔플이 원인이라고 단정할 수는 없습니다. 같은 노드에서 도는 다른 처리도 메모리를 쓰기 때문입니다. (확인 필요)
- 같은 구성에서 `repartition`을 빼고 멀티 노드로 바꾼 뒤 처리가 끝났다는 점이 가장 직접적인 근거입니다. 이후 같은 증상이 있으면 드라이버 로그의 종료 사유와, 변경 전후 드라이버와 워커 메모리 그래프를 비교해 보면 됩니다.

### 컴퓨트 이벤트 로그

이벤트 로그에는 다음 문구가 남아 있었습니다. (직접 확인)

```
Spark exception received from driver. Driver down cause: driver state change (exit code: 1)
```

- 이 문구와 exit code의 의미를 직접 설명하는 공식 문서는 찾지 못했습니다. 아래는 커뮤니티 글에서 본 경향이며 **공식 아님**입니다. 같은 문구에서 exit code 137이나 143은 메모리 부족 종료와 함께 언급되고, 134는 시작 실패, 10은 init 스크립트 실패와 함께 언급됩니다. 즉 **exit code마다 원인이 다르고 하나의 공통 의미는 없습니다.** (확인 필요)
- exit code 1은 위 목록에 없는 일반적인 실패 종료 코드입니다. OS가 프로세스를 강제 종료했을 때 흔히 보이는 137과는 다른 값이라는 점이 이번 건의 단서입니다. 프로세스가 오류로 스스로 종료했을 가능성을 같이 봐야 하고, 그 오류 내용은 드라이버 로그(stderr, log4j)에 남아 있을 수 있습니다. (일반 지식, 확인 필요)
- 따라서 이 로그만으로 메모리 부족이 직접 원인이라고 단정하지 않고, 드라이버 로그 확인 전까지는 "메모리 지표는 한도에 근접했고 종료 코드는 1이었다"는 사실만 둡니다.

### 드라이버 로그(log4j 등) 보는 방법

| 방법 | 내용 | 근거 |
|---|---|---|
| Driver logs 탭 | 컴퓨트 상세 페이지의 Driver logs 탭에서 stdout, stderr, log4j 3종을 파일 이름을 눌러 내려받습니다. 노트북, Job, 라이브러리의 print와 로그가 여기로 갑니다 | Databricks 문서 |
| 워커 로그 | Spark UI 탭에서 봅니다. 싱글 노드는 워커가 없으므로 드라이버 로그만 있습니다 | Databricks 문서 |
| 로그 전달(log delivery) | 컴퓨트 설정의 Advanced, Logging 탭에서 위치를 지정하면 드라이버, 워커, 이벤트 로그가 **5분마다 전달되고 1시간마다 보관**됩니다. 위치는 Unity Catalog Volume(권장), S3, DBFS(레거시) 중 선택합니다. 컴퓨트가 종료될 때까지 계속 전달합니다 | Databricks 문서 |
| 볼 수 있는 권한 | 기본적으로 Job 컴퓨트와 전용·표준 접근 모드 올퍼퍼스 컴퓨트에서는 **CAN MANAGE** 권한이 있어야 드라이버 로그를 볼 수 있습니다. 완화하려면 Spark 설정 `spark.databricks.acl.needAdminPermissionToViewLogs false`를 둡니다 | Databricks 문서 |

- 로그를 볼 때는 이벤트 로그의 종료 시각 직전 구간을 먼저 찾습니다. stderr와 log4j에서 `OutOfMemoryError`, `Killed`, 예외 스택, 마지막으로 실행된 스테이지를 확인합니다.
- Driver logs 탭은 컴퓨트가 존재하는 동안의 화면입니다. 종료 이후에도 확인하려면 로그 전달을 미리 설정해 두어야 하고, 이번 건의 컴퓨트에 설정되어 있었는지는 확인하지 못했습니다.
- 쓰기 시점의 로그 레벨이나 Spark UI 이벤트 로그는 확인하지 못했습니다.

### 알 수 없는 것을 확인하려면 어디를 보나

| 알고 싶은 것 | 볼 곳 | 근거 |
|---|---|---|
| 종료 사유(OS 메모리 부족 종료인지, exit code 1처럼 프로세스가 오류로 종료한 것인지) | 컴퓨트 상세의 **Driver logs 탭**: stdout, stderr, log4j를 내려받아 종료 직전 로그를 봅니다. OS가 프로세스를 종료했다면 로그가 끊기듯 끝나거나 JVM 오류 없이 재시작 기록만 남을 수 있고, JVM OOM이면 `OutOfMemoryError`가 남습니다 (후자 설명은 일반 지식, 확인 필요) | Databricks 문서(드라이버 로그는 stdout, stderr, log4j 3종) |
| 드라이버가 응답하지 않았는지, GC 때문인지 | **Event log 탭**에서 드라이버 응답 없음 이벤트(KB: `Driver_Not_Responding`)와 이벤트 JSON 상세, log4j의 `paused the JVM process ... because of GC` 경고 | Databricks 문서(이벤트는 60일 보관, CSV 내보내기), Databricks KB |
| 힙 밖 메모리가 얼마나 늘었나 | **Metrics 탭**에서 `JVM heap usage`(실제 사용, 용량, 최대 한도)와 `Container memory`(사용, file cache, 한도)를 같은 시간 축에 놓고, 두 그래프의 차이가 언제부터 벌어졌는지 봅니다 | Databricks 문서(컴퓨트 메트릭) |
| 어떤 단계에서 메모리가 늘었나 | 같은 시간대의 Spark 메트릭(`Total shuffle read/write`, 활성 태스크 수)과 **Spark UI**의 해당 스테이지(셔플 읽기·쓰기 크기, spill)를 대조해, 메모리가 오르기 시작한 시점에 어떤 스테이지가 돌았는지 봅니다 | Databricks 문서(Spark 메트릭), Spark UI 항목 구성은 확인 필요 |
| 힙 밖 메모리의 정체(네이티브, direct, Python) | 메트릭만으로는 어렵습니다. JVM Native Memory Tracking(`-XX:NativeMemoryTracking`)이나 프로세스별 메모리(노드에서 `top`/`ps`) 같은 도구가 필요합니다 | 일반 지식, 이 글에서 문서로 확인하지 못함 (확인 필요) |
| 쓰기가 원인인지 셔플이 원인인지 | 변수를 하나씩 바꿔 재현: 싱글 노드에서 `repartition`만 제거, 또는 `repartition`은 두고 멀티 노드로만 변경해 비교 | 제안 |

- 메트릭 화면은 최근 30일을, 이벤트 로그는 60일을 보관합니다. 지금 보지 않으면 사라지므로 **먼저 CSV로 내려받아 두는 것**이 안전합니다. 차트마다 Download CSV가 있습니다.
- 드라이버 로그를 클러스터 종료 후에도 보려면 컴퓨트에 **로그 전달(log delivery) 위치**를 설정해야 합니다. 이번 건에서 이미 설정되어 있었는지는 확인하지 못했습니다.
- 메트릭 화면의 기본값은 전체 노드 평균이고, 노드별 보기가 따로 있습니다. 싱글 노드는 노드가 하나라 평균과 개별 값이 같습니다.

싱글 노드 클러스터는 Databricks 문서 기준으로 "**드라이버가 마스터와 워커를 겸하고 워커 노드가 없는**" 구성이고, 논리 코어 수에서 드라이버용 1개를 뺀 만큼의 익스큐터 스레드를 한 노드 안에서 돌립니다. 그래서 전체 데이터를 섞는 셔플, 쓰기 태스크, 드라이버 작업이 **같은 노드의 메모리와 디스크를 나눠 씁니다.** 앞 장의 "셔플 데이터는 드라이버를 거치지 않는다"는 설명은 워커가 따로 있는 멀티 노드 기준이고, 싱글 노드에서는 드라이버 노드가 곧 워커라서 "셔플하면 드라이버 메모리가 찬다"는 경험과 겹칠 수 있습니다. 문서에는 "대규모 데이터 처리는 싱글 노드 자원을 소진시키므로 멀티 노드를 권장한다"고 적혀 있습니다.

효과가 있었던 이유에 대한 가설입니다. 어느 것도 직접 확인하지 못했습니다. (확인 필요)

| 가설 | 내용 |
|---|---|
| 전체 셔플의 메모리 부담 | `repartition(n)`이 전체 데이터를 셔플하면서 태스크당 입력이 커졌거나 spill이 늘어 OOM. 제거하면 셔플 자체가 없어짐 |
| 싱글 노드의 자원 한계 | 한 노드에서 셔플과 여러 쓰기 태스크가 메모리를 같이 써서 부담이 컸고, 노드가 늘면서 분산됨 |
| 두 변경의 조합 | 셔플을 없앤 것과 노드를 늘린 것이 함께 작용 |

`repartition`을 빼면 **파일 크기를 직접 조절하던 수단이 사라지므로**, 소스 파티션이 큰 경우에는 사례 1의 파트 한도 에러가 날 수 있습니다. 이때 `maxRecordsPerFile`을 안전장치로 두는 방법이 있습니다. 원인을 분리하려면 멀티 노드에서 `repartition`을 켠 경우와 끈 경우를 비교하면 됩니다.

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

### repartition을 쓸 때의 메모리 주의

`repartition(n)`은 데이터 **전체를 셔플**합니다. 이 글의 테이블처럼 500GB가 넘는 LOB 데이터라면 셔플 비용이 만만치 않습니다.

| 질문 | 내용 | 근거 |
|---|---|---|
| 셔플 데이터가 드라이버 메모리를 채우는가 | **워커가 따로 있는 멀티 노드 기준입니다. 싱글 노드(사례 2)에서는 드라이버 노드가 곧 워커라서 이 구분이 적용되지 않고, 셔플 버퍼도 같은 노드 메모리를 씁니다.** 멀티 노드에서 셔플은 **익스큐터 사이**에서 데이터를 복사합니다. map 태스크 결과는 메모리에 두다가 안 들어가면 정렬해 **디스크 파일**로 쓰고, reduce 태스크가 그 블록을 읽습니다. 데이터 본체는 드라이버를 거치지 않습니다 | Spark RDD 가이드 (Shuffle operations) |
| 그럼 드라이버 OOM은 언제 나는가 | `collect()`처럼 결과를 드라이버로 모을 때(`spark.driver.maxResultSize`로 보호), 큰 테이블을 드라이버로 모아 broadcast할 때, 로컬 데이터를 `createDataFrame`으로 올릴 때 등. 태스크가 매우 많을 때 드라이버가 들고 있는 map 출력 정보(메타데이터)가 늘 수는 있으나 이 영향은 직접 확인하지 못했습니다 (확인 필요) | Spark 설정 문서, 이 블로그의 driver OOM 글 |
| 셔플로 OOM이 날 수 있는가 | **익스큐터** 쪽에서 날 수 있습니다. 셔플 연산은 태스크 안에서 해시 테이블 등 자료구조를 만들 수 있고, 한 태스크의 입력이 너무 크면 `OutOfMemoryError`가 나며, 공식 튜닝 문서의 처방은 **병렬도를 늘려 태스크당 입력을 줄이는 것**입니다. 메모리에 안 들어가면 디스크로 spill하면서 디스크 I/O와 GC가 늘어납니다 | Spark 튜닝 가이드, RDD 가이드 |
| 디스크 | 셔플은 중간 파일을 로컬 디스크에 많이 만들고(`spark.local.dir`), 오래 유지되면 디스크를 많이 쓸 수 있습니다. 전체 데이터를 셔플하면 워커 로컬 디스크 여유도 확인해야 합니다 | Spark RDD 가이드 |

- 그래서 `n`을 너무 **작게** 잡으면 파티션 하나가 커져서 익스큐터 OOM이나 spill이 늘고, 파일도 다시 커집니다. 한 행이 큰 BLOB 컬럼은 행 하나도 메모리에 올려야 해서 더 민감합니다.
- 컬럼을 지정한 `repartition(col)`은 해시로 나누므로 값이 쏠리면 특정 파티션이 커집니다. 파일 크기를 맞추는 용도라면 컬럼 없이 `repartition(n)`을 쓰는 편이 낫습니다. 실행 계획에 `RoundRobinPartitioning(n)`으로 나오며 행을 고르게 나눕니다.
- **셔플 자체를 피하는 쪽**이 더 안전할 수 있습니다. 읽는 쪽(JDBC `numPartitions`)에서 처음부터 태스크당 데이터를 작게 나누고, 쓰는 쪽은 `maxRecordsPerFile`로 파일 상한을 두는 방식입니다. 이 경우 전체 데이터를 다시 섞지 않습니다.
- `n` 값은 설명용 숫자가 아니라, 전체 용량 ÷ 목표 파티션 크기에서 출발해 Spark UI의 셔플 읽기·spill 지표로 확인하면서 조정하는 것이 안전합니다.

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
| 셔플은 익스큐터 간 이동과 디스크 spill, 드라이버 OOM 원인은 collect 등 | 공식 문서 (직접 테스트 아님) | Spark RDD 가이드, 튜닝 가이드, 설정 문서 |
| 태스크당 입력이 크면 OOM, 처방은 병렬도 증가 | 공식 문서 (직접 테스트 아님) | Spark 튜닝 가이드 |
| 사례 2에서 에러 직전 JVM heap 한도 44.91GB 중 약 30GB, 노드 Memory 한도 57.39GB 중 51.61GB(file cache 4.85GB), 메모리 그래프는 15GB에서 54GB 근처까지 지속 상승 | 직접 확인(메트릭) | 시각은 기록해 두지 않았습니다. 환경은 DBR 16.4, `m5d.4xlarge`. 사용률과 힙 밖 약 21~22GB는 위 값에서 계산한 것 |
| 힙이 한도에 못 미쳤는데 종료된 것은 노드 메모리 한도 초과와 맞는다는 해석 | 추정 | 드라이버 로그를 확인하지 못했고, 이벤트 로그의 exit code가 1이라 강제 종료로 단정할 수 없음 (확인 필요) |
| 이벤트 로그 "Driver down cause: driver state change (exit code: 1)" | 직접 확인(이벤트 로그) | 시각은 기록해 두지 않았습니다. 이 문구와 exit code의 공식 설명은 찾지 못했고, 커뮤니티 글만 있음 (공식 아님, 확인 필요) |
| 드라이버 메모리 병목이 이 메시지의 일반 원인, 메모리를 늘려도 반복되면 GC 문제 가능 | 공식 KB (직접 테스트 아님) | Databricks KB: Driver is temporarily unavailable, Spark driver unexpected stop and restart |
| 사례 2: 다른 대용량 테이블(500GB 미만)에서 OOM, `repartition` 제거와 싱글→멀티 노드(worker 2대) 변경 후 처리 성공 | 직접 확인(업무 경험) | 두 변경을 동시에 적용해 분리하지 못했고, `n` 값, 드라이버 로그는 기록해 두지 않았습니다. 환경은 싱글 노드, DBR 16.4, `m5d.4xlarge`. 에러 메시지는 "The driver has been killed unexpectedly" |
| 싱글 노드는 드라이버가 마스터와 워커를 겸하고 워커 노드가 없음 | 공식 문서 (직접 테스트 아님) | Databricks Compute configuration 문서 |
| `m5d.4xlarge`는 vCPU 16개, 메모리 64GiB, NVMe SSD 2 x 300GB | 공식 문서 (직접 테스트 아님) | AWS EC2 인스턴스 타입 문서 |
| 사례 1: `maxRecordsPerFile=3000000` 적용 후 적재 성공 | 직접 확인(업무 경험) | 싱글 노드, DBR 16.4, `m5d.4xlarge`. 행 수와 파일 크기는 따로 기록해 두지 않았습니다 |
| 테이블이 500GB를 넘고 LOB 컬럼이 2개라는 점 | 제 판단과 업무 경험 | 정확한 크기는 측정 기록 없음 |
| LOB 때문에 단일 파일이 커졌다는 인과 | 추정 | 파일 크기를 직접 측정하지 못함 (확인 필요) |
| 파트 크기 기본값, Spark에 바이트 기준 분할 설정이 없다는 점 | 확인하지 못함 | 문서에서 찾지 못했을 뿐이며 단정하지 않음 (확인 필요) |

# 9. 한 줄 정리

이 에러는 테이블이 커서가 아니라 **한 태스크가 쓰는 Parquet 파일 하나가 S3 멀티파트 한도(파트 10,000개)를 넘어서** 난 것이고, `maxRecordsPerFile`은 파일 크기를 행 수로 간접 제한해 피한 방법이므로 LOB처럼 행 크기가 들쭉날쭉한 테이블에서는 태스크당 데이터를 줄이는 방법(파티션 늘리기, Optimized writes)을 함께 보는 편이 안전합니다.
