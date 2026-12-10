---
title:  "[DE/CDC] MySQL → Delta 적재에서 삭제 데이터 반영하기: JDBC 증분의 한계와 CDC 선택지"
excerpt: "시간 컬럼 증분 적재가 물리 삭제를 반영하지 못하는 이유, PK 비교·논리 삭제·스냅샷 비교·Lakeflow query-based·로그 기반 CDC(binlog) 선택지와 사전 확인 사항을 공식 문서 기준으로 정리"

categories:
  - DataEngineering
tags:
  - [CDC, MySQL, Delta Lake, Lakeflow Connect, Binlog, AWS DMS, Databricks]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/mysql-delta-delete-sync-and-cdc/

date: 2026-11-30
last_modified_at: 2026-11-30
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Databricks: MySQL ingestion](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql) ·
[MySQL connector limits](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-limits) ·
[RDS·Aurora MySQL 설정](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-aws-rds-config) ·
[MySQL 권한](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-privileges) ·
[Query-based connector reference](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/query-based-reference) ·
[AUTO CDC](https://docs.databricks.com/aws/en/ldp/cdc) ·
[MERGE INTO](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into)
{: .notice--warning}

> 출발점은 **사용자가 정리한 질의응답 노트(2026-11-30)** 입니다. 이 글은 그 노트를 **공식 문서와 대조해 틀리거나 부족한 부분을 보완**한 것입니다. **직접 실행·측정한 테스트 결과는 없습니다.** 현재 적재 방식에 대한 서술은 **사용자 설명**이며 이 글이 확인한 것이 아닙니다. (11장 근거 표)    
> 노트와 달라진 점은 **9장**에 모았습니다.

# 1. 상황

- 원천은 **MySQL 호환 DB(Aurora MySQL 가정)**, 타깃은 **Delta 테이블**입니다.
- 현재 적재 방식 (사용자 설명):
  - 타깃 테이블이 **없으면 Full 적재**
  - **있으면 `created_at`·`updated_at` 시간 기준 1일 증분** 적재 (JDBC)
- 원천에서 **행이 삭제**되면 Delta에도 지워져야 하는지, CDC가 가능한지 확인하려 합니다.

# 2. 증상

원천에서 지운 행이 **Delta에 그대로 남아 있습니다.**

# 3. 원인

| 구분 | 설명 |
|---|---|
| 시간 컬럼 증분 | **"지금 남아 있는 행 중 최근 변경된 것"** 을 SELECT로 가져옴 |
| 물리 삭제된 행 | 원천에 **존재하지 않으므로 조회에 걸리지 않음** → 타깃에 남음 |
| 논리 삭제(플래그) | 삭제 플래그 변경 시 **`updated_at`이 갱신되면** 증분에 걸려 값이 넘어옴. 타깃에서 지우려면 **별도 조건**이 필요 |

- 로그 기반 CDC는 **변경 이력(binlog)** 을 읽으므로 삭제도 압니다. JDBC는 SQL로 **현재 데이터**를 조회하므로 binlog를 읽지 않습니다.

# 4. 기존 방식의 문제와 숨은 위험

```python
# 현재 방식 (개념)
src = (spark.read.format("jdbc")
       .option("url", "<jdbc-url>")
       .option("query", """
          SELECT * FROM sales.orders
          WHERE created_at >= CURDATE() - INTERVAL 1 DAY
             OR updated_at >= CURDATE() - INTERVAL 1 DAY""")
       .load())
src.createOrReplaceTempView("src")
spark.sql("MERGE INTO sales_dw.orders t USING src s ON t.order_id = s.order_id "
          "WHEN MATCHED THEN UPDATE SET * WHEN NOT MATCHED THEN INSERT *")
```

| 문제 | 설명 |
|---|---|
| **물리 삭제 미반영** | 위 원인 |
| **고정 1일 증분** | Job이 하루 실패하면 그날 변경분을 **영구 누락**(추정). 타깃의 `MAX(updated_at)`에서 **여유(overlap)를 두고** 읽는 방식이 안전 |
| `updated_at`이 갱신되지 않는 변경 | 증분에 걸리지 않음 (원천 애플리케이션이 `updated_at`을 항상 갱신하는지 확인 필요) |
| 중간 상태 유실 | 하루에 여러 번 바뀐 행은 **최종 상태만** 보임 (이력이 필요하면 CDC) |
| 트랜잭션 커밋 지연 | 오래 열려 있던 트랜잭션이 늦게 커밋되면 `updated_at` 기준에서 빠질 수 있음 (일반적 설계 이슈, 추정) → overlap + `MERGE`(멱등)로 완화 |

```python
# 개선 ①: 고정 1일 → 타깃 최대값 기준 + 여유
wm = spark.sql("SELECT COALESCE(MAX(updated_at), TIMESTAMP '1970-01-01') FROM sales_dw.orders").first()[0]
query = f"SELECT * FROM sales.orders WHERE updated_at >= '{wm}' - INTERVAL 1 HOUR"
```
- `MERGE`가 같은 PK를 덮어쓰므로 **겹쳐 읽어도 중복되지 않습니다.**

# 5. 개선: 삭제 반영 선택지

## 5-1. PK 비교 삭제 (JDBC 유지, 변경 범위가 가장 작음)

처리 순서:

1. 기존 **증분 `MERGE`** 를 먼저 실행
2. 원천의 **PK 전체**를 JDBC로 읽어 **staging 테이블**에 저장
3. **안전장치**: 키가 비어 있거나 **삭제 대상이 임계치(예: 5%)** 를 넘으면 **중단**
4. staging에 **없는** 타깃 행을 삭제

```python
keys = (spark.read.format("jdbc")
        .option("url", "<writer-jdbc-url>")                 # reader가 아닌 writer (복제 지연 방지)
        .option("query", "SELECT order_id FROM sales.orders")
        .load())
keys.write.mode("overwrite").saveAsTable("stg.orders_keys")

src_cnt = spark.table("stg.orders_keys").count()
tgt_cnt = spark.table("sales_dw.orders").count()
del_cnt = spark.sql("""SELECT count(*) FROM sales_dw.orders t
                       LEFT ANTI JOIN stg.orders_keys s ON t.order_id = s.order_id""").first()[0]
if src_cnt == 0 or del_cnt > tgt_cnt * 0.05:
    raise RuntimeError(f"삭제 반영 중단: src={src_cnt}, tgt={tgt_cnt}, 삭제대상={del_cnt}")
```

```sql
MERGE INTO sales_dw.orders t
USING stg.orders_keys s          -- 증분이 아닌 PK '전체'
ON t.order_id = s.order_id
WHEN NOT MATCHED BY SOURCE THEN DELETE
```

공식 문서로 확인한 `WHEN NOT MATCHED BY SOURCE`:

| 항목 | 내용 |
|---|---|
| 의미 | **소스에 대응 행이 없는 타깃 행**에 적용 |
| 동작 | `DELETE` 또는 `UPDATE SET`만 가능 (`INSERT` 불가) |
| 조건 | 추가 조건은 **타깃 컬럼만** 참조 가능 |
| 권장 | 변경되는 행 수를 **조건으로 제한** |
| 버전 | Databricks SQL, **Runtime 12.2 LTS 이상** |

```sql
-- 안전 강화: 삭제 범위를 제한 (예: 최근 2년 범위만 비교)
WHEN NOT MATCHED BY SOURCE AND t.created_at >= current_date() - INTERVAL 2 YEAR THEN DELETE
```
- (위 범위 조건은 **PK 비교 대상 범위와 staging 범위가 일치할 때만** 안전합니다. staging을 같은 범위로 읽도록 맞춰야 합니다. 설계 권고, 추정)

주의:
- **`USING`에 증분 데이터를 넣으면 기존 행이 대량 삭제됩니다.** 반드시 PK **전체**.
- **복제가 늦은 reader**에서 읽으면 **방금 적재한 행이 지워질 수** 있어 **writer**에서 읽거나 일관된 시점을 보장합니다.
- PK 전체 조회 부하가 큰 대형 테이블은 **범위 분할 비교**나 체크섬 비교를 검토합니다. (추정)

## 5-2. 원천 논리 삭제(플래그)

- 원천 애플리케이션이 삭제 플래그를 세우고 **`updated_at`을 갱신**하면, 증분에 걸려 오므로 타깃에서 지울 수 있습니다.

```sql
MERGE INTO sales_dw.orders t USING src s ON t.order_id = s.order_id
WHEN MATCHED AND s.is_deleted = 'Y' THEN DELETE
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED AND s.is_deleted <> 'Y' THEN INSERT *
```
- **원천 시스템 변경**(플래그 도입, `updated_at` 갱신 보장)이 필요하고, 이미 물리 삭제된 과거 행에는 효과가 없습니다.

## 5-3. 스냅샷 비교로 삭제 감지 (AUTO CDC FROM SNAPSHOT) — 노트에 없던 선택지

JDBC로 **전체 스냅샷**을 읽는 구조라면, Databricks의 **AUTO CDC FROM SNAPSHOT**이 **연속된 스냅샷을 비교해 삽입·수정·삭제를 도출**합니다. (Python: `create_auto_cdc_from_snapshot_flow`)

| 항목 | 내용 | 근거 |
|---|---|---|
| 기본 동작 | 키가 타깃에 없으면 **삽입**, 있으면 **값이 바뀐 경우에만 갱신**, **타깃에는 있고 소스에는 없는 키는 삭제** | **공식 문서(원문 확인)** |
| 스냅샷 공급 | `source`는 테이블/뷰 이름 또는 **(스냅샷 DataFrame, 버전)을 돌려주는 Python 함수**. SQL은 `FROM SNAPSHOT (...)` + 선택적 **`WITH VERSION (...)`** | **공식 문서(원문 확인)** |
| 제약 | **expectations 정의 불가** | **공식 문서(원문 확인)** |
| 조합 | **SCD Type 1 타깃**에서는 정기 스냅샷 + 그 사이의 저지연 CDC 피드를 **함께** 쓸 수 있음 (트리거 파이프라인 조건) | **공식 문서(원문 확인)** |
| 한계 | **스냅샷 사이의 중간 변경은 알 수 없음** (A→B→C가 A→C로 보임) | 검색 요약. **열람한 페이지에서 해당 문구를 찾지 못함** → 구조상의 해석(추정)으로 취급 |
| 위험 | 스냅샷이 **아직 로딩 중**일 때 비교하면 **잘못된 삭제** 가능 | 구조상의 해석(추정). 삭제 규칙이 "소스에 없는 키 삭제"인 점에서 도출 |

- 대용량이면 매번 전체 스냅샷 비용이 크므로 5-1(PK만 조회)이 가볍습니다. (추정)

## 5-4. Lakeflow Connect query-based connector

JDBC/Lakehouse Federation 기반의 **커서(시간 컬럼) 증분** 커넥터이며, 삭제 반영 옵션이 있습니다.

| 항목 | 내용 (공식 문서) |
|---|---|
| 커서 컬럼 | **단조 증가하는 단일 컬럼** (복수면 `INVALID_CURSOR_COLUMNS`), **커서가 NULL인 행은 적재 안 됨** |
| 모드 | `SCD_TYPE_1`(기본), `SCD_TYPE_2`, `APPEND_ONLY` |
| `primary_keys` | **SCD_TYPE_1/2에서 필수** |
| **논리 삭제** | `deletion_condition`(예: `deleted_at IS NOT NULL`). **API로만 설정**. 일치 행은 제거(SCD1) 또는 삭제 표시(SCD2) |
| **물리 삭제** | `hard_deletion_sync_min_interval_in_seconds`. **Beta, API로만 설정.** PK를 스냅샷해 **소스에 없는 행을 삭제로 처리**. **`SCD_TYPE_2`에서는 미지원**, `primary_keys` 필요 |
| 소스 | MySQL 및 MariaDB를 포함 (외부 연결 방식) |

- **"SCD Type 2 불가"가 아니라 "물리 삭제 동기화와 SCD_TYPE_2 조합이 불가"** 입니다. (노트 표현 정정)

## 5-5. 로그 기반 CDC (binlog)

**binlog**는 MySQL의 **INSERT/UPDATE/DELETE를 순서대로 기록하는 로그**입니다. 이를 읽는 도구가 삭제 이력까지 압니다.

| 도구 | 테이블 지정 | Delta 반영 |
|---|---|---|
| **Databricks Lakeflow Connect (Integrated CDC 파이프라인)** | 파이프라인 정의에서 `source_schema`, `source_table` 지정 | 커넥터가 적용. 기능 표에서 **SCD type 2 지원이 확인됨** |
| **AWS DMS → S3** | table mapping의 selection rule | CDC 파일의 **`Op`(I/U/D)** 를 **AUTO CDC 또는 `MERGE`** 로 반영 |

Databricks 문서 현황:
- MySQL 적재는 **Integrated CDC 파이프라인**(추출과 적용을 한 파이프라인에서)을 안내합니다.
- **gateway 기반 아키텍처는 Public Preview이며 신규 고객에게 제공되지 않습니다.**
- Integrated CDC 파이프라인 자체의 **GA/Beta 표기는 열람한 페이지에 없습니다.** → 워크스페이스에서 사용 가능한지, 출시 상태를 **직접 확인**해야 합니다.
- **행 단위 DELETE가 어떻게 반영되는지는 열람한 페이지에 서술이 없습니다.** 삭제 반영이 목적이면 **도입 전에 반드시 확인**해야 합니다. (미확인)

DMS를 쓸 때의 주의 (AWS DMS 문서 **원문 확인**, 2026-11-30):
- 기본값(`CdcInsertsOnly=false`)에서 CSV/Parquet CDC 레코드의 **첫 필드에 `I`/`U`/`D`** 가 들어갑니다.
- **`CdcInsertsOnly=true`** 이면 **INSERT만**, **`CdcInsertsAndUpdates=true`** 이면 **INSERT와 UPDATE만** 파일에 기록됩니다. 두 설정은 **같은 엔드포인트에서 동시에 켤 수 없고**, 둘 다 **DELETE를 기록하지 않으므로** 삭제 반영 용도에는 쓰면 안 됩니다. (삭제 미기록은 두 설정의 서술에서 도출한 해석)
- **`TimestampColumnName`** 을 설정하면 **STRING 컬럼**이 추가됩니다. **CDC 행은 원천 DB의 커밋 시각**, **전체 적재(full load) 행은 DMS가 타깃으로 옮긴 시각**(`UseTaskStartTimeForFullLoadTimestamp=true`면 태스크 시작 시각)이 들어갑니다. 형식은 `yyyy-MM-dd HH:mm:ss.SSSSSS`(기본 마이크로초).
- **Parquet 출력은 여러 테이블에 걸친 원래 트랜잭션 순서가 보존되지 않아**, 문서는 이 타임스탬프 컬럼으로 순서를 재구성하라고 안내합니다. 이 컬럼이 AUTO CDC의 **`sequence_by`** 후보입니다. (`sequence_by`는 **정렬 가능한 타입, NULL 불가** — Databricks 문서. 위 문자열 형식은 사전순 정렬이 시간순과 일치하는 형태이나 이 점은 해석임)
- MySQL 소스는 **binlog가 표준 블록 스토리지가 아닌 곳(예: Amazon S3)에 있으면 CDC가 동작하지 않습니다.**
- **read replica를 CDC 소스로** 쓰면 문서가 **데이터 유실 가능성**을 경고합니다. primary에 커밋됐지만 복제 지연 때문에 DMS 태스크 시작 이후에야 replica에 반영된 트랜잭션은 full load/CDC 어디에도 기록되지 않을 수 있습니다. 복제 지연이 길수록 위험이 커지며, replica 사용 시 **`log_slave_updates=TRUE`** 가 필요합니다.
- DMS 계정 권한: **`REPLICATION CLIENT`**, **`REPLICATION SLAVE`**(둘 다 **CDC 태스크에만** 필요), 복제 대상 테이블 **`SELECT`**. 보존 설정 점검에는 `mysql.rds_configuration`의 `SELECT`가 필요합니다.
- 소스 설정: **`binlog_format=ROW`**, **`binlog_row_image=FULL`**, (DMS 3.4.7 이하는 `binlog_checksum=NONE`). MySQL에서 `binlog_format`은 **동적 파라미터라 재부팅 없이 바뀌지만 새 세션에만 적용**되므로, 기존 세션이 MIXED로 binlog를 계속 쓸 수 있어 **변경 후 DB 또는 DML 애플리케이션을 재시작**하라고 안내합니다.

AUTO CDC 삭제 반영 (공식 문서):

```python
# Python: 삭제 이벤트 지정 (예: DMS의 Op 컬럼)
dp.create_auto_cdc_flow(
    target="sales_dw.orders",
    source="stg.orders_cdc_raw",
    keys=["order_id"],
    sequence_by="commit_ts",
    apply_as_deletes=expr("Op = 'D'"),
    stored_as_scd_type=1)
```
- **SCD Type 1**: 현재 상태만 유지, 삭제된 키는 결과에서 사라짐. **SCD Type 2**: 이력 유지(`__START_AT`/`__END_AT`), 삭제 시 `__END_AT`이 채워짐.
- **순서 어긋남**은 `sequence_by`로 처리되고, 정렬 컬럼은 **정렬 가능한 타입, NULL 불가**입니다.

# 6. 선택지 비교

| 방안 | 삭제 반영 시점 | 필요 조건 | 제약 |
|---|---|---|---|
| **PK 비교 (JDBC)** | 비교 실행 시 | 조회 권한, PK | PK 전체 조회 부하, 중간 변경 이력 없음 |
| **원천 논리 삭제** | 증분 실행 시 | 원천 수정, `updated_at` 갱신 | 원천 시스템 변경, 과거 물리 삭제 불가 |
| **스냅샷 비교 (AUTO CDC FROM SNAPSHOT)** | 파이프라인 실행 시 | 전체 스냅샷 제공 | 중간 변경 유실, 로딩 중 스냅샷 위험 |
| **Lakeflow query-based** | 삭제 스캔/조건 실행 시 | `primary_keys`, API 설정 | 물리 삭제 추적은 **Beta**, **SCD2와 조합 불가**, 커서 컬럼 1개 |
| **로그 기반 CDC** | 파이프라인 실행 시 | **writer 접속**, binlog, 수집 도구 | DB 설정·권한, 도구 선정 |

# 7. CDC가 이미 적용되어 있는지 확인하는 방법

"CDC 적용"이라는 **단일 설정은 없습니다.** 다음을 순서대로 봅니다. (SQL은 MySQL 클라이언트에서 **writer**에 접속해 실행)

```sql
-- 1) binlog 설정
SHOW GLOBAL VARIABLES
WHERE Variable_name IN ('log_bin', 'binlog_format', 'binlog_row_image');

-- 2) 지금 binlog를 읽고 있는 접속 (PROCESS 권한 필요)
SELECT id, user, host, command, time, state
FROM information_schema.processlist
WHERE command LIKE 'Binlog Dump%';
```

| 확인 결과 | 해석 |
|---|---|
| 설정이 켜져 있음 | CDC를 **쓰고 있다는 뜻은 아님** (복제·백업 등 다른 용도일 수 있음) |
| 접속 결과가 없음 | **주기적으로 접속하는 도구**는 있을 수 있음 |
| 추가 확인 | **AWS DMS 태스크, Databricks 수집 파이프라인(MySQL 연결), Debezium 커넥터**가 있는지 각 시스템에서 확인 |

- Aurora MySQL은 **`binlog_format` DB 클러스터 파라미터**로 binlog를 켭니다 (**기본값 `OFF`**, `ROW`/`STATEMENT`/`MIXED` 중 선택). **기본 파라미터 그룹은 수정할 수 없어 커스텀 클러스터 파라미터 그룹**을 만들어 연결해야 하고, **`OFF`에서 다른 값으로 바꿀 때는 클러스터 재부팅**이 필요합니다. `binlog_format`을 `OFF`로 두면 `log-bin`도 자동으로 `OFF`가 됩니다. (AWS Aurora 문서 **원문 확인**)
- AWS 문서는 일반 복제용으로 `MIXED`를 권장하지만, **Databricks 커넥터와 DMS CDC는 `ROW`가 필요**합니다.
- **`binlog_row_image`는 Aurora에서 수정 가능한 클러스터 파라미터**로 나열됩니다. (원문 확인)
- 재부팅 후 **실제 반영 여부**(`SHOW GLOBAL VARIABLES`)를 반드시 재확인하세요. (재확인 권고)
- Aurora MySQL은 **binlog 파일에 직접 접근할 수 없다**고 문서에 적혀 있습니다. `SHOW BINARY LOGS` 같은 명령의 동작은 **MySQL 매뉴얼이 접속 차단(403)으로 열리지 않아 확인하지 못했습니다.** (일반 지식)

# 8. CDC 적용 전 확인 사항 (보완 체크리스트)

- [ ] **Aurora writer(primary) 접속** 허용 — **reader endpoint, read replica, RDS Proxy는 미지원** (Databricks 문서). RDS MySQL은 **백업을 켠 read replica는 가능**
- [ ] **버전**: Aurora MySQL **5.7.mysql_aurora.2.12.2 이상**, RDS MySQL **5.7.44 이상**. **MariaDB·기타 MySQL 호환 DB는 미지원**
- [ ] **`binlog_format=ROW`, `binlog_row_image=FULL`** (`binlog_row_value_options=PARTIAL_JSON`은 **미지원**). Aurora는 **클러스터 파라미터 그룹**에서 설정, 변경 후 **재부팅·반영 확인**
- [ ] **binlog 보존**: 최소 **24시간**, Databricks 권장 **7일(168시간)**. 낮으면 커넥터가 처리하기 전에 **정리될 수 있음**
  ```sql
  CALL mysql.rds_set_configuration('binlog retention hours', 168);
  ```
  - Aurora MySQL 문서: 설정하지 않으면 **기본 24시간**, 최대 **2160시간(90일)** (Aurora MySQL 2.11.0 이상, 3). 최대보다 큰 값은 최대로 적용됩니다.
- [ ] **복제 계정 권한**:
  - `REPLICATION SLAVE`, `REPLICATION CLIENT` (전체 `*.*`)
  - 대상 테이블 `SELECT`
  - `mysql.user`의 `SELECT(plugin, user)`
  - **`mysql_native_password` 인증은 미지원**
- [ ] **네트워크**: Databricks 또는 DMS에서 **writer로의 연결**
- [ ] **수집 도구 선정**: 워크스페이스에서 사용 가능한지, 출시 상태
- [ ] **테이블 수·크기**: 파이프라인당 **250개 이하 권장**, **10 MiB 초과 값은 빈 값**으로 적재, **공간(spatial) 타입 미지원**
- [ ] **원천 테이블 삭제 시** 타깃 테이블은 **자동 삭제되지 않음**(수동 삭제), 삭제된 컬럼은 **inactive 처리**
- [ ] (gateway 방식 한정) gateway는 **binlog가 정리되기 전에 변경을 가져오도록 계속 실행**됨

# 9. 노트에서 보완·정정한 부분

| 노트의 내용 | 확인 결과 |
|---|---|
| Lakeflow Connect가 **SCD Type 1 또는 2**로 반영 | MySQL 페이지 기능 표에서 확인된 것은 **SCD type 2 지원**. **Type 1은 열람한 페이지에서 확인 못 함** |
| Lakeflow Connect가 삭제를 반영 | **행 단위 DELETE 처리 방식이 열람한 페이지에 서술 없음** → 도입 전 확인 필요 |
| query-based: "**SCD Type 2 불가**" | SCD2 자체는 **지원**. **물리 삭제 동기화(Beta)와 SCD2 조합이 불가** |
| query-based: "primary_keys, API 설정" | 맞음. 추가로 **논리 삭제는 `deletion_condition`(API)** 으로 가능하다는 점이 누락됨 |
| 복제 권한: `REPLICATION SLAVE/CLIENT` | 부족. **대상 테이블 `SELECT`, `mysql.user`의 `SELECT(plugin,user)`** 필요, **`mysql_native_password` 미지원** |
| Aurora는 reader 불가, writer + binlog | 맞음. 추가: **RDS Proxy 미지원, MariaDB 미지원, 최소 버전**, RDS는 read replica 가능 |
| binlog 보존 7일 권장 | 맞음. 최소 24시간, **설정 명령**(`rds_set_configuration`) 보완 |
| 파라미터 변경 후 재부팅 | Aurora는 **binlog `OFF`→다른 값에서 재부팅 필요**(AWS 문서, 검색 확인). 파라미터별 재부팅 필요 여부는 **개별 확인** |
| 삭제 반영 방안 4개 | **AUTO CDC FROM SNAPSHOT**(스냅샷 비교) 누락 → 5-3에 추가 |
| "1일 고정 증분은 job 실패 시 누락" | 맞음. 개선 코드와 **트랜잭션 지연 위험**을 보완 |
| DMS → `Op` 컬럼(I/U/D) | 맞음. 추가: **`CdcInsertsOnly`/`CdcInsertsAndUpdates`는 삭제 누락**, **`TimestampColumnName`을 순서(sequence) 후보로** |
| PK 비교 `MERGE` | 맞음(문법·버전 확인). 추가: **삭제 범위 조건**, **빈 키/임계치 안전장치**, **reader 복제 지연** |
| Q4의 프로세스리스트 확인 | 가능하나 **Binlog Dump 접속이 없다고 CDC 미사용이 아님**. DMS/Debezium/Databricks 파이프라인 직접 확인이 필요 |

# 10. 상황별 선택

| 상황 | 선택 |
|---|---|
| **삭제 반영만** 필요, DB 설정 변경 불가 | **PK 비교 (5-1)** |
| 원천을 수정할 수 있음 | **논리 삭제 + `updated_at` 갱신 보장 (5-2)** |
| 전체 스냅샷을 이미 읽음 | **AUTO CDC FROM SNAPSHOT (5-3)**, 단 로딩 중 스냅샷 주의 |
| Databricks 관리형으로 간단히 | **query-based connector (5-4)**, 물리 삭제는 Beta·SCD2 불가 확인 |
| **변경 이력**이 필요하거나 **반영이 빨라야** 함 | **로그 기반 CDC (5-5)** + 8장 체크리스트 |

# 11. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 현재 적재 방식(Full/1일 증분), 삭제가 반영되지 않는 현상 | **사용자 설명** | 사용자 노트 기준. 이 글이 직접 확인한 것이 아님 |
| MySQL Integrated CDC 파이프라인, gateway 신규 고객 미제공, binlog 요건·보존 권장, 지원 버전, Aurora reader 미지원, RDS Proxy 미지원, 권한 요건, 제한사항(250개, 10 MiB, spatial) | **공식 문서** | Databricks Lakeflow Connect MySQL 페이지들 |
| query-based connector의 커서·`primary_keys`·`deletion_condition`·물리 삭제 Beta·SCD2 조합 불가 | **공식 문서** | Databricks Query-based connector reference |
| `MERGE ... WHEN NOT MATCHED BY SOURCE` 문법과 조건 | **공식 문서(원문 확인)** | Databricks MERGE INTO 페이지: 조건은 **타깃 컬럼만** 참조, 동작은 `DELETE`/`UPDATE`, 여러 절은 순서대로 평가되며 **마지막 절을 제외하고 조건 필요**. 버전은 페이지의 "Databricks Runtime 12.2 LTS or above" 표기(이미지 대체 텍스트) |
| AUTO CDC의 SCD 1/2, `apply_as_deletes`, `sequence_by` 조건 | **공식 문서** | Databricks AUTO CDC 페이지 |
| AUTO CDC FROM SNAPSHOT의 삭제 도출, `WITH VERSION`, expectations 불가, CDC 피드와 조합 | **공식 문서(원문 확인)** | Databricks `create_auto_cdc_from_snapshot_flow`, AUTO CDC 페이지 |
| 스냅샷 사이 중간 변경 유실, 로딩 중 스냅샷의 오삭제 위험 | **추정** | 열람한 페이지에서 직접 서술을 찾지 못함. 삭제 규칙에서 도출한 해석 |
| DMS `Op`(I/U/D), `CdcInsertsOnly`/`CdcInsertsAndUpdates`, `TimestampColumnName`(CDC=커밋 시각, full load=전송 시각), binlog 저장 위치 제한, read replica 유실 경고, 권한, binlog 요건 | **공식 문서(원문 확인)** | AWS DMS 사용자 가이드의 S3 타깃, MySQL 소스 페이지 (2026-11-30 열람) |
| `CdcInserts*`가 DELETE를 기록하지 않는다는 점 | **공식 문서 서술에서 도출** | 두 설정의 서술(INSERT만 / INSERT+UPDATE만)에서 도출한 해석 |
| Aurora `binlog_format` 클러스터 파라미터(기본 OFF), `OFF`→변경 시 재부팅, `binlog_row_image` 수정 가능, binlog 보존 기본 24시간·최대 90일 | **공식 문서(원문 확인)** | AWS Aurora 사용자 가이드 binlog 복제 설정, 파라미터 레퍼런스 페이지 |
| `SHOW GLOBAL VARIABLES`, processlist `Binlog Dump`, `SHOW BINARY LOGS` | **일반 지식(공식 확인 안 함)** | MySQL 매뉴얼(dev.mysql.com)이 접속 차단(403)으로 열리지 않아 확인하지 못함 |
| 5-1의 안전장치(임계치), 범위 제한 조건, 대형 테이블 비교 방식, 커밋 지연 위험 | **추정(설계 제안)** | 문서 규칙을 조합한 설계 |
| 직접 테스트·실측 결과 | **없음** | 환경·런타임 버전: **기록 없음, 기록 권장** |

# 12. 한 줄 정리

- **시간 컬럼 JDBC 증분은 물리 삭제를 반영하지 못한다.** 삭제만 필요하면 **증분 `MERGE` 후 PK 전체 비교**(안전장치 포함)가 변경 범위가 가장 작다.
- **로그 기반 CDC는 가능**하지만 **Aurora writer 접속, binlog ROW/FULL, 7일 보존, 복제 권한, 수집 도구**가 필요하다. Lakeflow Connect의 **행 삭제 반영 방식과 출시 상태는 도입 전에 직접 확인**한다.

# 관련 용어
[CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [SCD Type 1/2](/dataengineering/term-scd-type-1-2/), [MySQL binlog](/dataengineering/term-mysql-binlog/), [MERGE의 NOT MATCHED BY SOURCE](/dataengineering/term-merge-not-matched-by-source/), [멱등성](/dataengineering/term-idempotency/), [Staging 후 전환 패턴](/dataengineering/term-staging-swap-pattern/)

## 🔗 참고
- [Databricks: MySQL ingestion](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql)
- [Databricks: MySQL connector limits](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-limits)
- [Databricks: Configure RDS and Aurora MySQL for ingestion](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-aws-rds-config)
- [Databricks: MySQL privileges](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-privileges)
- [Databricks: Query-based connector reference](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/query-based-reference)
- [Databricks: The AUTO CDC APIs](https://docs.databricks.com/aws/en/ldp/cdc)
- [Databricks: create_auto_cdc_from_snapshot_flow](https://docs.databricks.com/aws/en/ldp/developer/ldp-python-ref-apply-changes-from-snapshot)
- [Databricks: MERGE INTO](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into)
- [AWS DMS: Using Amazon S3 as a target](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.S3.html)
- [AWS DMS: Using a MySQL-compatible database as a source](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MySQL.html)
- [AWS: Setting up binary log replication for Aurora MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Replication.MySQL.SettingUp.html)
