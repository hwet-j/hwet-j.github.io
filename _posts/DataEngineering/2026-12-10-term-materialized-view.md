---
title:  "[DE/용어] Materialized View (구체화 뷰)"
excerpt: "쿼리 결과를 저장해 두고 주기적으로 갱신하는 객체. 대부분 증분으로 갱신되며 서버리스에서만 증분 가능"

categories:
  - Databricks
tags:
  - [Glossary, Materialized View, Lakeflow, Incremental Refresh]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-materialized-view/

date: 2026-12-10
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Materialized views](https://docs.databricks.com/aws/en/ldp/materialized-views)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[MV 증분 갱신과 비결정적 함수](/dataengineering/term-mv-incremental-refresh/), [Streaming Table full refresh](/dataengineering/term-streaming-table-full-refresh/) 글의 바탕이 되는 기본 개념입니다.

# 1. 한 줄 정의

**Materialized view**는 쿼리 결과를 저장해 두고 지정한 주기로 갱신하는 객체입니다. 일반 뷰는 조회할 때마다 다시 계산하지만, 구체화 뷰는 미리 계산한 결과를 읽으므로 더 빨리 조회됩니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

일반 뷰가 **즉석에서 계산해 주는 계산기**라면, 구체화 뷰는 **계산해 둔 결과표**입니다. 원본이 바뀌면 바뀐 부분만 다시 계산해 표를 고칩니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 구성 | 정의 쿼리, 갱신 플로우, 캐시된 결과를 가진 선언형 파이프라인 객체. 하나의 파이프라인이 정의·갱신 |
| 갱신 | 상위 데이터 변경을 추적, 트리거 시 변경분을 처리. 대부분 증분 갱신, 필요하면 전체 재계산하더라도 결과는 항상 정확 |
| 증분 갱신 조건 | **서버리스 컴퓨트가 필요**. 클래식 컴퓨트에서는 매 갱신마다 전체 재계산 |
| 단독 생성 | 파이프라인 밖에서 만들면 Databricks가 갱신용 파이프라인을 자동 생성(유형 MV/ST) |
| 한계 | 입력 변경에 따라 전체 재계산이 필요할 수 있고 비용이 클 수 있음. 지연은 초~분 단위로 저지연용이 아님. 모든 계산이 증분 가능하지는 않음 |

# 4. 주의점

- 지연이 밀리초 단위여야 하는 용도에는 맞지 않는다.
- 증분 갱신이 되는지는 쿼리 형태와 입력 변경에 달려 있다. 자세한 조건은 증분 갱신 글을 본다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 정의, 갱신 방식, 한계 | 공식 문서 | Materialized views 페이지, 직접 테스트 아님 |

# 6. 한 줄 정리

구체화 뷰는 계산해 둔 결과를 서버리스에서 대부분 증분으로 갱신하는 객체이며, 저지연용은 아니다.

# 관련 용어
[MV 증분 갱신과 비결정적 함수](/dataengineering/term-mv-incremental-refresh/), [Streaming Table](/dataengineering/term-streaming-table/), [Streaming Table full refresh](/dataengineering/term-streaming-table-full-refresh/), [Jobs 테이블 업데이트 트리거](/dataengineering/term-job-table-update-trigger/)
