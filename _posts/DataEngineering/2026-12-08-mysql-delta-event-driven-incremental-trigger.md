---
title:  "[DE/Databricks] MySQL → Delta 증분 적재를 '변경이 있을 때만' 실행하는 방법"
excerpt: "Databricks 트리거는 MySQL을 직접 감시하지 못한다. 변경 신호를 어디서 만들 것인가에 따른 4가지 설계"

categories:
  - Databricks
tags:
  - [MySQL, Lakeflow Jobs, Lakeflow Connect, CDC, AWS DMS]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/mysql-delta-event-driven-incremental-trigger/

date: 2026-12-08
last_modified_at: 2026-12-28
---

업무 상황을 일반화해서 정리했습니다.    
공식 문서(AWS 기준)를 참고하여 정리하였습니다. (확인일: 2026-12-08) 직접 테스트한 내용은 없습니다.    
[Automate jobs with schedules and triggers](https://docs.databricks.com/aws/en/jobs/triggers) ·
[Table update trigger](https://docs.databricks.com/aws/en/jobs/trigger-table-update) ·
[File arrival trigger](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers) ·
[SQL conditions (Beta)](https://docs.databricks.com/aws/en/jobs/trigger-sql-conditions) ·
[MySQL 커넥터](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql)
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 목표 | MySQL 변경분만 Delta에 증분 적재, **갱신 주기가 불규칙**해서 변경이 있을 때만 Job 실행 |
| 핵심 사실 | Databricks의 Job 트리거(스케줄, 테이블 갱신, 파일 도착 등)에는 **외부 MySQL의 변경을 직접 감시하는 트리거가 없다** |
| 따라서 | "변경 신호"를 **어디서 만들지**가 설계의 전부다. (소스에서 파일로 밀어내기 / 주기 확인 / 스케줄) |
| 추천 | ① 지연 허용이 분 단위이고 운영 부담을 줄이려면 **Lakeflow Connect 통합 CDC**, ② 진짜 이벤트 기반이면 **DMS → S3 파일 + 파일 도착 트리거** |

# 2. 상황

- MySQL 원천 데이터를 Delta로 적재 중이고, 이제 **증분 처리**를 하려고 합니다.
- 원천 갱신 시점이 매우 **비일관적**입니다(몇 시간 조용하다가 몰아서 변경). 고정 주기로 Job을 돌리면 변경이 없을 때도 클러스터를 띄우고, 변경이 있어도 다음 주기까지 기다립니다.
- 그래서 "**변화가 생겼을 때만** Job이 실행"되길 원합니다.

# 3. 먼저 알아야 할 사실: 트리거가 볼 수 있는 것

공식 문서가 정리한 Job 트리거 종류입니다.

| 트리거 | 무엇이 실행을 일으키나 | MySQL 변경에 쓸 수 있나 |
|---|---|---|
| Scheduled | 시간 | 변경 여부와 무관하게 실행 |
| **Table update** | UC 테이블(Delta, Iceberg, MV, 스트리밍 테이블 등)이 갱신됨 | **Delta 테이블이 갱신된 뒤**에만 감지. MySQL 자체는 못 봄 |
| **File arrival** | UC 외부 위치/볼륨에 새 파일 도착 | **변경분이 파일로 떨어지면** 감지 |
| Model update, Job completion | 모델/상위 Job | 해당 없음 |
| Continuous | 항상 실행 | 상시 비용 |
| SQL condition (Beta) | 위 트리거 + 조회 결과 조건 | MySQL 직접 감시는 아니고, 아래 5장 방법에서 활용 |

> 즉 "MySQL이 바뀌면 Databricks가 알아서 깨어난다"는 기능은 **없습니다.** 변경을 **파일이나 Delta 테이블 갱신으로 바꿔 주는 층**이 하나 필요합니다.
{: .notice--info}

# 3-1. CDC는 두 종류다: "RDB를 조회하는가"가 갈린다

| 구분 | 변경을 알아내는 방법 | MySQL 테이블 조회 | 삭제 | 예 |
|---|---|---|---|---|
| **쿼리 기반 CDC** | 커서 컬럼(`updated_at` 등)으로 **주기적으로 `SELECT`** | **매번 필요** (JDBC/Federation 경유) | 별도 옵션(논리 삭제 조건, 물리 삭제 동기화 Beta) | Lakeflow Connect query-based connector, 직접 만든 JDBC 증분 |
| **로그 기반 CDC** | **binlog를 읽음** | 최초 스냅샷에만 테이블을 읽고, 이후는 **로그만 읽음**(테이블 `SELECT` 없음) | 로그에 포함되어 반영 가능 | Lakeflow Connect 통합 CDC, AWS DMS, Debezium |

- "CDC도 결국 RDB 조회가 필요하다"는 이해는 **쿼리 기반 CDC에 해당**합니다. 로그 기반은 테이블을 조회하지 않지만, **MySQL에 연결해 binlog를 읽는 세션과 binlog 보존·설정(ROW, FULL 이미지)** 이 필요합니다.
- 두 방식 모두 "증분 데이터만 추출"이 목적이지만, **언제 실행되는지는 별개**입니다. 통합 CDC도 파이프라인 **업데이트가 주기적으로 실행**되어 그때까지 쌓인 binlog를 가져옵니다(연속 모드는 Beta).

# 3-2. connection 기반 ingestion 파이프라인

- Lakeflow Connect는 **Unity Catalog connection**(접속 정보와 자격 증명을 담은 UC 객체)을 만들고, 파이프라인이 `connection_name`으로 참조합니다. 문서: 통합 CDC는 "연결을 먼저 만든 뒤 파이프라인을 만든다"입니다.
- 사용자(관리자와 일반 사용자)를 나눠 **관리자가 소스 DB 설정과 connection을 만들고, 일반 사용자는 그 connection으로 파이프라인을 만들게** 할 수 있습니다(문서의 persona 구분).
- 이 방식은 **코드를 직접 짜지 않는 관리형 ingestion**이고, 스키마 진화(컬럼 추가·삭제)와 SCD Type 1/2를 지원합니다. 타입 변경은 대상 테이블에 type widening을 켰을 때 **넓히는 변경**(`INT`에서 `BIGINT` 등)만 반영되고, 그 밖의 변경은 full refresh가 필요합니다. 컬럼 이름 변경은 제한 문서에 "실패, full refresh 필요"로 적혀 있습니다.
- 같은 종류의 UC connection이 Lakehouse Federation에도 쓰이지만, **하나의 connection을 두 용도에 공유할 수 있는지는 확인하지 못했습니다.**

# 3-3. 로그를 읽는 쪽도 "누군가는 계속 실행 중"이어야 한다

로그 기반 CDC여도 **binlog를 읽는 프로세스가 어딘가에서 실행되어야** 합니다. 누가 실행되느냐가 방식을 가릅니다.

| 방식 | binlog를 읽는 주체 | 그 주체가 켜져 있는 시간 | Databricks Job은 언제 도는가 |
|---|---|---|---|
| 통합 CDC(triggered) | **Databricks 파이프라인 업데이트** | 스케줄 때만(업데이트마다 추출 단계가 최소 10분, 따라잡으면 종료) | **스케줄마다.** 변경이 없어도 실행 |
| 통합 CDC(continuous, Beta) | Databricks 파이프라인 | 상시 | 계속 실행 중(Job을 "띄우는" 개념이 아님) |
| **DMS/Debezium → 파일** | **소스 쪽 별도 프로세스(DMS 등)** | 상시(Databricks 밖) | **파일이 도착할 때만**(파일 도착 트리거) |

- 즉 "변경이 있을 때만 Databricks 컴퓨트를 실행"하려면 **감시는 Databricks 밖의 상시 프로세스(DMS 등)가 맡고, 변경을 파일로 떨어뜨려 트리거를 깨우는 구조**여야 합니다. 이것이 파일 트리거 방식(B)이 이벤트 기반인 이유입니다.
- 감시 비용은 없어지지 않고 **DMS 인스턴스 비용(상시)** 으로 옮겨 갑니다.
- 통합 CDC를 스케줄로 돌리면 Databricks가 **변경 유무를 확인하러 가는 폴링**이므로, 변경이 없는 구간에도 실행됩니다. (변경이 없을 때 비용이 얼마인지는 문서에서 확인하지 못했습니다.)

# 4. 선택지 4가지

| 방식 | 변경 신호 | 실행 시점 | 지연 | 운영 부담 | 삭제 반영 |
|---|---|---|---|---|---|
| **A. Lakeflow Connect 통합 CDC** | binlog | 스케줄(권장 시작 60분), 연속 모드는 Beta | 분~시간 | 낮음(관리형) | 가능(CDC) |
| **B. DMS/Debezium → 파일 + 파일 도착 트리거** | 소스에서 파일로 밀어냄 | 파일 도착 시 | 약 1분 + 처리 시간 | 중간(DMS 운영) | 가능(Op 컬럼) |
| **C. 주기 확인 + 조건부 실행** | 가벼운 조회로 변경 감지 | 스케줄마다 확인, 변경 시만 본 실행 | 확인 주기 | 중간(확인마다 MySQL 조회) | 감지 방식에 따라 다름 |
| D. 현재 방식(JDBC 증분, 고정 주기) | 워터마크 | 스케줄 | 주기 | 낮음 | 별도 처리 필요 |

## 4-1. A. Lakeflow Connect 통합 CDC (관리형)

- 문서: MySQL 커넥터는 **CDC**로 데이터를 수집하며, 신규 파이프라인은 **통합 CDC(integrated CDC)** 를 써야 합니다. 게이트웨이 방식은 **Public Preview이며 신규 고객에게는 제공되지 않습니다.**
- 한 번의 파이프라인 업데이트가 **추출(binlog) → UC 스테이징 볼륨 → 스트리밍 테이블에 적용**을 수행하고, 따라잡으면 **자동 종료**됩니다.
- **기본은 triggered 모드**이고 Lakeflow Jobs 작업으로 스케줄합니다. **추출 단계가 최소 10분** 걸려 **60분 이상 간격**을 시작점으로 권장합니다. 연속 모드는 **Beta**입니다.
- 한계: 데이터 타입 변경은 type widening을 켠 넓히는 변경만 자동 반영, 파이프라인당 최대 테이블 250개, 행 필터링 미지원.
- **변경이 있을 때만 실행**이라는 요구에는 **직접 맞지 않습니다.** 스케줄이 기본입니다. 대신 이 파이프라인이 만든 **스트리밍 테이블에 Table update 트리거**를 걸어 **하류 변환 Job은 변경이 있을 때만** 돌릴 수 있습니다. (문서: 스트리밍 테이블도 감시 대상)

### 4-1-1. connection 방식 구성 순서 (공식 문서)

1. **MySQL 준비**: 바이너리 로그 활성화, `binlog_format=ROW`, `binlog_row_image=FULL`, `binlog_row_value_options`는 비움(`PARTIAL_JSON` 미지원). **복제 권한 사용자** 생성, Databricks에서 MySQL로의 네트워크 허용.
   - 지원: RDS/EC2/Azure/GCP는 5.7.44 이상, Aurora는 `5.7.mysql_aurora.2.12.2` 이상이며 **Aurora는 쓰기(primary) 인스턴스만**(읽기 복제본 불가). RDS 등은 읽기 복제본에서 수집 가능(복제 지연만큼 신선도 저하). **RDS Proxy처럼 연결을 종료하는 프록시는 미지원.**
2. **UC connection 생성**: 접속 정보와 자격 증명(인증은 사용자명/비밀번호만 지원).
3. **파이프라인 생성**: `connection_name`, `connector_type: CDC`, 대상 카탈로그/스키마, 테이블 목록, `scd_type`(`SCD_TYPE_1`/`SCD_TYPE_2`).
4. **Lakeflow Jobs로 스케줄**: 파이프라인 태스크를 담은 Job에 스케줄 트리거. 추출 단계가 최소 10분이라 **60분 이상 간격이 시작점**. 실행 중에 트리거가 또 오면 새 업데이트는 **대기열**에 들어갑니다.

```yaml
# 공식 문서 예시를 줄여 옮김 (직접 실행하지 않음)
resources:
  pipelines:
    integrated_cdc_pipeline:
      name: shop_mysql_cdc
      catalog: main
      schema: ingestion
      ingestion_definition:
        connection_name: mysql_shop_conn
        connector_type: CDC
        objects:
          - table:
              source_schema: shop
              source_table: orders
              destination_catalog: main
              destination_schema: ingestion
              destination_table: orders
              table_configuration:
                scd_type: SCD_TYPE_1
  jobs:
    integrated_cdc_job:
      name: shop_mysql_cdc-job
      tasks:
        - task_key: cdc_ingestion
          pipeline_task:
            pipeline_id: ${resources.pipelines.integrated_cdc_pipeline.id}
      schedule:
        quartz_cron_expression: '0 0 * * * ?'   # 매시 정각 (공식 예시)
        timezone_id: 'UTC'
```

**운영 시 알아둘 점**
- **첫 실행은 전체 스냅샷**이며 큰 테이블이어도 **한 번의 업데이트로 끝**납니다. 이때는 MySQL 테이블을 읽으므로 부하 시간대를 확인하세요.
- **binlog가 먼저 삭제(purge)되면 해당 테이블 full refresh**가 필요합니다. 업데이트 간격보다 **binlog 보존 기간이 충분히 길어야** 합니다.
- 실행 시간은 **자동 관리(smart closure)** 되며 최소/최대 실행 시간을 설정할 수 없습니다. 변경이 많으면 여러 업데이트에 걸쳐 따라잡습니다.
- `connection_name`, `connector_type`은 **생성 후 변경 불가**(소스를 바꾸려면 새 파이프라인).
- PK가 없는 테이블은 NOT NULL 고유 키를 쓰고, 없으면 대형 객체를 뺀 전체 컬럼을 복합 키로 써서 **중복 행이 하나로 합쳐질 수 있습니다.**
- 테이블 수는 파이프라인당 최대 250개, 행 필터링은 미지원이고, 타입 변경은 넓히는 변경만 자동 반영됩니다.

## 4-2. B. 소스에서 파일로 밀어내기 + 파일 도착 트리거 (진짜 이벤트 기반)

```
MySQL ──binlog──> AWS DMS(CDC) ──> S3(외부 위치/볼륨) ──> [파일 도착 트리거] ──> Job
                                                              (Auto Loader + AUTO CDC → Delta)
```

- 파일 도착 트리거는 **약 1분 간격으로 새 파일을 확인(best effort)** 하고, 모니터링 위치의 **하위 디렉터리까지 재귀적으로** 봅니다. 추가 비용은 **스토리지 목록 조회 비용**뿐입니다.
- 요건: Unity Catalog, 외부 위치 또는 볼륨, 외부 위치에 **file events 활성화 권장**(성능·확장성), 트리거 설정자는 저장 위치 READ와 Job CAN MANAGE 권한.
- 고급 옵션으로 **최소 트리거 간격**과 **마지막 변경 후 대기 시간**을 줘서 변경이 몰릴 때 한 번에 처리할 수 있습니다.
- Job 안에서는 **Auto Loader로 새 파일만 읽고 AUTO CDC로 적용**하면 삭제까지 반영됩니다. (→ 이전 글 `mysql-delta-delete-sync-and-cdc`의 DMS/Op 컬럼 절)
- 부담: DMS 인스턴스·태스크 운영, MySQL binlog 설정 필요.

## 4-3. C. 주기 확인 + 조건부 실행

"MySQL을 직접 보는 트리거가 없다"를 **가벼운 확인 쿼리**로 메우는 방식입니다.

**(1) Scheduled 트리거 + SQL 조건(Beta)**: 짧은 주기로 트리거가 깨어나고, SQL 웨어하우스에서 확인 쿼리를 돌려 **조건을 만족할 때만 본 Job을 시작**합니다.

- 조건 유형: `QUERY_RETURNS_ROWS`(결과 행이 1개 이상) 또는 `RESULT_VALUE_CHANGES`(결과 값이 이전 확인과 다름, **한 행 한 열**).
- 제약: **Beta**(워크스페이스 관리자가 Previews에서 켜야 함), 연속 트리거 미지원, 확인은 **SQL 웨어하우스에서 읽기 전용**, 시작 포함 **5분 타임아웃**, Run as 주체가 쿼리 대상 테이블 읽기 권한 필요.

```json
{
  "job_id": 9001,
  "new_settings": {
    "trigger": {
      "pause_status": "UNPAUSED",
      "table_update": { "table_names": ["main.sales.orders"], "condition": "ANY_UPDATED" },
      "sql_condition": { "sql_query_id": "<saved-query-id>", "warehouse_id": "<warehouse-id>", "trigger_mode": "QUERY_RETURNS_ROWS" }
    }
  }
}
```

(위는 공식 문서의 `table_update` + `sql_condition` 설정 예시이며, 스케줄 트리거에서는 `schedule` 쪽에 `sql_condition`을 둡니다.)

**(2) MySQL 변경 여부를 확인하는 쿼리**를 만드는 방법 (아래 두 가지는 **직접 테스트하지 않은 설계안**입니다)

- **Lakehouse Federation은 권장하지 않습니다.** 공식 문서 기준 쿼리 페더레이션은 **쿼리를 JDBC로 외부 DB에 푸시다운해 원격 DB에서 실행**하며(읽기 전용), 용도는 **임시 조회·BI·PoC**로 안내됩니다. 확인 쿼리를 자주 돌리면 **그 횟수만큼 MySQL에 쿼리가 갑니다.** 게다가 SQL 조건이 Federation 테이블 조회를 지원하는지도 문서에 명시되어 있지 않습니다(추정).
- 또는 스케줄 Job의 **첫 태스크에서 JDBC로 가벼운 확인**(예: 최대 `updated_at`, 행 수)을 하고 **If/else 조건 태스크**로 본 처리를 건너뜁니다. 확인용 컴퓨트가 매번 뜨는 비용이 있고, **마찬가지로 확인 횟수만큼 MySQL을 조회**합니다. 그래서 확인 주기를 짧게 가져가야 하는 요구에는 C가 맞지 않습니다.

**감지 신호의 한계(일반 설계 판단, 공식 확인 아님)**

| 확인 신호 | 놓치는 것 |
|---|---|
| `MAX(updated_at)` | **삭제**, `updated_at`을 갱신하지 않는 변경 |
| `COUNT(*)` | 값만 바뀌는 UPDATE, 삭제+삽입이 같은 수일 때 |
| 체크섬/전체 해시 | 큰 테이블에서 비용 큼 |

→ 삭제까지 정확히 반영해야 하면 C보다 **A나 B(로그 기반 CDC)** 가 안전합니다.

# 4-5. 비용 구조 비교 (금액이 아닌 구조, 요금은 직접 계산 필요)

| 항목 | A 통합 CDC(스케줄) | A 통합 CDC(continuous, Beta) | B DMS + 파일 도착 트리거 |
|---|---|---|---|
| Databricks 컴퓨트 | **스케줄 횟수 × 업데이트 시간.** 문서상 추출 단계가 **최소 10분**이라 60분 간격이면 하루 24회 × 최소 10분(=하루 최소 4시간)이 **변경 유무와 무관하게** 쌓일 수 있음(계산, 변경이 없을 때도 적용되는지는 미확인) | **24시간 상시** | **변경 파일이 올 때만** Job 실행 |
| 감시 비용 | Databricks 컴퓨트에 포함 | Databricks 컴퓨트에 포함 | 트리거 자체는 문서상 **스토리지 목록 조회 비용 외 추가 없음** + **DMS 상시 비용(AWS)** |
| 추가 비용 | UC 스테이징 볼륨 저장 | 동일 | S3 저장·요청, 작은 파일이 많을 때의 처리 오버헤드 |
| 운영 비용(사람) | 낮음(관리형) | 낮음 | **높음**(DMS 태스크, binlog, 파일 포맷, 재시작 관리) |
| 지연 | 스케줄 간격 | 가장 짧음 | DMS CDC 지연(**SLA 없음, 수 분 이상 가능**, AWS 문서) + 파일 감지 약 1분 + Job 시작·처리 |

- **"파일 트리거가 가장 낫다"는 조건부로 맞습니다.** 변경이 **드물고 몰려서** 오는 패턴이면 Databricks 컴퓨트를 변경 때만 쓰는 B가 유리할 가능성이 큽니다. 다만 **DMS 상시 비용이 고정으로 붙으므로** 총합으로 비교해야 합니다.
- 변경이 **거의 상시**(몇 분마다)이면 B는 Job이 자주 뜨며 기동 오버헤드가 커져서 **continuous나 짧은 스케줄이 나을 수** 있습니다. 파일 트리거의 **최소 트리거 간격·마지막 변경 후 대기**로 묶어 처리하세요.
- 테이블이 **많고 변경이 적으면** 테이블마다 DMS를 늘리는 것보다 통합 CDC(최대 250테이블/파이프라인)가 단순합니다.
- Lakeflow Connect 관리형 수집의 **과금 방식과 단가**, DMS 요금은 이 글에서 **확인하지 않았습니다.** 각 공식 요금표로 계산하세요.

# 5. 상황별 선택

| 상황 | 추천 |
|---|---|
| 분~시간 단위 지연 허용, 관리 부담 최소, 삭제 반영 필요 | **A** (통합 CDC, 60분 시작점으로 조정) + 하류에 Table update 트리거 |
| 변경 즉시(분 단위) 반영, 이벤트 기반 | **B** (DMS → S3 → 파일 도착 트리거) |
| CDC 도입이 어렵고(binlog 권한 없음), `updated_at`이 믿을 만하며 삭제 없음 | **C** (짧은 확인 주기 + 조건부 실행) |
| 변경이 드물고 지연이 커도 됨 | 현재처럼 **D**에서 주기만 늘리기 |

- **binlog를 쓸 수 있는지**가 첫 분기입니다. (ROW 포맷, 보존 기간 등 → `term-mysql-binlog` 글, 이전 글 8장 체크리스트)
- 하류 변환이 있으면 어떤 방식이든 **하류 Job은 Table update 트리거**로 연결하면 "적재된 뒤에만" 실행됩니다. 감시 가능한 테이블은 트리거당 최대 25개이고, 10개를 넘으면 file events가 필요합니다.

# 6. 주의점

- **트리거 간격 조절**: 파일 도착·테이블 갱신 트리거 모두 "최소 트리거 간격"과 "마지막 변경 후 대기"를 둬서 **작은 변경마다 Job이 뜨는 것**을 막으세요.
- **동시 실행**: 기본은 Job당 동시 실행 1개입니다. 실행 중 새 변경이 오면 대기 또는 건너뛰기가 되므로 **재실행에 안전(멱등)** 하게 만드세요. (→ 멱등성 용어 글)
- **권한**: Table update 트리거는 Run as 주체에 **감시 테이블 SELECT** 가 필요하고, 없으면 트리거 평가가 실패해 Job이 실행되지 않습니다.
- **비용 직관과 다름**: "변경이 있을 때만"이라도 감시(파일 목록 조회, 확인 쿼리, 웨어하우스 기동)에는 비용이 듭니다. 파일 도착·테이블 갱신 트리거는 문서상 **스토리지 목록·읽기 비용 외 추가 비용 없음**이고, SQL 조건은 **웨어하우스 실행 비용**이 듭니다.
- 이 글의 어떤 방식도 **MySQL 쪽 부하와 binlog 보존**(DMS/CDC가 멈췄을 때 로그가 쌓임)을 확인해야 합니다.

# 7. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | Job 트리거 종류에 외부 DB를 직접 감시하는 것은 없다 | **공식 문서** | Automate jobs with schedules and triggers (2026-11-13 갱신) |
| 2 | Table update 트리거의 감시 대상, 동작, 제한(25개 등), 권한 | **공식 문서** | Trigger jobs when source tables are updated (2026-11-06) |
| 3 | 파일 도착 트리거의 약 1분 확인, 재귀 감시, file events, 권한 | **공식 문서** | Trigger jobs when new files arrive (2026-11-13) |
| 4 | SQL 조건(Beta)의 조건 유형, 제약, 5분 타임아웃 | **공식 문서** | Add SQL conditions to job triggers (2026-12-07) |
| 5 | 통합 CDC는 triggered 기본, 60분 시작점, 최소 10분 추출, 연속 모드 Beta | **공식 문서** | Create an integrated CDC pipeline for MySQL (2026-11-23), MySQL ingestion connector (2026-11-16) |
| 6 | MySQL Lakehouse Federation은 Pro/Serverless SQL 웨어하우스에서 지원, 집계 푸시다운 | **공식 문서** | Run federated queries on MySQL (2026-12-02) |
| 7 | 쿼리 페더레이션은 원격 DB에 쿼리를 푸시다운하며 임시 조회·BI·PoC용이다 | **공식 문서** | Connect to external databases and catalogs (2026-11-12). SQL 조건이 Federation 테이블을 읽을 수 있는지는 **문서에 없음(추정, 직접 테스트 필요)** |
| 7-1 | 로그 기반 CDC는 최초 스냅샷 이후 binlog만 읽는다 | **공식 문서** | 통합 CDC 문서: 첫 실행에 스냅샷, 이후 binlog로 삽입·수정·삭제 수집 |
| 7-2 | 쿼리 기반 CDC는 커서 컬럼 조회가 매번 필요하다 | **공식 문서** | Lakeflow Connect query-based connector(커서 컬럼 증분). 기존 글 5-4절 |
| 8 | `MAX(updated_at)` 등의 감지 한계, 선택 기준 | **추정(일반 설계 판단)** | 공식 문서 아님 |
| 9 | 모든 방식의 동작과 비용 | **직접 테스트 아님** | 이 글은 공식 문서만으로 정리했고 실행·측정은 없음 |

- 직접 테스트가 없어 포트폴리오 자료는 만들지 않았습니다. A, B, C 중 하나를 실제로 구현해 테스트하면 근거를 추가하겠습니다.

# 8. 한 줄 정리

- Databricks 트리거는 **MySQL을 직접 보지 못합니다.** "변경 시에만 실행"하려면 **변경을 파일(DMS→S3)이나 Delta 갱신(통합 CDC)으로 바꿔 주는 층**이 필요하고, 그렇지 않으면 **확인 쿼리로 주기적으로 묻는 방식**이 됩니다.
- 삭제까지 정확히 반영하려면 **로그 기반 CDC(A 또는 B)**, 지연 허용이 있고 단순함이 우선이면 A, 이벤트 기반이면 B를 선택하세요.

# 관련 글
Amazon RDS와 Aurora(용어) · AWS DMS(용어) · MySQL → Delta 삭제 반영과 CDC · MySQL binlog · 멱등성 · SCD Type 1/2

## 🔗 참고
- [Automate jobs with schedules and triggers](https://docs.databricks.com/aws/en/jobs/triggers)
- [Trigger jobs when source tables are updated](https://docs.databricks.com/aws/en/jobs/trigger-table-update)
- [Trigger jobs when new files arrive](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers)
- [Add SQL conditions to job triggers (Beta)](https://docs.databricks.com/aws/en/jobs/trigger-sql-conditions)
- [MySQL ingestion connector (Lakeflow Connect)](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql)
- [Create an integrated CDC pipeline for MySQL](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-integrated-pipeline)
- [Run federated queries on MySQL](https://docs.databricks.com/aws/en/query-federation/mysql)
