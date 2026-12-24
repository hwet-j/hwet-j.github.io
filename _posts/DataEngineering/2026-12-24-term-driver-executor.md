---
title: "[DE/용어] Driver와 Executor"
categories:
  - Spark
permalink: /dataengineering/term-driver-executor/
tags:
  - Glossary
  - Cluster
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Cluster Mode Overview](https://spark.apache.org/docs/latest/cluster-overview.html) · [Spark Configuration](https://spark.apache.org/docs/latest/configuration.html)
{: .notice--warning}

# 한 줄 정의

**Driver**는 계획하고 지시하는 프로세스, **Executor**는 워커 노드에서 실제로 계산하는 프로세스입니다.

| 항목 | Driver | Executor |
|---|---|---|
| 수 | 애플리케이션당 1 | 여러 개 |
| 하는 일 | 계획, 태스크 배정, 결과 수집 | 태스크 실행, 캐시 보관 |
| 죽으면 | 애플리케이션 종료 | 태스크를 다른 곳에서 재실행 |

# 용어 구분

| 용어 | 뜻 |
|---|---|
| Node | 서버 한 대 |
| Worker node | 익스큐터가 뜨는 서버 |
| Executor | 워커 위의 JVM 프로세스 |
| Core(slot) | 태스크 하나를 동시에 처리하는 자리 |

# 드라이버에 부담을 주는 코드

```python
rows = df.collect()      # 전체를 드라이버로
pdf = df.toPandas()      # 전체를 드라이버의 pandas로
```

`spark.driver.maxResultSize`의 기본값은 1g이며, 넘으면 작업이 중단됩니다.

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Job·Stage·Task](/dataengineering/term-job-stage-task/) | 드라이버가 나누는 일의 단위 |
| [JVM 메모리](/dataengineering/term-jvm-memory/) | 각 프로세스의 메모리 |
| [Shuffle](/dataengineering/term-shuffle/) | 익스큐터 사이의 데이터 이동 |
| [Spot](/dataengineering/term-spot-instance/) | 워커가 회수되는 경우 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
