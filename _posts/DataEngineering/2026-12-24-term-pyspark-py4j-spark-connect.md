---
title: "[DE/용어] PySpark, Py4J, Spark Connect"
categories:
  - Spark
permalink: /dataengineering/term-pyspark-py4j-spark-connect/
tags:
  - Glossary
  - PySpark
  - Spark Connect
toc: true
toc_sticky: true
last_modified_at: 2026-12-28
---

확인일: 2026-12-24    
[Spark Connect](https://spark.apache.org/docs/latest/spark-connect-overview.html) · [PySpark 설치](https://spark.apache.org/docs/latest/api/python/getting_started/install.html)
{: .notice--warning}

# 한 줄 정의

**PySpark**는 Python에서 Spark를 쓰는 라이브러리이고, **Py4J**와 **Spark Connect**는 Python 쪽 요청을 Spark 엔진에 전달하는 방식입니다.

| 항목 | 기본(classic) | Spark Connect |
|---|---|---|
| 연결 | Py4J로 JVM 객체 호출 | gRPC로 서버에 요청 |
| 전달하는 것 | 메서드 호출 | 해석 전 논리 계획(protocol buffers) |
| 결과 | JVM을 통해 | Arrow 형식 batch |
| 클라이언트 | 드라이버와 밀접 | 분리, 가벼움 |

# 차이가 나타나는 점

- Spark Connect에서는 RDD처럼 지원하지 않는 API가 있습니다.
- 분석이 실행 시점까지 미뤄져, 컬럼 이름 오류 등이 늦게 드러날 수 있습니다.
- Databricks의 serverless와 standard access mode는 Spark Connect 기반입니다. standard는 Python DBR 14.3 이상, Scala DBR 13.3 이상이 해당합니다. (공식 문서)

관련 사례: [createDataFrame과 드라이버 OOM](/dataengineering/databricks-driver-oom-spark-connect-createdataframe/)

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [JVM](/dataengineering/term-jvm/) | Python이 말을 거는 대상 |
| [직렬화](/dataengineering/term-serialization/) | 데이터 왕복 |
| [Catalyst와 Photon](/dataengineering/term-catalyst-photon/) | 전달된 계획을 최적화 |
| [Driver와 Executor](/dataengineering/term-driver-executor/) | 드라이버 위치 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
