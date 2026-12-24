---
title: "[DE/용어] 직렬화(Serialization)"
categories:
  - Spark
permalink: /dataengineering/term-serialization/
tags:
  - Glossary
  - Performance
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Tuning Spark](https://spark.apache.org/docs/latest/tuning.html) · [Arrow in PySpark](https://spark.apache.org/docs/latest/api/python/tutorial/sql/arrow_pandas.html)
{: .notice--warning}

# 한 줄 정의

**직렬화**는 메모리의 객체를 저장하거나 전송할 수 있는 바이트로 바꾸는 일이고, 되돌리는 것이 **역직렬화**입니다.

# Spark에서 일어나는 곳

셔플 전송, 디스크 기록, 직렬화 캐시, 태스크 결과 반환, Python UDF의 데이터 왕복

# 방식

| 방식 | 특징 |
|---|---|
| Java 직렬화 | Spark의 객체 직렬화 기본값. 범용이지만 느리고 큼 |
| Kryo | 더 빠르고 작음. 클래스 등록을 권장 |
| Apache Arrow | 열 단위 형식. PySpark와 pandas 사이 전송에 사용 |

DataFrame과 SQL은 Spark 내부 이진 형식을 쓰므로 `spark.serializer` 설정의 영향은 주로 RDD 작업에서 나타납니다. (일반적인 설명)

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Shuffle](/dataengineering/term-shuffle/) | 전송할 때 직렬화 |
| [PySpark와 Spark Connect](/dataengineering/term-pyspark-py4j-spark-connect/) | Python과 JVM 사이 전송 |
| [GC](/dataengineering/term-garbage-collection/) | 객체 수와 GC |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
