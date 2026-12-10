---
title:  "[DE/용어] Jobs 테이블 업데이트 트리거 (Table update trigger)"
excerpt: "감시하는 Unity Catalog 테이블이 갱신되면 Job을 실행하는 트리거. 최대 25개 테이블, Run as의 SELECT 권한 필요"

categories:
  - Databricks
tags:
  - [Glossary, Lakeflow Jobs, Table Update Trigger, Unity Catalog]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-job-table-update-trigger/

date: 2026-12-10
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Trigger jobs when source tables are updated](https://docs.databricks.com/aws/en/jobs/trigger-table-update)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[MySQL → Delta 증분 적재를 변경이 있을 때만 실행하는 방법](/dataengineering/mysql-delta-event-driven-incremental-trigger/) 글에서 Delta 테이블이 갱신되면 다음 Job을 실행하는 용도로 나옵니다.

# 1. 한 줄 정의

**테이블 업데이트 트리거**는 감시 중인 테이블에 **업데이트·머지·삭제 같은 데이터 변경**이 생기면 Job을 실행합니다. 상시 실행 클러스터나 테이블을 갱신하는 프로세스에 대한 지식 없이도 "데이터가 준비되면 실행"을 구현하는 방법으로 소개됩니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**원본 장부가 바뀌었을 때만 다음 부서에 알림**이 가는 구조입니다. 누가 어떻게 바꿨는지는 몰라도 됩니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 감시 대상 | UC Delta·Iceberg 관리형 테이블, Delta 기반 외부 테이블, 구체화 뷰, 스트리밍 테이블, 이들에 의존하는 뷰·메트릭 뷰, OpenSharing 테이블·뷰, 시스템 테이블 |
| 여러 테이블 | 모두 갱신될 때 또는 하나라도 갱신될 때 중 선택 |
| 필요 권한 | Job의 **Run as** 주체에게 감시 대상 모두에 `SELECT`(+ `USE CATALOG`, `USE SCHEMA`). 없으면 트리거가 평가에 실패해 Job이 실행되지 않음 |
| 개수 제한 | 트리거당 최대 25개. 10개를 넘게 감시하려면 각 테이블에 file events가 켜져 있어야 함 |
| 추가 비용 | 테이블 목록 조회·변경 내역 읽기에 드는 클라우드 비용 외에는 없음 |
| 실행 빈도 옵션 | Minimum time between triggers, Wait after last change |
| SQL 조건 | 추가 가능(Beta) |

# 4. 주의점

- 두 옵션을 함께 쓰면 먼저 최소 간격을 기다린 다음 마지막 변경 후 대기를 적용한다. 문서 예: 최소 120초, 마지막 변경 후 60초이면 최소 120초가 지나기 전에는 실행되지 않는다.
- 뷰를 감시할 때는 뷰 정의에서 걸러지는 변경에도 트리거가 발동될 수 있다고 문서가 밝힌다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 감시 대상·권한·개수 제한 | 공식 문서 | Table update triggers 페이지, 직접 테스트 아님 |
| 2 | 옵션 조합 동작 예 | 공식 문서 | 같은 페이지의 note |
| 3 | 트리거 감지 지연 | 확인 못함 | (확인 필요) |

# 6. 한 줄 정리

테이블 업데이트 트리거는 감시 테이블이 바뀔 때만 Job을 실행하며, Run as에 SELECT가 없으면 실행되지 않는다.

# 관련 용어
[Jobs 파일 도착 트리거](/dataengineering/term-job-file-arrival-trigger/), [Jobs SQL 조건 트리거](/dataengineering/term-job-sql-condition/), [Unity Catalog 테이블 권한](/dataengineering/term-uc-table-privileges/), [Streaming Table](/dataengineering/term-streaming-table/), [Materialized View](/dataengineering/term-materialized-view/)
