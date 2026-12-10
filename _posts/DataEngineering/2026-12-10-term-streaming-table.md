---
title:  "[DE/용어] Streaming Table (스트리밍 테이블)"
excerpt: "스트리밍·증분 처리를 지원하는 Delta 테이블. 입력 행을 한 번만 처리해 수집(ingestion)에 적합"

categories:
  - Databricks
tags:
  - [Glossary, Streaming Table, Lakeflow, Ingestion]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-streaming-table/

date: 2026-12-10
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Streaming tables](https://docs.databricks.com/aws/en/ldp/streaming-tables)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[Streaming Table full refresh](/dataengineering/term-streaming-table-full-refresh/) 글의 바탕이 되는 기본 개념입니다.

# 1. 한 줄 정의

**Streaming table**은 스트리밍·증분 처리를 추가로 지원하는 Delta 테이블입니다. 파이프라인의 플로우가 스트리밍 원천에서 바뀐 정보를 읽어 테이블에 추가합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**우체통에 들어온 편지를 한 번만 읽고 장부에 적는 사람**입니다. 이미 적은 편지를 다음에 다시 읽지 않습니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 처리 방식 | 각 입력 행을 **한 번만** 처리. 추가·upsert 수집에 적합 |
| 소유 | 하나의 파이프라인이 소유·갱신. 다른 파이프라인이 수정 불가 |
| 플로우 | 한 스트리밍 테이블에 여러 플로우로 추가 가능 |
| 수집 원천 | Auto Loader(클라우드 스토리지), Kafka, Azure Event Hubs, Google Pub/Sub |
| 원천이 갱신·삭제되는 경우 | 추가가 아니라 `AUTO CDC`로 변경을 반영 |
| 정의 변경 | 쿼리를 바꿔도 **기존 행은 갱신되지 않고** 새 행에만 적용 |
| 단독 생성 | 파이프라인 밖에서 만들면 갱신용 파이프라인이 자동 생성(유형 MV/ST) |

# 4. 주의점

- 기존 행에도 변경을 반영하려면 full refresh가 필요하다. 이 글의 관련 용어 글에서 위험과 회피 전략을 다룬다.
- 내부 지원 테이블은 `system.information_schema.tables`에는 보이지만 Catalog Explorer에는 보이지 않는다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 처리 방식, 소유, 원천, 정의 변경 동작 | 공식 문서 | Streaming tables 페이지, 직접 테스트 아님 |

# 6. 한 줄 정리

스트리밍 테이블은 입력을 한 번만 처리하는 수집용 Delta 테이블이며, 쿼리를 바꿔도 기존 행은 그대로다.

# 관련 용어
[Streaming Table full refresh](/dataengineering/term-streaming-table-full-refresh/), [Materialized View](/dataengineering/term-materialized-view/), [Auto Loader](/dataengineering/term-auto-loader/), [Structured Streaming](/dataengineering/term-structured-streaming/), [Lakeflow Connect](/dataengineering/term-lakeflow-connect/)
