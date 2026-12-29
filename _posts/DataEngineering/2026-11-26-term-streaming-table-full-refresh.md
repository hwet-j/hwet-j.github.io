---
title:  "[DE/용어] Streaming Table full refresh"
excerpt: "스트리밍 테이블을 비우고 체크포인트를 초기화해 소스를 처음부터 다시 처리하는 작업과 회피 전략"

categories:
  - Databricks
tags:
  - [Glossary, Lakeflow, Streaming Table, Full Refresh]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-streaming-table-full-refresh/

date: 2026-11-26
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-26)    
[Databricks: Full refresh of streaming tables](https://docs.databricks.com/aws/en/ldp/full-refresh-st)    
[Databricks: Streaming tables](https://docs.databricks.com/aws/en/ldp/streaming-tables)
{: .notice--warning}

# 1. 한 줄 정의

**Streaming Table full refresh**는 **기존 데이터와 메타데이터를 모두 버리고 스트림을 처음부터 다시 시작**하는 작업입니다. 테이블을 비우고 **체크포인트를 제거**한 뒤 각 플로우를 새 체크포인트로 재시작합니다. **명시적으로 실행해야** 합니다.

# 2. 일반 refresh와의 차이

| 구분 | 동작 |
|---|---|
| refresh | 마지막 체크포인트 이후 **새로 추가된 데이터만** 처리 |
| **full refresh** | 데이터와 체크포인트를 **초기화**하고 **소스 전체를 다시** 처리 |

# 3. 위험

- 소스의 **보존 기간을 넘은 데이터는 복구할 수 없을 수** 있습니다.
- 이 ST를 읽는 **다운스트림 테이블은 같이 full refresh**해야 합니다. 안 하면 파이프라인이 실패합니다(`skipChangeCommits` 설정 시 예외). 다운스트림 MV도 마찬가지.
- 대용량이거나 재생이 불가능한 소스에는 **권장되지 않습니다.**
- **REPLACE WHERE 플로우 테이블**은 full refresh 시 **현재 조건 범위 밖의 행이 영구 삭제**됩니다.

# 4. full refresh가 필요한 변경 (문서)

| 구분 | 예 |
|---|---|
| 스키마 | 컬럼 이름 변경(column mapping을 켜지 않은 경우), 타입 축소·호환 불가 변경, 컬럼 하드 삭제 |
| 레이아웃 | 레거시 파티셔닝 → 클러스터링 |
| 소스 | 읽는 소스 변경, 소스 테이블 DROP 후 재생성 |
| 상태 연산 | 집계 키/함수, 조인, 중복 제거 변경 |
| 연속성 | CDC 로그 만료, 체크포인트 손상 |

- **컬럼 추가는 대체로 안전.** 쿼리 정의 변경은 **새 행에만 적용**됩니다.

# 5. 회피 전략

| 전략 | 내용 |
|---|---|
| `pipelines.reset.allowed = false` | full refresh 차단 (증분 쓰기는 가능) |
| 새 ST + 뷰 | 새 ST를 만들고 옛 것과 **UNION 뷰**로 합침 (재처리 회피) |
| 새 플로우 / 체크포인트 재설정 | **데이터 중복 위험** |

# 6. 한 줄 정리
- 처음부터 다시 처리하는 **파괴적 작업**이다. 필요한 변경 목록을 알고, **`pipelines.reset.allowed=false`** 와 **소스 보존 기간 확인**으로 사고를 막는다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 일반 refresh와의 차이, 데이터 손실 위험 | 공식 문서 | Full refresh of streaming tables, Streaming tables (직접 테스트 아님) |
| full refresh가 필요한 변경 목록 | 공식 문서 | Full refresh of streaming tables (직접 테스트 아님) |
| 회피 전략 | 추정/해석 | 문서 규칙을 바탕으로 한 제안 |

# 관련 용어
[REPLACE WHERE 플로우](/dataengineering/term-replace-where-flow/), [스트림-정적 조인](/dataengineering/term-stream-static-join/), [MV 증분 갱신과 비결정적 함수](/dataengineering/term-mv-incremental-refresh/)

## 🔗 참고
- [Databricks: Full refresh of streaming tables](https://docs.databricks.com/aws/en/ldp/full-refresh-st)
- [Databricks: Streaming tables](https://docs.databricks.com/aws/en/ldp/streaming-tables)
