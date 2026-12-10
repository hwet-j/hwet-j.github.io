---
title:  "[DE/용어] Jobs SQL 조건 트리거 (SQL conditions, Beta)"
excerpt: "트리거가 발동한 뒤 SQL 조회 결과가 조건을 만족할 때만 Job을 시작하는 기능. 행이 있을 때, 값이 바뀔 때 두 방식"

categories:
  - Databricks
tags:
  - [Glossary, Lakeflow Jobs, SQL Condition, Beta]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-job-sql-condition/

date: 2026-12-10
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Add SQL conditions to job triggers](https://docs.databricks.com/aws/en/jobs/trigger-sql-conditions)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[MySQL → Delta 증분 적재를 변경이 있을 때만 실행하는 방법](/dataengineering/mysql-delta-event-driven-incremental-trigger/) 글의 "확인 쿼리 + SQL 조건" 방식을 설명하는 글입니다.

# 1. 한 줄 정의

**SQL 조건**은 트리거가 발동한 뒤 지정한 SQL warehouse에서 조회를 실행하고, **결과가 조건을 만족할 때만 Job 실행을 시작**합니다. 별도 체크 태스크를 Job에 넣지 않고 "업스트림 적재가 끝났을 때" 같은 조건을 걸 수 있습니다. **Beta**이며 워크스페이스 관리자가 Previews 페이지에서 SQL conditions for triggers를 켜야 합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**출입 게이트에서 한 번 더 확인하는 검문**입니다. 트리거가 "문을 두드리면" SQL 조건이 "들어올 자격이 있는지" 확인합니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 역할 분담 | 트리거는 **언제 확인할지**, SQL 조건은 **실행할지**를 결정 |
| 조건 유형 | `QUERY_RETURNS_ROWS`: 결과에 행이 1개 이상일 때. `RESULT_VALUE_CHANGES`: 결과가 직전 확인값과 다를 때(1행 1열, 1 MiB 이하) |
| 붙일 수 있는 트리거 | 스케줄, 테이블 업데이트, 파일 도착, 모델 업데이트, Job 완료. **continuous 트리거는 불가** |
| 쿼리 실행 | 읽기 전용 모드, 선택한 SQL warehouse에서 Run as 권한으로 실행 |
| 확인 시간 제한 | warehouse 시작 포함 5분. 초과하면 실행하지 않고 다음 평가에서 다시 확인 |
| 중복 확인 | 한 번에 확인 하나만. 확인 중에 다음 평가 시점이 오면 건너뜀 |
| 수동 실행 | Run now 등 수동 실행에는 SQL 조건을 확인하지 않음 |

# 4. 주의점

- `QUERY_RETURNS_ROWS`에서 데이터가 준비되지 않았을 때 **0행**을 돌려주도록 써야 한다. `SELECT count(*) > 100 ...`는 항상 1행을 돌려주므로 조건이 충족된 것으로 본다. `WHERE`나 `HAVING`으로 걸러야 한다.
- `RESULT_VALUE_CHANGES`는 저장 직후 기준값(baseline)을 저장하고, 쿼리·warehouse·조건 유형을 바꾸면 기준값이 초기화된다.
- 외부 DB를 Lakehouse Federation으로 조회하는 조건은 이 문서에서 확인하지 못했다. (확인 필요)

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 조건 유형, 제한, 5분 시간 제한 | 공식 문서 | SQL conditions 페이지(최종 수정 2026-12-07), 직접 테스트 아님 |
| 2 | Federation 테이블 조건 동작 | 확인 못함 | (확인 필요) |

# 6. 한 줄 정리

SQL 조건은 트리거 뒤에 "데이터가 준비됐는지"를 한 번 더 묻는 Beta 기능이며, 준비되지 않았을 때 0행을 돌려주게 써야 한다.

# 관련 용어
[Jobs 파일 도착 트리거](/dataengineering/term-job-file-arrival-trigger/), [Jobs 테이블 업데이트 트리거](/dataengineering/term-job-table-update-trigger/), [Lakehouse Federation](/dataengineering/term-lakehouse-federation/), [Lakeflow Connect](/dataengineering/term-lakeflow-connect/)
