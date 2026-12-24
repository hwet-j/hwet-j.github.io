---
title:  "[DE/면접] Q6. checkpoint를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-checkpoint/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 6
excerpt_text: "저장 내용, 재시작 동작, exactly-once, 변경 시 주의"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-24
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-24)    
[Structured Streaming checkpoints](https://docs.databricks.com/aws/en/structured-streaming/checkpoints)
{: .notice--warning}

# 한 줄로

checkpoint는 **스트리밍 쿼리의 저장된 진행 상황**입니다. 게임의 세이브 파일처럼, 다시 켜면 거기서 이어 갑니다.

# 1. 무엇이 들어 있나

```
checkpoint/
  metadata     쿼리 고유 ID
  offsets/     배치마다 "어디까지 읽을지"
  commits/     배치가 끝났다는 표시
  state/       집계·조인·중복 제거의 중간 상태 (있는 경우)
```

# 2. 동작 순서

```
1. 이번 배치에서 읽을 범위를 offsets에 기록
2. 처리
3. sink에 쓰기
4. commits에 완료 기록
```

3과 4 사이에 죽으면 재시작 시 **같은 배치를 같은 범위로 다시** 처리합니다. sink가 이미 쓴 배치를 알아보거나 멱등하면 중복이 생기지 않습니다. 그래서 checkpoint만으로 exactly-once가 되는 것이 아니라 **sink의 성질이 함께 필요**합니다.

```python
query = (df.writeStream
  .option("checkpointLocation", "/Volumes/main/etl/ckpt/orders")
  .toTable("main.sales.orders_bronze"))
```

# 3. 규칙

| 규칙 | 이유 |
|---|---|
| 쿼리마다 위치를 따로 | 공유하면 진행 상황이 섞임 |
| 임의로 지우지 않기 | 처음부터 다시 처리, 중복·누락 위험 |
| 내구성 있는 스토리지(Volume, S3) | 클러스터가 사라져도 남아야 함 |
| 테이블 디렉터리 안에 두면 `_checkpoints`처럼 `_`로 시작 | VACUUM이 `_`로 시작하는 디렉터리를 건너뜀 |

`display()` 같은 일부 sink는 임시 checkpoint를 만들지만, **장애 복구를 보장하지 않습니다.**

# 4. 코드를 바꾼 뒤 재시작

| 변경 | 같은 checkpoint 사용 |
|---|---|
| 필터 추가·삭제, rate limit, trigger 간격 | 대체로 가능 |
| 소스 종류·개수, 구독 토픽, Auto Loader 경로 | 대체로 새 checkpoint 필요 |
| 상태 연산 종류, 상태 스키마(groupBy 키 등) | 대체로 새 checkpoint 필요 |
| sink 종류 | 대체로 새 checkpoint 필요 |

"대체로"라고 한 이유는 조합에 따라 다르기 때문입니다. 바꾸기 전에 문서의 표를 확인합니다.

## 새 checkpoint로 다시 시작해야 할 때

1. 어디부터 읽을지 정합니다(`startingOffsets`, `startingVersion` 등).
2. sink의 중복을 어떻게 처리할지 정합니다(`MERGE`, 대상 비우기).
3. 옛 checkpoint는 확인 전까지 지우지 않습니다.

# 5. 다른 "checkpoint"와 구분

| 이름 | 용도 |
|---|---|
| 스트리밍 `checkpointLocation` | 진행 상황과 상태 저장 (이 글) |
| `DataFrame.checkpoint()` | 긴 실행 계획(lineage)을 끊고 중간 결과 저장 |
| Delta 로그의 checkpoint 파일 | 트랜잭션 로그를 빨리 읽기 위한 요약 |

# 6. 답변 예시

> checkpoint는 Structured Streaming이 처리한 offset과 커밋 기록, 상태를 저장하는 위치입니다. 장애 후 같은 checkpoint로 재시작하면 중단 지점부터 이어 처리합니다. exactly-once를 위해서는 다시 읽을 수 있는 소스와 멱등하거나 트랜잭션을 지원하는 sink가 함께 필요합니다. 쿼리마다 분리해 두고, 소스나 상태 구조를 바꿀 때는 새 checkpoint가 필요한지 확인합니다.

# 7. 꼬리 질문

**Q. checkpoint를 지우면?** 처음 상태로 시작합니다. 소스 설정에 따라 전체를 다시 읽거나 최신부터 읽어 누락이 생길 수 있습니다.

**Q. 상태가 너무 커지면?** watermark로 오래된 상태를 버리고, 키 수를 줄이고, 상태 저장소 설정(RocksDB)을 검토합니다.

# 8. 스스로 점검

- offsets와 commits의 차이를 설명할 수 있나
- checkpoint만으로 중복이 안 생긴다고 말하면 왜 부족한지 아나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q5. 실시간 데이터 처리는 어떻게 하겠습니까](/dataengineering/interview-realtime-processing/)    
다음: [Q7. Spark 4.0에서 바뀐 것](/dataengineering/interview-spark-4/)
