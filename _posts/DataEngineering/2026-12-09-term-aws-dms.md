---
title:  "[DE/용어] AWS DMS (Database Migration Service)"
excerpt: "DB를 AWS로 옮기거나 변경분(CDC)을 계속 복제해 주는 관리형 서비스. S3로 변경 파일을 쓰면 Databricks 파일 도착 트리거와 연결할 수 있다"

categories:
  - AWS
tags:
  - [Glossary, AWS DMS, CDC, MySQL]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-aws-dms/

date: 2026-12-09
last_modified_at: 2026-12-28
---

공식 문서(AWS)를 참고하여 정리하였습니다. (확인일: 2026-12-09) 직접 테스트한 내용은 없습니다.    
[What is AWS DMS?](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) ·
[MySQL as a source](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MySQL.html) ·
[S3 as a target](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.S3.html) ·
[Ongoing replication (CDC)](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html) ·
[DMS Serverless](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Serverless.html)
{: .notice--warning}

# 1. 한 줄 정의

**AWS DMS는 데이터 저장소 사이의 데이터를 옮기거나 변경분을 계속 복제해 주는 AWS 관리형 서비스**입니다. 공식 문서의 표현으로는 "기본적으로 복제 소프트웨어를 실행하는 AWS 클라우드의 서버"이고, 소스와 타깃 연결을 정의한 뒤 그 서버에서 **태스크**를 실행해 데이터를 옮깁니다. Databricks의 기능이 아니라 **AWS 서비스**입니다.

# 2. 왜 필요한가

- DB 마이그레이션(같은 엔진 또는 다른 엔진 사이)과 **지속 복제(CDC)** 를 직접 개발하지 않고 쓸 수 있습니다.
- 이 블로그의 맥락에서는 **MySQL의 변경을 binlog로 읽어 S3에 파일로 떨어뜨리는 역할**입니다. 그 파일이 Databricks의 **파일 도착 트리거**를 깨워 "변경이 있을 때만 Job 실행"이 가능해집니다. (→ MySQL → Delta 증분 트리거 글)

# 3. 핵심 개념

| 개념 | 설명 (공식 문서 기준) |
|---|---|
| 엔드포인트(endpoint) | 소스와 타깃의 접속 정보. **엔드포인트 하나는 AWS 서비스 안에 있어야** 하며, 온프레미스 DB끼리의 이전은 불가 |
| 복제 인스턴스 | 복제를 실제로 실행하는 서버 (Standard 방식). 용량 산정·프로비저닝·버전 패치를 사용자가 관리 |
| **DMS Serverless** | 복제 용량의 **자동 프로비저닝·확장, 내장 고가용성, 사용한 만큼 과금** 모델. 복제 인스턴스 관리를 없앰 (복제 구성 replication configuration으로 관리) |
| 태스크 | 실제로 옮기는 작업. **전체 적재(full load)**, **CDC만**, **전체 적재 후 CDC** 형태가 있음 |
| CDC | 소스 엔진의 **트랜잭션 로그를 엔진 고유 API로 읽어** 변경을 수집. MySQL은 **row 단위 binlog** 필요 |

# 4. MySQL 소스에서 필요한 것

| 항목 | 요구 사항 (공식 문서) |
|---|---|
| 로그 형식 | `binlog_format=ROW` (STATEMENT/MIXED는 타깃에 불일치를 만들 수 있다고 안내) |
| 행 이미지 | `binlog_row_image=FULL` |
| 로그 보존 | 직접 운영하는 MySQL은 `binlog_expire_logs_seconds`를 **86400초(1일) 이상** 권장. **RDS·Aurora**는 `mysql.rds_set_configuration('binlog retention hours', 24)` 이상으로 설정 |
| 권한 | CDC 태스크는 `REPLICATION CLIENT`, `REPLICATION SLAVE` 필요 (전체 적재만이면 불필요) |
| 읽기 복제본 소스 | `log_slave_updates=TRUE` 필요, 일부 조건에서 **데이터 누락 가능성**이 문서에 경고됨 |

- Databricks Lakeflow Connect 통합 CDC도 binlog `ROW` / `FULL`을 요구합니다. 같은 binlog 설정을 두 방식이 공유합니다.

# 5. S3 타깃으로 쓸 때의 출력

- 기본은 **CSV**이고 **Parquet**도 선택할 수 있습니다. 버킷은 **복제 인스턴스와 같은 리전**이어야 합니다.
- CDC 파일의 **첫 필드에 `I`(INSERT), `U`(UPDATE), `D`(DELETE)** 가 들어갑니다. 이 컬럼이 있어야 Databricks에서 **삭제를 반영**할 수 있습니다.
- **`CdcInsertsOnly=true`** 면 INSERT만 기록해 U/D 정보가 없어집니다. 삭제 반영이 필요하면 쓰지 마세요.
- **Parquet 출력**에서는 여러 테이블의 **원래 트랜잭션 순서가 보존되지 않습니다.** 순서가 중요하면 **`TimestampColumnName`** 으로 소스 커밋 시각을 각 행에 넣어 하류에서 복원합니다. **CSV**는 `PreserveTransactions=true`와 `CdcPath`로 순서를 보존할 수 있습니다.

```
MySQL ─binlog→ DMS(CDC) ─→ S3: orders/2026/12/09/LOAD..., 2026...csv (I/U/D 첫 컬럼)
                                  │ 파일 도착 트리거
                                  ▼
                       Databricks Job: Auto Loader → AUTO CDC (Op 컬럼으로 삭제 처리)
```

# 6. 자주 헷갈리는 점

- **DMS는 실시간이 아닙니다.** 문서: "DMS CDC는 실시간 복제를 제공하지 않으며 **지연에 대한 SLA가 없고**, 소스 부하·네트워크·복제 인스턴스 자원·타깃 수집 능력에 따라 **수 분 이상**까지 늘어날 수 있다." 그래서 파일 트리거 방식의 지연은 DMS 지연 + 파일 감지(약 1분) + Job 시작·처리입니다.
- **DMS는 상시 실행**입니다. 변경이 없어도 인스턴스(또는 Serverless 용량)는 켜져 있어 그 비용이 듭니다. 요금과 Serverless의 최소 용량은 이 글에서 확인하지 않았으니 AWS 요금 페이지로 계산하세요.
- CDC 태스크는 **테이블만** 포함하고 **뷰는 전체 적재 전용 태스크에서만** 옮길 수 있습니다.
- Lakeflow Connect 통합 CDC와 DMS는 **같은 binlog를 읽지만 실행 주체가 다릅니다.** 통합 CDC는 Databricks 파이프라인이 읽고, DMS는 AWS 쪽 프로세스가 읽습니다.

# 7. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | DMS의 정의, 엔드포인트·태스크 개념, 한쪽 엔드포인트는 AWS 안 | **공식 문서** | What is AWS DMS? / Terminology and concepts (2026-12-09 확인) |
| 2 | DMS Serverless의 자동 프로비저닝·확장, 사용량 과금 | **공식 문서** | Working with AWS DMS Serverless |
| 3 | CDC는 로그를 읽고, 실시간이 아니며 SLA가 없고 지연이 수 분 이상이 될 수 있다 | **공식 문서** | Ongoing replication (CDC) |
| 4 | MySQL 소스 요건(ROW, FULL, 보존 1일 이상 권장, REPLICATION 권한) | **공식 문서** | MySQL as a source |
| 5 | S3 타깃의 I/U/D, `CdcInsertsOnly`, `TimestampColumnName`, 순서 보존 한계 | **공식 문서** | S3 as a target |
| 6 | Databricks 파일 도착 트리거와 연결하는 구성도, 지연 합산 | **추정(설계 정리)** | 위 공식 문서들을 조합한 해석. 직접 구성·측정 안 함 |

# 8. 관련 용어
[Change Data Capture(CDC)](/dataengineering/term-change-data-capture/), [MySQL binlog](/dataengineering/term-mysql-binlog/), [Lakeflow Connect](/dataengineering/term-lakeflow-connect/), [SCD Type 1/2](/dataengineering/term-scd-type-1-2/)

## 🔗 참고
- [What is AWS Database Migration Service?](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [Using a MySQL-compatible database as a source for AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MySQL.html)
- [Using Amazon S3 as a target for AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.S3.html)
- [Creating tasks for ongoing replication using AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html)
- [Working with AWS DMS Serverless](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Serverless.html)
