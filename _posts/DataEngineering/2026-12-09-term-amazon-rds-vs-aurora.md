---
title:  "[DE/용어] Amazon RDS와 Aurora의 차이 (CDC 관점)"
excerpt: "RDS는 관리형 DB 서비스 전체, Aurora는 그 안의 AWS 자체 엔진. MySQL CDC(DMS, Lakeflow Connect)에서 달라지는 점"

categories:
  - AWS
tags:
  - [Glossary, RDS, Aurora, MySQL, CDC]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-amazon-rds-vs-aurora/

date: 2026-12-09
last_modified_at: 2026-12-28
---

공식 문서(AWS, Databricks)를 참고하여 정리하였습니다. (확인일: 2026-12-09) 직접 테스트한 내용은 없습니다.    
[What is Amazon RDS?](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) ·
[What is Amazon Aurora?](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html) ·
[Aurora storage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html) ·
[RDS for MySQL 바이너리 로그 설정](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.MySQL.BinaryFormat.html) ·
[binlog retention hours](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-stored-proc-configuring.html) ·
[Configure MySQL for ingestion (Databricks)](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-source-setup)
{: .notice--warning}

# 1. 한 줄 정의

- **Amazon RDS**: 관계형 DB를 설정·운영·확장하기 쉽게 해 주는 AWS **관리형 서비스**입니다. 일반 RDS 가이드는 **Aurora를 제외한** 엔진(RDS for MySQL, PostgreSQL 등)을 다룹니다.
- **Amazon Aurora**: MySQL·PostgreSQL과 호환되는 AWS **자체 관리형 DB 엔진**이며, **RDS 서비스의 일부**입니다. 엔진을 분산 스토리지에 맞게 customizing했습니다.

# 2. 차이

| 항목 | RDS for MySQL | Aurora MySQL |
|---|---|---|
| 정체 | 오픈소스 MySQL 엔진을 관리형으로 제공 | AWS가 MySQL 호환으로 만든 엔진 |
| 스토리지 | DB 인스턴스에 붙는 스토리지 | **클러스터 볼륨**: 한 리전의 **3개 AZ에 데이터 복사본**을 두는 공유 분산 스토리지, 자동 확장, 최대 256TiB (공식 문서) |
| 구성 단위 | DB 인스턴스(읽기 복제본 선택) | **DB 클러스터**(writer 인스턴스 + 선택적 reader) |
| 성능 | — | 문서상 "유사 하드웨어에서 stock MySQL 대비 최대 6배 처리량" (**벤더 주장**) |
| 바이너리 로그 켜기 | **자동 백업 보존 기간을 0보다 크게** 하면 켜짐 | 클러스터 파라미터 `binlog_format`을 `ROW` 등으로 바꾸고 재부팅 (기본 `OFF`) |

- 요금과 성능 우열은 **워크로드마다 다르고 이 글에서 비교하지 않았습니다.**

# 3. CDC(DMS, Lakeflow Connect)에서 달라지는 점

| 항목 | RDS for MySQL | Aurora MySQL |
|---|---|---|
| Lakeflow Connect 수집 | 지원(5.7.44 이상) | 지원(`5.7.mysql_aurora.2.12.2` 이상) |
| **읽기 복제본에서 수집** | **가능**(복제 지연만큼 신선도 저하) | **불가**(문서: 쓰기 primary만) |
| 연결 대상 | 인스턴스 엔드포인트 | **클러스터 writer 엔드포인트** (프록시 엔드포인트 아님) |
| RDS Proxy 같은 프록시 | 미지원 | 미지원 |

## RDS for MySQL에서 CDC 전에 확인할 것

1. **바이너리 로그가 켜져 있는가**: 자동 백업 보존 기간이 **0보다 커야** 켜집니다(공식 문서).
2. **형식**: 파라미터 그룹에서 `binlog_format=ROW`, `binlog_row_image=FULL`. RDS 문서 기본 권장은 mixed이지만 **DMS와 Lakeflow Connect는 ROW를 요구**합니다. (MySQL 8.0.34부터 `binlog_format`은 deprecated이고, 새 복제에는 row 기반을 권장)
3. **로그 보존 시간**: RDS for MySQL의 `binlog retention hours` 기본값은 **NULL이며 이는 보존 0시간**입니다(문서). 즉 **기본 설정에서는 바이너리 로그를 가능한 한 빨리 지웁니다.** 배치(스케줄) 방식의 CDC는 업데이트 사이의 로그가 지워지면 **full refresh가 필요**해지므로 간격보다 충분히 길게 설정하세요.
   ```sql
   -- 예시: 로그를 24시간 보존 (공식 프로시저, 직접 실행하지 않음)
   CALL mysql.rds_set_configuration('binlog retention hours', 24);
   CALL mysql.rds_show_configuration;
   ```
4. **복제 권한 사용자**: `REPLICATION CLIENT`, `REPLICATION SLAVE`.
5. **네트워크**: Databricks 컴퓨트 또는 DMS 복제 인스턴스에서 RDS로의 보안 그룹·라우팅.

# 4. 자주 헷갈리는 점

- **RDS 안에 Aurora가 있다**: Aurora도 "RDS" 서비스에 속하지만, 문서·기능이 **RDS 가이드와 Aurora 가이드로 나뉩니다.** "RDS"라고 하면 보통 Aurora가 아닌 RDS for MySQL/PostgreSQL을 뜻합니다.
- 같은 AWS 계정·리전 안이면 **DMS 사용 조건(엔드포인트 하나는 AWS 안)** 을 충족합니다. S3 버킷은 **DMS 복제 인스턴스와 같은 리전**이어야 합니다.
- 읽기 복제본으로 부하를 줄이는 것은 **RDS는 가능, Aurora는 불가**입니다(Lakeflow Connect 기준). 복제본에서 읽을 때는 복제 지연이 데이터 신선도에 영향을 줍니다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | RDS 가이드는 Aurora를 제외한 엔진을 다룬다. Aurora는 RDS 서비스의 일부이며 MySQL·PostgreSQL 호환 엔진 | **공식 문서** | What is Amazon RDS? / What is Amazon Aurora? |
| 2 | Aurora는 3개 AZ에 복사본을 두는 분산 스토리지, 최대 256TiB, 최대 6배 처리량 주장 | **공식 문서(벤더 주장 포함)** | Aurora overview / storage |
| 3 | RDS MySQL의 바이너리 로그는 자동 백업 보존 기간이 0보다 클 때 켜진다 | **공식 문서** | Configuring RDS for MySQL binary logging |
| 4 | `binlog retention hours` 기본 NULL은 0시간 보존 | **공식 문서** | mysql.rds_set_configuration |
| 5 | Lakeflow Connect는 RDS 읽기 복제본 수집 가능, Aurora는 primary(writer)만 | **공식 문서** | Configure MySQL for ingestion into Databricks (2026-11-24) |
| 6 | DMS CDC 요건(ROW, FULL, REPLICATION 권한, 로그 보존) | **공식 문서** | AWS DMS MySQL source |
| 7 | 배치 CDC에서 보존 시간이 짧으면 full refresh가 필요해진다 | **공식 문서 + 추정** | Databricks 문서: binlog가 purge되면 full refresh. RDS 기본 0시간과의 조합은 해석 |

# 6. 관련 용어
[AWS DMS](/dataengineering/term-aws-dms/), [MySQL binlog](/dataengineering/term-mysql-binlog/), [Change Data Capture](/dataengineering/term-change-data-capture/)

## 🔗 참고
- [Amazon RDS란?](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Amazon Aurora란?](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [RDS for MySQL 바이너리 로깅](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.MySQL.BinaryFormat.html)
- [mysql.rds_set_configuration](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-stored-proc-configuring.html)
- [Configure MySQL for ingestion into Databricks](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/mysql-source-setup)
