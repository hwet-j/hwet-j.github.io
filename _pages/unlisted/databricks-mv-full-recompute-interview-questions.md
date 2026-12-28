---
title:  "[DE/면접] Materialized View 증분 갱신과 Full Recompute 면접 질문"
layout: single
permalink: /dataengineering/databricks-mv-full-recompute-interview-questions/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 101
excerpt_text: "MV와 Streaming Table 구분, 증분 갱신 조건, Full Recompute 원인과 점검 방법에 대한 면접 질문과 답변 포인트"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-25
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-25)    
[Incremental refresh for materialized views](https://learn.microsoft.com/en-us/azure/databricks/optimizations/incremental-refresh)    
[Materialized views](https://learn.microsoft.com/en-us/azure/databricks/ldp/materialized-views)    
[EXPLAIN CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view)
{: .notice--warning}

# 0. 이 글을 읽기 전에

상세 설명은 [MV Full Recompute 사례](/dataengineering/databricks-mv-full-recompute-cases/) 글에 있습니다.

# 1. 질문과 답변 포인트

## Q1. Materialized View는 일반 뷰와 무엇이 다른가요?

- 일반 뷰는 조회할 때마다 계산하고, MV는 결과를 미리 저장해 두었다가 지정한 주기로 갱신합니다. 복잡한 집계·조인의 조회가 빨라지고 대시보드에 유리합니다.
- MV는 서버리스 인프라의 파이프라인으로 갱신되고 Unity Catalog로 권한과 리니지를 관리합니다. (공식 문서 기준)

> **답변 예시:** 일반 뷰는 쿼리만 저장해서 조회할 때마다 다시 계산합니다. MV는 계산한 결과를 저장해 두고 정해진 주기로 갱신합니다. 그래서 여러 사람이 같은 집계를 반복해서 보는 대시보드에 알맞습니다. 대신 마지막 갱신 시점의 데이터라는 점을 사용자와 맞춰 두어야 합니다.

## Q2. MV와 Streaming Table은 언제 각각 쓰나요?

| | MV | Streaming Table |
|---|---|---|
| 용도 | 정제, 집계, BI 성능 | 수집(ingestion), append-only 처리 |
| 위치 | Silver, Gold | 주로 Bronze |
| 소스 | 다른 테이블, 뷰 | 클라우드 스토리지(Auto Loader), Kafka 등 |

- 공식 문서: 이력이 없는 소스(Kafka)나 수집, 처리 후 삭제·아카이브하는 소스는 MV가 아니라 Streaming Table 대상입니다.

> **답변 예시:** 한 번 들어온 행이 바뀌지 않는 수집에는 Streaming Table을, 조인과 집계처럼 결과가 항상 최신 소스와 맞아야 하는 곳에는 MV를 씁니다. 보통 Bronze는 Streaming Table, Silver와 Gold는 MV가 됩니다. Kafka처럼 지난 데이터를 다시 읽을 수 없는 소스는 전체 재계산을 할 수 없으니 MV로 받지 않습니다.

## Q3. MV 증분 갱신이란?

- 소스의 변경분만 감지해 결과를 갱신하는 방식입니다. 결과는 항상 배치 쿼리와 동일합니다.
- 서버리스에서만 동작하고, 지원하지 않는 연산이면 전체 재계산합니다.
- 최선의 노력(best-effort)이며 비용 모델이 증분과 전체 재계산 중 싼 쪽을 고릅니다.

> **답변 예시:** 소스에서 바뀐 부분만 찾아 결과에 반영하는 방식입니다. 처음부터 다시 계산한 것과 결과는 같고 비용만 줄어듭니다. 다만 항상 보장되는 것은 아닙니다. 서버리스에서 동작하고, 쿼리가 지원 범위에 있어도 비용 모델이 전체 재계산이 더 싸다고 보면 그쪽을 택합니다.

## Q4. MV가 전체 재계산(Full Recompute)되는 대표 원인은?

1. 서버리스가 아닌 컴퓨트
2. `SELECT`·조인 조건·집계 안의 시간 함수(`current_date()` 등)와 그 밖의 비결정적 함수
3. FLOAT/DOUBLE 합계(`DECIMAL`로 캐스팅해야 함)
4. 소스를 `INSERT OVERWRITE` 등으로 갱신(전체 행이 변경분이 되어 전체 재계산을 택하기 쉬움) 또는 `CREATE OR REPLACE TABLE`(새 정체성, 전체 재계산)
5. 비용 모델 거절: 변경분이 큼, 조인이 많음, 중첩이 깊음
6. 지원하지 않는 소스(볼륨, 외부 위치 등)

> **답변 예시:** 저는 세 가지로 나눠 봅니다. 첫째는 쿼리입니다. SELECT 안의 `current_date()`나 DOUBLE 합계가 있으면 증분이 안 됩니다. 둘째는 소스입니다. 매번 Overwrite하면 값이 같아도 모든 행이 바뀐 것으로 잡힙니다. 셋째는 비용 모델입니다. 변경분이 크거나 조인이 많으면 전체 재계산을 고릅니다. 원인마다 고칠 곳이 달라서 이벤트 로그로 어느 쪽인지부터 확인합니다.

## Q5. `current_date()`는 어디에 써야 하나요?

- 한 입력 테이블에 직접 적용되는 `WHERE`에서는 증분이 지원되고, `SELECT` 목록·조인 조건·집계 안에서는 전체 재계산입니다.
- 현재 날짜에 의존하는 값은 MV를 읽는 쿼리나 뷰에서 계산합니다. 롤링 윈도우는 REPLACE WHERE 플로우가 공식 권장입니다.

> **답변 예시:** 위치가 중요합니다. 한 테이블에 바로 걸리는 WHERE 조건에서는 증분이 지원되지만, SELECT 목록이나 조인 조건, 집계 안에 있으면 전체 재계산이 됩니다. 그래서 '가입 후 며칠'처럼 오늘 날짜에 따라 바뀌는 값은 MV에 날짜만 저장하고, 읽는 쪽에서 계산하게 합니다.

## Q6. 증분이 되는지 어떻게 확인하나요?

- 배포 전: `EXPLAIN CREATE MATERIALIZED VIEW`로 구조상 적격성을 확인합니다. "불가"이면 AUTO 정책에서 항상 전체 재계산입니다.
- 배포 후: 이벤트 로그 `planning_information`에서 선택된 기법(`ROW_BASED`, `GROUP_AGGREGATE`, `COMPLETE_RECOMPUTE` 등)과 `incrementalization_issues`를 확인합니다.
- "적격"이어도 비용 모델이 전체 재계산을 고를 수 있어 두 단계를 모두 봅니다.

> **답변 예시:** 두 번 확인합니다. 배포 전에는 `EXPLAIN CREATE MATERIALIZED VIEW`로 이 쿼리가 증분이 가능한 구조인지 봅니다. 배포 후에는 이벤트 로그의 `planning_information`에서 실제로 어떤 방식이 선택됐는지 봅니다. 가능하다고 나와도 비용 모델이 전체 재계산을 고를 수 있어서 앞의 확인만으로는 부족합니다.

## Q7. 전체 재계산이 일어나지 않게 강제할 수 있나요?

- `REFRESH POLICY INCREMENTAL STRICT`는 증분이 불가능하면 실패시킵니다. 단, 처음 만들거나 다시 초기화할 때는 전체 갱신을 합니다. `INCREMENTAL`은 비용과 무관하게 증분을 선호합니다.
- 단, 큰 변경분에서는 증분이 전체 재계산보다 비쌀 수 있으니 측정한 뒤 적용합니다.

> **답변 예시:** `REFRESH POLICY`로 정할 수 있습니다. `INCREMENTAL STRICT`를 쓰면 증분이 안 될 때 전체 재계산 대신 실패합니다. 비용이 갑자기 늘어나는 것은 막지만 갱신이 멈출 수 있습니다. 그래서 먼저 원인을 고치고, 늦어지는 것보다 비용 폭증이 더 큰 문제인 테이블에만 적용하겠습니다.

## Q8. 소스 테이블이 Overwrite로 갱신될 때 어떻게 하나요?

- `MERGE`로 바꿔 변경된 행만 기록합니다. 바꿀 수 없으면 선행 작업에서 변경분만 안정 테이블에 MERGE해 파이프라인의 소스로 씁니다.
- 비교는 null-safe(`<=>`)로 하고, 누락 행 삭제는 같은 구간으로 제한합니다.

> **답변 예시:** Overwrite는 값이 같은 행도 새로 쓰기 때문에 MV에는 전부 바뀐 것으로 보입니다. 먼저 적재를 MERGE로 바꾸고, 값이 실제로 달라진 행만 업데이트하도록 조건을 넣습니다. 적재 쪽을 고칠 수 없으면 중간 테이블을 두고 거기에 변경분만 MERGE한 뒤 MV가 그 테이블을 보게 합니다.

## Q9. LEFT JOIN에서 오른쪽(Dimension)이 자주 바뀌면?

- 조인 키가 자주 바뀌면 양쪽 변경분이 커져 비용 모델이 전체 재계산을 택할 수 있습니다.
- 대안: Dimension 갱신 주기 조정, Streaming Table의 Stream-Static Join(소급 반영 불가), ST와 보정 배치의 하이브리드, 조인 MV 분리.
- MV는 소급 반영을 하면서 증분 갱신될 수도 있지만, Dimension 변경분이 크면 비용 모델이 전체 재계산을 고를 수 있어 보장되지 않습니다. 소급 반영이 필요한지 먼저 정하고 선택합니다.

> **답변 예시:** 먼저 과거 결과까지 새 Dimension 값으로 바뀌어야 하는지 업무 쪽에 확인합니다. 바뀌어야 하면 MV를 유지하고 Dimension 갱신 횟수를 줄이거나 조인을 나눠 변경분을 줄입니다. 처리 시점의 값으로 충분하면 Streaming Table에서 stream-static 조인을 합니다. 과거까지 반영하면서 재계산을 피하는 것은 보장되지 않아서, 이 선택을 먼저 합의해야 합니다.

## Q10. 증분을 위해 소스 테이블에 켜 두는 설정은?

- Row tracking과 Deletion vectors를 권장합니다. 레거시 Change Data Feed는 켤 필요가 없다고 문서가 설명합니다.

> **답변 예시:** 소스 테이블에 row tracking과 deletion vectors를 켭니다. row tracking은 어떤 행이 바뀌었는지 추적하게 해 주고, 일부 증분 방식은 이것이 있어야 동작합니다. 예전 방식인 `delta.enableChangeDataFeed`는 MV 증분을 위해 따로 켤 필요가 없습니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Q3~Q7, Q10 | 공식 문서 | Incremental refresh, EXPLAIN, CREATE MATERIALIZED VIEW (직접 테스트 아님) |
| Q1, Q2, Q8, Q9 | 공식 문서 + 업무 경험 | 사례의 실측 로그는 기록 없음 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 | Q2, Q7, Q9의 선택 기준은 의견 |

# 한 줄 정리

"MV는 서버리스에서 변경분만 갱신하되 비용 모델이 전체 재계산을 고를 수 있고, EXPLAIN으로 적격성을, 이벤트 로그로 실제 선택을 확인한다"를 중심으로 답하고 원인별 대응과 경험으로 이어 가면 됩니다.

# 🔗 참고
- [Incremental refresh for materialized views](https://learn.microsoft.com/en-us/azure/databricks/optimizations/incremental-refresh)
- [Materialized views](https://learn.microsoft.com/en-us/azure/databricks/ldp/materialized-views)
- [EXPLAIN CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view)
