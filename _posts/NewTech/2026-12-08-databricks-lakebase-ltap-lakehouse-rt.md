---
title:  "[기술동향/Databricks] Lakebase LTAP: CDC 없이 운영 데이터를 분석하는 구조와 Lakehouse//RT"
excerpt: "OLTP와 OLAP를 한 벌의 데이터로 서비스하는 LTAP 아키텍처와 Lakehouse//RT(Beta)의 동작, 제약, 도입 판단"

categories:
  - NewTech
tags:
  - [Tech Trends, Databricks, Lakebase, LTAP, Lakehouse RT, PostgreSQL, CDC]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: Beta
permalink: /newtech/databricks-lakebase-ltap-lakehouse-rt/

date: 2026-12-08
last_modified_at: 2026-12-08
---

Databricks 공식 문서·블로그·보도자료를 확인해 정리했습니다. (확인일: 2026-12-08, AWS 기준 문서) 직접 테스트한 내용은 없고, 성능·비용 수치는 모두 **Databricks가 발표한 값**입니다.
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | Lakebase(서버리스 Postgres)의 저장소가 데이터를 Parquet 컬럼형으로도 lake에 내려 주고, 분석 엔진(Lakehouse//RT)이 그 저장소를 직접 읽어 **CDC·ETL 파이프라인 없이** 운영 데이터를 분석하게 하는 구조 |
| LTAP 자체 | **아키텍처**이며 단일 기능이 아님. 여러 Lakebase 기능의 조합으로 제공 (공식 문서) |
| 발표 | 2026-06-16 (Data + AI Summit 보도자료) |
| 제공 주체 | Databricks |
| 확인일 | 2026-12-08 |

## 기능별 상태 (AWS 문서 기준)

| 기능 | 상태 | 역할 |
|---|---|---|
| Unity Catalog에 Lakebase 등록 | **GA** | Lakebase 데이터를 UC로 거버넌스, 레이크하우스와 교차 조회 |
| Synced tables | **GA** | 레이크하우스 테이블을 Lakebase로 서빙(저지연 OLTP 읽기). 방향은 **레이크하우스 → Lakebase** |
| **Lakehouse//RT on Lakebase** | **Beta** (워크스페이스 등록 필요, 계정팀 문의) | 라이브 Postgres 데이터에 분석 쿼리 |
| Lakebase Change Data Feed | **Public Preview** | 행 단위 변경을 UC Delta 테이블로 저장(하류 파이프라인·감사) |

> 문서는 "사용 가능한 기능은 클라우드에 따라 다르다"고 밝힙니다. 이 글은 AWS 문서를 기준으로 했으므로 Azure/GCP는 각 문서를 확인하세요.
{: .notice--info}

# 2. 왜 나왔나

- 앱은 OLTP(소수 행의 빠른 읽기·쓰기)용 DB에 쓰고, 분석은 웨어하우스·레이크하우스에서 하는 **두 시스템 구조**가 오래 이어졌습니다.
- 둘을 맞추려면 CDC, 스트리밍 파이프라인, 읽기 복제본이 필요합니다. 문서는 이것이 **취약하고, 데이터 지연을 만들고, 기본 트랜잭션 DB의 자원을 쓰며, 복사본이 늘어 거버넌스(계보, 삭제 요청 대응)가 어려워진다**고 설명합니다.
- 블로그는 CDC가 멈추면 기본 DB가 로그를 비우지 못해 최악의 경우 운영 DB 장애로 이어질 수 있다는 점도 지적합니다. (공식 블로그 주장)
- 과거 시도인 **HTAP**은 한 엔진 안에서 둘을 통합해 워크로드가 같은 하드웨어를 두고 경쟁했고, **Zero ETL**은 파이프라인을 숨길 뿐 없애지 못했다는 것이 Databricks의 입장입니다. (벤더 입장)

# 3. 핵심 개념

| 개념 | 설명 (공식 문서 기준) |
|---|---|
| **Lakebase** | 상태 없는 Postgres 컴퓨트 + safekeeper + pageserver + 클라우드 객체 저장소로 구성. 트랜잭션은 safekeeper 쿼럼이 WAL을 내구적으로 기록하면 커밋되고, pageserver가 비동기로 객체 저장소에 반영 |
| **LTAP** | Lakebase 저장소가 객체 저장소에 반영할 때 **행 기반 Postgres 데이터를 Parquet 컬럼형으로 transcode**해 함께 둠. Delta·Iceberg 같은 개방형 테이블 포맷으로 읽을 수 있음 |
| **Lakehouse//RT** | 별도 컴퓨트(Real-Time SQL 웨어하우스)에서 Lakebase 저장소를 직접 읽는 분석 엔진. **Databricks SQL 의미론**으로 실행(Postgres 의미론 아님) |
| 거버넌스 | 등록 후 Unity Catalog가 **분석 접근**(Lakehouse//RT, Change Data Feed)의 권한·계보·감사를 통제. 애플리케이션의 Postgres 접속은 여전히 Postgres 권한(`GRANT`/`REVOKE`) |
| 단일 작성자 | 각 테이블은 **작성자가 Lakebase 또는 레이크하우스 중 하나** |

# 4. 동작 방식

```
[앱] --쓰기--> Postgres 컴퓨트 → safekeeper(WAL) → pageserver → 객체 저장소
                                                      │  (Postgres 페이지 + Parquet 컬럼형 사본)
[분석] Lakehouse//RT 쿼리
   1) Unity Catalog가 테이블·권한 확인
   2) Postgres 컴퓨트에는 "현재 커밋 지점(LSN)"만 요청  ← Postgres가 하는 유일한 일
   3) 컬럼형 사본을 객체 저장소에서 직접 읽고, 아직 반영 전인 최근 변경은 pageserver에서 읽어 병합
   4) MVCC 가시성 규칙을 적용해 일관된 스냅샷을 Lakehouse//RT 컴퓨트에서 계산
```

- 문서: 쿼리는 시작 전에 커밋된 모든 트랜잭션을 보고, 쿼리당 하나의 스냅샷(Read Committed)을 읽으며 미커밋 데이터(dirty read)는 보지 않습니다.
- 인덱스는 컬럼으로 변환하지 않고 원래 표현으로 둡니다(점 조회는 Postgres가 담당). **Lakehouse//RT는 Postgres 인덱스를 쓰지 않아 쿼리마다 테이블을 스캔**합니다.

# 5. 기존 기술과 비교

| 항목 | CDC/ETL 파이프라인 | HTAP (단일 엔진) | LTAP (Lakebase + Lakehouse//RT) |
|---|---|---|---|
| 분석용 사본 | 별도 복사본(브론즈/실버 등) | 같은 엔진 내부 | **저장소의 컬럼형 사본 1벌**(논리적으로 하나) |
| 신선도 | 파이프라인 주기·지연에 의존 (블로그: "약 5분 이상" 언급) | 즉시 | 커밋 직후(문서 주장) |
| OLTP 영향 | 파이프라인이 기본 DB 자원 사용 | 같은 하드웨어에서 경쟁 | 분석은 별도 컴퓨트, Postgres는 LSN만 반환(문서 주장) |
| 운영 부담 | CDC·동기화·스키마 변경 대응 | 새 엔진의 성숙도 | 파이프라인 없음, 대신 Beta·제약 확인 필요 |
| 쓰기 | — | — | **Lakehouse//RT는 읽기 전용** |

# 6. 장점과 한계·주의점

## 장점 (공식 주장, 직접 검증 아님)
- 분석 전용 CDC 파이프라인과 두 번째 복사본·두 번째 거버넌스 대상이 줄어듭니다.
- Lakebase 데이터와 Delta 테이블을 **한 쿼리로 조인/UNION**할 수 있습니다.
- Lakebase는 표준 Postgres로 남아, 기존 확장·인덱스·쿼리·애플리케이션 코드를 바꿀 필요가 없다고 문서는 설명합니다.

## 한계 (Lakehouse//RT on Lakebase 문서, 2026-11-30 갱신 문서)
- **Beta**이고 워크스페이스 등록이 필요합니다(계정팀 문의). 쓰기 불가.
- Postgres **16/17/18** 만 지원합니다.
- **Postgres 의미론이 아니라 Databricks SQL 의미론**입니다. Postgres 전용 함수·연산자가 안 될 수 있고 엣지 케이스 결과가 다를 수 있습니다.
- 지원 타입: `smallint/integer/bigint/real/double precision/numeric(p,s ≤ 38)`, `text/varchar/json`(STRING), `date/timestamp/timestamptz`, `boolean/uuid/bytea`.
  - **미지원 타입이 한 컬럼이라도 있으면 그 컬럼을 참조하지 않아도 쿼리가 실패**합니다 (`jsonb`, 배열, `interval`, enum, `xml`, 정밀도 없는 `numeric`, `vector` 등).
- 읽을 수 있는 것: 일반 테이블, **개별 파티션**, 채워진 materialized view. **뷰, 파티션 부모 테이블, unlogged 테이블, synced table은 불가**(파티션은 UC 뷰로 합쳐 조회).
- Postgres **행 수준 보안(RLS)·컬럼 수준 권한**이 있는 테이블은 쿼리가 실패합니다. Postgres `GRANT`는 이 경로에 적용되지 않고 **UC 권한**을 따로 줘야 합니다. 행 필터·컬럼 마스크를 Lakebase 테이블에 직접 지정할 수 없습니다(ABAC 정책은 적용).
- **1TB 이하 프로젝트에 최적화**되어 있고, 인덱스를 쓰지 않으므로 점 조회는 Lakebase를 직접 쓰세요.
- 등록한 DB 하나만 읽습니다(주로 프로덕션 브랜치). 자식 브랜치는 별도 카탈로그로 등록할 수 없습니다. **재등록하면 UC 권한이 초기화**됩니다.
- Genie와 Jobs는 Lakehouse//RT를 지원하지 않습니다.
- 폴백이 없습니다. Lakehouse//RT에서 지원하지 않는 기능은 다른 경로로 대체되지 않고 오류가 납니다.
- Private Link와 컴플라이언스 보안 프로필을 지원합니다(문서).

# 7. 도입 판단

- **적합한 경우**
  - 운영 DB(주문·결제 등)의 **현재 상태를 즉시 분석**해야 하는 대시보드·조사 업무가 있고, 지금 그 목적만의 CDC 파이프라인을 운영 중인 경우
  - 이미 Lakebase(Postgres 16~18)를 쓰고 있고 프로젝트 크기가 1TB 이하인 경우
  - 라이브 운영 데이터와 레이크하우스 이력을 한 쿼리로 합쳐야 하는 경우
- **부적합한 경우**
  - 운영 DB가 Lakebase가 아닌 경우(예: 온프레미스 Oracle/MySQL, 타사 Postgres). 이 글의 구조는 **Lakebase 저장소에 의존**하며, 외부 DB의 CDC는 대체하지 않음
  - `jsonb`·배열·`vector` 컬럼이 많거나 RLS를 쓰는 테이블을 분석해야 하는 경우
  - 변경 이력·감사·하류 파이프라인이 필요한 경우 (→ Change Data Feed, 이쪽은 Public Preview)
  - 프로덕션에 Beta를 바로 쓰기 어려운 조직
- **도입 전 확인할 것**: 대상 클라우드(AWS/Azure/GCP)에서의 제공 여부, Beta 등록 절차, 지원 타입·객체 제약에 걸리는 테이블 목록, Lakehouse//RT 요금 모델, SQL이 Databricks SQL 의미론으로 동일 결과를 내는지 검증
- **의견(추정)**: "CDC를 줄일 수 있는가"는 **분석 대상이 이미 Lakebase에 있는 경우에만** 의미가 있습니다. 기존 외부 DB를 쓰는 조직에는 Lakebase로의 이전이라는 별도 의사결정이 먼저입니다. 또 Lakehouse//RT는 인덱스 없이 스캔하므로 "분석 부하가 Postgres에 영향 없음"과 "쿼리 하나의 비용·지연이 작음"은 별개입니다.

# 8. 시작하기 (공식 문서의 절차, 직접 실행하지 않음)

1. 워크스페이스를 Lakehouse//RT on Lakebase Beta에 등록한다(계정팀).
2. SQL Warehouses에서 **Real-Time** 유형 웨어하우스를 만든다.
3. Lakebase 데이터베이스를 Unity Catalog 카탈로그로 **등록**한다(스키마를 먼저 확정).
4. 분석 사용자에게 UC 권한을 부여한다(Real-Time 웨어하우스에서는 `GRANT`를 실행하지 않고 serverless SQL 웨어하우스에서 실행).
5. Real-Time 웨어하우스로 3단계 이름으로 조회한다.

```sql
-- 공식 문서 예시 (직접 실행하지 않음)
GRANT USE CATALOG ON CATALOG lakebase_app TO `analysts`;
GRANT SELECT      ON CATALOG lakebase_app TO `analysts`;

SELECT o.order_id, o.status, o.amount, c.segment
FROM lakebase_app.public.orders AS o
JOIN main.crm.customers AS c ON o.customer_id = c.customer_id   -- Delta 테이블과 조인
WHERE o.created_at >= current_date() - INTERVAL 7 DAYS;
```

# 9. 성능·비용 수치는 어떻게 나온 것인가

| 발표 | 근거(블로그 설명) | 읽을 때 주의 |
|---|---|---|
| **평균 18배 이상, 복잡한 쿼리는 100배 이상** | TPC-H 파생 22개 쿼리, **SF=10(원본 약 10GB)**. Postgres 112 CU 인스턴스의 자체 실행기 vs Lakehouse//RT X-Large 클러스터. 22개 전체가 **5.2초 vs 96.4초** | 96.4 ÷ 5.2 ≈ 18.5배로 "평균 18배"는 **전체 합계 시간 비율**입니다(내가 계산). 작은 데이터(10GB)이고, **컴퓨트 크기가 같지 않으며**(블로그도 클러스터가 더 큼을 인정), 자체 벤치마크입니다. 자사 환경의 쿼리·데이터에서는 **직접 측정 필요** |
| **OLTP에 영향 없음** | 분석이 별도 컴퓨트에서 저장소를 직접 읽고 Postgres는 LSN만 반환 | 설계상의 설명이며 부하 테스트 결과는 공개하지 않음(확인한 범위) |
| **TCO 약 60% 절감** | 비용 모델: 6 DBU/hr 상시 파이프라인(CDC→브론즈→실버) 약 $1,584/월 제거, 쿼리 비용은 양쪽 $1,050/월로 가정 → $2,634 vs $1,050 | **실측이 아닌 모델**입니다. 쿼리 비용을 같다고 가정했고, 쿼리가 많을수록 절감률은 낮아집니다(블로그도 인정). Lakehouse//RT 쿼리는 인덱스 없이 스캔한다는 점이 반영되었는지는 확인되지 않음 |

# 10. 성숙도·로드맵 메모

- Lakehouse//RT on Lakebase는 **Beta**, Change Data Feed는 **Public Preview**, 나머지 두 기능은 GA입니다.
- 문서는 "LTAP은 활발히 개발·확장 중인 기능들의 조합"이라고 밝혀, 지원 범위(타입, 객체, 도구)가 바뀔 수 있습니다.
- 블로그가 든 사용 사례 고객(Afresh, DEICHMANN, Independer)은 LTAP 아키텍처를 쓰는 Lakebase 고객으로 소개되며, 이들이 Lakehouse//RT Beta를 쓰는지는 글에 명시되지 않았습니다.

# 11. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | LTAP은 아키텍처이며 기능 조합이고, 기능별 상태는 GA/Beta/Public Preview이다 | **공식 문서** | Databricks on AWS, LTAP architecture (갱신 2026-12-01) |
| 2 | 저장소가 행 기반 데이터를 Parquet으로 transcode하고 인덱스는 변환하지 않는다 | **공식 문서** | 같은 문서 |
| 3 | Lakehouse//RT의 읽기 방식(LSN, MVCC, 스냅샷)과 사용 절차 | **공식 문서** | Query Lakebase tables with Lakehouse//RT (갱신 2026-11-30) |
| 4 | 지원 타입·객체·권한·크기·도구 제약 | **공식 문서** | 같은 문서의 Supported data types, Limitations, Access control |
| 5 | 평균 18배·100배 이상 빠르다, OLTP 영향 없음, TCO 60% 절감 | **공식 블로그(벤더 주장)** | LTAP in action 블로그. TPC-H SF10 자체 벤치마크, 비용은 모델. **직접 테스트 아님, 독립 검증 확인 못함** |
| 6 | "평균 18배"는 22개 쿼리 합계 시간 5.2초 대 96.4초의 비율이다 | **추정(계산)** | 블로그 수치로 나눈 값(약 18.5). 블로그가 계산 방식을 명시하지는 않음 |
| 7 | HTAP·Zero ETL의 한계에 대한 설명 | **공식 블로그·보도자료(벤더 입장)** | 보도자료(2026-06-16), 블로그 |
| 8 | "Lakebase 이외 운영 DB에는 해당되지 않는다", "분석 부하 ≠ 쿼리 비용" 등 도입 판단 | **추정(의견)** | 문서의 구조 설명(Lakebase 저장소 의존)에서의 해석 |

- 이 글은 **공식 자료만으로 정리**했고 직접 실행·측정은 없어 포트폴리오 자료로 만들지 않았습니다.

# 12. 한 줄 정리

- LTAP은 **Lakebase 저장소가 컬럼형 사본을 함께 만들고 분석 엔진이 그 저장소를 직접 읽게 해 CDC 파이프라인을 없애는 아키텍처**입니다. 다만 현재 핵심 기능인 Lakehouse//RT on Lakebase는 **Beta, 읽기 전용, 타입·객체·권한 제약**이 있습니다.
- 18배·100배·60%는 **Databricks 자체 벤치마크와 비용 모델**이므로, 도입 전에는 자사 쿼리·데이터로 측정하고, 대상이 **이미 Lakebase에 있는지**부터 확인하세요.

## 🔗 참고
- [LTAP in action: Lakebase Postgres now supports real-time analytics on live operational data (Databricks Blog)](https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data)
- [Databricks Launches LTAP (보도자료, 2026-06-16)](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-ltap-first-lake-transactionalanalytical)
- [LTAP architecture (Databricks on AWS)](https://docs.databricks.com/aws/en/oltp/projects/ltap-overview)
- [LTAP (Databricks on AWS)](https://docs.databricks.com/aws/en/oltp/projects/ltap)
- [Query Lakebase tables with Lakehouse//RT (Databricks on AWS)](https://docs.databricks.com/aws/en/oltp/projects/query-lakehouse-rt)
