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
last_modified_at: 2026-12-24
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

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
