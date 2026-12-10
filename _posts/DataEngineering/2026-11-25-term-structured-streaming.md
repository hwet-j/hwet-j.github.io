---
title:  "[DE/용어] Structured Streaming"
excerpt: "배치와 같은 Spark API로 스트리밍 파이프라인을 만드는 엔진. 마이크로배치 기본, 실시간 모드 선택"

categories:
  - Spark
tags:
  - [Glossary, Structured Streaming, Checkpoint, Watermark]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-structured-streaming/

date: 2026-11-25
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Structured Streaming concepts](https://docs.databricks.com/aws/en/structured-streaming/concepts)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[워터마크(Watermark)](/dataengineering/term-watermark/), [스트림-스트림 조인](/dataengineering/term-stream-stream-join/), [스트림-정적 조인](/dataengineering/term-stream-static-join/) 글의 바탕이 되는 개념입니다.

# 1. 한 줄 정의

Apache Spark **Structured Streaming**은 배치 처리와 **같은 Spark API로 스트리밍 애플리케이션·파이프라인**을 만들게 합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**컨베이어 벨트**에 올라온 물건을 작은 상자 단위로 묶어 처리하는 공장입니다(마이크로배치). 속도가 아주 중요하면 하나씩 바로 처리하는 모드(실시간)도 있습니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 처리 모드 | **마이크로배치**(기본, 분석·ETL, 지연은 초~분) / **실시간 모드(RTM)**(서브초 운영 워크로드, 최저 약 5 ms) |
| 읽기 | Auto Loader, Delta 테이블 스트리밍 읽기·쓰기(exactly-once), SQL·Spark API로 메시지 버스 연결 |
| 쓰기 | 체크포인트(내결함성, exactly-once 전달), 출력 모드(append·update·complete), 트리거 간격 |
| 상태 | 무상태(stateless) 쿼리와, 집계·스트림-스트림 조인·중복 제거 같은 **상태 유지(stateful)** 쿼리. 워터마크로 늦게 도착하는 데이터를 기다리는 시간을 조절 |
| 운영 | StreamingQueryListener 등으로 진행 상황 모니터링 |
| Lakeflow 파이프라인 | Structured Streaming이 기반이며, 파이프라인은 오케스트레이션·체크포인트·복구를 관리 |

# 4. 주의점

- 두 모드는 같은 API를 쓰므로 모드 전환은 트리거와 컴퓨트 설정으로 한다.
- 상태를 유지하는 쿼리는 워터마크 없이는 상태가 무한히 커질 수 있다. 자세한 내용은 워터마크 글을 본다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 처리 모드, 구성요소 | 공식 문서 | Structured Streaming concepts 페이지(최종 수정 2026-11-24), 직접 테스트 아님 |

# 6. 한 줄 정리

Structured Streaming은 배치와 같은 API로 스트림을 처리하는 엔진이며, 기본은 마이크로배치이고 상태 쿼리는 워터마크가 필요하다.

# 관련 용어
[워터마크](/dataengineering/term-watermark/), [스트림-스트림 조인](/dataengineering/term-stream-stream-join/), [스트림-정적 조인](/dataengineering/term-stream-static-join/), [Auto Loader 파일 추적과 체크포인트](/dataengineering/term-auto-loader-file-tracking/), [Streaming Table](/dataengineering/term-streaming-table/)
