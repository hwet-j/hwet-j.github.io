---
title:  "[DE/Iceberg] Redshift 타임 트래블 쿼리와 Iceberg v2→v3 in-place 업그레이드"
excerpt: "Redshift의 AS OF TIMESTAMP 조회 제약과 동작 방식, Iceberg v3 업그레이드를 Redshift와 Databricks에서 하는 방법과 되돌릴 수 있는지 차이"

categories:
  - DataEngineering
tags:
  - [Apache Iceberg, Amazon Redshift, Time Travel, Snapshot, Deletion Vectors, Row Lineage]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/iceberg-time-travel-redshift-v3-upgrade/

date: 2026-12-11
last_modified_at: 2026-12-28
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11) 직접 테스트한 내용은 없습니다.    
[Redshift: Time travel queries on Iceberg tables](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-time-travel.html) · [Redshift: Iceberg v3 features](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-v3-features.html) · [Redshift: Querying Iceberg tables](https://docs.aws.amazon.com/redshift/latest/dg/querying-iceberg.html) · [Databricks: Iceberg v3](https://learn.microsoft.com/en-us/azure/databricks/iceberg/iceberg-v3)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- Delta의 삭제 벡터는 [Deletion Vectors](/dataengineering/term-deletion-vectors/), 행 식별은 [Row tracking](/dataengineering/term-row-tracking/) 글을 먼저 보면 Iceberg v3의 deletion vector, row lineage가 쉽게 읽힙니다.
- Iceberg 스펙 원문은 확인하지 않았고, AWS·Databricks 문서가 설명하는 범위만 정리했습니다.

# 1. 상황

S3 위의 Iceberg 테이블을 Redshift에서 조회하다 보면 두 가지가 궁금해집니다.

1. 어제 시점의 데이터와 지금을 비교하고 싶다. Redshift에서 타임 트래블이 되는가?
2. v2로 만든 기존 테이블을 다시 만들지 않고 v3로 올릴 수 있는가? 올리면 되돌릴 수 있는가?

# 2. Redshift 타임 트래블

## 2-1. 문법

```sql
SELECT ... FROM iceberg_schema.orders
AS OF TIMESTAMP { 'timestamp_literal' | (timestamp_expression) } [ [AS] alias ]
```

```sql
-- 현재, 1일 전, 7일 전 건수 비교
SELECT 'current' AS period, COUNT(*) AS order_count FROM iceberg_schema.orders
UNION ALL
SELECT '1 day ago', COUNT(*) FROM iceberg_schema.orders
  AS OF TIMESTAMP (CURRENT_TIMESTAMP - INTERVAL '1 day')
UNION ALL
SELECT '7 days ago', COUNT(*) FROM iceberg_schema.orders
  AS OF TIMESTAMP (CURRENT_TIMESTAMP - INTERVAL '7 days');
```

- 절은 **테이블 이름 바로 뒤**에만 쓸 수 있고, 그 테이블 참조에만 적용됩니다. 다른 테이블은 현재 상태로 읽습니다.
- 시점은 쿼리 실행 전에 **한 번** 결정됩니다.
- 타임존 없는 값은 세션 타임존으로 해석하므로, 같은 결과를 반복해서 얻으려면 **타임존이 포함된 고정 값**을 쓰라고 문서가 권고합니다(`CURRENT_TIMESTAMP`는 실행할 때마다 다른 시점).

## 2-2. 동작 방식

| 단계 | 내용 |
|---|---|
| 1 | Glue Data Catalog에서 테이블의 현재 metadata 파일을 찾음 |
| 2 | `snapshot-log`에서 요청 시점 **이전(포함)에 current가 된 가장 최근 항목**을 찾음 |
| 3 | `snapshots`에서 해당 스냅샷을 찾고, 스냅샷의 `schema-id`로 **그 시점의 스키마**를 사용 (없으면 현재 스키마) |

- 권한은 **과거 시점이 아니라 현재 기준**으로 검사하며, 추가 Glue·S3 권한은 필요 없습니다.
- 스냅샷이 만료(expire)되었거나, 요청 시점이 `snapshot-log` 첫 항목보다 이르면 **에러**입니다. 즉 얼마나 과거까지 볼 수 있는지는 **스냅샷 보존 정책**이 정합니다.

## 2-3. 제약 (문서 기준)

| 구분 | 제약 |
|---|---|
| 기준 | **timestamp만** 가능(스냅샷 ID와 `AS OF VERSION`은 지원하지 않는다고 문서에 명시), 미래 시점 불가 |
| 표현식 | 리터럴, 캐스트, 연산자, IMMUTABLE/STABLE 내장 함수만. 컬럼 참조, 서브쿼리, CASE/COALESCE, UDF, volatile 함수, 바인드 파라미터 불가. `GETDATE` 미지원 |
| 대상 | Glue Data Catalog의 Iceberg 테이블(Iceberg MV 포함). Redshift 네이티브 테이블·뷰는 불가 |
| 스키마 | 읽는 스냅샷의 스키마에 **struct/array/map 컬럼이 있으면 불가**(해당 컬럼을 select하지 않아도) |
| 거버넌스 | Lake Formation 관리 테이블(데이터 필터·컬럼 권한 포함, S3 Tables 카탈로그 포함) 불가, **데이터 공유**로 접근하는 테이블 불가 |
| SQL | 읽기 전용. DML·DDL·COPY·VACUUM·GRANT 대상에 사용 불가. 서브쿼리나 CTE 이름 뒤에는 불가(CTE 안의 테이블에 붙여야 함). 뷰·MV 정의 안에서 사용 불가 |
| Prepared statement | 시점은 PREPARE 시 고정되며, EXECUTE에서 다른 시점을 주면 에러 |

## 2-4. 문서의 모범 사례

- 보존 기간만큼만 스냅샷을 유지하고 오래된 것은 정기적으로 expire (스냅샷이 많으면 플래닝이 느려지고, 스냅샷만 참조하는 파일이 스토리지에 남음)
- 관련 쓰기는 한 트랜잭션으로 묶어 **하나의 스냅샷**으로 커밋
- 수개월~수년 이력은 스냅샷이 아니라 **테이블 안에 이력 컬럼**으로 보관
- 컴팩션 이전 스냅샷은 작은 파일이 많아 읽기가 느릴 수 있으므로 컴팩션을 정기 수행

# 3. Iceberg v3 in-place 업그레이드

## 3-1. Redshift에서

```sql
-- 기존 v2 테이블을 v3로
ALTER TABLE iceberg_schema.orders SET TABLE PROPERTIES ('format-version' = '3');
```

- **메타데이터만 바꾸는 작업**이며 기존 데이터 파일은 다시 쓰지 않습니다. v2의 positional delete 파일은 그대로 유효하고 읽을 때 적용됩니다.
- 업그레이드 **후 첫 쓰기**에서 테이블 전체의 row lineage 값이 생성되고, 이후 DELETE/UPDATE/MERGE 시 영향받는 데이터 파일의 v2 positional delete가 deletion vector로 합쳐집니다.
- 새 v3 테이블은 `TABLE PROPERTIES ('format-version'='3')`로 만들며, 지정하지 않으면 v2로 생성됩니다.
- **v3→v2 다운그레이드는 지원되지 않습니다**(문서 명시).

Redshift v3 제약(문서 기준):

| 항목 | 내용 |
|---|---|
| 지원 대상 | Redshift Serverless, RG 인스턴스를 쓰는 provisioned 클러스터만 |
| 데이터 타입 | struct, list, map, variant, geometry, geography, binary, uuid, time, timestamp_ns, timestamptz_ns, unknown 사용 불가. 복합 타입 읽기·쓰기 불가 |
| 기타 | equality delete를 포함한 v3 테이블 불가, v3 테이블에 대한 MV 생성 불가, 업그레이드 후 `timestamptz`가 `TIMESTAMPTZ`로 매핑되어 타임존 정보 포함 결과 반환 |

v3로 얻는 기능:

| 기능 | Redshift 문서 설명 |
|---|---|
| 기본값 | 리터럴 기본값만. 컬럼을 추가해도 데이터 파일을 다시 쓰지 않고 기존 파일은 기본값을 반환. CTAS는 기본값을 상속하지 않음 |
| Row lineage | `_row_id`, `_last_updated_sequence_number` 의사 컬럼. **SELECT \* 에 포함되지 않아** 명시해야 함. 업그레이드 전 데이터는 첫 쓰기 전까지 NULL |
| Deletion vector | 데이터 파일당 최대 1개의 압축 비트맵(Puffin 파일). v3 테이블에는 새 positional delete 파일을 추가할 수 없고 DV만 가능 |

## 3-2. Databricks(UC 관리형)에서

Databricks 문서 기준으로 Unity Catalog와 Databricks Runtime 18 LTS 이상이 필요합니다.

```sql
-- Iceberg 읽기를 켠 Delta 테이블
ALTER TABLE main.sales.orders SET TBLPROPERTIES (
  'delta.enableIcebergCompatV3' = 'true',
  'delta.enableIcebergCompatV2' = 'false'
);

-- 관리형 Iceberg 테이블
ALTER TABLE main.sales.orders SET TBLPROPERTIES ('format-version' = 3);
```

- 기존 Iceberg 테이블에 v3 기능(deletion vector, VARIANT, geo 컬럼)을 켜면 테이블이 v3로 업그레이드됩니다.
- **외부 Iceberg 엔진은 v3 관리형 테이블을 만들 수는 있어도 기존 테이블을 업그레이드할 수는 없습니다.**
- 문서가 안내한 다운그레이드: `RESTORE TABLE ... TO VERSION AS OF n` + `spark.databricks.delta.restore.protocolDowngradeAllowed=true`. 형식만 낮추는 것이 아니라 **업그레이드 이전 버전으로 되돌리는 것**이므로, 그 뒤에 쓴 데이터는 다시 적재해야 합니다.
- 제약: 초기 기본값, unknown 타입, 나노초 타임스탬프, 다중 인자 변환 미지원. 외부 클라이언트는 Iceberg REST 카탈로그로 equality delete 파일을 커밋할 수 없음.
- Databricks MV 문서는 UC 관리형 Iceberg 테이블에서 **증분 갱신 지원을 위해 v3를 권장**합니다.

# 4. 상황별 선택

| 상황 | 선택 |
|---|---|
| Redshift로 과거 시점 비교·재현 리포트 | 스냅샷 보존 기간을 먼저 확인하고, 타임존 포함 고정 timestamp 사용 |
| 테이블에 struct/array/map 컬럼 존재 | Redshift 타임 트래블 불가. 컬럼 구조를 바꾸거나 다른 엔진 사용 |
| Lake Formation, 데이터 공유 사용 | Redshift 타임 트래블 불가 |
| Redshift에서 v3 업그레이드 | **되돌릴 수 없으므로** 타입·MV·equality delete 제약을 먼저 확인 |
| Databricks 관리형 테이블 v3 | RESTORE로 다운그레이드 경로가 문서에 있으나, 프로퍼티·런타임 조건 확인 후 진행 |
| 한 테이블을 Redshift와 Databricks가 함께 사용 | 한쪽에서 올린 v3가 다른 쪽 엔진의 읽기·쓰기 제약에 걸리는지 확인 (확인 필요, 문서에 조합별 호환표 없음) |

# 5. 주의점

- 타임 트래블의 과거 시점 **권한은 현재 기준**입니다. 과거에 볼 수 있던 데이터라도 지금 권한이 없으면 읽을 수 없습니다.
- 스냅샷 expire와 컴팩션 정책이 곧 타임 트래블 범위입니다. 비용(스토리지)과 범위가 상충합니다.
- Redshift 문서는 `Python UDF` 지원 종료(2026-06-30)를 같은 페이지 상단에 공지하고 있으나 이 글의 주제와는 무관합니다.

# 6. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| AS OF TIMESTAMP 문법·제약·동작 방식·모범 사례 | 공식 문서 | Redshift 타임 트래블 페이지 (직접 테스트 아님) |
| Redshift v2→v3 업그레이드는 메타데이터 전용, 다운그레이드 불가, 타입 제약 | 공식 문서 | Redshift v3 features 페이지 (직접 테스트 아님) |
| Databricks v3 업그레이드 명령과 RESTORE 다운그레이드 | 공식 문서 | Databricks Iceberg v3 페이지 (직접 테스트 아님) |
| Iceberg 스펙 자체의 동작 | 확인 못함 | `iceberg.apache.org` 접근 불가 (확인 필요) |
| 엔진 간 v3 호환 조합 | 확인 못함 | 문서에 호환표 없음 (확인 필요) |

# 7. 한 줄 정리

Redshift 타임 트래블은 **timestamp 기준 읽기 전용**이며 복합 타입·Lake Formation·데이터 공유에서는 쓸 수 없고 범위는 스냅샷 보존이 정합니다. v2→v3 업그레이드는 Redshift에서 메타데이터만 바꾸지만 **되돌릴 수 없고**, Databricks는 RESTORE 경로가 문서에 있습니다.
