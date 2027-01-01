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
last_modified_at: 2027-01-01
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
| Shuffle spill (disk) | 디스크에 쓴 크기(직렬화 상태, 기본 설정에서는 압축까지 된 크기) |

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

# 로컬에서 직접 테스트한 결과

드라이버 메모리를 1GB로 줄이고 8,000,000행을 정렬했습니다. 바꾼 것은 파티션 수뿐입니다.

| 파티션 수 | 태스크당 행 수 | spill (memory) | spill (disk) | 전체 시간 |
|---|---|---|---|---|
| 4 | 2,000,000 | 638MB | 439MB | 4.06초 (3.94~4.41) |
| 64 | 125,000 | **0** | **0** | 3.54초 (3.40~4.09) |

![파티션 수에 따른 spill 양](/assets/images/local-tests/spill.png)

- 메모리를 늘리지 않고 파티션만 잘게 나눠도 spill이 사라졌습니다. 태스크 하나가 다루는 양이 줄었기 때문입니다.
- 같은 데이터인데 memory 값(638MB)이 disk 값(439MB)보다 큽니다. 이 시험에서는 spill 파일을 **압축**하기 때문입니다. `spark.shuffle.spill.compress`(기본값 `true`)를 끄니 memory는 638MB 그대로인데 disk는 649MB가 됐습니다.
- 시간은 처음에 준비 실행 없이 쟀을 때 먼저 실행한 쪽이 불리해 순서에 따라 결과가 뒤집혔습니다. 두 경우를 한 번씩 먼저 돌린 뒤 번갈아 재니 9번 모두 64개 쪽이 빨랐습니다. 태스크당 정렬 크기도 함께 줄었으므로 이 차이가 모두 spill 때문이라고 볼 수는 없습니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 시간은 Spark를 3번 새로 띄워 3번씩 번갈아 잰 값의 중앙값이고, 괄호는 최소~최대입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
| 파티션 수에 따른 spill 양 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |
