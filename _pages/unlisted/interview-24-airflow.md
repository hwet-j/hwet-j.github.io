---
title:  "[DE/면접] Q24. Airflow를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-airflow/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 24
excerpt_text: "구성 요소, 버전별 차이, 멱등한 작업, 센서, 재시도"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-25
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-25)    
[Dag Runs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html) · [Best Practices](https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html) · [Sensors](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/sensors.html) · [Deadline Alerts](https://airflow.apache.org/docs/apache-airflow/stable/howto/deadline-alerts.html)
{: .notice--warning}

{% raw %}
# 한 줄로

Airflow는 작업을 직접 처리하는 도구가 아니라 **언제, 어떤 순서로 실행할지 관리하는** 도구입니다. 면접은 문법보다 **실패와 재실행**을 묻습니다.

# 1. 구성 요소

| 용어 | 뜻 |
|---|---|
| DAG | 작업의 순서도. 되돌아가는 화살표가 없음 |
| Task, Operator | 작업 하나와 그 작업의 종류 |
| Scheduler | 실행할 때가 된 작업을 찾아 보냄 |
| Executor, Worker | 실제로 실행하는 쪽 |
| Sensor | 파일 도착 같은 조건을 기다리는 작업 |
| XCom | 작업끼리 주고받는 작은 값 |

큰 데이터는 XCom에 넣지 않고 저장소에 쓴 뒤 **경로만** 넘깁니다.

# 2. 버전에 따라 달라진 것

버전을 확인하지 않고 답하면 틀리기 쉬운 부분입니다.

| 항목 | Airflow 2 | Airflow 3 |
|---|---|---|
| `catchup` 기본값 | 켜짐 | **꺼짐** |
| `@daily` 같은 cron 문자열의 처리 구간 | 지난 하루 구간 | 시작과 끝이 같은 시각(기본 설정) |
| SLA 기능 | 있음 | 제거. 3.1부터 Deadline Alerts(실험적) |

`catchup`은 지난 구간의 실행을 자동으로 만드는 기능입니다. 켜 두고 시작일을 1년 전으로 잡으면 밀린 실행이 한꺼번에 생깁니다.

# 3. 좋은 작업의 조건

변경 전: 언제 실행하느냐에 따라 결과가 달라집니다.

```python
sql = f"INSERT INTO SALES.ORDERS_DAILY SELECT ... WHERE order_dt = '{date.today()}'"
```

변경 후: 실행이 맡은 날짜를 쓰고, 그 날짜만 교체합니다.

```python
sql = """
INSERT INTO SALES.ORDERS_DAILY
REPLACE WHERE order_dt = DATE'{{ ds }}'
SELECT ... WHERE order_dt = DATE'{{ ds }}'
"""
```

- 공식 문서도 재실행 시 중복되는 `INSERT` 대신 UPSERT를 쓰고, 최신 데이터가 아니라 **정해진 구간**을 읽으라고 권합니다.
- `ds`가 어제인지 오늘인지는 버전과 스케줄 설정에 따라 달라지므로 확인하고 씁니다.
- DAG 파일은 반복해서 읽히므로(Airflow 3에서는 별도의 DAG processor가 읽음), 함수 밖에서 DB를 조회하거나 API를 호출하지 않습니다. (일반적인 권고)

# 4. 기다리는 작업(Sensor)

| 방식 | 기다리는 동안 | 알맞은 때 |
|---|---|---|
| `poke` (기본) | 워커 자리를 계속 차지 | 초 단위로 확인 |
| `reschedule` | 확인할 때만 차지 | 분 단위로 확인 |
| deferrable | 차지하지 않음. triggerer가 대신 기다림 | 오래, 많이 기다릴 때 |

`poke` 센서가 워커 자리를 모두 차지하면 정작 일할 작업이 시작되지 못합니다.

# 5. 실패 대비

| 설정 | 역할 |
|---|---|
| `retries`, `retry_delay` | 일시적인 오류를 다시 시도 |
| `execution_timeout` | 멈춘 작업을 끊음 |
| `max_active_runs` | 같은 DAG의 동시 실행 수 제한 |
| `pool` | DB처럼 약한 시스템에 동시에 붙는 수 제한 |

재시도는 **멱등한 작업에만** 안전합니다. 데이터가 잘못된 오류는 다시 시도해도 실패하므로 바로 알리는 편이 낫습니다.

# 6. Databricks Jobs와 비교

| 상황 | 선택 |
|---|---|
| 작업이 대부분 Databricks 안에 있음 | Lakeflow Jobs. 따로 운영할 서버가 없음 |
| 여러 시스템을 함께 묶어야 함 | Airflow |
| 이미 Airflow가 표준임 | Airflow에서 Databricks Job을 호출 |

# 7. 답변 예시

> Airflow는 순서와 재시도를 관리하고 무거운 처리는 Spark나 DB에 맡깁니다. 작업은 처리할 구간을 받아 그 구간만 교체하도록 만들어 재시도와 백필이 안전하게 합니다. 오래 기다리는 센서는 deferrable이나 reschedule로 바꿔 워커를 차지하지 않게 하고, 소스 DB에 붙는 작업은 pool로 수를 제한합니다. 버전마다 catchup 기본값과 구간의 의미가 달라 업그레이드할 때 그 부분을 먼저 확인합니다.

# 8. 꼬리 질문

**Q. DAG 하나가 늦으면 뒤의 DAG은?** 시간으로 맞추면(예: 1시간 뒤 시작) 늦을 때 빈 데이터를 읽습니다. 데이터가 준비됐다는 신호로 시작하게 합니다. 단, Airflow 3에서 asset으로 시작된 실행에는 logical date가 없어 `ds`를 쓸 수 없으므로 처리할 날짜를 매개변수나 이벤트 정보로 넘깁니다.

**Q. 작업을 얼마나 잘게 나누나?** 실패했을 때 다시 시작하고 싶은 지점에서 나눕니다. 너무 잘게 나누면 관리와 시작 비용이 커집니다.

# 9. 스스로 점검

- 지금 쓰는 버전의 `catchup` 기본값을 아나
- 내 작업의 처리 날짜가 어디에서 오는지 설명할 수 있나

{% endraw %}

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 공식 문서 (간접) | Airflow 문서는 원문을 직접 열지 못해 공식 사이트 검색 결과로 확인 |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q23. Parquet을 쓰는 이유와 파일 관리](/dataengineering/interview-file-format/)    
다음: [Q25. Kafka를 설명해 주세요](/dataengineering/interview-kafka/)
