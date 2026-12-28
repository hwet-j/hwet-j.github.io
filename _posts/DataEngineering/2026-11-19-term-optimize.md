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
last_modified_at: 2026-12-28
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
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

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 사용법, 권장 사항, 예측 최적화 | 공식 문서 | Optimize data file layout(최종 수정 2026-12-01), 직접 테스트 아님 |

# 6. 한 줄 정리

OPTIMIZE는 파일을 합치고 배치를 정리하는 명령이며, 새 설계는 Liquid Clustering과 예측 최적화를 우선 본다.

# 관련 용어
[Liquid Clustering](/dataengineering/term-liquid-clustering/), [Delta 테이블 파티셔닝](/dataengineering/term-table-partitioning/), [Deletion vectors](/dataengineering/term-deletion-vectors/), [VACUUM](/dataengineering/term-vacuum/)
