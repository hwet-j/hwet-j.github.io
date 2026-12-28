---
title:  "[DE/면접] Q25. Kafka를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-kafka/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 25
excerpt_text: "파티션과 순서, 전달 보장, 유실 방지, lag 대응"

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
[Kafka Design](https://kafka.apache.org/43/design/design/) · [KafkaProducer](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html) · [Databricks Kafka](https://docs.databricks.com/aws/en/connect/streaming/kafka)
{: .notice--warning}

# 한 줄로

Kafka는 메시지를 **순서대로 쌓아 두는 분산 로그**입니다. 읽어도 지워지지 않고, 읽는 쪽이 **어디까지 읽었는지(offset)** 를 기억합니다.

# 1. 구조

```
topic: orders
  partition 0: [0][1][2][3] ...
  partition 1: [0][1][2] ...
  partition 2: [0][1][2][3][4] ...
```

| 용어 | 뜻 |
|---|---|
| Topic | 메시지 종류 |
| Partition | 토픽을 나눈 조각. **병렬 처리와 순서의 단위** |
| Offset | 파티션 안의 순번 |
| Consumer group | 함께 나눠 읽는 묶음 |
| Broker | 데이터를 저장하는 서버 |

# 2. 순서와 병렬 처리

- 순서는 **한 파티션 안에서만** 보장됩니다.
- 같은 키는 같은 파티션으로 갑니다. 주문의 상태 변경 순서가 중요하면 `order_id`를 키로 씁니다.
- 한 consumer group 안에서 파티션 하나는 **한 consumer만** 읽습니다. 파티션이 6개면 consumer를 10개로 늘려도 4개는 놉니다.
- 파티션 수를 늘리면 키가 가는 파티션이 바뀌어, 늘리기 전과 후의 순서가 섞일 수 있습니다.

최근 버전의 share group은 파티션 하나를 여러 consumer가 나눠 읽게 하는 별도 방식입니다. 위 설명은 일반 consumer group 기준입니다.

# 3. 전달 보장

읽은 위치를 **언제 저장하느냐**가 결정합니다.

| 보장 | 순서 | 장애 시 |
|---|---|---|
| at-most-once | 위치 저장 → 처리 | 유실될 수 있음 |
| at-least-once | 처리 → 위치 저장 | 중복될 수 있음 |
| exactly-once | 처리 결과와 위치를 **함께** 저장 | 둘 다 없음 |

Kafka 안에서 읽고 쓰는 것은 트랜잭션으로 exactly-once가 가능합니다. **외부 DB에 쓸 때는** 결과와 위치를 같은 트랜잭션에 저장하거나, 중복이 와도 괜찮게 [멱등하게 쓰는](/dataengineering/interview-idempotency-backfill/) 방법을 씁니다.

# 4. 보내는 쪽의 유실 방지

| 설정 | 내용 |
|---|---|
| `acks=all` | 복제본까지 저장된 뒤 성공으로 봄 |
| `enable.idempotence=true` | 재시도로 생기는 중복을 막음. Kafka 3.0부터 기본값 |
| `min.insync.replicas` | `acks=all`일 때 쓰기가 성공하는 데 필요한, 리더를 포함한 동기화 복제본의 최소 수 |

이 멱등성은 **전송 재시도**의 중복만 막습니다. 애플리케이션이 같은 주문을 두 번 보내면 두 건입니다.

# 5. 밀림(lag) 대응

lag은 가장 최근 offset과 읽은 offset의 차이입니다.

| 상황 | 대응 |
|---|---|
| 잠깐 몰렸다가 줄어듦 | 지켜봄 |
| 계속 늘어남 | 처리 속도 < 들어오는 속도. consumer를 파티션 수까지 늘리고 처리 로직 점검 |
| 한 파티션만 밀림 | 키 쏠림 또는 처리할 수 없는 메시지 |
| 보존 기간에 가까워짐 | **유실 직전.** 보존 기간을 먼저 늘림 |

처리할 수 없는 메시지 하나가 파티션 전체를 막을 수 있습니다. 몇 번 시도한 뒤 별도 토픽(dead letter queue)으로 빼고 계속 진행합니다.

# 6. Spark로 읽기

```python
df = (spark.readStream.format("kafka")
      .option("kafka.bootstrap.servers", "<host:port>")
      .option("subscribe", "orders")
      .option("startingOffsets", "earliest")
      .load())
```

Spark Structured Streaming은 읽은 위치를 Kafka가 아니라 [checkpoint](/dataengineering/interview-checkpoint/)에 저장합니다. 그래서 `startingOffsets`는 **처음 시작할 때만** 쓰이고, 재시작하면 checkpoint를 따릅니다.

# 7. 답변 예시

> 순서가 필요한 단위를 키로 정하고, 필요한 처리량으로 파티션 수를 정합니다. 보내는 쪽은 acks=all과 멱등 전송으로 유실과 재전송 중복을 막습니다. 읽는 쪽은 처리한 뒤 위치를 저장하는 at-least-once로 두고, 저장할 때 이벤트 ID로 중복을 제거해 결과를 한 번 처리한 것과 같게 만듭니다. 운영에서는 lag과 보존 기간을 함께 봅니다.

# 8. 꼬리 질문

**Q. 파티션은 많을수록 좋은가?** 병렬성은 늘지만 관리할 파일과 연결이 늘고 장애 복구가 길어질 수 있습니다. 줄이기도 어려워 필요한 만큼에 여유를 더합니다. (일반적인 설명)

**Q. 메시지 큐와 다른 점은?** 일반 큐는 처리하면 사라지지만, Kafka는 보존 기간 동안 남아 여러 시스템이 각자 읽고 다시 읽을 수 있습니다.

**Q. log compaction은?** 키마다 최소한 마지막 값은 남기고 옛 값을 정리하는 방식입니다. 현재 상태를 다시 만들 때 씁니다.

# 9. 스스로 점검

- consumer를 늘려도 빨라지지 않는 이유를 말할 수 있나
- "exactly-once입니다"라고 할 때 어디까지인지 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 공식 문서 (간접) | Kafka 문서는 원문을 직접 열지 못해 공식 사이트 검색 결과로 확인 |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q24. Airflow를 설명해 주세요](/dataengineering/interview-airflow/)    
다음: [Q26. 장애가 나면 어떻게 대응합니까](/dataengineering/interview-incident/)
