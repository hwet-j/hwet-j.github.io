---
title: "[DE/용어] Garbage Collection (GC)"
categories:
  - Spark
permalink: /dataengineering/term-garbage-collection/
tags:
  - Glossary
  - Garbage Collection
  - JVM
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Java GC 튜닝 가이드](https://docs.oracle.com/en/java/javase/17/gctuning/introduction-garbage-collection-tuning.html) · [G1](https://docs.oracle.com/en/java/javase/17/gctuning/garbage-first-g1-garbage-collector1.html) · [Tuning Spark](https://spark.apache.org/docs/latest/tuning.html) · [Spark Web UI](https://spark.apache.org/docs/latest/web-ui.html)
{: .notice--warning}

# 한 줄 정의

**GC**는 더 이상 참조되지 않는 객체를 찾아 heap을 자동으로 회수하는 일입니다.

# 동작의 큰 그림

```
새 객체 → Eden
   살아남으면 → Survivor
   계속 살아남으면 → Old
```

| 구분 | 대상 | 특징 |
|---|---|---|
| Young GC | Eden, Survivor | 자주, 대체로 짧음 |
| Old 영역 정리 | 오래된 객체 | 덜 자주, 비용이 큼 |
| Full GC | heap 전체 | 가장 무거움. 반복되면 문제 신호 |

**G1**은 heap을 여러 구역으로 나눠, 버릴 것이 많은 구역부터 회수하며 멈춤 시간 목표를 맞추려 합니다.

# Spark에서 확인

- Spark UI의 태스크 지표 **GC Time**: 태스크 시간에 비해 크면 메모리 압박을 의심합니다.
- 익스큐터 탭에서도 GC 시간을 볼 수 있습니다.

# 줄이는 방법

1. 파티션을 늘려 태스크당 데이터를 줄임
2. 쓰지 않는 캐시 해제
3. 객체를 많이 만드는 RDD·UDF 대신 DataFrame 내장 연산
4. 메모리가 큰 노드
5. 그다음에 GC 옵션 조정

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [JVM 메모리](/dataengineering/term-jvm-memory/) | GC가 치우는 공간 |
| [JVM](/dataengineering/term-jvm/) | GC를 수행하는 주체 |
| [OOM](/dataengineering/term-oom/) | 치워도 모자랄 때 |
| [직렬화](/dataengineering/term-serialization/) | 객체 수를 줄이는 것과 연결 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
