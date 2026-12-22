---
title:  "[기술동향/Google Cloud] Iceberg 테이블 세분화 접근 제어(FGAC) GA: 행과 열 보안과 동적 마스킹"
excerpt: "Lakehouse 런타임 카탈로그의 Iceberg 테이블에 BigQuery 행 수준 보안, 열 수준 보안, 동적 데이터 마스킹이 GA. 설정 방법, 제약, 외부 엔진 접근 차단 조건"

categories:
  - NewTech
tags:
  - [Tech Trends, BigQuery, Apache Iceberg, Fine-grained Access Control, Data Masking]

toc: true
toc_sticky: true
published: true
tech_vendor: Google Cloud
tech_status: GA
permalink: /newtech/google-lakehouse-iceberg-fgac-ga/

date: 2026-12-17
last_modified_at: 2026-12-20
---

Google Cloud 공식 문서와 릴리스 노트를 확인해 정리했습니다. (확인일: 2026-12-20) 직접 테스트한 내용은 없습니다.    
[Lakehouse 릴리스 노트](https://docs.cloud.google.com/lakehouse/docs/release-notes) · [Row-level and column-level security (Lakehouse)](https://docs.cloud.google.com/lakehouse/docs/fine-grained-access-control) · [BigQuery 릴리스 노트](https://docs.cloud.google.com/bigquery/docs/release-notes)
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | Lakehouse 런타임 카탈로그가 관리하는 Iceberg 테이블에 BigQuery의 행 수준·열 수준 보안과 동적 데이터 마스킹을 적용할 수 있음 |
| 상태 | GA. Lakehouse 릴리스 노트의 일자는 **2026-11-18** |
| 대상 | Lakehouse 런타임 카탈로그의 Apache Iceberg 테이블. 연합(federated) 카탈로그와 교차 클라우드 외부 테이블은 제외 |
| 관리 방법 | BigQuery GoogleSQL DDL만 가능 |
| 요금 | 확인하지 못함 |
| 확인일 | 2026-12-20 |

이름 변경에 유의하세요. 문서 상단 안내에 따르면 **2026-04-20부터 BigLake는 Lakehouse, BigLake metastore는 Lakehouse runtime catalog**로 불립니다. API, 클라이언트 라이브러리, CLI 명령, IAM 이름은 그대로 BigLake를 가리킵니다.

# 2. 왜 나왔나

Iceberg 테이블은 여러 엔진이 같은 파일을 읽을 수 있어서, 민감한 컬럼이나 특정 행만 보여 주려면 **복제본을 따로 만들거나 엔진마다 권한을 맞춰야** 했습니다. 이 기능은 BigQuery 엔진이 정책을 적용해 **Cloud Storage 파일을 복제하지 않고** 행과 열 접근을 제어하게 합니다. (문서: "without duplicating underlying Cloud Storage files")

# 3. 핵심 개념

- **행 수준 보안**: 테이블에 행 접근 정책(`CREATE ROW ACCESS POLICY ... GRANT TO (...) FILTER USING (...)`)을 붙여 볼 수 있는 행을 제한합니다.
- **열 수준 보안 + 동적 데이터 마스킹**: 컬럼에 데이터 정책을 직접 붙여, 권한에 따라 원본 값 또는 가려진 값을 보여 줍니다. 마스킹 값은 `DATA_MASKING_POLICY`, 원본은 `RAW_DATA_ACCESS_POLICY`로 구분하고 조회 주체에게 `FINE_GRAINED_READ`를 부여합니다.
- **credential vending 모드**: 카탈로그가 이 모드일 때 Iceberg REST 카탈로그 엔드포인트가 보호된 테이블의 스토리지 임시 자격 증명을 **모든 보호 컬럼의 원본 접근 권한과(행 정책이 있으면) 필터 없는 행 접근 권한이 있는 주체에게만** 발급합니다. 그렇지 않은 주체의 요청에는 `403 Forbidden`을 돌려줍니다.

# 4. 동작 방식

1. Lakehouse 런타임 카탈로그를 credential vending 모드의 Iceberg REST 카탈로그 엔드포인트로 설정하고 Iceberg 테이블을 만듭니다.
2. BigQuery GoogleSQL DDL로 정책을 붙입니다. 테이블은 **프로젝트.카탈로그.네임스페이스.테이블 4단 식별자**로 참조합니다.
3. 조회 주체는 테이블 IAM 권한과 정책 권한(`FINE_GRAINED_READ`, 행 정책 grantee)을 모두 가져야 합니다.
4. 외부 오픈소스 엔진(Spark, Trino 등)이 스토리지 자격 증명을 요청하면, 위 조건을 만족하지 않는 한 403으로 막힙니다.

```sql
-- 행 정책 예 (문서 형식)
CREATE OR REPLACE ROW ACCESS POLICY analyst_policy
ON `PROJECT_ID.CATALOG_ID.NAMESPACE.TABLE_NAME`
GRANT TO ("group:ANALYST_GROUP_EMAIL")
FILTER USING (region = 'KR');
```

# 5. 기존 기술과 비교

| 항목 | 복제본 분리 방식 | Lakehouse Iceberg FGAC |
|---|---|---|
| 민감 데이터 보호 | 마스킹·필터된 사본을 별도 생성 | 정책으로 같은 테이블에 적용 |
| 스토리지 | 사본이 늘어남 | 파일 복제 없음 |
| 외부 엔진의 직접 파일 접근 | 사본 권한에 따라 다름 | credential vending 모드에서 403으로 차단 |
| 정책 관리 | 파이프라인으로 사본 갱신 | GoogleSQL DDL |

# 6. 장점과 한계·주의점

- 정책은 **GoogleSQL DDL로만** 붙이고 뗄 수 있습니다. Google Cloud 콘솔, `tables.patch` API, `bq` 도구, Terraform으로 이 바인딩을 관리하는 것은 지원되지 않습니다.
- **Data Catalog 정책 태그와 Resource Manager 거버넌스 태그는 지원하지 않습니다.** 컬럼에 데이터 정책을 직접 붙입니다.
- 행 접근 정책의 `FILTER USING`에는 **서브쿼리를 쓸 수 없습니다.**
- 카탈로그가 credential vending 모드가 **아니면**(end-user credentials 모드) BigQuery 안의 쿼리에만 정책이 적용되고, **스토리지 파일을 직접 읽는 경로는 막지 못합니다.** 뉴스 요약에서 "외부 엔진의 파일 직접 접근을 자동으로 막는다"고 한 부분은 **credential vending 모드일 때** 해당합니다.
- 연합 카탈로그와 교차 클라우드 연결의 외부 테이블에는 적용되지 않습니다.

# 7. 도입 판단 (의견은 추정)

- **적합**: 하나의 Iceberg 테이블을 BigQuery와 외부 엔진이 함께 쓰는데 민감 컬럼·행을 제한해야 하는 경우.
- **부적합**: 정책을 Terraform으로 코드화해야 하는 조직(바인딩은 DDL만 지원), Data Catalog 정책 태그 체계를 이미 쓰는 경우.
- **도입 전 확인**: 카탈로그의 credential vending 모드, IAM 역할(BigQuery Data Policy Admin, BigLake Admin 등), 4단 식별자 사용 여부, 연합 카탈로그 사용 여부, 외부 엔진용 자격 증명 설정.
- 의견(추정): 보호 대상 테이블을 읽는 외부 엔진이 있다면 403 정책 때문에 **서비스 계정에 원본 접근 권한을 줄지** 먼저 정해야 합니다.

# 8. 성숙도·이력 메모

- Lakehouse 릴리스 노트의 2026-11-18 항목은 Lakehouse 런타임 카탈로그의 Iceberg 테이블에 대한 행·열 보안과 동적 마스킹을 **GA**로 표시합니다.
- BigQuery 릴리스 노트에는 2025-04-21 항목으로 "BigQuery metastore Iceberg 테이블의 FGAC가 GA"라는 기록이 있습니다(날짜 위치는 페이지 구조상 추정). 이름이 BigLake metastore에서 Lakehouse runtime catalog로 바뀌었으므로, 같은 계열 기능이 이름과 범위를 넓히며 이어진 것으로 보입니다. (추정)
- 요약 기사가 "12월 17일 보도"로 전한 시점과 공식 GA 일자(11월 18일)는 다릅니다. 이 글은 공식 일자를 기준으로 했습니다.

# 9. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| GA 일자 2026-11-18, 기능 요약, credential vending 조건 | 공식 문서 | Lakehouse 릴리스 노트 (직접 테스트 아님) |
| 제약(DDL만, 4단 식별자, 태그 미지원, 서브쿼리 불가, 연합 카탈로그 불가), 권한 구조, 정책 예시 | 공식 문서 | Lakehouse "Row-level and column-level security" 페이지 |
| BigLake에서 Lakehouse로 이름 변경 | 공식 문서 | 위 문서 상단 안내 |
| 2025-04-21 BigQuery metastore Iceberg FGAC GA | 공식 문서 | BigQuery 릴리스 노트 (날짜 위치 추정) |
| 요금, 리전별 지원 | 확인 못함 | 이 글에서 조사하지 않음 (확인 필요) |
| 도입 판단 | 추정 | 공식 자료를 바탕으로 한 해석 |

# 10. 한 줄 정리

Lakehouse 런타임 카탈로그의 Iceberg 테이블에 **BigQuery의 행·열 보안과 동적 마스킹이 GA**(공식 2026-11-18)이고, 외부 엔진의 파일 직접 접근 차단은 **credential vending 모드에서만** 보장됩니다.
