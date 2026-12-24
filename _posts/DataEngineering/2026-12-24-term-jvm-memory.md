---
title: "[DE/용어] JVM 메모리 — heap, stack, off-heap, overhead"
categories:
  - Spark
permalink: /dataengineering/term-jvm-memory/
tags:
  - Glossary
  - JVM
  - Memory
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[JVM 명세 2.5](https://docs.oracle.com/javase/specs/jvms/se17/html/jvms-2.html) · [Spark Configuration](https://spark.apache.org/docs/latest/configuration.html) · [Tuning Spark](https://spark.apache.org/docs/latest/tuning.html)
{: .notice--warning}

# 한 줄 정의

**heap**은 객체가 저장되는 메모리, **stack**은 스레드의 메서드 호출 공간, **off-heap**과 **overhead**는 heap 바깥에서 쓰는 메모리입니다.

# 구분

| 영역 | 담는 것 | 관련 설정 |
|---|---|---|
| heap | 객체, 배열 | `spark.driver.memory`, `spark.executor.memory` |
| stack | 호출 프레임, 지역 변수 | 스레드마다 별도 |
| off-heap | Spark가 heap 밖에 직접 잡는 메모리 | `spark.memory.offHeap.enabled` (기본 false) |
| overhead | JVM 자체, 네이티브 라이브러리 등 | `spark.executor.memoryOverhead` |

`spark.executor.memoryOverheadFactor`의 기본값은 0.10입니다. overhead 설정은 클러스터 매니저에 따라 적용 여부가 다릅니다. Databricks에서는 노드 타입에 맞춰 메모리 설정이 정해지므로 직접 바꾸기 전에 지표를 먼저 봅니다.

# heap 안의 Spark 영역

```
heap
├─ 예약 300MB
├─ Spark 메모리 = (heap - 300MB) × spark.memory.fraction(0.6)
│    ├─ 실행: 셔플, 조인, 정렬, 집계
│    └─ 저장: 캐시, broadcast
└─ 나머지: 사용자 객체, 내부 데이터
```

실행과 저장은 경계를 서로 넘나듭니다. 실행이 필요하면 캐시를 밀어낼 수 있습니다.

# 자주 헷갈리는 점

- 서버 메모리 64GiB가 heap 64GiB라는 뜻이 아닙니다.
- heap에 여유가 있어도 Python 프로세스나 네이티브 메모리 때문에 서버 메모리가 가득 찰 수 있습니다.

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [JVM](/dataengineering/term-jvm/) | 메모리를 관리하는 주체 |
| [GC](/dataengineering/term-garbage-collection/) | heap을 치우는 일 |
| [Spill](/dataengineering/term-spill/) | 메모리가 모자랄 때 |
| [Driver와 Executor](/dataengineering/term-driver-executor/) | 메모리를 가지는 프로세스 |
| [OOM](/dataengineering/term-oom/) | 메모리가 끝났을 때 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
