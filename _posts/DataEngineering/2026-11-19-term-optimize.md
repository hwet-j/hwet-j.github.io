---
title:  "[DE/용어] OPTIMIZE (파일 레이아웃 최적화와 Z-order)"
excerpt: "작은 파일을 합치고 데이터 배치를 정리하는 명령. Liquid Clustering 권장, 예측 최적화가 자동 실행"

categories:
  - Databricks
tags:
  - [Glossary, Delta Lake, OPTIMIZE, Z-order, Data Layout]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-optimize/

date: 2026-11-19
last_modified_at: 2027-01-01
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 결과는 아래에 따로 정리했습니다.    
[Optimize data file layout](https://docs.databricks.com/aws/en/delta/optimize)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[Liquid Clustering](/dataengineering/term-liquid-clustering/), [Delta 테이블 파티셔닝](/dataengineering/term-table-partitioning/)과 함께 보는 데이터 레이아웃 명령입니다.

# 1. 한 줄 정의

`OPTIMIZE`는 **데이터 파일을 다시 써서 레이아웃을 개선**하는 명령입니다. Liquid Clustering이 켜진 테이블은 클러스터링 키 기준으로 묶고, 파티션이 있는 테이블은 **파티션 안에서** 파일 병합과 배치를 수행합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**어질러진 서류를 한 바인더로 모아 분류해 주는 정리 작업**입니다. 작은 종이 조각을 큰 묶음으로 합쳐 찾기 쉽게 합니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 기본 사용 | `OPTIMIZE table_name`, 부분 범위는 `OPTIMIZE table_name WHERE date >= ...` |
| 클러스터링 | Liquid Clustering이 없는 Delta 테이블은 선택적으로 `ZORDER BY`. Iceberg는 별도 클러스터링·정렬 전략 사용 |
| 권장 | **Liquid Clustering**을 파티션·ZORDER 등 다른 방식보다 권장 |
| 자동화 | 예측 최적화(predictive optimization)가 UC 관리형 테이블에서 `OPTIMIZE`를 자동 실행. 문서는 UC 관리형 테이블 전체에 켜기를 권장 |
| 전체 재클러스터링 | DBR 16.0 이상에서 `OPTIMIZE <table> FULL` |
| `OPTIMIZE EXTENDED` | 키 선택·클러스터링을 돕는 **Beta** (Previews에서 활성화) |

# 4. 주의점

- bin-packing(작은 파일 병합)은 멱등이다. 같은 데이터에 두 번 실행하면 두 번째는 효과가 없다고 문서가 밝힌다.
- 새 테이블은 ZORDER나 파티션보다 Liquid Clustering부터 검토한다.

# 로컬에서 직접 테스트한 결과

주문 데이터 4,000,000행을 일부러 작은 파일 800개로 쓴 뒤, `OPTIMIZE` 전후에 같은 집계 쿼리를 5번씩 실행했습니다.

|  | 파일 수 | 크기 | 조회 시간 |
|---|---|---|---|
| 전 | 800개 | 56.0MB | 0.89초 (0.69~1.08) |
| 후 | 1개 | 55.2MB | **0.39초** (0.35~0.48) |
| 합친 뒤, 예전 800개 버전을 다시 조회 | 800개 | - | 1.51초 (1.22~1.79) |

![OPTIMIZE 전후 파일 수와 조회 시간](/assets/images/local-tests/optimize.png)

- 데이터 크기는 거의 같은데 조회 시간이 크게 줄었습니다. 줄어든 것은 데이터가 아니라 **파일을 여는 횟수와 태스크 수**입니다.
- "전"은 먼저 재서 조금 불리했습니다. 그래서 두 테이블을 따로 만들어 번갈아 10번씩 다시 쟀더니 800개는 **0.64초**(0.59~0.76), 1개는 **0.36초**(0.33~0.40)였습니다. 순서의 영향을 줄이면 차이는 약 1.8배입니다.
- 표의 마지막 줄은 타임 트래블 비용이 섞여 있어 참고용입니다.
- `OPTIMIZE` 자체에 3.2초(2.8~3.4)가 걸렸습니다. 한 번 읽고 말 테이블이라면 이득이 없습니다.
- 실행 직후 디스크에는 파일이 801개 있었습니다. 예전 파일은 `VACUUM`을 해야 지워집니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 표의 시간은 Spark를 새로 띄워 시험 전체를 4번 반복한 값의 중앙값이고, 괄호는 최소~최대입니다. "예전 800개 버전"은 3번 반복했고, 번갈아 잰 값은 한 번 띄운 Spark에서 잰 중앙값입니다. 이미지는 그중 한 번의 출력입니다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 사용법, 권장 사항, 예측 최적화 | 공식 문서 | Optimize data file layout(최종 수정 2026-12-01), 직접 테스트 아님 |
| 2 | OPTIMIZE 전후 파일 수(800→1)와 조회 시간 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 6. 한 줄 정리

OPTIMIZE는 파일을 합치고 배치를 정리하는 명령이며, 새 설계는 Liquid Clustering과 예측 최적화를 우선 본다.

# 관련 용어
[Liquid Clustering](/dataengineering/term-liquid-clustering/), [Delta 테이블 파티셔닝](/dataengineering/term-table-partitioning/), [Deletion vectors](/dataengineering/term-deletion-vectors/), [VACUUM](/dataengineering/term-vacuum/)
