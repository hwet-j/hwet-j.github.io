---
title:  "[DE/저장 포맷] 데이터 압축 코덱 비교와 선택 기준: Zstd, Snappy, Gzip, Bzip2, LZ4 외"
excerpt: "압축 코덱을 고를 때 보는 세 가지(압축률, 속도, 분할 가능성)를 정리하고, LZ4·Zstd·Snappy·Gzip·Bzip2와 Brotli·XZ·LZO·ZIP을 비교한 뒤 상황별 Best Practice를 정리"

categories:
  - DataEngineering
tags:
  - [Compression, Parquet, Zstandard, Snappy, Gzip, Performance]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/data-compression-codecs-splittability/

date: 2026-12-31
last_modified_at: 2027-01-01
---

공식 문서를 확인하고 로컬에서 측정해 정리했습니다. (확인일: 2026-12-31)    
[Spark Configuration](https://spark.apache.org/docs/latest/configuration.html) · [Spark Parquet](https://spark.apache.org/docs/latest/sql-data-sources-parquet.html) · [Databricks Table properties](https://docs.databricks.com/aws/en/tables/table-properties) · [Athena 데이터 최적화](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html) · [Zstandard](https://github.com/facebook/zstd)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- 글에 나오는 측정 수치는 모두 아래 환경에서 직접 실행한 결과이고, 실행 이미지는 출력 내용을 그대로 옮긴 것입니다. 클러스터나 S3에서 잰 값이 아니므로 코덱끼리 비교하는 용도로만 봐 주세요.
- 파티셔닝, Liquid Clustering까지 포함한 조회 성능 전체 그림은 [테이블 조회 성능 정리](/dataengineering/table-read-performance-layout-and-compression/) 글에 있습니다. 이 글은 그중 **압축**만 자세히 다룹니다.

![테스트 환경: Ubuntu 24.04, 4코어, 메모리 15.7GiB, Python 3.13.18, Spark 4.3.0](/assets/images/compression-codecs/test-environment.png)

# 1. 압축은 무엇을 맞바꾸는 일인가

데이터를 압축하면 저장 공간과 읽고 보내는 양이 줄어듭니다. 대신 압축하고 푸는 데 CPU를 씁니다. 코덱(압축 방식)을 고를 때는 세 가지를 봅니다.

| 기준 | 질문 | 영향 |
|---|---|---|
| 압축률 | 얼마나 작아지나 | 저장 비용, 스토리지와 네트워크 I/O |
| 속도 | 압축하고 푸는 데 얼마나 걸리나 | CPU 사용량, 처리 시간 |
| 분할 가능성 | 큰 파일 하나를 여러 태스크가 나눠 읽을 수 있나 | 병렬 처리 |

세 번째는 놓치기 쉽지만, 분산 처리에서는 차이가 가장 크게 나기도 합니다.

# 2. 분할 가능성 (Splittability)

Spark 같은 분산 처리 시스템은 큰 파일을 여러 조각으로 나눠 동시에 읽습니다. 그런데 Gzip으로 통째로 압축한 파일은 **처음부터 순서대로 풀어야** 해서 중간부터 읽을 수 없습니다.

100GB짜리 `.csv.gz` 파일 하나가 있다면, 클러스터에 코어가 수백 개 있어도 **태스크 하나**가 전부 읽습니다. 나머지 코어는 기다립니다.

## 2-1. 통째로 압축한 것과 안에서 압축한 것은 다르다

같은 Gzip이라도 **어디에 적용했는지**에 따라 결과가 다릅니다.

| 방식 | 예 | 나눠 읽기 |
|---|---|---|
| 텍스트 파일을 통째로 압축 | `orders.csv.gz`, `orders.json.zst` | Spark 기본 구성에서는 Bzip2만 가능 |
| Parquet, ORC, Avro 내부에서 압축 | `orders.gz.parquet`, `orders.snappy.parquet` | **가능** |

Parquet은 파일을 row group으로 나누고, 그 안의 페이지 단위로 압축합니다. 그래서 Gzip이나 Snappy처럼 그 자체로는 나눌 수 없는 코덱을 써도 row group 단위로 나눠 읽을 수 있습니다. 다만 row group이 하나뿐인 파일은 나눌 곳이 없습니다.

반대로 **이미 만든 Parquet 파일을 다시 gzip으로 감싸면** 이 장점이 사라집니다. BigQuery는 이렇게 감싼 Parquet, ORC, Avro 파일의 적재를 지원하지 않습니다.

## 2-2. 직접 확인한 결과

같은 CSV(400만 행)를 압축 방식만 바꿔 Spark로 읽었습니다.

| 파일 | 크기 | 파티션 수 | 읽는 시간 |
|---|---|---|---|
| `t.csv` (압축 없음) | 338.9MB | 11 | 1.1 ~ 2.2초 |
| `t.csv.gz` | 75.3MB | **1** | 3.7 ~ 4.7초 |
| `t.csv.bz2` | 54.8MB | 4 | 4.9 ~ 6.0초 |

![압축 방식별 파티션 수와 읽는 시간 실행 결과](/assets/images/compression-codecs/split-test.png)

- Gzip은 파일이 커도 파티션이 1개였습니다.
- Bzip2는 나뉘었지만 푸는 속도가 느려서, 4코어로 나눠 읽고도 Gzip보다 오래 걸렸습니다. **나눌 수 있다고 해서 빠른 것은 아닙니다.** 코어가 더 많으면 결과가 달라질 수 있습니다.

# 3. 코덱별 특징

## 3-1. 압축은 어떻게 작아지나

대부분의 코덱은 두 단계의 조합입니다.

1. **반복 찾기:** 앞에 나온 내용이 다시 나오면, 내용 대신 "몇 글자 앞에서 몇 글자를 복사하라"고 적습니다. (LZ77 계열)
2. **짧은 부호로 바꾸기:** 자주 나오는 값에는 짧은 부호를, 드문 값에는 긴 부호를 줍니다. (엔트로피 부호화)

예를 들어 `PAID,PAID,PAID,`는 1단계에서 `PAID,` + "5글자 앞에서 10글자 복사"가 됩니다.

| 코덱 | 반복 찾기 | 짧은 부호 | 결과 |
|---|---|---|---|
| LZ4, Snappy | O | X | 매우 빠르지만 덜 작아짐 |
| Gzip, Zstd, Brotli | O | O | 더 작아지지만 CPU를 더 씀 |

LZ4와 Snappy가 빠른 이유는 **2단계를 아예 하지 않기 때문**입니다. Zstd는 2단계까지 하면서도 그 단계를 빠르게 만들어 균형을 잡았습니다. Bzip2는 글자 순서를 바꿔 비슷한 것끼리 모으는 다른 방식(Burrows-Wheeler)을 씁니다.

## 3-2. 한눈에 비교

약 60MB의 CSV를 한 스레드로 압축하고 푼 결과입니다. 속도는 4번 반복한 값의 중앙값이고, 이미지는 그중 한 번의 출력입니다. 압축률은 원본을 압축 크기로 나눈 값이라 클수록 작아졌다는 뜻입니다.

| 코덱 | 압축률 | 압축 속도 | 해제 속도 | 텍스트 파일 분할 |
|---|---|---|---|---|
| LZ4 | 2.83 | 560 MB/s | 1,268 MB/s | 불가능 |
| Snappy | 2.80 | 577 MB/s | 825 MB/s | 불가능 |
| Zstd 레벨 1 | 4.48 | 480 MB/s | 1,213 MB/s | 불가능 |
| Zstd 레벨 3 (기본값) | 4.17 | 244 MB/s | 916 MB/s | 불가능 |
| Zstd 레벨 9 | 4.75 | 48 MB/s | 774 MB/s | 불가능 |
| Zstd 레벨 19 | 5.58 | 약 1 MB/s | 741 MB/s | 불가능 |
| Gzip 레벨 6 | 4.51 | 52 MB/s | 366 MB/s | 불가능 |
| Brotli 레벨 1 | 4.18 | 312 MB/s | 431 MB/s | 불가능 |
| Brotli 레벨 5 | 4.63 | 43 MB/s | 472 MB/s | 불가능 |
| XZ 레벨 1 | 4.82 | 16 MB/s | 118 MB/s | 불가능 |
| XZ 레벨 6 | 6.27 | 약 1 MB/s | 98 MB/s | 불가능 |
| Bzip2 레벨 9 | 6.20 | 16 MB/s | 33 MB/s | **가능** |

![코덱별 압축률과 속도 실행 결과](/assets/images/compression-codecs/codec-speed-test.png)

- **Zstd 레벨 1은 Gzip과 비슷한 크기를 약 9배 빠르게** 만들었습니다.
- 푸는 속도는 LZ4와 Zstd 레벨 1이 비슷하게 가장 빨랐습니다. Zstandard README의 벤치마크(LZ4 3,850 MB/s, Zstd 레벨 1 1,550 MB/s)만큼 LZ4가 앞서지는 않았습니다. Python 라이브러리로 쟀고 CPU와 데이터도 달라서일 수 있습니다. (추정)
- Zstd는 레벨을 올리면 압축은 급격히 느려지지만 푸는 속도는 그만큼 느려지지 않습니다. 레벨 19의 압축 속도는 레벨 1의 수백 분의 1인데, 푸는 속도는 약 60%였습니다. 공식 문서도 푸는 속도는 레벨과 관계없이 비슷하다고 설명합니다.
- 레벨 3이 레벨 1보다 덜 줄었습니다. Zstd 문서도 데이터에 따라 레벨이 오를 때마다 꼭 좋아지지는 않는다고 설명합니다. 그래서 자기 데이터로 재 봐야 합니다.

## 3-3. LZ4

**푸는 속도를 가장 중요하게 만든 코덱**입니다. Zstd를 처음 만든 Yann Collet이 만들었고, 오픈소스로 공개되어 있습니다.

- **원리:** 앞의 64KB 안에서 반복되는 부분을 찾아 "여기서 복사"로 바꿉니다. 풀 때는 적힌 대로 복사만 하면 되어서 매우 빠릅니다.
- **장점:** 문서는 코어 하나에서 초당 수 GB를 풀고, 멀티코어에서는 메모리 속도 한계에 이른다고 설명합니다.
- **단점:** 압축률은 Snappy와 비슷하게 낮습니다.
- **어울리는 곳:** 잠깐 쓰고 버리는 데이터. **Spark의 셔플, 브로드캐스트, 직렬화된 RDD 캐시의 기본 코덱**입니다.

이름이 비슷한 것이 여러 개 있어 헷갈리기 쉽습니다.

| 이름 | 무엇인가 |
|---|---|
| LZ4 | 기본 방식. 압축과 해제가 모두 빠름 |
| LZ4 HC | 압축에 시간을 더 써서 더 작게 만드는 방식. 푸는 속도는 같음 (이번 측정: 압축률 3.52, 압축 32 MB/s) |
| Parquet의 `LZ4` | 구현마다 달라 호환성 문제가 있던 예전 코덱. **사용 중단(deprecated)** |
| Parquet의 `LZ4_RAW` | 위 문제를 고친 코덱. Parquet에 LZ4를 쓴다면 이것을 선택 |

## 3-4. Zstandard (Zstd)

Meta(당시 Facebook)가 공개한 코덱으로, 압축률과 속도의 균형이 좋습니다.

- **장점:** Gzip 수준의 압축률을 훨씬 빠르게 냅니다. 레벨을 1~22로 조절할 수 있고, 더 빠른 음수 레벨도 있습니다.
- **단점:** 오래된 시스템에서는 읽지 못할 수 있습니다. 20 이상의 레벨은 압축할 때도, 풀 때도 메모리를 더 씁니다.
- **어울리는 곳:** 데이터 레이크와 웨어하우스의 Parquet, ORC, Iceberg 테이블

## 3-5. Snappy

Google이 만든 코덱으로, 문서에 **최대 압축이 아니라 매우 빠른 속도와 적당한 압축률이 목표**라고 적혀 있습니다.

- **장점:** 압축과 해제가 빠르고 CPU를 적게 씁니다. Parquet에서 오래 쓰여 호환성이 좋습니다.
- **단점:** Zstd나 Gzip보다 파일이 큽니다.
- **어울리는 곳:** 호환성이 중요한 Parquet, CPU가 부족한 작업, Kafka 메시지

## 3-6. Gzip

웹과 리눅스에서 오래 쓰인 표준입니다.

- **장점:** 거의 모든 시스템이 읽을 수 있고 압축률도 좋습니다.
- **단점:** 압축이 느리고, 통째로 압축한 텍스트 파일은 나눠 읽을 수 없습니다.
- **어울리는 곳:** 외부 시스템과 주고받는 파일, 작은 CSV·JSON, 로그 백업

## 3-7. Bzip2

- **장점:** 압축률이 높고, 텍스트 파일을 통째로 압축해도 **나눠 읽을 수 있습니다.** 블록 경계를 찾을 수 있는 구조라서, Hadoop과 Spark가 분할 가능한 코덱으로 처리합니다.
- **단점:** 압축도 해제도 매우 느립니다. 이번 측정에서 해제 속도는 Zstd의 20분의 1에서 40분의 1 수준이었습니다.
- **어울리는 곳:** 거의 읽지 않는 텍스트 원본의 장기 보관. 다시 읽을 일이 있다면 Parquet + Zstd가 대체로 낫습니다.

## 3-8. 그 밖의 압축 형식

| 형식 | 무엇인가 | 장점 | 단점 | 만나는 곳 |
|---|---|---|---|---|
| Brotli | Google이 공개한 코덱 | Gzip과 비슷한 속도로 더 작게 압축 | Zstd보다 푸는 속도가 느림 | 웹 페이지 전송, 일부 Parquet |
| XZ (LZMA2) | 압축률을 우선하는 형식 | 매우 작게 압축. Bzip2보다 훨씬 빨리 풀림 | 높은 레벨은 매우 느리고 메모리를 많이 씀 | 리눅스 배포 파일, 장기 보관, Avro |
| LZO | 속도 위주의 오래된 코덱 | 압축과 해제가 빠름 | 별도 라이브러리가 필요한 경우가 많음 | 예전 Hadoop 환경의 파일 |
| Deflate, zlib | Gzip의 바탕이 되는 방식과 형식 | Gzip과 같은 압축률 | Gzip과 같은 한계 | Avro(Deflate), ORC(zlib) |
| ZIP | 여러 파일을 묶는 **보관 형식** | 윈도우 등 어디서나 열림 | Spark가 바로 읽지 못함 | 외부에서 받은 파일 |
| TAR | 여러 파일을 하나로 **묶기만** 하는 형식 | 폴더 구조 유지 | 압축 기능이 없어 `.tar.gz`처럼 함께 씀 | 서버 백업, 배포 파일 |

- **Deflate, zlib, Gzip, ZIP의 관계:** Deflate가 압축 방식이고, zlib과 Gzip은 그것을 감싼 형식입니다. ZIP도 안에서 주로 Deflate를 씁니다. 그래서 압축률이 비슷합니다. 이번 측정에서 zlib과 Gzip의 압축률은 4.51로 같았습니다.
- 새로 만드는 분석용 데이터에 LZO나 XZ를 고를 이유는 많지 않습니다. 대부분 **이미 있는 파일을 읽을 때** 만나게 됩니다.

## 3-9. 인코딩은 압축과 다르다

Parquet은 코덱으로 압축하기 **전에** 컬럼 값을 먼저 짧게 바꿉니다. 이것을 인코딩이라고 합니다.

| 인코딩 | 하는 일 | 예 |
|---|---|---|
| 딕셔너리 | 반복되는 값을 번호로 바꿈 | `PAID`, `SHIPPED` → 0, 1 |
| RLE (Run Length) | 연속된 같은 값을 개수로 적음 | 0이 1,000번 → "0 × 1000" |
| Delta | 앞 값과의 차이만 적음 | 1001, 1002, 1003 → +1, +1 |

컬럼별로 비슷한 값이 모여 있어 효과가 좋습니다. 이번 데이터도 CSV 338.9MB가 **압축 없는 Parquet만으로 264.5MB**가 되었고, 여기에 Zstd를 더해 64.0MB가 되었습니다.

# 4. 제품별 기본값

"무엇을 쓰고 있는지"는 설정하지 않았을 때의 기본값에 달려 있습니다.

| 대상 | 기본 코덱 |
|---|---|
| Spark로 쓰는 Parquet | Snappy |
| Spark로 쓰는 ORC | Zstd (4.0부터, 이전에는 Snappy) |
| Spark로 쓰는 Avro | Snappy |
| Spark 셔플, 브로드캐스트, 직렬화된 RDD 캐시 | LZ4 |
| Databricks Unity Catalog 관리형 테이블 (DBR 16.0 이상에서 생성) | Zstd |
| Apache Iceberg의 Parquet | Zstd |
| Athena Hive 테이블의 Parquet | Gzip |
| Kafka 프로듀서 | 압축 안 함 (`none`) |

- 새로 만드는 테이블은 Zstd로 옮겨 가는 흐름이지만, **오픈소스 Spark의 Parquet 기본값은 아직 Snappy**입니다.
- Databricks에서도 예전에 만든 테이블은 기존 코덱을 그대로 씁니다.

# 5. Best Practice (2026-12-31 기준)

## 5-1. 분석용 테이블은 Parquet + Zstd로 시작한다

Parquet으로 저장하고 코덱은 Zstd를 기본으로 둡니다. 같은 데이터를 Parquet으로 저장하고 전체를 읽은 결과입니다. (Spark를 4번 새로 띄워 3회씩 측정, 이미지는 그중 한 번)

| 코덱 | 파일 크기 | 쓰는 시간 | 읽는 시간 |
|---|---|---|---|
| 압축 없음 | 264.5MB | 2.3 ~ 3.0초 | 0.41 ~ 0.58초 |
| Snappy | 114.2MB | 2.2 ~ 3.0초 | 0.84 ~ 1.37초 |
| LZ4_RAW | 114.5MB | 2.6 ~ 3.0초 | 0.73 ~ 1.11초 |
| Gzip | 67.9MB | 9.8 ~ 12.9초 | 1.07 ~ 1.48초 |
| **Zstd** | **64.0MB** | 2.7 ~ 3.2초 | 0.81 ~ 0.97초 |

![Parquet 코덱별 파일 크기와 시간 실행 결과](/assets/images/compression-codecs/parquet-codec-test.png)

Zstd는 Snappy보다 파일이 **약 44% 작았고**, 쓰고 읽는 시간은 비슷했습니다. 로컬 디스크에서 잰 값이라, 네트워크로 읽는 S3에서는 파일이 작은 쪽이 더 유리할 수 있습니다. 이 부분은 측정하지 않았습니다.

표에서 압축 없음이 두 배쯤 빨리 읽힌 것은 **대부분 병렬도 차이**입니다. 압축 없음은 row group이 2개라 데이터를 읽는 태스크도 2개까지 나뉘고, 나머지는 1개뿐입니다. 코어 하나로 다시 재면 차이가 작아집니다.

| 코덱 | 코어 1개로 읽는 시간 (중앙값) |
|---|---|
| 압축 없음 | 0.84초 |
| LZ4_RAW | 0.93초 |
| Zstd | 0.96초 |
| Snappy | 0.97초 |
| Gzip | 1.29초 |

![코어 하나로 읽은 Parquet 코덱별 시간](/assets/images/compression-codecs/parquet-single-core.png)

```python
# 변경 전: 지정하지 않으면 Spark 기본값인 Snappy
df.write.parquet("s3://my-bucket/orders/")

# 변경 후: 이 쓰기에만 적용
df.write.option("compression", "zstd").parquet("s3://my-bucket/orders/")

# 또는 세션 전체에 적용
spark.conf.set("spark.sql.parquet.compression.codec", "zstd")
```

## 5-2. 원본 CSV·JSON은 받자마자 Parquet이나 Delta로 바꾼다

큰 `.csv.gz` 파일을 계속 다시 읽는 구조가 가장 비효율적입니다. 처음 한 번만 느리게 읽고, 이후에는 나눠 읽을 수 있는 포맷을 씁니다.

```python
# 변경 전: 조회할 때마다 태스크 하나가 파일 전체를 푼다
df = spark.read.option("header", True).csv("/Volumes/main/raw/orders.csv.gz")

# 변경 후: 한 번 읽어 나눠 저장하고, 이후에는 테이블을 읽는다
(spark.read.option("header", True).csv("/Volumes/main/raw/orders.csv.gz")
    .repartition(32)
    .write.saveAsTable("sales.orders"))
```

`repartition(32)`는 이어지는 쓰기를 병렬로 하려는 것이고, **Gzip을 읽는 단계는 여전히 태스크 하나**입니다. 32는 데이터 크기와 코어 수에 맞춰 바꿉니다.

## 5-3. Gzip을 써야 한다면 파일을 여러 개로 나눠 받는다

파일 하나는 나눌 수 없지만, 파일이 여러 개면 파일마다 태스크가 붙습니다. 보내는 쪽에 하나의 큰 파일 대신 비슷한 크기의 여러 파일을 요청합니다.

- Redshift는 압축 후 **1MB~1GB**의 비슷한 크기로 나누고, 파일 수를 클러스터 슬라이스 수의 배수로 맞추라고 안내합니다.
- BigQuery는 Gzip CSV를 병렬로 읽지 못합니다. 네트워크가 느리면 압축하고, 적재 속도가 중요하고 대역폭이 충분하면 압축하지 말라고 안내합니다.
- 반대로 너무 잘게 나누면 작은 파일 문제가 생깁니다.

## 5-4. 압축 레벨은 기본값에서 시작한다

- 자주 쓰는 테이블은 기본 레벨(parquet-java와 Athena 모두 3)로 둡니다.
- **한 번 쓰고 오래 보관하며 여러 번 읽는** 데이터만 레벨을 올려 봅니다. 푸는 속도는 압축만큼 느려지지 않아 읽는 쪽 부담이 작습니다.
- 이번 측정에서 레벨 19는 레벨 3보다 25%가량 작았지만 압축 속도가 200분의 1 이하였습니다. 중간 레벨부터 시험합니다.

## 5-5. 셔플 코덱은 병목을 확인한 뒤 바꾼다

기본값 LZ4로 충분한 경우가 많습니다. 셔플 양이 많아 **디스크나 네트워크가 병목**이고 CPU에 여유가 있을 때 Zstd를 시험합니다.

```text
spark.io.compression.codec        zstd
spark.io.compression.zstd.level   1
```

이 설정은 클러스터를 시작할 때 넣습니다. Parquet 코덱 설정(`spark.sql.parquet.compression.codec`)과는 별개입니다.

## 5-6. 기존 테이블은 코덱만 바꿔서는 작아지지 않는다

설정은 **앞으로 쓰는 파일**에만 적용됩니다. Databricks에서는 기존 파일까지 다시 압축하는 명령을 따로 실행합니다.

```sql
ALTER TABLE sales.orders SET TBLPROPERTIES ('delta.parquet.compression.codec' = 'ZSTD');
OPTIMIZE sales.orders FULL;
```

전체 파일을 다시 쓰는 작업이라 큰 테이블은 비용을 먼저 확인합니다. DBR 16.0 이상에서 쓸 수 있습니다.

## 5-7. 바꾸기 전에 읽는 쪽을 모두 확인한다

Spark는 읽을 수 있어도 오래된 BI 도구나 다른 엔진이 Zstd를 못 읽을 수 있습니다. 파일을 직접 읽는 시스템을 모두 확인하고, 하나라도 지원하지 않으면 Snappy로 둡니다.

# 6. 상황별 선택

| 상황 | 추천 | 이유 |
|---|---|---|
| 데이터 레이크, 웨어하우스 테이블 | Parquet + Zstd | 크기와 속도의 균형 |
| 오래된 시스템도 읽는 Parquet | Parquet + Snappy | 호환성 |
| Spark 셔플, 직렬화된 RDD 캐시 | LZ4 (기본값) | 빠른 압축과 해제 |
| Kafka 메시지 | LZ4, Snappy, Zstd 중 측정해 선택 | 압축은 배치 단위라 배치가 클수록 효과가 큼 |
| 외부에서 ZIP, XZ로 받은 파일 | 먼저 풀고 Parquet이나 Delta로 저장 | Spark가 바로 읽으면 깨진 데이터가 됨 |
| 외부 기관과 주고받는 파일 | Gzip, 여러 파일로 분할 | 어디서나 읽을 수 있음 |
| 거의 안 읽는 장기 보관 | Parquet + Zstd 높은 레벨 | 작고, 다시 읽을 때도 빠름 |
| 텍스트 원본 그대로 장기 보관 | Bzip2 또는 나눠 압축한 Gzip | Bzip2는 작고 분할 가능하지만 매우 느림 |

# 7. 주의할 점

## 7-1. Spark는 `.zip`과 `.xz`를 오류 없이 잘못 읽는다

정상 CSV 1,000행을 압축해 Spark로 읽어 본 결과입니다.

| 파일 | 읽은 행 수 | 결과 |
|---|---|---|
| `a.csv.zst` | 1,000 | 정상 (Spark 4.3.0) |
| `a.csv.zip` | 9 | **오류 없이 깨진 글자** |
| `a.csv.xz` | 7 | **오류 없이 깨진 글자** |

![zst, zip, xz 파일을 Spark로 읽은 실행 결과](/assets/images/compression-codecs/zip-xz-read-test.png)

`.zst`는 버전을 확인해야 합니다. Spark 4.0.1 기본 설치에서는 같은 파일이 `native zStandard library not available` 오류로 실패했습니다. 오류가 나므로 깨진 값이 조용히 들어가지는 않습니다.

모르는 형식은 압축된 내용을 그대로 텍스트로 읽기 때문입니다. Job은 성공으로 끝나므로 **행 수를 확인하지 않으면 놓칩니다.** ZIP은 먼저 풀고 읽습니다. Databricks 문서도 `unzip`으로 푼 뒤 읽으라고 안내합니다.

```python
import zipfile

# 변경 전: 오류 없이 깨진 데이터가 읽힌다
df = spark.read.csv("/Volumes/main/raw/orders.zip")

# 변경 후: 먼저 풀고 읽는다
with zipfile.ZipFile("/Volumes/main/raw/orders.zip") as z:
    z.extractall("/Volumes/main/raw/orders/")
df = spark.read.csv("/Volumes/main/raw/orders/")
```

## 7-2. 설정에 이름이 있어도 바로 쓸 수 있는 것은 아니다

Spark의 Parquet 코덱 목록에는 `brotli`와 `lzo`도 있지만, 기본 설치한 Spark 4.3.0에서는 둘 다 쓰기에 실패했습니다. Brotli는 문서에도 별도 코덱을 설치해야 한다고 적혀 있습니다.

## 7-3. 그 밖에

- **압축률은 데이터에 따라 크게 다릅니다.** 반복되는 문자열이 많으면 잘 줄고, 이미 압축된 이미지나 무작위 값은 거의 줄지 않습니다.
- **정렬이나 클러스터링도 압축률에 영향을 줍니다.** 비슷한 값이 모이면 같은 코덱으로도 더 작아질 수 있습니다. 이번에 측정하지는 않았습니다.
- 확장자로 압축 방식을 알아내는 도구가 많습니다. Athena는 `.GZ` 같은 **대문자 확장자를 인식하지 못합니다.**

# 8. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 파일별 파티션 수와 읽는 시간, Parquet 코덱별 크기와 시간 | 직접 테스트 (로컬) | PySpark 4.3.0, `local[4]`, 4코어·메모리 15.7GiB(위 환경 캡처), 임의로 만든 주문 데이터 400만 행·6개 컬럼, `maxPartitionBytes` 32MB, Spark를 4번 새로 띄워 각 3회(코어 1개 읽기는 3번 띄워 각 5회). Parquet은 파일 1개로 저장. 클러스터와 S3에서는 측정하지 않음 |
| `.zip`, `.xz`, `.zst` 읽기, Parquet `brotli`·`lzo` 쓰기 실패 | 직접 테스트 (로컬) | PySpark 4.3.0 기본 설치, 1,000행 CSV. `.zst`는 4.0.1 기본 설치에서도 시험. Databricks에서는 확인하지 않음 |
| 압축 원리(반복 찾기, 부호화) | 공식 문서 | LZ4·Snappy 형식 문서, Zstandard·Brotli README, Athena의 Gzip·Bzip2 설명 |
| Brotli, XZ, LZO, zlib의 특징 | 공식 문서 + 직접 테스트 | 각 프로젝트 README, Athena 압축 포맷. LZO의 속도는 재지 않음 |
| ZIP이 주로 Deflate를 쓴다는 점, TAR의 역할, 형식별로 만나는 곳 | 일반 지식 | 공식 문서로 확인하지 않음 (확인 필요) |
| Parquet 인코딩 | 공식 문서 | parquet-format `Encodings.md` |
| 코덱별 압축률과 속도 | 직접 테스트 (로컬) | 위 CSV의 앞 60MB, Python 3.13(zstandard 0.26.0, lz4 4.4.5, python-snappy 0.7.3, brotli 1.2.1, 표준 라이브러리 gzip·bz2), 한 스레드, 압축 1회·해제 3회 중 가장 빠른 값을 4번 반복해 중앙값 사용. 다시 재면 속도가 달라질 수 있음 |
| Bzip2만 텍스트 파일 분할 가능 | 공식 소스 코드 + 직접 테스트 | Hadoop `BZip2Codec`, Spark `FileFormat.scala`. Gzip과 Bzip2는 직접 확인, 나머지는 코드 기준 |
| Gzip 분할 불가와 파일 나누기 권장 | 공식 문서 | AWS Glue 튜닝 가이드, Redshift, BigQuery, Athena 문서 |
| Zstd 레벨, 해제 속도 유지 | 공식 문서 + 직접 테스트 | Zstandard README와 명령어 문서 |
| Snappy, LZ4의 설계 목표 | 공식 문서 | 각 프로젝트 README |
| Parquet의 `LZ4` 사용 중단 | 공식 문서 | parquet-format `Compression.md` |
| 제품별 기본값 | 공식 문서 | Spark 설정·마이그레이션 문서와 소스, Databricks 릴리스 노트(2025-10-21), Iceberg, Athena, Kafka 소스 |
| `OPTIMIZE FULL`로 재압축 | 공식 문서 (직접 테스트 아님) | Databricks Table properties |
| S3에서 작은 파일이 더 유리할 수 있음, 셔플 코덱 전환 기준, 상황별 추천 | 추정(의견) | 문서와 측정 결과에서 끌어낸 판단 |

# 9. 한 줄 정리

분석용 테이블은 **Parquet + Zstd**로 시작하고, 큰 텍스트 파일을 **통째로 Gzip 하나로 압축해 두지 않으며**, 기본값을 바꿀 때는 자기 데이터로 재 본 뒤 읽는 쪽의 지원 여부까지 확인합니다.

## 🔗 참고

- [Spark: ORC 기본 코덱 변경 (Migration Guide)](https://spark.apache.org/docs/latest/sql-migration-guide.html)
- [Databricks: 관리형 테이블 기본 압축 Zstd 전환 (2025-10-21)](https://docs.databricks.com/aws/en/release-notes/product/2025/october)
- [AWS Glue for Spark: 태스크 병렬화](https://docs.aws.amazon.com/prescriptive-guidance/latest/tuning-aws-glue-for-apache-spark/parallelize-tasks.html)
- [Amazon Redshift: 데이터 파일 적재](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-use-multiple-files.html)
- [BigQuery: 압축 데이터와 비압축 데이터 적재](https://docs.cloud.google.com/bigquery/docs/batch-loading-data)
- [Athena 압축 포맷](https://docs.aws.amazon.com/athena/latest/ug/compression-formats.html)
- [Parquet 압축 코덱 명세](https://github.com/apache/parquet-format/blob/master/Compression.md)
- [Parquet 인코딩 명세](https://github.com/apache/parquet-format/blob/master/Encodings.md)
- [Databricks: ZIP 파일 읽기](https://docs.databricks.com/aws/en/files/unzip-files)
- [LZ4](https://github.com/lz4/lz4) · [Brotli](https://github.com/google/brotli) · [XZ Utils](https://github.com/tukaani-project/xz) · [Snappy](https://github.com/google/snappy)
