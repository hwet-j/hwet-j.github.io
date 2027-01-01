---
title: "[DE/용어] Shuffle"
categories:
  - Spark
permalink: /dataengineering/term-shuffle/
tags:
  - Glossary
  - Performance
toc: true
toc_sticky: true
last_modified_at: 2027-01-01
---

확인일: 2026-12-24    
[RDD Programming Guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html) · [SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
{: .notice--warning}

# 한 줄 정의

**Shuffle**은 다음 연산을 위해 데이터를 파티션(대개 노드) 사이에서 다시 나누는 일입니다.

# 언제 생기나

`groupBy`, `join`(broadcast 제외), `distinct`, `orderBy`, `repartition`, 윈도 함수의 `partitionBy`

# 왜 비싼가

```
map 쪽: 키별로 나눠 로컬 디스크에 기록
          ↓ 네트워크
reduce 쪽: 각 노드에서 자기 몫을 가져와 처리
```

디스크 I/O, 네트워크, 직렬화가 모두 듭니다. 셔플 데이터는 드라이버를 거치지 않고 익스큐터끼리 주고받습니다.

# repartition과 coalesce

| 함수 | 셔플 | 용도 |
|---|---|---|
| `repartition(n)` | 있음 | 늘리기, 고르게 다시 나누기 |
| `coalesce(n)` | 보통 없음 | 줄이기. 너무 줄이면 앞 단계 병렬도까지 줄 수 있음 |

# 줄이는 방법

필터와 컬럼 선택을 먼저, 작은 테이블은 broadcast, 불필요한 `distinct`·`orderBy` 제거.

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Job·Stage·Task](/dataengineering/term-job-stage-task/) | 셔플이 stage를 나눔 |
| [Spill](/dataengineering/term-spill/) | 셔플 중 메모리가 모자랄 때 |
| [Data Skew](/dataengineering/term-data-skew/) | 셔플 후 쏠림 |
| [직렬화](/dataengineering/term-serialization/) | 전송 전 바이트 변환 |
| [Instance store와 EBS](/dataengineering/term-instance-store-ebs/) | 셔플 파일이 놓이는 디스크 |

# 로컬에서 직접 테스트한 결과

8,000,000행 테이블과 1,000행 테이블을 두 방식으로 조인했습니다.

| 조인 방식 | 셔플로 쓴 데이터 | 시간 |
|---|---|---|
| sort-merge join | 318.6MB | 2.32초 (2.10~2.52) |
| broadcast join | **0MB** | 0.65초 (0.51~0.81) |

![sort-merge join과 broadcast join의 셔플 양과 시간](/assets/images/local-tests/shuffle.png)

- 작은 테이블을 모든 태스크에 보내면 큰 테이블을 옮길 필요가 없습니다. 셔플과 정렬이 함께 사라지면서 약 3.5배 빨라졌습니다.

둘 중 무엇의 효과인지 보려고, 셔플은 하고 정렬만 하지 않는 shuffle hash join을 넣어 따로 번갈아 18번씩 쟀습니다.

| 조인 방식 | 셔플 | 정렬 | 시간 범위 |
|---|---|---|---|
| sort-merge join | 2번 | 2번 | 2.11~2.54초 |
| shuffle hash join | 2번 | 없음 | 1.47~1.79초 |
| broadcast join | 없음 | 없음 | 0.44~0.66초 |

![조인 방식별 셔플과 정렬 횟수, 시간](/assets/images/local-tests/join-kinds.png)

- 정렬 대신 해시 테이블을 쓰면 빨라졌고, 셔플까지 없애면 더 빨라졌습니다.
- 컴퓨터 한 대에서 잰 값이라 네트워크 비용은 들어 있지 않습니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 첫 표의 시간은 Spark를 새로 띄워 시험 전체를 4번 반복한 값의 중앙값이고, 괄호는 최소~최대입니다. 두 번째 표는 3번 새로 띄워 쟀습니다. 이미지는 그중 한 번의 출력입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
| 조인 방식별 셔플 양과 시간 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |
