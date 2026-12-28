---
title:  "[기술동향/AWS] Amazon Redshift의 Iceberg 타임 트래블 쿼리(AS OF TIMESTAMP)"
excerpt: "Redshift에서 Glue Data Catalog의 Iceberg 테이블을 과거 시점으로 조회하는 기능. 문법, 동작 방식, 제약, Athena·Spark와 비교"

categories:
  - NewTech
tags:
  - [Tech Trends, Amazon Redshift, Apache Iceberg, Time Travel, Snapshot]

toc: true
toc_sticky: true
published: true
tech_vendor: AWS
tech_status: GA
permalink: /newtech/amazon-redshift-iceberg-time-travel/

date: 2026-12-11
last_modified_at: 2026-12-28
---

AWS 공식 문서를 확인해 정리했습니다. (확인일: 2026-12-20) 직접 테스트한 내용은 없습니다.    
[Redshift: Time travel queries on Iceberg tables](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-time-travel.html) · [Athena: Time travel and version travel queries](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg-time-travel-and-version-travel-queries.html)
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | Redshift SQL에서 `AS OF TIMESTAMP`로 Iceberg 테이블의 과거 스냅샷을 읽는다 |
| 상태 | 공식 문서가 일반 기능으로 설명 (Preview 표기는 확인하지 못함). 정식 발표 일자는 확인하지 못함 (확인 필요) |
| 대상 | AWS Glue Data Catalog의 Iceberg 테이블(Iceberg 구체화 뷰 포함) |
| 기준 | timestamp만 가능 (스냅샷 ID 지정은 **지원하지 않는다**고 문서에 명시) |
| 요금 | 확인하지 못함 |
| 확인일 | 2026-12-20 |

문법과 제약, v3 업그레이드까지 자세한 정리는 [Redshift 타임 트래블과 Iceberg v3 업그레이드](/dataengineering/iceberg-time-travel-redshift-v3-upgrade/) 글에 있습니다. 이 글은 동향 관점에서 요약하고 다른 엔진과 비교합니다.

# 2. 왜 나왔나

데이터 레이크의 Iceberg 테이블은 스냅샷 이력을 갖고 있지만, Redshift에서는 현재 상태만 읽을 수 있었습니다. 어제 기준 리포트 재현, 변경 전후 건수 비교, 잘못된 적재 확인 같은 작업은 Athena나 Spark로 옮겨서 해야 했습니다. 이 기능은 같은 작업을 Redshift SQL 안에서 하게 합니다.

# 3. 핵심 개념과 문법

```sql
SELECT * FROM iceberg_schema.orders
AS OF TIMESTAMP '2026-12-01 09:00:00+09';

SELECT COUNT(*) FROM iceberg_schema.orders
AS OF TIMESTAMP (CURRENT_TIMESTAMP - INTERVAL '1 day');
```

- 절은 테이블 이름 바로 뒤에 붙고 그 테이블 참조에만 적용됩니다.
- 시점은 쿼리 실행 전에 한 번 정해지며, 읽기 전용입니다.
- 타임존이 없는 값은 세션 타임존으로 해석됩니다. 반복 재현이 필요하면 타임존이 포함된 고정 값을 쓰라고 문서가 권고합니다.

# 4. 동작 방식

| 단계 | 내용 |
|---|---|
| 1 | Glue Data Catalog에서 현재 metadata 파일 확인 |
| 2 | `snapshot-log`에서 요청 시점 이전에 current였던 가장 최근 항목 선택 |
| 3 | 해당 스냅샷과 그 스냅샷의 `schema-id` 스키마로 읽기 |

- 얼마나 과거까지 볼 수 있는지는 **스냅샷 보존 정책**이 정합니다. 만료된 스냅샷이나 로그 첫 항목보다 이른 시점은 에러입니다.
- 권한은 과거가 아닌 현재 기준으로 검사됩니다.

# 5. 기존 기술과 비교

| 항목 | Redshift | Athena | Spark 4.3 |
|---|---|---|---|
| 시점 지정 | `AS OF TIMESTAMP` | `FOR TIMESTAMP AS OF` | 테이블 이름에 `@` 구문 (릴리스 노트 기준) |
| 스냅샷 ID 지정 | 지원하지 않음 | `FOR VERSION AS OF <snapshot id>` | 확인하지 못함 |
| 타임존 | 없으면 세션 타임존 | 없으면 UTC로 간주 | 확인하지 못함 |
| 주요 제약 | 복합 타입 컬럼 스키마 불가, Lake Formation 관리·데이터 공유 불가 | 문서 참고 | 문서 참고 |

Athena 열은 공식 문서 첫 부분과 예제로 확인했고, Spark 열은 4.3 릴리스 노트의 한 줄 설명만 보았습니다. 세부 동작은 확인이 더 필요합니다.

# 6. 제약과 주의점

| 구분 | 내용 |
|---|---|
| 기준 | timestamp만, 미래 시점 불가 |
| 표현식 | 리터럴·캐스트·연산자·IMMUTABLE/STABLE 내장 함수만. 서브쿼리, UDF, volatile 함수, 바인드 파라미터 불가 |
| 대상 | Redshift 네이티브 테이블·뷰 불가 |
| 스키마 | 읽는 스냅샷 스키마에 struct/array/map 컬럼이 있으면 불가 |
| 거버넌스 | Lake Formation 관리 테이블, 데이터 공유 접근 불가 |
| 준비된 문장 | PREPARE 시점이 고정되고 EXECUTE에서 다른 시점이면 에러. `CURRENT_TIMESTAMP`를 쓰면 다른 트랜잭션에서 에러 |

# 7. 도입 판단

| 구분 | 내용 |
|---|---|
| 적합 | Redshift에서 과거 시점 건수 비교, 리포트 재현, 적재 오류 확인 |
| 부적합 | 복합 타입 컬럼이 있는 테이블, Lake Formation 관리 테이블, 수개월~수년의 이력 조회 |
| 사전 확인 | 스냅샷 보존·만료 정책, 테이블 스키마의 복합 타입 여부, 컴팩션 주기 |
| 의견 (추정) | 긴 이력은 문서도 스냅샷 대신 테이블 안의 이력 컬럼을 권하므로, 스냅샷은 며칠~몇 주 단위 복구·검증용으로 보는 편이 안전해 보임 |

# 8. 시작하기

위 3절의 쿼리가 공식 문서의 형태입니다. 직접 실행해 본 것은 아닙니다. 먼저 대상 테이블이 Glue Data Catalog의 Iceberg 테이블인지, 스키마에 복합 타입이 없는지 확인한 뒤 최근 시점으로 시도해 보는 순서가 무난합니다.

# 9. 성숙도와 로드맵

- 타임 트래블은 Redshift **Patch 207** 릴리스 노트에 추가됐고, 문서에 Preview 표기는 없습니다. 클러스터 버전이 그보다 낮으면 쓸 수 없으니 버전을 먼저 확인합니다.
- 문서의 제약(복합 타입, Lake Formation 등)이 이후 완화될 수 있는지는 공개된 로드맵을 확인하지 못했습니다.

# 10. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 문법, 동작 방식, 제약 | 공식 문서 (직접 테스트 아님) | Redshift 타임 트래블 문서 |
| Athena 문법과 UTC 기본 | 공식 문서 (직접 테스트 아님) | Athena 타임 트래블 문서 |
| Spark 4.3 `@` 구문 | 공식 릴리스 노트 (직접 테스트 아님) | Spark 4.3.0 릴리스 노트 |
| 발표 일자, 요금 | 확인하지 못함 | 공식 발표 페이지에 접근하지 못했습니다 (확인 필요) |
| 며칠~몇 주용이라는 판단 | 추정 | 문서의 모범 사례를 바탕으로 한 개인 의견 |

# 11. 한 줄 정리

Redshift에서도 Iceberg 테이블을 `AS OF TIMESTAMP`로 과거 시점 조회할 수 있지만, 복합 타입·Lake Formation 제약과 스냅샷 보존 기간을 먼저 확인해야 합니다.
