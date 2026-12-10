---
title:  "[DE/용어] Lakeflow Connect (관리형 수집 커넥터)"
excerpt: "데이터베이스·SaaS·파일·스트리밍 원천에서 데이터를 가져오는 Databricks 관리형 커넥터 묶음. 커넥터 유형과 구조"

categories:
  - Databricks
tags:
  - [Glossary, Lakeflow Connect, Ingestion, CDC]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-lakeflow-connect/

date: 2026-12-08
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Lakeflow Connect connector concepts](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[MySQL → Delta 증분 적재를 변경이 있을 때만 실행하는 방법](/dataengineering/mysql-delta-event-driven-incremental-trigger/) 글의 "통합 CDC"가 이 커넥터를 씁니다. [Databricks SFTP 커넥터](/dataengineering/term-sftp-connector/)도 이 계열입니다.

# 1. 한 줄 정의

**Lakeflow Connect**는 원천 유형별로 커넥터를 묶은 관리형 수집 기능입니다. 관리형 커넥터는 Unity Catalog가 관리하고, 서버리스 컴퓨트와 Lakeflow 파이프라인으로 구동되며 효율적인 증분 읽기·쓰기로 데이터를 최신으로 유지합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**택배 회사의 정기 수거 서비스**입니다. 보내는 곳(원천)마다 수거 방식(커넥터)이 정해져 있고, 수거한 물건은 정해진 창고(대상 테이블)에 쌓입니다.

# 3. 핵심 정리 (공식 문서)

| 커넥터 유형 | 설명 (공식 문서) |
|---|---|
| 데이터베이스(CDC) | MySQL, PostgreSQL, SQL Server 등에서 변경 데이터 캡처로 수집 |
| 쿼리 기반 | CDC 설정 없이 원천 DB를 직접 쿼리해서 수집 |
| SaaS | Salesforce, HubSpot, Jira, Workday 등 |
| 파일 | Google Drive, SharePoint 등 |
| 스트리밍 | Apache Kafka, RabbitMQ 등 |
| 커뮤니티·사용자 지정 | 기본 제공 커넥터가 없는 원천 |

**구조**

- SaaS·파일 커넥터: 연결(connection), 수집 파이프라인, 대상 테이블
- 데이터베이스 커넥터: 위에 더해 **수집 게이트웨이와 스테이징 스토리지**(연속적 변경 캡처용)
- 쿼리 기반 커넥터: 게이트웨이·스테이징 없이 원천을 일정에 맞춰 직접 쿼리. 수집 파이프라인은 기본적으로 서버리스에서 실행되고 스트리밍 테이블에 기록

# 4. 주의점

- 커넥터마다 릴리스 상태(GA, Preview 등)가 다르다고 문서가 밝힌다. 사용할 커넥터의 상태는 별도로 확인해야 한다.
- 더 많은 제어가 필요하면 SQL·Spark API로 직접 수집하는 방법이 있으나 자동화를 일부 포기해야 한다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 커넥터 유형과 구조 | 공식 문서 | Lakeflow Connect connector concepts(최종 수정 2026-12-08), 직접 테스트 아님 |
| 2 | 커넥터별 릴리스 상태 | 확인 못함 | 커넥터마다 다름 (확인 필요) |

# 6. 한 줄 정리

Lakeflow Connect는 원천 종류별 관리형 수집 커넥터이며, 데이터베이스 커넥터는 게이트웨이와 스테이징을 더 쓴다.

# 관련 용어
[Databricks SFTP 커넥터](/dataengineering/term-sftp-connector/), [CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [Lakehouse Federation](/dataengineering/term-lakehouse-federation/), [Streaming Table](/dataengineering/term-streaming-table/), [Auto Loader](/dataengineering/term-auto-loader/)
