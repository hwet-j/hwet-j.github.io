---
title:  "[DE/용어] Jobs 파일 도착 트리거 (File arrival trigger)"
excerpt: "외부 위치나 볼륨에 새 파일이 도착하면 Job을 실행하는 트리거. 약 1분 주기 확인, 파일 이벤트 권장"

categories:
  - Databricks
tags:
  - [Glossary, Lakeflow Jobs, File Arrival Trigger, Unity Catalog]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-job-file-arrival-trigger/

date: 2026-12-08
last_modified_at: 2026-12-28
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Trigger jobs when new files arrive](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers) · [Schedules and triggers](https://docs.databricks.com/aws/en/jobs/triggers)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[MySQL → Delta 증분 적재를 변경이 있을 때만 실행하는 방법](/dataengineering/mysql-delta-event-driven-incremental-trigger/) 글에서 DMS가 S3에 쓴 파일을 감지하는 수단으로 나옵니다. 이 글은 그 트리거 자체를 설명합니다.

# 1. 한 줄 정의

**파일 도착 트리거**는 Unity Catalog 외부 위치(External Location)나 볼륨에 **새 파일이 도착하면 Job 실행을 시작**하는 Lakeflow Jobs 트리거입니다. 새 데이터가 불규칙하게 들어와 스케줄 실행이 비효율적일 때 쓰라고 문서가 소개합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

우편함에 **센서**를 달아 두고, 우편물이 들어올 때만 집배원을 부르는 방식입니다. 시간표(스케줄)대로 계속 방문하는 것보다 낭비가 적습니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 확인 주기 | 약 1분마다 새 파일을 확인하려 시도(best effort). 클라우드 스토리지 성능에 영향을 받음 |
| 추가 비용 | 파일 목록 조회에 드는 클라우드 비용 외에는 없음 |
| 감시 대상 | UC 외부 위치 또는 볼륨의 루트나 하위 경로. **하위 디렉터리까지 재귀적으로** 확인 |
| 파일 이벤트 | 외부 위치에 file events를 켜면 성능이 좋아지며, 문서가 권장. 켜려면 외부 위치 소유자이거나 `MANAGE` 권한 필요 |
| 필요 조건 | Unity Catalog 사용, 스토리지 위치에 `READ`, Job에 `CAN MANAGE` |
| 실행 빈도 조절 | **Minimum time between triggers**(실행 사이 최소 간격, cooldown), **Wait after last change**(마지막 변경 후 대기, debouncing) |
| 설정 확인 | 저장 전 **Test connection**으로 검증 |
| SQL 조건 | 트리거에 SQL 조건을 추가할 수 있음(Beta) |

# 4. 주의점

- 파일이 여러 개로 나뉘어 들어오면 **Wait after last change**로 모두 도착한 뒤 한 번에 실행하도록 조절한다.
- "도착"은 새 파일 기준이다. 원천 DB의 변경이 파일로 만들어지는 경로(DMS, CDC 도구)가 앞에 있어야 한다.
- file events를 켜지 않은 위치는 파일 10,000개, 워크스페이스당 이런 트리거를 쓰는 Job 50개까지다. 같은 이름으로 덮어쓴 파일은 보통 실행을 일으키지 않는다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 파일 도착 트리거 동작(1분 주기, 재귀, 비용) | 공식 문서 | File arrival triggers 페이지, 직접 테스트 아님 |
| 2 | 실행 빈도 옵션, 필요 권한 | 공식 문서 | 같은 페이지 |
| 3 | 실제 감지 지연 | 확인 못함 | best effort 문서 표기만 확인 (확인 필요) |

# 6. 한 줄 정리

파일 도착 트리거는 새 파일이 생길 때만 Job을 깨우는 트리거이며, 약 1분 단위 확인과 파일 이벤트 사용이 핵심이다.

# 관련 용어
[Auto Loader](/dataengineering/term-auto-loader/), [External Location](/dataengineering/term-external-location/), [CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [AWS DMS](/dataengineering/term-aws-dms/), [Jobs 테이블 업데이트 트리거](/dataengineering/term-job-table-update-trigger/), [Jobs SQL 조건 트리거](/dataengineering/term-job-sql-condition/)
