---
title:  "[DE/Databricks] 테이블 조회 성능 정리: 파티셔닝, Z-order, Liquid Clustering, 압축 형식(Snappy/zstd)"
excerpt: "조회가 빨라지는 원리를 '읽을 파일 수를 줄이는 것'과 '읽는 바이트를 줄이는 것'으로 나누고, 파티셔닝, Z-order, Liquid Clustering, 데이터 스키핑, OPTIMIZE, 압축 코덱을 한 줄기로 정리"

categories:
  - Databricks
tags:
  - [Delta Lake, Data Layout, Data Skipping, Compression, Parquet]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/table-read-performance-layout-and-compression/

date: 2026-12-22
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-22) 직접 테스트한 수치는 이 글에 없습니다.    
[Liquid clustering](https://docs.databricks.com/aws/en/delta/clustering) · [When to partition tables](https://docs.databricks.com/aws/en/tables/partitions) · [Data skipping](https://docs.databricks.com/aws/en/delta/data-skipping) · [Optimize data file layout](https://docs.databricks.com/aws/en/delta/optimize) · [Control data file size](https://docs.databricks.com/aws/en/delta/tune-file-size) · [Table properties reference](https://docs.databricks.com/aws/en/tables/table-properties) · [OPTIMIZE (SQL)](https://docs.databricks.com/aws/en/sql/language-manual/delta-optimize) · [Spark Parquet 설정](https://spark.apache.org/docs/latest/sql-data-sources-parquet.html)
{: .notice--warning}

# 0. 이 글을 읽기 전에

개별 용어는 이미 따로 정리해 둔 글이 있어서, 이 글은 **전체 지도**만 그립니다.

- [테이블 파티셔닝](/dataengineering/term-table-partitioning/) · [Liquid Clustering](/dataengineering/term-liquid-clustering/) · [OPTIMIZE](/dataengineering/term-optimize/) · [VACUUM](/dataengineering/term-vacuum/) · [Deletion Vectors](/dataengineering/term-deletion-vectors/)

# 1. 큰 그림: 조회가 빨라지는 길은 두 가지

테이블 조회 시간은 크게 "몇 개의 파일을 여는가"와 "연 파일에서 몇 바이트를 읽고 푸는가"로 나뉩니다.

| 축 | 목표 | 관련 기술 |
|---|---|---|
| 1. 읽을 **파일 수**를 줄인다 | 필터에 안 맞는 파일은 열지도 않기 | 파티셔닝, Z-order, Liquid Clustering, 데이터 스키핑(통계) |
| 2. 파일의 **상태**를 좋게 한다 | 너무 작거나 큰 파일, 삭제된 행 때문에 느려지지 않게 | OPTIMIZE, 자동 압축(auto compaction), 최적화 쓰기, 파일 크기 자동 조정, Deletion Vectors |
| 3. 연 파일에서 읽는 **바이트와 CPU**를 줄인다 | 저장 크기와 압축 해제 비용의 균형 | 압축 코덱(Snappy, zstd 등), Parquet 형식 버전 |

저는 압축 형식을 Snappy에서 zstd로, 파티셔닝을 Liquid Clustering으로 바꿔 본 적이 있습니다. 정리해 보니 zstd는 3번 축, Liquid Clustering은 1번 축이었습니다. 둘은 서로 다른 문제를 푸는 도구라서, 하나를 바꾼다고 다른 쪽 효과가 대신 생기지는 않습니다. 그동안 두 가지를 대략적으로만 알고 있었는데, 이번에 공식 문서로 경계를 다시 나눠 봤습니다.

# 2. 1번 축: 읽을 파일 수를 줄이는 기술

## 2-1. 모든 것의 바탕: 데이터 스키핑(파일별 통계)

- Delta·관리형 Iceberg 테이블은 쓸 때 **파일별 통계**(컬럼별 최솟값, 최댓값, null 개수, 전체 행 수)를 자동 수집하고, 조회 시 이 통계로 관련 없는 파일을 건너뜁니다.
- 기본값으로 **테이블 스키마의 앞 32개 컬럼**에 통계를 수집합니다. Unity Catalog 관리형 테이블은 predictive optimization이 자주 필터되는 추가 컬럼까지 선택해 수집합니다. 설정하려면 `dataSkippingNumIndexedCols`, `dataSkippingStatsColumns`(DBR 13.3 LTS 이상)를 씁니다.
- 통계로는 **텍스트의 단어·부분 문자열 검색**을 건너뛸 수 없습니다. (공식 문서가 별도로 안내)

아래 세 가지(파티셔닝, Z-order, Liquid Clustering)는 모두 **"비슷한 값을 같은 파일에 모아서 파일별 최솟값·최댓값 범위가 좁아지게" 만드는 방법**입니다. 범위가 좁을수록 건너뛸 파일이 많아집니다.

## 2-2. 세 방식 비교

| 항목 | 파티셔닝 | Z-order | Liquid Clustering |
|---|---|---|---|
| 방식 | 컬럼 값별 **디렉터리**로 물리적으로 분리 | `OPTIMIZE ... ZORDER BY`로 다차원 정렬 | `CLUSTER BY`로 키 기준 증분 정리 |
| 적용 시점 | 쓸 때 | `OPTIMIZE` 실행 때 | 쓸 때(임계 크기 이상일 때)와 `OPTIMIZE` |
| 키 변경 | 전체 재작성이 필요할 수 있음 | 실행할 때마다 컬럼 지정 가능 | `ALTER TABLE ... CLUSTER BY`로 변경, 기존 데이터는 안 다시 씀 |
| 카디널리티 | 낮거나 알려진 값에 적합 | 높은 카디널리티 가능 | 낮은/높은 카디널리티 모두 가능 |
| 서로 함께 사용 | Z-order와는 가능(파티션 안에서만 동작) | 파티션과 가능, Liquid Clustering과는 **불가** | 파티셔닝, Z-order와 **불가** |
| 공식 권장 | 대부분 테이블에 불필요 | 신규 테이블은 Liquid Clustering 권장 | **모든 신규 테이블 권장** |

Z-order의 특징은 OPTIMIZE 문서에 다음처럼 나옵니다.

- bin-packing(단순 파일 병합)은 **멱등**이지만 Z-order는 멱등이 아니고 **증분**으로 동작합니다. 방금 Z-order한 파티션에 새 데이터가 없으면 다시 실행해도 효과가 없습니다.
- 파티션 경계를 넘어 파일을 합칠 수 없어서 **Z-order는 파티션 안에서만** 일어납니다. 파티션 없는 테이블은 테이블 전체에서 합칠 수 있습니다.
- 통계가 수집된 컬럼이어야 Z-order 효과가 있습니다.

## 2-3. 파티셔닝 쪽 기준 (요약)

- 1 TB 미만이면 하지 않고, 1~100 TB는 Liquid Clustering, 100 TB 이상일 때만 파티셔닝을 비교 검토합니다. 파티션 하나는 **1 GB 이상**이어야 합니다.
- 파티션 없는 Delta 테이블은 **수집 시간 기준 클러스터링(ingestion time clustering)**이 자동 적용되어 날짜형 파티셔닝과 비슷한 효과를 냅니다. UPDATE·MERGE가 많아서 이 순서가 깨지면 수집 순서와 맞는 컬럼(이벤트 시각, 생성일)에 Liquid Clustering을 쓰라고 안내합니다.
- 자세한 기준은 [테이블 파티셔닝](/dataengineering/term-table-partitioning/)과 [Liquid Clustering](/dataengineering/term-liquid-clustering/) 글의 적용 기준 절에 정리했습니다.

# 3. 2번 축: 파일 상태를 좋게 하는 기술

| 기술 | 하는 일 | 비고 |
|---|---|---|
| OPTIMIZE | 작은 파일을 합치고, 클러스터링 키가 있으면 키 기준으로 재배치 | 파티션이 있으면 파티션 안에서 수행. Unity Catalog 관리형 테이블은 predictive optimization이 자동 실행 |
| 자동 압축 (auto compaction) | 쓰기 후 같은 파티션·테이블의 작은 파일을 병합 | 쓰기 클러스터에서 동기 실행. OPTIMIZE를 완전히 대체하지는 못함 |
| 최적화 쓰기 (optimized writes) | 쓸 때 파일 개수를 줄이도록 정리 | 설정은 `delta.autoOptimize.optimizeWrite` |
| 파일 크기 자동 조정 | 테이블 크기에 맞춰 목표 파일 크기를 자동 조절 | Unity Catalog 관리형 테이블에서는 수동 튜닝 권장이 적용되지 않음 |
| Deletion Vectors | 삭제·수정 시 파일을 다시 쓰지 않고 삭제 표시만 | 상세는 [Deletion Vectors](/dataengineering/term-deletion-vectors/) |
| VACUUM | 더는 참조되지 않는 오래된 파일 삭제 | 조회 성능보다는 저장 비용 관련. [VACUUM](/dataengineering/term-vacuum/) |

- 1 TB가 넘는 테이블은 자동 압축과 최적화 쓰기만으로 부족할 수 있어서 `OPTIMIZE`를 일정에 따라 실행하라고 안내합니다.
- `OPTIMIZE`의 출력 파일 크기는 `spark.databricks.delta.optimize.maxFileSize`(기본 1073741824, 1 GB)로 조절합니다.

# 4. 3번 축: 압축 형식 (Snappy, zstd 등)

## 4-1. 어디서 정해지는가

Delta 테이블의 데이터 파일은 Parquet이고, 압축은 **Parquet 파일 안의 컬럼 청크 단위**로 적용됩니다. 코덱은 쓰는 시점에 정해집니다.

| 우선순위 | 설정 | 비고 |
|---|---|---|
| 1 | 쓰기 옵션 `DataFrame.write.option("compression", "...")` | 테이블 속성보다 우선 |
| 2 | 테이블 속성 `parquet.compression.codec` (DBR 16.0 이상) | 이후의 모든 쓰기에 적용, 클러스터·세션 기본값을 덮어씀 |
| 3 | 세션 설정 `spark.sql.parquet.compression.codec` | Apache Spark 기본값은 **snappy** |

- 허용 값: Spark 문서 기준 `none, uncompressed, snappy, gzip, lzo, brotli, lz4, lz4_raw, zstd`. Databricks 테이블 속성 문서는 `ZSTD, SNAPPY, GZIP, LZ4, BROTLI`를 유효 값으로 쓰고 "형식에 따라 지원이 다르다"고 합니다.
- **기본값이 바뀐 점이 중요합니다.** Databricks 문서에 따르면 DBR 16.0 이상에서 만든 Unity Catalog 관리형 테이블의 기본값은 **ZSTD**이고, 테이블을 만들 때 `parquet.compression.codec`을 명시적으로 기록합니다. 새 외부 Delta 테이블은 `spark.databricks.delta.properties.defaults.parquet.compression.codec`로 정합니다. 반면 순수 Apache Spark의 기본값은 지금도 snappy입니다.
- 속성 이름은 Delta 테이블이면 **`delta.parquet.compression.codec`** 입니다. 테이블 속성 문서는 접두사를 뺀 이름(`parquet.compression.codec`)을 적고, Delta는 `delta.`, Iceberg는 `iceberg.`를 붙이라고 설명합니다. 이 속성은 DBR 16.0 이상에서 앞으로 쓰는 파일에 적용되고, 기존 파일은 `OPTIMIZE ... FULL`로 다시 압축합니다.

## 4-2. 코덱을 바꾸면 기존 파일은 어떻게 되는가

```sql
-- 이후 쓰기부터 zstd 적용 (기존 파일은 그대로)
ALTER TABLE SALES.ORDERS SET TBLPROPERTIES ('delta.parquet.compression.codec' = 'ZSTD');

-- 기존 파일까지 다시 압축
OPTIMIZE SALES.ORDERS FULL;
```

- 속성을 바꿔도 **기존 파일은 다시 쓰이지 않습니다.** 새로 쓰는 파일부터 새 코덱이 적용되어, 한 테이블 안에 Snappy 파일과 zstd 파일이 섞일 수 있습니다.
- 기존 데이터를 재압축하려면 `OPTIMIZE table_name FULL`을 실행합니다. (OPTIMIZE 문서) 큰 테이블에서는 전체를 다시 쓰는 작업이므로 시간과 비용을 먼저 가늠해야 합니다.
- Liquid Clustering이 켜진 테이블에서 `FULL`은 재클러스터링도 함께 수행하므로, 작업 범위가 압축 변경보다 넓습니다. (Liquid Clustering 문서)

## 4-3. 코덱 선택 감각

| 코덱 | 일반적으로 알려진 성향 | 비고 |
|---|---|---|
| Snappy | 압축·해제가 빠르고 CPU가 적게 들지만 압축률은 낮음 | Apache Spark 기본값 |
| zstd | 압축률이 높고 해제 속도도 빠른 편, 레벨 조정 가능 | DBR 16.0+ UC 관리형 테이블 기본값 |
| gzip | 압축률은 높지만 상대적으로 느림 | |
| lz4 | Snappy와 비슷하게 속도 위주 | |

- 위 표의 성향은 일반 지식이며, 이 글에서 Parquet 공식 사양이나 벤치마크로 확인하지 않았습니다. (확인 필요) 효과는 데이터(문자열 비율, 반복도)와 클러스터 사양에 따라 달라서, 같은 데이터로 직접 비교하는 편이 정확합니다.
- 압축률이 높아지면 **읽는 바이트(스토리지 I/O)가 줄어드는 대신 해제 CPU가 늘 수** 있습니다. 조회가 I/O에 묶이는지 CPU에 묶이는지에 따라 체감이 다릅니다. 이것도 일반 원리이며 이 글에서 측정하지 않았습니다. (확인 필요)
- `parquet.format.version`을 `2.12.0`으로 올리면 고급 인코딩, v2 데이터 페이지 헤더, INT64 timestamp가 켜져 조회 성능과 저장 크기에 도움이 될 수 있다고 문서가 설명합니다. 기본값은 `1.0.0`이고, 일부 OSS Iceberg 리더는 Parquet v2 인코딩을 지원하지 않을 수 있다고 합니다. 코덱과는 별개의 설정입니다.

# 5. 제가 해 본 두 가지를 지도 위에 올려 보면

| 제가 바꿔 본 것 | 축 | 바뀌는 것 | 바뀌지 않는 것 |
|---|---|---|---|
| Snappy → zstd | 3번 | 파일 크기(저장·읽는 바이트), 해제 CPU | 읽는 파일 개수. 기존 파일은 재압축하기 전까지 그대로 |
| 파티셔닝 → Liquid Clustering | 1번 | 필터 시 건너뛰는 파일 비율, 작은 파일 문제, 키 변경 유연성 | 압축 방식 |

- 그래서 둘을 같이 적용하면 효과가 합쳐질 것으로 보입니다. 다만 **어느 쪽이 얼마나 기여했는지**는 한 번에 같이 바꾸면 구분되지 않습니다. 다음에 바꿀 때는 하나씩 바꿔서 같은 쿼리로 측정해 보려고 합니다.
- 제가 바꿨을 때의 쿼리 시간과 크기 변화는 따로 기록해 두지 않아 이 글에 수치를 적지 않았습니다. 다음에는 전후 수치를 남겨 두려고 합니다.

# 6. 상황별 선택

| 상황 | 먼저 볼 것 |
|---|---|
| 특정 컬럼 필터가 느리다 | 그 컬럼에 통계가 있는지, Liquid Clustering 키로 지정했는지 |
| 작은 파일이 많다 | OPTIMIZE, 자동 압축, 최적화 쓰기, predictive optimization |
| UPDATE·DELETE 이후 느려졌다 | Deletion Vectors와 OPTIMIZE 상태 |
| 스토리지가 크고 읽기가 I/O 위주다 | 코덱(zstd), 기존 파일 재압축 필요 여부 |
| 파티션된 테이블을 유지하고 있다 | `REPLACE PARTITIONED BY WITH CLUSTER BY`(DBR 18.1 이상) 전환 검토 |
| Z-order를 쓰고 있다 | ZORDER 컬럼을 Liquid Clustering 키로 옮기는 방법 검토 (함께 쓸 수는 없음) |

# 7. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 통계 수집, 32개 컬럼, 텍스트 검색 제외 | 공식 문서 (직접 테스트 아님) | Data skipping 문서 |
| Z-order의 비멱등, 파티션 안 동작 | 공식 문서 (직접 테스트 아님) | OPTIMIZE 문서, 파티셔닝 문서 |
| 파티셔닝·Liquid Clustering 기준 | 공식 문서 (직접 테스트 아님) | Liquid clustering, Partitioning 문서 |
| 파일 크기 자동 조정, 자동 압축, 최적화 쓰기 | 공식 문서 (직접 테스트 아님) | Control data file size 문서 |
| 코덱 우선순위, DBR 16.0+ UC 관리형 기본값 ZSTD, 기존 파일 미재작성 | 공식 문서 (직접 테스트 아님) | Table properties reference, OPTIMIZE 문서 |
| Spark 기본값 snappy, 허용 코덱 | 공식 문서 | Spark Parquet 문서, `SQLConf.scala` |
| 코덱별 속도·압축률 성향, I/O·CPU 트레이드오프 | 일반 지식 | 이 글에서 확인하지 않음 (확인 필요) |
| Snappy→zstd, 파티셔닝→Liquid Clustering으로 바꿔 본 경험 | 직접 경험 (수치 기록 없음) | 업무에서 두 가지를 바꿔 본 적이 있지만 환경, 런타임 버전, 전후 수치는 남겨 두지 않았습니다 |
| 속성 이름은 `delta.parquet.compression.codec` | 공식 문서 | Table properties 문서의 접두사 설명 |

# 8. 한 줄 정리

조회 성능은 "읽을 파일 수(파티셔닝, Z-order, Liquid Clustering, 통계)", "파일 상태(OPTIMIZE, 자동 압축, Deletion Vectors)", "읽는 바이트와 CPU(압축 코덱)"의 세 축으로 나뉘고, Snappy→zstd는 세 번째, 파티셔닝→Liquid Clustering은 첫 번째 축이며 코덱을 바꿔도 기존 파일은 `OPTIMIZE FULL`을 해야 재압축됩니다.
