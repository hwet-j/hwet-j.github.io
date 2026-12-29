---
title:  "[DE/용어] CDC (Change Data Capture)"
excerpt: "원천 데이터의 변경(삽입·수정·삭제)을 감지해 타깃에 반영하는 방식. 로그 기반과 쿼리 기반의 차이"

categories:
  - DataEngineering
tags:
  - [Glossary, CDC, Delta Lake, Lakeflow Connect, Databricks]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-change-data-capture/

date: 2026-11-30
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Databricks: The AUTO CDC APIs](https://docs.databricks.com/aws/en/ldp/cdc)    
[Databricks: Query-based connector reference](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/query-based-reference)
{: .notice--warning}

# 1. 한 줄 정의

**CDC(Change Data Capture)** 는 원천 데이터의 **변경(INSERT/UPDATE/DELETE)을 감지해 타깃에 반영**하는 방식입니다.

# 2. 감지 방식 비교

| 방식 | 읽는 대상 | 삭제 감지 | 예 |
|---|---|---|---|
| **로그 기반** | DB의 **변경 로그**(MySQL binlog 등) | **가능** (이력을 읽음) | Lakeflow Connect Integrated CDC, AWS DMS, Debezium |
| **쿼리 기반(시간 컬럼 증분)** | SQL로 **현재 남은 행** 조회 | **조회만으로는 물리 삭제 불가** (Lakeflow query-based는 키를 비교하는 물리 삭제 추적을 따로 제공) | JDBC 증분, Lakeflow query-based |
| **스냅샷 비교** | 전체 스냅샷 두 개를 비교 | 가능(중간 변경은 유실) | AUTO CDC FROM SNAPSHOT |

# 3. 타깃 반영 (Databricks AUTO CDC)

| 구분 | 내용 |
|---|---|
| SCD Type 1 | 현재 상태만 유지, 삭제 키는 결과에서 사라짐 |
| SCD Type 2 | 이력 유지(`__START_AT`/`__END_AT`) |
| 삭제 이벤트 | `apply_as_deletes`(Python) / `APPLY AS DELETE WHEN`(SQL) |
| 순서 보장 | `sequence_by` (정렬 가능한 타입, NULL 불가) |

# 4. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "JDBC로도 CDC가 된다" | JDBC는 **현재 데이터 조회**. 삭제 반영은 PK 비교 등 **별도 로직**이 필요 |
| "binlog만 켜면 CDC가 적용된 것" | **수집 도구**가 있어야 함. 설정만으로는 사용 중이라는 뜻이 아님 |
| "시간 컬럼이 있으면 삭제도 잡힌다" | 물리 삭제 행은 **조회되지 않음** |

# 5. 한 줄 정리
- **삭제까지 정확히 반영하려면 변경 이력(로그)이나 키 비교가 필요**하다. 시간 컬럼 증분만으로는 물리 삭제를 모른다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| AUTO CDC의 반영 방식 | 공식 문서 | The AUTO CDC APIs, Query-based connector reference (직접 테스트 아님) |
| query-based connector의 삭제 추적 | 공식 문서 | The AUTO CDC APIs, Query-based connector reference (직접 테스트 아님) |
| 감지 방식 비교 | 일반적인 설명 | 방식별 특성을 단순화한 정리 |

# 관련 용어
[SCD Type 1/2](/dataengineering/term-scd-type-1-2/), [MySQL binlog](/dataengineering/term-mysql-binlog/), [MERGE의 NOT MATCHED BY SOURCE](/dataengineering/term-merge-not-matched-by-source/), [멱등성](/dataengineering/term-idempotency/)

## 🔗 참고
- [Databricks: The AUTO CDC APIs](https://docs.databricks.com/aws/en/ldp/cdc)
- [Databricks: Query-based connector reference](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/query-based-reference)
