---
title:  "[DE/용어] Staging 후 전환 패턴"
excerpt: "임시(staging) 테이블에 먼저 적재·검증한 뒤 한 번의 트랜잭션으로 본 테이블에 반영하는 설계"

categories:
  - DataEngineering
tags:
  - [Glossary, Data Modeling, Idempotency, Transaction, JDBC]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-staging-swap-pattern/

date: 2026-11-26
last_modified_at: 2027-01-01
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-15)    
[Spark: JDBC data source](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html)    
[Databricks: ACID guarantees](https://docs.databricks.com/aws/en/lakehouse/acid)
{: .notice--warning}

> **공식 용어가 아닌 설계 패턴**입니다. 공식 문서는 `truncate`, `replaceWhere` 같은 개별 옵션만 다루고, 이 글은 그 옵션들을 조합한 구성을 정리한 것입니다.

# 1. 한 줄 정의

**Staging 후 전환**은 본 테이블에 바로 쓰지 않고 **임시 테이블에 먼저 적재 → 검증 → 한 번의 트랜잭션으로 본 테이블에 반영**하는 방식입니다. 실패해도 **staging만 지우면** 본 테이블은 영향이 없습니다.

# 2. 왜 필요한가

- 외부 JDBC 쓰기는 **Spark 작업 전체가 하나의 트랜잭션이 아닙니다.** (Spark 소스에서 커밋 단위가 파티션임을 확인, Spark 공식 문서는 원자성을 약속하지 않음)
- 직접 쓰면 실패 시 **일부 파티션만 커밋된 부분 적재**가 본 테이블에 남습니다.

# 3. 절차

```
1. staging 테이블에 쓴다 (mode overwrite + truncate)
2. 건수·체크섬을 검증한다 (원천 count = staging count)
3. DB 안에서 INSERT INTO target SELECT * FROM staging; COMMIT;
4. 실패하면 staging 만 정리한다
```

- Oracle 문서상 트랜잭션은 **첫 실행 SQL에서 암묵적으로 시작**되므로 `BEGIN;` 대신 **DML 후 `COMMIT`** 으로 씁니다. (Oracle 19c 문서 원문 확인)
- **테이블 이름 교체(rename/swap)** 는 DDL이라 **문 전후 암묵적 커밋**이 일어나(Oracle 문서 원문 확인) 여러 개를 바꾸면 전체가 원자적이지 않습니다. (조합은 추정) 파티션 단위는 `EXCHANGE PARTITION`(세그먼트 교환, 기본 `WITH VALIDATION`, 글로벌 인덱스 무효화)이 후보입니다.

# 4. 선택 기준

| 상황 | 선택 |
|---|---|
| 원자성이 중요한 외부 DB 적재 | staging 후 전환 |
| 대상이 Delta, 기간 단위 재적재 | `replaceWhere` (write 단위로 원자적) |
| 단순 재시도 중복 방지 | `batch_id` 컬럼 + `DELETE WHERE`, 또는 `MERGE` |

# 5. 비용

- staging 공간과 **복사 한 번 더**의 비용이 듭니다. 대용량이면 반영 단계(`INSERT ... SELECT`)의 undo·잠금 부담을 확인해야 합니다. (추정)

# 6. 한 줄 정리
- **먼저 따로 쓰고, 검증하고, 한 번에 반영한다.** 실패의 영향 범위를 staging으로 한정하는 설계다.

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

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| JDBC `truncate` 옵션, Delta의 원자적 커밋 | 공식 문서 | JDBC data source, ACID guarantees (직접 테스트 아님) |
| Oracle DDL의 암묵적 커밋 | 공식 문서 | Oracle Database 문서 (직접 테스트 아님) |
| 절차와 선택 기준 | 추정/해석 | 공식 용어가 아닌 설계 패턴 |
| 실패 뒤 남은 행 수, staging 방식 비교 (H2, 동시 쓰기는 PostgreSQL 16) | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 관련 용어
[멱등성](/dataengineering/term-idempotency/), [replaceWhere](/dataengineering/term-replacewhere/), [Delta Idempotent writes](/dataengineering/term-delta-idempotent-writes/)

## 🔗 참고
- [Spark: JDBC data source](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html)
- [Databricks: ACID guarantees](https://docs.databricks.com/aws/en/lakehouse/acid)
