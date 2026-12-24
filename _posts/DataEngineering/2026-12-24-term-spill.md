---
title: "[DE/용어] Spill"
categories:
  - Spark
permalink: /dataengineering/term-spill/
tags:
  - Glossary
  - Performance
  - Memory
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Spark Web UI](https://spark.apache.org/docs/latest/web-ui.html) · [Tuning Spark](https://spark.apache.org/docs/latest/tuning.html)
{: .notice--warning}

# 한 줄 정의

**Spill**은 메모리에 담지 못한 중간 데이터를 디스크로 내려 쓰는 일입니다.

# Spark UI의 두 숫자

| 지표 | 뜻 |
|---|---|
| Shuffle spill (memory) | 내려보낸 데이터가 메모리에서 차지하던 크기(역직렬화 상태) |
| Shuffle spill (disk) | 디스크에 쓴 크기(직렬화 상태) |

같은 데이터를 두 방식으로 잰 것이라 memory 값이 더 크게 보이는 것이 보통입니다.

# 의미

spill은 오류가 아니라 **버티기 위한 동작**입니다. 다만 디스크를 오가므로 느려집니다.

# 대응

1. 셔플 파티션 늘리기
2. 쏠림이 원인이면 skew 처리
3. 코어당 메모리가 큰 노드
4. 필요 없는 컬럼 제거

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Shuffle](/dataengineering/term-shuffle/) | spill이 자주 나는 단계 |
| [JVM 메모리](/dataengineering/term-jvm-memory/) | 모자란 메모리 |
| [Instance store와 EBS](/dataengineering/term-instance-store-ebs/) | spill이 쓰이는 디스크 |
| [Data Skew](/dataengineering/term-data-skew/) | 일부 태스크만 spill |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
