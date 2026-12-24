---
title: "[DE/용어] Catalyst 옵티마이저와 Photon"
categories:
  - Spark
permalink: /dataengineering/term-catalyst-photon/
tags:
  - Glossary
  - Photon
  - Performance
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Spark SQL Guide](https://spark.apache.org/docs/latest/sql-programming-guide.html) · [SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html) · [Photon](https://docs.databricks.com/aws/en/compute/photon)
{: .notice--warning}

# 한 줄 정의

**Catalyst**는 SQL·DataFrame의 실행 계획을 최적화하는 부분이고, **Photon**은 Databricks의 C++ 벡터 실행 엔진입니다.

```
SQL / DataFrame
  → 논리 계획 → 최적화(Catalyst) → 물리 계획
  → 실행 : Spark(JVM) 또는 Photon(C++)
```

# Catalyst가 하는 일의 예

- 필터를 데이터 읽기 쪽으로 당기기
- 필요한 컬럼만 읽기
- 조인 방식 선택
- AQE: 실행 중 통계로 계획 조정

# Photon

- 열 단위 batch로 처리합니다.
- 지원하지 않는 연산은 Spark 실행으로 넘어갑니다.
- UDF와 RDD API는 Photon의 이점을 받지 못합니다. (확인 필요)
- 비용은 DBU 단가가 달라 작업 단위로 비교합니다.

# 확인 방법

`df.explain()`과 쿼리 프로파일에서 `Photon`으로 시작하는 연산자를 봅니다.

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [PySpark와 Spark Connect](/dataengineering/term-pyspark-py4j-spark-connect/) | 계획이 전달되는 경로 |
| [JVM](/dataengineering/term-jvm/) | Photon이 대신하는 실행 환경 |
| [Shuffle](/dataengineering/term-shuffle/) | 계획의 Exchange |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
