---
title:  "[기술동향/Spark] Spark 4.0부터 4.3까지: 릴리스별 변화 정리"
excerpt: "ANSI 기본값과 VARIANT, Spark Connect로 시작한 4.x가 Declarative Pipelines, Real-Time Mode, Geospatial, CDC, SCD Type 2까지 어떻게 넓어졌는지 릴리스 노트 기준으로 정리"

categories:
  - NewTech
tags:
  - [Tech Trends, Apache Spark, Spark Connect, Structured Streaming, Declarative Pipelines]

toc: true
toc_sticky: true
published: true
tech_vendor: Apache Spark
tech_status: GA
permalink: /newtech/spark-4-releases-4-0-to-4-3/

date: 2026-12-20
last_modified_at: 2026-12-28
---

Apache Spark 공식 릴리스 노트와 SQL 마이그레이션 가이드를 확인해 정리했습니다. (확인일: 2026-12-20) 직접 테스트한 내용은 없습니다.    
[4.0.0 릴리스 노트](https://spark.apache.org/releases/spark-release-4-0-0.html) · [4.1.0](https://spark.apache.org/releases/spark-release-4.1.0.html) · [4.2.0](https://spark.apache.org/releases/spark-release-4-2-0.html) · [4.3.0](https://spark.apache.org/releases/spark-release-4-3-0.html) · [SQL 마이그레이션 가이드](https://spark.apache.org/docs/latest/sql-migration-guide.html) · [Spark News](https://spark.apache.org/news/)
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | 4.0은 기반 교체(ANSI, Java 17, Scala 2.13)와 Connect·VARIANT, 4.1은 Declarative Pipelines와 Real-Time Mode, 4.2는 Geospatial·CDC, 4.3은 stateful Real-Time Mode와 SCD Type 2 |
| 상태 | 4.0~4.3 모두 GA 릴리스 (4.1.0, 4.2.0, 4.3.0은 각각 정식 릴리스 공지가 있음) |
| 최신 버전 | 4.3.0 (2026-10-30) |
| 유지보수 릴리스 | 4.0.5, 4.1.4, 4.2.1 (2026-10-27), 3.5.10 (2026-11-22) |
| 라이선스 | Apache License 2.0 |
| 확인일 | 2026-12-20 |

릴리스 일자는 Spark News 기준입니다.

| 버전 | 릴리스 일자 | 릴리스 노트가 밝힌 규모 |
|---|---|---|
| 4.0.0 | 2025-05-23 | 5,100건 이상의 티켓, 390명 이상 기여 |
| 4.1.0 | 2025-12-16 | 1,800건 이상, 230명 이상 |
| 4.2.0 | 2026-07-14 | 1,700건 이상, 250명 이상 |
| 4.3.0 | 2026-10-30 | 1,100건 이상, 210명 이상 |

4.3.0 릴리스 노트는 **분기별 feature release 주기가 시작**되었다고 밝힙니다.

# 2. 4.0.0 (2025-05-23): 기반을 바꾼 릴리스

## 2-1. 기본값과 플랫폼

- Scala 2.12를 버리고 **Scala 2.13이 기본**, JDK 8/11을 버리고 **JDK 17이 기본**입니다.
- **ANSI SQL 모드가 기본값**(`spark.sql.ansi.enabled`)이 되었습니다. 이전 동작은 `false`로 되돌릴 수 있습니다.
- 마이그레이션 가이드 기준으로 `CREATE TABLE`에서 `USING`과 `STORED AS`를 생략하면 Hive가 아니라 `spark.sql.sources.default` 값을 테이블 제공자로 씁니다.
- `encode()`/`decode()`는 변환할 수 없는 문자를 만나면 깨진 글자로 바꾸지 않고 `MALFORMED_CHARACTER_CODING` 오류를 냅니다.
- Spark Kubernetes Operator와 Standalone 클러스터 개선도 포함되었습니다.

## 2-2. Spark SQL

- **VARIANT 데이터 타입**, **SQL 사용자 정의 함수**, **세션 변수**, **SQL 파이프 구문**, **문자열 collation**, 내장 XML 데이터 소스.
- `EXECUTE IMMEDIATE`, `MERGE`의 스키마 진화 구문, `GROUP BY`에서 MapType 지원, 상관 서브쿼리 개선, DataFrame 서브쿼리·TVF API.
- 뷰 스키마 진화, `DESCRIBE TABLE AS JSON`, 한 명령으로 여러 컬럼 변경.

## 2-3. PySpark와 Spark Connect

- PySpark **네이티브 플로팅 API**, **Python Data Source API**, Python UDTF, UDF 통합 프로파일링.
- Spark Connect: 약 1.5 MB의 **경량 Python 클라이언트(`pyspark-client`)**, Connect가 기본으로 켜진 별도 배포본, `spark.api.mode` 설정, Java 클라이언트 API 호환, ML on Connect, Swift 클라이언트.

## 2-4. Structured Streaming

- **Arbitrary State API v2**(`transformWithState`)와 **State Data Source**(상태 조회·디버깅)가 들어왔습니다.

# 3. 4.1.0 (2025-12-16): 선언형 파이프라인과 저지연

- **Spark Declarative Pipelines(SDP)**: 데이터셋과 쿼리를 정의하면 실행 그래프, 의존성 순서, 병렬성, 체크포인트, 재시도를 Spark가 처리하는 새 컴포넌트입니다.
- **Structured Streaming Real-Time Mode(RTM)**: 첫 공식 지원. 서브초 지연 처리를 목표로 하며, 무상태 작업은 한 자릿수 밀리초까지 낮출 수 있다고 노트가 설명합니다. 4.1에서는 **Scala 무상태** 지원이 중심입니다.
- **VARIANT가 GA**(기본 활성화)이고 shredding으로 읽기를 빠르게 합니다. **SQL Scripting도 GA**(기본 활성화), **재귀 CTE** 지원.
- 근사 집계 함수(KLL, Theta sketch, `approx_top_k`) 등 **내장 함수 77개 추가**.
- Python **Arrow 네이티브 UDF/UDTF** 데코레이터, Python Data Source 필터 푸시다운. **ML on Connect가 Python 클라이언트에서 GA**.
- Spark Connect용 **JDBC 드라이버**(SPIP), 카탈로그용 **Stored Procedures API**, 셔플 단계 체크섬 기반 전체 재시도.

# 4. 4.2.0 (2026-07-14): 데이터 타입과 CDC

- **Geospatial**: `GEOMETRY`, `GEOGRAPHY` 타입과 `ST_*` 함수, WKB/WKT, Parquet 읽기·쓰기, SRID 레지스트리. **기본으로 켜져 있습니다.**
- **Change Data Capture**: SQL `CHANGES` 절과 DataFrame·PySpark·Connect API로 배치와 스트리밍에서 행 단위 변경을 읽고, Declarative Pipelines의 **Auto CDC(SCD Type 1 upsert)**가 들어왔습니다.
- **Arrow 최적화 Python UDF와 Arrow 기반 PySpark IPC가 기본값**이 되었습니다.
- Data Source V2: **트랜잭션 관리**(여러 작업을 원자적으로 커밋), INSERT 스키마 진화, 파티션 통계 필터링.
- SQL: `SET PATH`와 `CURRENT_PATH()`로 경로 기반 이름 해석(기본 꺼짐, `spark.sql.path.enabled`), **Metric view**(`CREATE VIEW ... WITH METRICS`), `QUALIFY`, `NEAREST BY` top-K 조인, `INSERT INTO ... REPLACE ON/USING`.
- Streaming: 스트리밍 소스·싱크에 **이름을 붙여** 소스를 추가·삭제·재정렬해도 체크포인트가 깨지지 않게 함, 상태 저장소 체크섬과 자동 스냅샷 복구, 스트림-스트림 non-outer 조인의 Update 모드 지원.
- Web UI 현대화(다크 모드, SQL 플랜 검색·확대), **Java 25**에서 빌드·실행, Kubernetes 이종 executor 관리.

# 5. 4.3.0 (2026-10-30): 상태 있는 저지연과 SCD Type 2

- **stateful Real-Time Mode**: 스트리밍 집계, `dropDuplicates`, `transformWithState`가 약 100 밀리초 수준의 종단 지연으로 동작합니다. 내부적으로 동시 stage 스케줄링과 파이프라인 셔플이 추가되었고, RTM의 `@Experimental` 표시가 제거되었습니다.
- **Auto CDC의 SCD Type 2**: Python, SQL, Spark Connect에서 레코드 변경 이력을 `__START_AT`/`__END_AT` 버전 행으로 보존합니다. 대상 테이블은 DSv2 행 단위 연산을 지원하는 카탈로그(예: Apache Iceberg)에 있어야 합니다.
- **작은 데이터 빠르게**: 셔플 없는 단일 태스크 실행, Arrow 네이티브 Dataset 캐시(둘 다 opt-in).
- Spark Connect: 세션·작업을 조회하는 REST 엔드포인트, operation ID, 더 완성된 JDBC 드라이버.
- SQL: `JSON_TABLE`, VARIANT 변환 함수(`variant_set`, `variant_insert`, `variant_delete` 등), ANSI `UNNEST`, **`ASOF JOIN`**(기본 꺼짐, `spark.sql.join.asofJoin.enabled`), 테이블 이름 뒤 `@` 구문 시간 여행, **나노초 정밀도 타임스탬프**(preview, 기본 꺼짐, `spark.sql.timestampNanosTypes.enabled`).
- Python 3.10 지원 종료, NumPy 최소 1.23.2.

# 6. 흐름으로 보면

| 영역 | 4.0 | 4.1 | 4.2 | 4.3 |
|---|---|---|---|---|
| SQL 기반 | ANSI 기본, 파이프 구문, 세션 변수, SQL UDF | SQL Scripting GA, 재귀 CTE | 경로 해석, QUALIFY, Metric view | JSON_TABLE, UNNEST, ASOF JOIN |
| 반정형 | VARIANT 도입 | VARIANT GA, shredding | 타입 확장(Geospatial) | VARIANT 변환 함수 |
| 스트리밍 | transformWithState, State Data Source | Real-Time Mode(무상태) | 소스·싱크 이름 붙이기, 상태 복구 | stateful Real-Time Mode |
| 파이프라인 | 해당 없음 | Declarative Pipelines 도입 | Auto CDC(SCD 1) | Auto CDC SCD Type 2 |
| Connect | 경량 클라이언트, ML on Connect | ML Connect GA, JDBC 드라이버 SPIP | GetStatus API, RDD 호환 | REST 엔드포인트, JDBC 보강 |
| Python | 플로팅, Data Source API | Arrow UDF | Arrow UDF 기본값 | Python 3.10 지원 종료 |

# 7. 업그레이드 때 확인할 점

- **4.0**: ANSI 모드 기본, 테이블 기본 제공자(Hive 대신 `spark.sql.sources.default`), JDK 17, Scala 2.13. 오류와 `NULL` 동작이 달라질 수 있으니 기존 쿼리를 먼저 점검합니다.
- **4.1**: Parquet 리더가 요청한 struct 필드가 파일에 모두 없을 때 더 이상 struct 전체를 null로 간주하지 않습니다. Thrift Server의 `ORDINAL_POSITION`이 1부터 시작합니다.
- **4.2**: `NATURAL JOIN`의 컬럼 이름 비교가 `spark.sql.caseSensitive`를 따릅니다. `GROUPING SETS(())`는 입력이 비어 있어도 한 행을 돌려줍니다.
- **4.3**: map 타입 인자를 쓰는 `DISTINCT` 집계가 키 순서를 정규화합니다. 길이 0인 Parquet 파일은 스키마 추론에서 건너뜁니다. `Dataset.observe` 지표가 마지막 성공 시도 값만 포함합니다.
- Databricks Runtime에 포함된 Spark 버전과 기능 노출 시점은 이 글에서 확인하지 못했습니다. (확인 필요)

# 8. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 4.0~4.3의 기능 목록, 릴리스 규모, 기본값 변경 | 공식 문서 | Apache Spark 릴리스 노트 4.0.0, 4.1.0, 4.2.0, 4.3.0 (직접 테스트 아님) |
| 릴리스 일자, 유지보수 릴리스 | 공식 문서 | Spark News 페이지 |
| 업그레이드 시 동작 변경 | 공식 문서 | SQL 마이그레이션 가이드 (`4.0`, `4.1`, `4.2`, `4.3` 절) |
| 기본으로 꺼져 있는 기능 | 공식 소스 코드 | Spark 4.3.0 `SQLConf.scala`의 기본값 (직접 테스트 아님) |
| 릴리스 노트에 없는 세부 기능, 성능 수치 | 확인 못함 | 하이라이트 위주로 정리했고 전체 변경은 JIRA 참고 (확인 필요) |
| Databricks Runtime 등 배포판의 지원 시점 | 확인 못함 | 이 글에서 조사하지 않음 (확인 필요) |

# 9. 한 줄 정리

4.0이 ANSI·VARIANT·Connect로 기반을 새로 깔았다면, 4.1~4.3은 그 위에 Declarative Pipelines, Real-Time Mode, Geospatial, CDC와 SCD Type 2 같은 **데이터 엔지니어링 기능을 순서대로 쌓은** 흐름입니다.
