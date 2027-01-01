---
title:  "[DE/Spark] JDBC 쓰기의 트랜잭션 범위와 '전부 성공/전부 실패' 설계"
excerpt: "Delta의 ACID가 Oracle 같은 외부 JDBC 대상에는 적용되지 않는 이유, 실패 시 되돌리는 방법, staging 후 전환·replaceWhere·idempotent write 설계를 공식 문서와 Spark 소스로 확인해 정리"

categories:
  - Spark
tags:
  - [JDBC, Oracle, Delta Lake, Transaction, Idempotency, Databricks]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/spark-jdbc-write-transaction-guide/

date: 2026-11-26
last_modified_at: 2027-01-01
---

공식 문서와 Spark 소스 코드를 참고하여 정리하였습니다. (확인일: 2026-12-15)    
[Spark: JDBC data source](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html) ·
[Databricks: ACID guarantees](https://docs.databricks.com/aws/en/lakehouse/acid) ·
[Databricks: Selective overwrite](https://docs.databricks.com/aws/en/delta/selective-overwrite) ·
[Databricks: Table history and RESTORE](https://docs.databricks.com/aws/en/tables/history) ·
[Databricks: foreachBatch](https://docs.databricks.com/aws/en/structured-streaming/foreach) ·
[Spark 소스: JdbcUtils.scala](https://github.com/apache/spark/blob/master/sql/core/src/main/scala/org/apache/spark/sql/execution/datasources/jdbc/JdbcUtils.scala)
{: .notice--warning}

> Spark JDBC 쓰기는 공식 JDBC 문서에 트랜잭션 서술이 없어서, **Spark 소스 코드(`JdbcUtils.savePartition`)**, Databricks·Delta 문서, Oracle 19c 문서를 함께 대조해 정리했습니다. 실패했을 때 남는 행은 로컬에서 직접 시험했습니다.

관련 글: [Oracle → Delta 병렬 적재가 부분 실패할 때](/dataengineering/databricks-oracle-jdbc-partial-load/) (같은 주제를 **읽기·적재 쪽**에서 다룬 글)

# 1. 상황

Spark로 데이터를 **Oracle 같은 외부 DB에 쓰는(이관)** 작업을 하고 있습니다. Delta 테이블에서는 write가 실패해도 "반쯤 들어간" 상태가 남지 않았으니, **외부 DB에서도 Spark 작업 전체가 하나의 원자적 트랜잭션**일 것이라고 기대하기 쉽습니다.

# 2. 핵심 요약

> **Delta의 트랜잭션 보장은 외부 JDBC 대상에 자동으로 적용되지 않습니다.** Spark 작업 전체가 Oracle에서 하나의 원자적 트랜잭션으로 처리된다고 가정할 수 없습니다.

| | Delta 테이블 | 외부 RDB (JDBC) |
|---|---|---|
| 보장 | **Delta 트랜잭션 경계** 안에서 ACID | **파티션별 DB 트랜잭션** (Spark 소스에서 확인) |
| 의미 | Delta 로그에 대한 커밋 | **Spark 작업 전체를 아우르는 단일 commit/rollback은 기본 보장 아님** |

- **Delta 쪽은 공식 문서로 확인**됩니다. 기본적으로 **SQL 문 하나가 테이블 하나에 대한 하나의 원자적 트랜잭션**이고, 데이터 파일을 먼저 쓴 뒤 **트랜잭션 로그에 커밋 항목이 기록되어야** 테이블의 일부가 됩니다. 커밋되지 않은 파일은 테이블에 포함되지 않습니다. (Databricks ACID 페이지) 이 페이지는 **Delta 기반 테이블에 대한 설명**이며 외부 시스템은 범위 밖입니다.
- **"JDBC는 파티션별 커넥션·트랜잭션"** 은 **Spark 소스 코드로 확인**했습니다. `JdbcUtils.saveTable`이 `foreachPartition`으로 `savePartition`을 호출하고, `savePartition`은 **파티션마다 커넥션을 열어 `setAutoCommit(false)` → 배치 INSERT → `commit()`**, 실패하면 **`rollback()`** 합니다(DB가 트랜잭션을 지원하고 isolation level이 `NONE`이 아닐 때). 즉 **커밋 단위는 파티션**이고 작업 전체를 묶는 트랜잭션은 없습니다. 반면 **Spark 공식 JDBC 문서에는 트랜잭션·롤백·원자성에 대한 서술이 없고**, `numPartitions`가 **최대 동시 JDBC 커넥션 수**를 정하며 쓸 파티션이 이 값을 넘으면 **`coalesce(numPartitions)`** 로 줄인다는 점만 적혀 있습니다.

# 3. 대상별 쓰기의 트랜잭션 범위

| 대상 | 실패 시 동작 | 근거 |
|---|---|---|
| **JDBC** (Oracle, MySQL, PostgreSQL) | **파티션마다 각자 커넥션·트랜잭션으로 커밋** | Spark 소스 `JdbcUtils.savePartition` (공식 문서에는 서술 없음) |
| **Parquet/CSV** (S3, ADLS, HDFS) | **파일 단위**로 씀. 작업이 끝나야 `_SUCCESS` 생김(오픈소스 Spark 기준) | Databricks는 다른 방식(7장) |
| **Delta Lake** | **한 번의 write는 원자적**, 실패하면 커밋 안 됨 | **공식 문서** |

## 3-1. 실패하면 이런 모양이 됩니다 (소스 동작 기반 해석, 로컬 시험으로 확인)

```
파티션 0~5: 각자 커밋 완료
파티션 6  : 실패 → 이 파티션만 롤백
결과      : Oracle에는 파티션 0~5의 데이터만 들어가 있음 (부분 적재)
```

- 이 상태에서 **그냥 재실행하면 0~5가 중복**됩니다. 그래서 **재실행 전에 정리가 먼저**여야 합니다.

# 4. 원래 상태로 돌리는 방법

| 대상 | 방법 |
|---|---|
| **Delta** | `DESCRIBE HISTORY`로 어디까지 커밋됐는지 확인 → `RESTORE TABLE ... TO VERSION AS OF <이관 전 버전>` |
| **JDBC** | 대상 테이블을 이관 전 상태로 복구. **신규 적재였다면 `TRUNCATE`**, **기존 데이터가 있었다면 적재 시각·키 범위 기준으로 `DELETE`**. 재실행 시 **중복이 생기지 않게 정리를 먼저** |
| **파일** | (오픈소스 Spark 기준) 대상 경로에 `_SUCCESS`가 있는지 확인. **없으면 그 경로는 불완전하니 통째로 삭제하고 재실행** |

## 4-1. Delta 복구 (공식 문서로 확인)

```sql
DESCRIBE HISTORY SALES.ORDERS;                       -- 어떤 버전까지 커밋됐는지
RESTORE TABLE SALES.ORDERS TO VERSION AS OF 42;      -- 이관 전 버전으로
```

- `RESTORE`는 **히스토리를 지우는 것이 아니라 새 커밋**으로 기록됩니다. 해당 버전의 **로그와 데이터 파일을 둘 다 보존**하고 있어야 하며, **`VACUUM`으로 파일이 삭제된 뒤에는 복구할 수 없습니다.** (`delta.logRetentionDuration` 기본 30일, `delta.deletedFileRetentionDuration` 기본 7일)
- `MODIFY` 권한이 필요하고, `RESTORE`는 데이터 변경 작업이라 **스트리밍으로 이 테이블을 읽는 쪽에는 중복처럼 보일 수 있습니다.**

## 4-2. Oracle 쪽 `TRUNCATE`/`DELETE` 주의 (Oracle 19c 문서 원문 확인)

- Oracle 문서(19c Concepts): **"데이터베이스는 모든 DDL 문 전후에 암묵적 COMMIT을 실행한다."** 현재 트랜잭션에 DML이 있으면 **먼저 커밋한 뒤 DDL을 별도의 단일 문 트랜잭션으로 실행하고 커밋**합니다. `CREATE`, `DROP`, `RENAME`, `ALTER` 등이 해당합니다.
- `TRUNCATE TABLE` 문서(SQL Language Reference): **"TRUNCATE TABLE 문은 롤백할 수 없고, FLASHBACK TABLE로도 비워진 내용을 되찾을 수 없다."** (private temporary table의 TRUNCATE는 기존 트랜잭션을 커밋하지 않는다는 예외가 문서에 있음)
- 따라서 "TRUNCATE로 정리"는 **되돌릴 수 없는 정리**입니다. **신규 적재 테이블**이거나 **정리 대상이 확실할 때**만 쓰고, 기존 데이터가 섞여 있으면 `DELETE ... WHERE load_ts = ...`처럼 **범위를 좁혀서** 지웁니다.

# 5. 전부 성공하거나 전부 실패하게 설계하는 방법

## 5-1. Staging 후 전환 (가장 확실한 방법)

```
(1) Spark → 임시(staging) 테이블에 먼저 쓴다
(2) 건수·체크섬을 검증한다
(3) 한 번의 트랜잭션으로 본 테이블에 반영한다
(4) 실패하면 staging만 지우면 된다 → 본 테이블은 영향 없음
```

```python
# (1) staging 에 먼저 쓴다 (실패해도 본 테이블은 무관)
(df.write.format("jdbc")
   .option("url", "<jdbc-url>")
   .option("dbtable", "SALES.ORDERS_STG")
   .option("user", "<user>").option("password", "<password>")
   .option("numPartitions", 4).option("batchsize", 5000)
   .mode("overwrite").option("truncate", "true")
   .save())
```

```sql
-- (3) DB 안에서 한 번에 반영
INSERT INTO SALES.ORDERS SELECT * FROM SALES.ORDERS_STG;
COMMIT;
```

- `BEGIN; INSERT INTO target SELECT * FROM staging; COMMIT;` 형태로 쓰는 예가 흔합니다. **Oracle 문서(19c Concepts, `SET TRANSACTION`)** 에 따르면 **트랜잭션은 "첫 번째 실행 가능한 SQL 문"에서 암묵적으로 시작**되고(DML, DDL, `SET TRANSACTION` 포함), **`COMMIT` 또는 `ROLLBACK`으로 끝납니다.** 별도의 `BEGIN TRANSACTION` 문은 문서에서 찾지 못했고, 명시적으로 시작하려면 `SET TRANSACTION`(트랜잭션의 첫 문이어야 함)을 씁니다. 따라서 **Oracle에서는 `INSERT ... SELECT` 후 `COMMIT`** 으로 쓰는 것이 맞습니다. (`BEGIN`이 PL/SQL 블록의 시작이라는 점은 PL/SQL 문서를 열람하지 않은 **일반 지식**입니다.)
- **테이블 이름 바꿔치기(rename/swap)** 는 DDL이라 **문 전후에 암묵적 커밋**이 일어나고(위 문서), **여러 테이블을 바꾸면 전체가 하나의 원자적 트랜잭션이 되지는 않습니다.** (두 사실의 조합은 추정)
- 파티션 단위 교체가 필요하면 Oracle의 **`ALTER TABLE ... EXCHANGE PARTITION`** 이 후보입니다. 문서(SQL Language Reference)에 따르면 파티션과 **비파티션 테이블의 세그먼트(테이블스페이스·로깅 등 세그먼트 속성 포함)를 교환**하고, **기본값은 `WITH VALIDATION`(교환 테이블의 행이 파티션 범위에 맞지 않으면 오류)** 이며, 교환 대상 객체의 **글로벌 인덱스는 무효화**되어 `UPDATE INDEXES` 등으로 갱신해야 합니다. 글로벌 통계는 교환되지 않으므로 `DBMS_STATS`로 다시 수집합니다. 이 역시 DDL이므로 **암묵적 커밋**이 일어납니다. (EXCHANGE PARTITION의 암묵적 커밋은 ALTER 문이 DDL이라는 점에서 도출한 해석)

## 5-2. Delta로 적재하기 (대상이 Databricks라면)

대상이 Delta이면 **write 단위로 원자성이 보장**됩니다.

```python
# 부분 덮어쓰기: replaceWhere (원자적)
(df.write.format("delta").mode("overwrite")
   .option("replaceWhere", "order_dt >= '2026-01-01' AND order_dt < '2026-02-01'")
   .saveAsTable("SALES.ORDERS"))
```

공식 문서로 확인한 `replaceWhere` 규칙:

| 항목 | 내용 |
|---|---|
| 의미 | **조건에 맞는 행을 원자적으로 덮어씀** |
| 파티션 | **조건 컬럼으로 파티션되어 있을 필요 없음** (임의 표현식 가능) |
| 범위 검증 | 쓰려는 데이터에 **조건 밖의 값이 있으면 기본적으로 오류** (`spark.databricks.delta.replaceWhere.constraintCheck.enabled`로 끌 수 있음, 클래식 컴퓨트) |
| **빈 원천 주의** | **"원천 쿼리가 비어 있으면 `REPLACE WHERE`가 테이블 행을 삭제할 수 있다"** |
| 되돌리기 | 실수로 덮어썼다면 `RESTORE`로 복구 가능 |

- **원천이 0건일 때 해당 구간이 통째로 지워질 수 있다**는 점은 이관 작업에서 특히 중요합니다. 0건이면 쓰기를 건너뛰는 분기를 두는 것이 안전합니다. (분기 설계는 추정)

중복 방지(멱등)를 위해서는 `MERGE`나 **`txnAppId`/`txnVersion` 옵션**을 씁니다.

```python
# foreachBatch 안에서: 같은 (txnAppId, txnVersion) 쓰기는 한 번만 반영
def write_batch(batch_df, batch_id):
    (batch_df.write.format("delta")
        .option("txnAppId", "orders_loader")     # 쿼리별 고유 문자열
        .option("txnVersion", batch_id)          # 배치마다 증가하는 값
        .mode("append").saveAsTable("SALES.ORDERS"))
```

- 근거: **Delta Lake 공식 문서(`docs.delta.io`) 원문 확인**(Databricks의 해당 페이지가 이곳으로 이동). 아래는 이 문서의 규칙입니다. Databricks 문서도 `foreachBatch`에서 `txnAppId`와 `txnVersion`을 `batchId`에 묶어 쓰라고 [안내합니다](https://docs.databricks.com/aws/en/structured-streaming/foreach). Databricks에서 직접 테스트하지는 않았습니다.
- **`foreachBatch`는 그 자체로 멱등이 아닙니다.** 쓰기가 "이 배치가 재실행인지" 알지 못해, 실패한 배치를 다시 실행하면 중복이 생길 수 있습니다.
- `txnAppId`: 쓰기마다 전달하는 **고유 문자열**(스트림 쿼리 ID나 작업 이름 등). `txnVersion`: **단조 증가하는 번호**. 이 조합으로 **중복 쓰기를 식별해 무시**합니다.
- **`txnVersion`은 같은 `txnAppId`로 마지막에 기록된 값보다 커야** 합니다. 문서 예: 마지막 쓰기가 `dailyETL:23423`이면 다음은 **23424 이상**이어야 하고, **23422 이하는 무시**됩니다. **다른 `txnAppId`(`anotherETL:23424`)는 성공**합니다. (즉 "같은 값만"이 아니라 **마지막 값 이하는 모두 무시**됩니다.)
- **재시도는 같은 `txnVersion`**을 써야 합니다. (배치 쓰기에서는 "예: 쿼리를 처음 시도한 시각의 epoch 초"를 예로 듭니다.)
- **체크포인트를 지우고 새 체크포인트로 재시작하면 `txnAppId`를 반드시 바꿔야** 합니다. 그대로면 배치 ID가 0부터 다시 시작해 **새 쿼리의 쓰기가 모두 무시**됩니다.
- 세션 설정으로도 지정할 수 있습니다: `spark.databricks.delta.write.txnAppId`, `spark.databricks.delta.write.txnVersion`, 그리고 쓰기 후 `txnVersion`을 자동 초기화하는 `spark.databricks.delta.write.txnVersion.autoReset.enabled`. **쓰기 옵션과 세션 설정이 둘 다 있으면 쓰기 옵션이 우선**입니다.
- **경고(문서)**: 이 방식은 **재시도 때 쓰는 데이터가 같다고 가정**합니다. 같은 옵션으로 **다른 데이터**를 다시 쓰면 두 번째 쓰기는 **무시되어 예상치 못한 결과**가 날 수 있습니다.

## 5-3. 재실행해도 결과가 같게 (멱등성)

적재 데이터에 **`batch_id`나 `load_ts` 컬럼**을 넣어 두면 실패 시 한 줄로 정리됩니다.

```sql
DELETE FROM SALES.ORDERS WHERE batch_id = '20261126_01';
```

## 5-4. JDBC 옵션 점검

| 옵션 | 내용 | 확인 |
|---|---|---|
| `spark.speculation=false` | **중복 실행 끄기.** 느린 태스크를 다시 실행하므로 외부 DB에 **중복 쓰기 위험** | 공식 문서: **기본값 `false`**, 느린 태스크를 재실행하는 기능. 외부 DB 중복 위험은 **추정** |
| `numPartitions`, `batchsize` | **동시 커넥션 수**와 한 번에 보내는 행 수 조절 | 공식 문서: `numPartitions`는 **최대 동시 커넥션 수**, `batchsize`는 **라운드트립당 삽입 행 수**(기본 1000) |
| `mode("overwrite")` + `truncate=true` | **테이블을 지우고 다시 만들지 않게** 하고 비운 뒤 적재 | 아래 설명 |
| `coalesce(1)` | **부분적 해결** | 아래 설명 |

### `overwrite` + `truncate=true`의 한계

- 공식 문서: `SaveMode.Overwrite`일 때 `truncate`가 켜져 있으면 **테이블을 DROP 후 재생성하는 대신 TRUNCATE**합니다. 스키마가 다르면 동작하지 않을 수 있고, **OracleDialect는 지원**합니다. **실패 시에는 `truncate`를 꺼서 `DROP TABLE`을 다시 쓰라**는 안내도 있습니다.
- 그런데 Oracle의 **TRUNCATE는 DDL(암묵적 커밋)** 입니다. 즉 **비우는 것은 이미 커밋된 상태**에서 파티션별 삽입이 각자 커밋되므로, 중간에 실패하면 **"비워진 뒤 일부만 채워진"** 상태가 됩니다. (해석, 추정) → 이 옵션은 **테이블 구조·권한·인덱스를 유지**하는 데에는 좋지만 **전부 성공/전부 실패를 만들지는 않습니다.** 원자성은 5-1의 staging 방식이 필요합니다.

### `coalesce(1)`의 의미와 비용

- 파티션이 1개면 커넥션·트랜잭션도 1개라서, **테이블 하나가 트랜잭션 하나로 들어가 그 테이블 안에서는 전부 들어가거나 전부 안 들어갑니다.** (Spark 소스의 파티션 단위 커밋 동작에서 따라오는 결과)
- 비용(추정): **병렬성이 1**이 되어 **처리 시간이 길어지고**, 한 트랜잭션이 커져 DB의 **undo 사용량·잠금 시간**이 늘 수 있습니다. 또 보장 범위가 **테이블 하나**뿐이라 여러 테이블을 함께 묶지는 못하므로 **부분적인 해결책**입니다.

## 5-5. 여러 테이블을 이관할 때

**테이블마다 성공 여부를 기록하는 관리 테이블**을 두고, **실패한 테이블만 정리하고 다시 실행**합니다.

```sql
CREATE TABLE ETL.LOAD_STATUS (
  table_name  STRING, batch_id STRING,
  status      STRING,   -- RUNNING / SUCCESS / FAILED
  rows_loaded BIGINT, updated_at TIMESTAMP);
```

- 참고: Databricks는 **Delta 테이블 여러 개를 하나의 원자적 트랜잭션으로 묶는 `BEGIN ATOMIC ... END;`** 도 문서화하고 있습니다. 단, **catalog commits가 켜진 테이블**끼리만 가능하며 **외부 JDBC 대상은 포함되지 않습니다.** (ACID 페이지)

# 6. 상황별 선택

| 상황 | 선택 |
|---|---|
| 대상이 **Oracle 등 외부 DB**, 원자성이 중요 | **staging → DB 안에서 한 번에 반영** (5-1) |
| 대상이 **Delta**, 기간 단위 재적재 | **`replaceWhere`** (+ 0건 분기) |
| 같은 배치를 **재시도해도 중복 불가** | **`MERGE`** 또는 **`txnAppId`/`txnVersion`** |
| **신규 테이블** 적재, 재실행 쉬워야 함 | `batch_id` 컬럼 + 실패 시 `DELETE WHERE batch_id` |
| 간단히 부분 실패만 줄이고 싶음 | `coalesce(1)` (병렬성 포기) |
| 여러 테이블 이관 | **관리 테이블**로 테이블별 상태 기록 |

# 7. `_SUCCESS` 파일에 대한 주의

- 오픈소스 Spark에서는 작업이 끝나면 `_SUCCESS`가 생기고, `mapreduce.fileoutputcommitter.marksuccessfuljobs=false`면 생기지 않습니다.
- **Databricks의 클라우드 저장소 쓰기는 모두 `_started_<id>`, `_committed_<id>`를 쓰는 트랜잭션 커밋**입니다(공식 문서). 그래서 Databricks에서는 `_SUCCESS` 유무로 완료를 판정하지 않습니다.
- 객체 저장소에서 rename 기반 커밋은 **느리고 실패 시 상태가 불분명**할 수 있다는 점은 Spark 클라우드 연동 문서에 있습니다.

# 8. 주의할 점 체크리스트

- [ ] 외부 DB 쓰기가 **전체 한 트랜잭션이라고 가정하지 않았는가?**
- [ ] 실패 후 **재실행 전에 정리(삭제 범위 확정)** 절차가 있는가?
- [ ] `TRUNCATE`가 **롤백되지 않는 DDL**임을 알고 쓰는가?
- [ ] `spark.speculation`이 **꺼져 있는가?** (기본값 false이지만 클러스터 설정 확인)
- [ ] `replaceWhere` 대상 원천이 **0건일 때** 구간이 지워지지 않게 분기했는가?
- [ ] Delta 복구가 필요하면 **`VACUUM` 보존 기간**(7일/30일) 안인가?
- [ ] 재시도에 **`batch_id` 또는 `txnAppId`/`txnVersion`** 이 쓰이는가?
- [ ] 여러 테이블이면 **테이블별 상태 기록**이 있는가?

# 9. 확인이 더 필요한 부분

| 항목 | 확인 상태 |
|---|---|
| JDBC 파티션별 커넥션·트랜잭션 | Spark 4.0.1 소스 주석에 "single database transaction"으로 적혀 있음. 로컬(Spark 4.0.1, H2)에서 4개 중 1개 파티션을 실패시키니 나머지 750행이 남았고, `coalesce(1)`은 0행이었음. Databricks Runtime에서는 시험하지 않음 |
| JDBC 공식 문서의 원자성 서술 | 보장도 부정도 없음. 소스 코드가 근거이므로 버전에 따라 달라질 수 있음 |
| Oracle에서 `BEGIN; ... COMMIT;` | 트랜잭션은 첫 실행 SQL에서 암묵적으로 시작하고 별도 `BEGIN TRANSACTION` 문은 문서에서 찾지 못함 (Oracle 문서 원문 확인) |
| `overwrite` + `truncate=true` 재적재 | `TRUNCATE`는 롤백 불가이고 DDL 전후에 암묵적 커밋이 일어남 (Oracle 문서 원문 확인). 파티션별 삽입과 합쳐 원자적이지 않다는 결론은 두 사실에서 도출한 **해석** |
| `_SUCCESS`로 완료 판정 | 설정으로 꺼질 수 있고, Databricks는 다른 커밋 방식을 씀 |
| `txnAppId`/`txnVersion` | Delta Lake 문서 원문 확인. "마지막 값 이하 무시", "체크포인트 재시작 시 appId 변경", "다른 데이터 재시도 시 무시"를 5-2에 반영 |
| `replaceWhere` | 공식 문서와 일치. **빈 원천이 행을 삭제할 수 있다**는 점에 주의 |

# 로컬에서 직접 테스트한 결과

H2 데이터베이스에 400,000행을 파티션 4개로 쓰면서, 네 번째 파티션에만 `NOT NULL`을 어기는 행을 하나 넣었습니다. 파티션이 차례로 처리되도록 이 시험만 `local[1]`로 실행했습니다.

| 단계 | 작업 결과 | 본 테이블 행 수 |
|---|---|---|
| 1. 본 테이블에 바로 쓰기 | 실패 | **300,000** |
| 2. 데이터를 고쳐서 다시 append | 실패 (기본 키 중복) | 300,000 |
| 3. 대신 staging 테이블에 쓰기 | 실패 | 0 |
| 4. 고친 데이터로 staging 덮어쓰기 | 성공 | 0 |
| 5. staging → 본 테이블 `INSERT SELECT` | 성공 | **400,000** |

![JDBC 쓰기 실패 뒤 남은 행 수와 staging 방식 비교](/assets/images/local-tests/jdbc-write.png)

- Spark 작업은 실패했는데 300,000행이 남았습니다. 파티션마다 따로 커밋하기 때문입니다.
- 300,000행은 파티션을 차례로 처리해서 나온 값입니다. 4개를 동시에 처리하는 시험은 PostgreSQL 16으로 따로 6번 했습니다. 작업이 실패로 끝난 직후에는 0행(5번)이나 100,000행(1번)이었는데, **1초 뒤에는 6번 모두 300,000행**이었습니다.

![PostgreSQL에서 실패한 작업 뒤에 늘어난 행 수](/assets/images/local-tests/jdbc-postgres.png)

- Spark가 실패를 알린 뒤에도 이미 돌고 있던 태스크가 커밋을 마친 것으로 보입니다. (추정) 실패 직후에 센 행 수를 믿지 말고, **더 늘지 않는 것을 확인한 뒤** 비우고 다시 시작해야 합니다.
- 다시 실행해도 기본 키가 겹쳐 실패했습니다. 기본 키가 없는 테이블이라면 오류 대신 중복이 생깁니다.
- staging을 거치면 실패하는 동안에도 본 테이블은 그대로이고, 마지막에 SQL 한 문장으로 한꺼번에 들어갑니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[1]`, 동시 처리 시험은 `local[4]`와 PostgreSQL 16), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다.

# 10. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Delta는 write 단위 원자적, 다른 시스템은 범위 밖 | **공식 문서** | Databricks ACID 페이지 |
| `replaceWhere` 규칙, 빈 원천 주의, RESTORE로 복구 | **공식 문서** | Selective overwrite 페이지, Table history 페이지 |
| `RESTORE` 새 커밋, VACUUM 후 복구 불가, 보존 기본값 | **공식 문서** | Table history 페이지 |
| `numPartitions`/`batchsize`/`truncate` 설명, 기본값 | **공식 문서** | Spark JDBC 페이지 |
| `spark.speculation` 기본 false | **공식 문서(원문 확인)** | Spark configuration 페이지 Scheduling 표: 기본 `false`, "느리게 도는 태스크를 다시 실행(re-launched)" |
| JDBC 파티션별 독립 트랜잭션 | **Spark 소스 코드(공식 저장소)** | `JdbcUtils.saveTable`/`savePartition` (v4.0.1과 master 확인). 공식 문서에는 서술 없음 |
| `txnAppId`/`txnVersion` 규칙 | **공식 문서(원문 확인)** | Delta Lake 문서의 foreachBatch 멱등 쓰기, Idempotent writes 절 |
| Oracle DDL 암묵적 커밋, TRUNCATE 롤백 불가, 트랜잭션 시작 시점, EXCHANGE PARTITION 동작 | **공식 문서(원문 확인)** | Oracle Database 19c Concepts(Transactions), SQL Language Reference(TRUNCATE TABLE, ALTER TABLE, SET TRANSACTION) |
| Databricks의 트랜잭션 커밋 파일 | **공식 문서** | Databricks ACID 페이지 |
| 재실행 중복, truncate 후 일부만 적재, `coalesce(1)` 비용 | **추정** | 위 근거를 결합한 해석 |
| 실패 뒤 남은 행 수, staging 방식 비교 (H2, 동시 쓰기는 PostgreSQL 16) | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 11. 한 줄 정리

- **Delta의 ACID는 Delta 안에서만** 보장되고, **외부 JDBC 쓰기는 Spark 작업 전체의 원자성이 보장되지 않는다.** (Spark 문서는 이에 대해 아무것도 약속하지 않는다.)
- 원자성이 필요하면 **staging에 쓰고 DB 안에서 한 번에 반영**하고, 재실행에 대비해 **`batch_id`로 정리 가능**하게 만든다.
- Delta로 쓴다면 **`replaceWhere`(빈 원천 주의) + `MERGE`/`txnAppId`·`txnVersion`** , 실패 시 **`RESTORE`**.

# 관련 용어
[Delta 트랜잭션과 원자성(ACID)](/dataengineering/term-delta-transaction-acid/), [replaceWhere](/dataengineering/term-replacewhere/), [멱등성](/dataengineering/term-idempotency/), [spark.task.maxFailures](/dataengineering/term-spark-task-max-failures/), [Delta Idempotent writes](/dataengineering/term-delta-idempotent-writes/), [Staging 후 전환 패턴](/dataengineering/term-staging-swap-pattern/), [Spark speculation](/dataengineering/term-spark-speculation/)

## 🔗 참고
- [Spark: JDBC To Other Databases](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html)
- [Spark: Configuration](https://spark.apache.org/docs/latest/configuration.html)
- [Spark: Integration with Cloud Infrastructures](https://spark.apache.org/docs/latest/cloud-integration.html)
- [Databricks: What are ACID guarantees on Databricks?](https://docs.databricks.com/aws/en/lakehouse/acid)
- [Databricks: Selectively overwrite data with Delta Lake](https://docs.databricks.com/aws/en/delta/selective-overwrite)
- [Databricks: Work with table history](https://docs.databricks.com/aws/en/tables/history)
- [Databricks: Use foreachBatch to write to arbitrary data sinks](https://docs.databricks.com/aws/en/structured-streaming/foreach)
- [Databricks: Transactional writes to cloud storage with DBIO (archived)](https://docs.databricks.com/aws/en/archive/legacy/dbio-commit)
