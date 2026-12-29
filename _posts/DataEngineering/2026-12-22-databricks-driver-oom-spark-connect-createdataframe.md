---
title:  "[DE/Databricks] createDataFrame으로 반복 적재할 때 driver OOM (Spark Connect)"
excerpt: "외부 소스에서 받은 list를 구간마다 createDataFrame으로 올려 Delta에 append하는 작업이 driver OOM으로 죽는 상황. 확인된 사실, 추정, 우회 설계를 구분해 정리"

categories:
  - Databricks
tags:
  - [Spark Connect, Driver OOM, createDataFrame, Standard Compute, Unity Catalog Volume]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-driver-oom-spark-connect-createdataframe/

date: 2026-12-22
last_modified_at: 2026-12-29
---

공식 문서, Databricks KB, Apache Spark 소스를 확인해 정리했습니다. (확인일: 2026-12-22) 원인 일부는 직접 확인하지 못한 추정이며, 해당 부분에 따로 표시했습니다.    
[Standard compute 제한](https://docs.databricks.com/aws/en/compute/standard-limitations) · [Spark Connect와 Spark Classic 비교](https://docs.databricks.com/aws/en/spark/connect-vs-classic) · [Databricks Runtime 릴리스 노트](https://docs.databricks.com/aws/en/release-notes/runtime/) · [Spark 설정](https://spark.apache.org/docs/latest/configuration.html) · [KB: Driver is temporarily unavailable](https://kb.databricks.com/jobs/driver-unavailable) · [KB: 드라이버 예기치 않은 중지와 재시작](https://kb.databricks.com/cloud/apache-spark-driver-failing-with-unexpected-stop-and-restart-message)
{: .notice--warning}

# 1. 상황

외부 소스(REST API, DB 커서, RFC 같은 Python 클라이언트)에서 데이터를 구간 단위로 받아 Delta 테이블에 append하는 작업입니다.

1. 구간 하나를 Python `list[dict]`로 받는다.
2. `spark.createDataFrame(data, schema)`로 DataFrame을 만든다.
3. Delta에 append한다.
4. 구간 수만큼 반복한다.

클러스터는 표준 접근 모드(`USER_ISOLATION`)의 job cluster이고, 노트북은 Spark Connect로 동작합니다.

# 2. 증상

- `The spark driver has been killed unexpectedly ... ran out of memory or exhausted other resources`
- `SparkConnectGrpcException: RESOURCE_EXHAUSTED ... Java heap space`

작업이 몇십 번 잘 돌다가 어느 반복에서 갑자기 죽는 형태입니다. driver 프로세스가 재시작되므로 코드의 `try/except` 재시도는 실행되지 못합니다.

# 3. 확인된 사실

| 항목 | 내용 | 근거 |
|---|---|---|
| driver는 1대 | worker를 늘려도 driver 메모리는 늘지 않음 | Databricks KB |
| 가장 쉬운 조치 | driver 노드 타입 상향. `collect()`, `toPandas()` 같은 driver 집중 연산과 Python 단독 로직도 원인 후보로 안내 | Databricks KB (Driver is temporarily unavailable) |
| 메모리를 늘려도 안 될 때 | GC 문제일 수 있음. log4j의 GC 경고, 전체 GC 메시지로 확인 | Databricks KB (드라이버 예기치 않은 중지) |
| Spark Connect 사용처 | standard compute(DBR 14.3+), serverless, Databricks Connect, 파이프라인 | Spark Connect 비교 문서 |
| standard compute 제한 | `createDataFrame`으로 로컬 데이터를 만들 때 **row 크기**가 128MB를 넘지 못함, RDD API 미지원 | Standard compute 제한 문서 |
| verifySchema | 기본값 True. pandas+Arrow나 `pyarrow.Table` 입력에서는 효과 없음 | PySpark `createDataFrame` 문서 |

128MB 제한은 문서 문장이 "row sizes cannot exceed 128MB"입니다. 전체 데이터 크기 제한이라고 읽으면 안 됩니다. 반복당 수십 MB여도 이 제한에는 걸리지 않으면서 다른 경로로 메모리를 쓸 수 있습니다.

# 4. Spark Connect가 로컬 데이터를 보내는 방식

Apache Spark의 Python Connect 클라이언트 소스(`pyspark/sql/connect/session.py`)에서 확인한 흐름입니다.

1. `createDataFrame`은 로컬 데이터를 Arrow 테이블로 만든다.
2. Arrow 테이블 크기가 `spark.sql.session.localRelationCacheThreshold` 이상이면 서버에 **캐시용 청크로 업로드**(`ChunkedCachedLocalRelation`)하고, 미만이면 요청에 직접 담는다(`LocalRelation`).
3. 캐시 경로에는 전체 크기 상한(`spark.sql.session.localRelationSizeLimit`, 내부 설정, 기본 3GiB)이 있고, 넘으면 `LOCAL_RELATION_SIZE_LIMIT_EXCEEDED`로 실패한다.

청크로 나눈 업로드와 크기 상한은 **Spark 4.1.0부터**입니다. Spark 3.5.x와 4.0.0은 나누지 않고 `CachedLocalRelation` 하나로 올리며 이 상한 설정이 없습니다. (소스 코드 기준)

임계값 기본값은 Spark 버전에 따라 다릅니다.

| Spark 버전 | `localRelationCacheThreshold` 기본값 | 대응하는 Databricks Runtime |
|---|---|---|
| 3.5.x | 64MB (67108864) | 14.3 LTS, 15.4 LTS (3.5.0), 16.4 LTS (3.5.2) |
| 4.0.0 | 64MB | 17.3 LTS |
| 4.1.0 이후 | **1MiB** (1048576), 청크 크기 설정 추가 | 18 LTS (4.1.0) |

- 기본값은 Apache Spark 공식 설정 문서의 버전별 페이지, 대응 표는 Databricks Runtime 릴리스 노트 기준입니다. Databricks가 이 값을 다르게 덮어쓰는지는 확인하지 못했습니다. (확인 필요)
- 따라서 "64MB 이상이면 캐시 경로"라는 설명은 **DBR 17.3 LTS 이하**에만 해당합니다. DBR 18 LTS(Spark 4.1.0) 이상이면 1MiB만 넘어도 캐시 경로를 탈 것으로 보입니다. (소스와 문서 기준, 직접 테스트 아님)

# 5. 확인하지 못한 원인 (추정)

아래는 확정된 원인이 아닙니다.

| 추정 | 상태 |
|---|---|
| 서버가 캐시한 로컬 데이터가 반복마다 해제되지 않고 JVM heap에 쌓인다 | Spark 3.5.2 소스에서는 **세션을 정리할 때** 해제한다. 다만 저장 수준이 `MEMORY_AND_DISK_SER`라 메모리가 모자라면 디스크로 내려갈 수 있어, heap에 계속 쌓인다고 단정할 수는 없다. Databricks가 이 동작을 바꿨는지는 모른다 |
| 반복당 크기가 캐시 임계값을 넘으면 누적이 심해진다 | 임계값 초과 시 캐시 경로를 타는 것까지는 확인. 누적 정도는 추정 |
| 청크를 반으로 줄였더니 오히려 더 일찍 죽었다 (10만 건×34회에서 실패, 5만 건×48회에서 실패) | 내가 본 관측 두 점. "반복당 고정 비용 + 건수 비례 비용"으로 해석했지만 두 점뿐이라 거친 추정 |
| 특정 DBR 유지보수 릴리스(16.4.37→16.4.38) 변경이 원인 | 유지보수 업데이트 문서에서 해당 항목을 찾지 못함. 두 실행의 데이터 양도 달라 비교 불가 |

그래서 "청크를 줄이세요"를 기본 처방으로 삼으면 안 됩니다. 누적 패턴이라면 반복 횟수가 늘어 역효과가 날 수 있습니다.

# 6. 기각한 가설

| 가설 | 결과 |
|---|---|
| 컬럼 순서 추출 함수가 전체 데이터를 복사한다 | 첫 행 key만 읽어서 문제 없음 |
| transform(select/withColumn) 단계가 메모리를 많이 쓴다 | lazy 연산이라 해당 없음 |
| 스키마가 있을 때 dict를 tuple로 바꾸면 메모리가 크게 준다 | 효과 작음 |

# 7. 메모리가 쓰이는 지점

| 위치 | 내용 | 청크를 줄이면 |
|---|---|---|
| A. Python 프로세스 | 소스 응답 전체(구간 단위). 클러스터 모드와 무관하고 처리가 끝날 때까지 상주 | 소스 호출 단위에 달려 있어 변하지 않음 |
| B. Python 변환·직렬화 복사본 | 청크 크기에 비례 | 줄어듦 |
| C. driver JVM (Spark Connect 서버) | 받은 로컬 데이터 보관·캐시, write 처리 | 누적되면 효과 불분명 |

driver 메모리는 A + B + C의 합이고, C가 누적될 수 있다는 점이 문제입니다. Python 클라이언트 호출은 스트리밍 없이 결과 전체를 메모리에 올리는 경우가 많아 A도 구간 크기만큼 상주합니다.

# 8. 개선

## 8-1. 변경 전 (로컬 list → createDataFrame)

```python
for start, end in ranges:
    data = client.fetch(start, end)            # list[dict], Python 메모리 A
    df = spark.createDataFrame(data, schema)   # driver로 업로드, 서버 쪽 C
    df.write.mode("append").saveAsTable("SALES.ORDERS")
```

## 8-2. 변경 후 (Volume에 파일로 저장 후 spark.read)

```python
import gc, json

for start, end in ranges:
    data = client.fetch(start, end)
    path = f"/Volumes/main/staging/landing/orders/{start}_{end}.json"
    with open(path, "w") as f:                  # 로컬 데이터를 서버로 보내지 않음
        for row in data:
            f.write(json.dumps(row, ensure_ascii=False, default=str) + "\n")
    del data
    gc.collect()                                # 다음 응답과 동시에 상주하지 않게

    (spark.read.schema(schema).json(path)
          .write.mode("append").saveAsTable("SALES.ORDERS"))
```

- 로컬 데이터가 gRPC로 올라가지 않고, 서버가 Volume 파일을 직접 읽습니다.
- 어디까지나 구조상 합리적인 우회이며, 이 변경만으로 OOM이 사라지는지는 분리해서 확인하지 못했습니다. (아래 9절 참고)

## 8-3. 함께 챙길 것

| 항목 | 내용 |
|---|---|
| 재시도 | 소스 연결을 `close` 후 다시 맺는다(끊어진 연결로 모든 재시도가 실패하는 것 방지) |
| 중복 방지 | 구간 기준 delete 후 insert 또는 `MERGE`로 idempotent하게 만든다 |
| 불필요한 `persist/unpersist` | 한 번만 쓰는 DataFrame이면 제거 |
| driver 노드 타입 | KB가 권하는 가장 쉬운 조치. 상향 |
| 구간 크기 | 소스 호출 단위는 행 수와 1:1이 아닐 수 있으므로 로그의 실제 행수로 맞춤 |

# 9. 접근 모드 변경(USER_ISOLATION → SINGLE_USER)

제 경우에는 접근 모드를 `SINGLE_USER`로 바꾸고 `single_user_name`을 지정한 뒤, 위 코드 변경과 함께 적용하자 성공했습니다. 하지만 **클러스터 변경과 코드 변경을 동시에 적용**해서 어느 쪽이 결정적이었는지는 분리하지 못했습니다.

- Dedicated(`SINGLE_USER`)가 Spark Classic으로 동작한다는 명시적 문장은 확인하지 못했습니다. Spark Connect 비교 문서의 사용처 목록에 dedicated는 없지만, 없다고 해서 사용하지 않는다는 뜻은 아닙니다. (확인 필요)
- 따라서 "Dedicated로 바꾸면 해결된다"고 단정할 수 없습니다.
- 바꾼다면 run-as 사용자의 Unity Catalog 권한과 Secret 접근 권한을 확인해야 합니다.

# 10. 진단 방법

| 방법 | 내용 |
|---|---|
| 단계별 메모리 로그 | `psutil`로 Python RSS와 노드 가용 메모리를 소스 응답 직후, `createDataFrame` 직후, write 직후에 출력 |
| 성공 run과 실패 run 비교표 | 반복당 행수, 컬럼 수, 행당 바이트, 반복당 대략 크기(임계값 대비) |
| 단일 변수 실험 | 같은 데이터로 접근 모드만 바꿔 비교 |
| 오류 구분 | driver 로그와 event log에서 JVM `Java heap space`인지 Python `MemoryError`인지 확인 |
| GC 확인 | driver log4j의 GC 경고, stdout의 전체 GC 메시지 |

# 11. 상황별 선택

| 상황 | 선택 |
|---|---|
| 반복당 데이터가 작고(수 MB) 안정적 | 기존 `createDataFrame` 유지, 노드 타입 여유 확보 |
| 반복 누적 후 죽는 패턴 | Volume 파일 경유로 변경, 접근 모드는 단일 변수로 따로 실험 |
| 노드를 키워도 계속 재시작 | GC 로그 확인, 한 번에 올리는 데이터 줄이기 |
| 소스 호출 결과가 한 번에 매우 큼 | A(Python 메모리) 쪽이 병목일 수 있으니 소스 호출 단위부터 줄이기 |

# 12. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| driver 1대, 노드 상향, GC 점검 | 공식 KB (직접 테스트 아님) | Databricks KB 두 문서 |
| standard compute에서 Spark Connect 사용, row 128MB 제한 | 공식 문서 (직접 테스트 아님) | Standard compute 제한, Spark Connect 비교 문서 |
| 캐시 경로와 크기 상한 | Apache Spark 소스 (직접 테스트 아님) | `pyspark/sql/connect/session.py`, `SQLConf.scala` (master 기준) |
| 임계값 64MB→1MiB, 버전별 기본값 | 공식 문서 | Spark 3.5.0, 4.0.0, 4.1.0, latest 설정 문서 |
| DBR↔Spark 대응 | 공식 문서 | Databricks Runtime 릴리스 노트 |
| 반복 누적과 청크 축소 역효과 | 직접 확인(실제 로그, 두 점뿐) | 10만×34회와 5만×48회 실패. 원인은 추정 |
| 접근 모드+코드 변경 후 성공 | 직접 확인(업무 경험) | 두 변경을 동시에 적용해서 분리하지 못했습니다. DBR 버전, 노드 타입, 컬럼 수는 따로 남겨 두지 않았습니다 |
| SPARK-42585, 53917, 55047 설명 | 확인하지 못함 | JIRA에 접근하지 못해 소스 코드로만 확인 (확인 필요) |
| 16.4.37→16.4.38 변경 영향 | 확인하지 못함 | 유지보수 업데이트 문서에서 해당 항목 없음 (확인 필요) |

# 13. 한 줄 정리

`createDataFrame`으로 로컬 데이터를 반복해서 올리면 Spark Connect 서버 쪽에 부담이 쌓일 수 있고, 청크를 줄이는 것보다 Volume 파일 경유와 driver 사양·GC 확인이 더 근거 있는 방향이지만, 누적 원인과 접근 모드의 효과는 아직 분리해서 확인하지 못했습니다.
