---
title:  "[DE/용어] MySQL binlog (바이너리 로그)"
excerpt: "MySQL의 데이터 변경을 순서대로 기록하는 로그. 로그 기반 CDC의 원천"

categories:
  - DataEngineering
tags:
  - [Glossary, MySQL, CDC, Binlog, Aurora]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-mysql-binlog/

date: 2026-11-30
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Databricks: Configure RDS and Aurora MySQL](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-aws-rds-config)    
[Databricks: MySQL ingestion](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql)
{: .notice--warning}

# 1. 한 줄 정의

**binlog(바이너리 로그)** 는 MySQL이 **INSERT, UPDATE, DELETE를 순서대로 기록**하는 로그입니다. 로그 기반 CDC 도구가 이를 읽습니다.

# 2. Databricks MySQL 커넥터의 요건 (공식 문서)

| 항목 | 내용 |
|---|---|
| 형식 | **`binlog_format=ROW`**, **`binlog_row_image=FULL`** |
| 미지원 | `binlog_row_value_options=PARTIAL_JSON` |
| 보존 | 최소 24시간, **Databricks 권장 7일(168시간)**. 짧으면 처리 전에 정리될 수 있음 |
| Aurora | **클러스터 파라미터 그룹**에서 설정, **primary(writer)** 에 접속. **reader·RDS Proxy 미지원** |
| 권한 | `REPLICATION SLAVE`, `REPLICATION CLIENT` 등 |

```sql
CALL mysql.rds_set_configuration('binlog retention hours', 168);   -- 보존 7일 (RDS/Aurora)
```

# 3. Aurora 참고 (AWS Aurora 사용자 가이드 원문 확인, 2026-11-30)

- binlog는 **`binlog_format` DB 클러스터 파라미터**(`ROW`/`STATEMENT`/`MIXED`)로 켜고, **기본값은 `OFF`**입니다. `OFF`로 두면 `log-bin`도 자동으로 `OFF`가 됩니다.
- **기본 파라미터 그룹은 수정할 수 없어**, 커스텀 클러스터 파라미터 그룹을 만들어 연결해야 합니다. **`OFF`에서 다른 값으로 바꿀 때 클러스터 재부팅**이 필요합니다.
- `binlog_row_image`도 **수정 가능한 클러스터 파라미터**입니다.
- Aurora MySQL은 **binlog 파일에 직접 접근할 수 없고**, 보존은 `mysql.rds_set_configuration('binlog retention hours', N)`로 정합니다. 설정하지 않으면(`NULL`) 보통 하루 안에 정리되고, **최대 2160시간(90일)** (Aurora MySQL 2.11.0 이상, 3).
- AWS는 일반 복제용으로 `MIXED`를 권장하지만, Databricks 커넥터와 DMS CDC는 **`ROW`** 가 필요합니다. DMS는 추가로 `binlog_row_image=FULL`을 요구합니다.

# 4. 확인 SQL

```sql
SHOW GLOBAL VARIABLES WHERE Variable_name IN ('log_bin','binlog_format','binlog_row_image');
```
- 설정이 켜져 있다고 CDC를 **쓰고 있다는 뜻은 아닙니다.**

# 5. 한 줄 정리
- binlog는 **변경 이력 로그**이며, Databricks 커넥터는 **ROW/FULL, 7일 보존, writer 접속**을 요구한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 커넥터의 binlog 요건과 권장 보존 기간 | 공식 문서 | Configure RDS and Aurora MySQL, MySQL ingestion (직접 테스트 아님) |
| Aurora의 보존 설정과 기본값(NULL) | 공식 문서 | AWS Aurora 사용자 가이드 (직접 테스트 아님) |

# 관련 용어
[CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [MERGE의 NOT MATCHED BY SOURCE](/dataengineering/term-merge-not-matched-by-source/)

## 🔗 참고
- [Databricks: Configure RDS and Aurora MySQL](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-aws-rds-config)
- [Databricks: MySQL ingestion](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql)
