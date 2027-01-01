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
last_modified_at: 2026-12-31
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

# 로컬에서 직접 테스트한 결과

문자열 4,000,000개의 앞뒤 공백을 지우고 소문자로 바꾸는 같은 작업을 네 가지로 했습니다.

| 방식 | 시간 | 내장 함수 대비 |
|---|---|---|
| 내장 함수 | 0.36초 (0.30~0.60) | 1배 |
| pandas UDF | 0.76초 (0.67~0.89) | 2.1배 |
| Python UDF (Arrow) | 1.40초 (1.24~1.54) | 3.9배 |
| Python UDF | 1.73초 (1.52~2.13) | 4.8배 |

![내장 함수와 UDF 종류별 시간](/assets/images/local-tests/udf.png)

- 내장 함수는 JVM 안에서 끝나지만, UDF는 데이터를 Python 프로세스로 보냈다가 받아야 합니다.
- Spark 4.2부터는 일반 Python UDF도 Arrow가 기본입니다. 표의 "Python UDF"는 Arrow를 쓰지 않는 4.0.1의 기본 방식입니다.
- UDF를 꼭 써야 한다면 묶음으로 처리하는 pandas UDF가 이 시험에서는 가장 빨랐습니다. **내장 함수로 되는지 먼저 찾아보는 것이 우선**입니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 시간은 Spark를 새로 띄워 시험 전체를 4번 반복한 값의 중앙값이고, 괄호는 최소~최대입니다. 이미지는 그중 한 번의 출력입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
| 내장 함수와 UDF 종류별 시간 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |
