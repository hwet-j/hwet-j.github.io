---
title:  "[DE/면접] Q8. ACID를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-acid/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 8
excerpt_text: "네 가지 속성, 트랜잭션 로그, 동시성 제어, 격리 수준"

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
[ACID guarantees](https://docs.databricks.com/aws/en/lakehouse/acid) · [Delta Lake Concurrency Control](https://docs.delta.io/latest/concurrency-control.html)
{: .notice--warning}

# 한 줄로

ACID는 **데이터 변경이 안전하게 이뤄지도록 하는 네 가지 약속**이고, Delta Lake는 **트랜잭션 로그**로 지킵니다.

# 1. 네 가지 속성

은행 이체(A 계좌에서 빼고 B 계좌에 넣기)로 생각합니다.

| 속성 | 뜻 | 이체 예 |
|---|---|---|
| Atomicity 원자성 | 전부 되거나 전부 안 되거나 | 빼기만 되고 끝나지 않음 |
| Consistency 일관성 | 규칙에 맞는 상태만 유지 | 총액이 맞음, 제약 위반 없음 |
| Isolation 격리성 | 동시에 하는 작업이 서로를 망치지 않음 | 처리 중간 상태를 남이 보지 않음 |
| Durability 지속성 | 완료된 것은 사라지지 않음 | 정전 후에도 남음 |

# 2. 파일만 쌓으면 왜 문제인가

객체 스토리지에 Parquet 파일만 두면, 100개를 쓰다가 50개에서 실패했을 때 읽는 쪽은 **반쪽짜리 데이터**를 보게 됩니다. 덮어쓰기 중에는 빈 상태를 볼 수도 있습니다.

# 3. Delta의 해결: 트랜잭션 로그

```
table/
  part-0001.parquet
  part-0002.parquet
  _delta_log/
    00000000000000000000.json   버전 0: 추가한 파일 목록
    00000000000000000001.json   버전 1: 추가·삭제한 파일 목록
```

- 읽는 쪽은 폴더의 파일이 아니라 **로그가 "유효하다"고 한 파일만** 읽습니다.
- 쓰기는 파일을 먼저 만들고 **마지막에 로그를 커밋**합니다. 커밋 전에 실패하면 그 파일은 아무도 보지 않습니다.

# 4. 동시 쓰기: 낙관적 동시성 제어

잠금을 걸지 않고 다음 순서로 합니다.

```
1. 읽기: 현재 버전 확인
2. 쓰기: 새 파일 준비
3. 검증 후 커밋: 그 사이에 겹치는 변경이 있었으면 실패
```

| 조합 | 충돌 |
|---|---|
| INSERT + INSERT | 충돌하지 않음 |
| UPDATE·DELETE·MERGE 끼리 | 충돌할 수 있음 |
| OPTIMIZE(압축)와 UPDATE·DELETE·MERGE | 충돌할 수 있음 |

위 표는 오픈소스 Delta 기준입니다. Databricks에서 파티션이 없고 deletion vector가 켜진 테이블(DBR 14.3 LTS 이상)은 **행 단위로 충돌을 판단**합니다. 같은 행을 바꿀 때만 충돌하고, `OPTIMIZE`는 `ZORDER BY`를 쓸 때만 충돌할 수 있습니다.

충돌을 줄이려면 작업마다 **건드리는 행 범위를 나누고** 재시도를 둡니다. 행 단위 판단을 쓸 수 없는 테이블은 파티션 조건을 명시합니다.

# 5. 격리 수준

- 읽기는 **snapshot isolation**: 시작 시점의 버전을 봅니다.
- 쓰기는 기본 **WriteSerializable**입니다. 더 강한 격리가 필요하면 테이블 속성 `delta.isolationLevel`을 `Serializable`로 바꿉니다.

# 6. 트랜잭션 범위

- 기본은 **SQL 문 하나 = 테이블 하나**의 트랜잭션입니다.
- 여러 문, 여러 테이블은 `BEGIN ATOMIC ... END;`를 쓰며, 여러 테이블에는 catalog commits가 필요합니다.

# 7. 답변 예시

> ACID는 원자성, 일관성, 격리성, 지속성입니다. Delta Lake는 객체 스토리지 위에 트랜잭션 로그를 두어 구현합니다. 데이터 파일을 쓴 뒤 로그에 커밋해야 유효해지므로 실패한 쓰기가 보이지 않고, 읽기는 스냅샷을 봅니다. 동시 쓰기는 낙관적 동시성 제어라 겹치면 커밋 시점에 실패하므로, 작업 범위를 나누고 재시도를 둡니다.

# 8. 꼬리 질문

**Q. UPDATE하면 파일이 바뀌나?** Parquet 파일은 수정하지 않고 새로 쓰고 로그에서 옛 파일을 제외합니다. deletion vector가 켜져 있으면 삭제 행만 표시해 다시 쓰기를 줄입니다.

**Q. 옛 파일은 언제 지워지나?** `VACUUM`이 보존 기간(기본 7일)이 지난 파일을 삭제합니다.

# 9. 스스로 점검

- 커밋 전 실패가 왜 보이지 않는지 설명할 수 있나
- 충돌이 나는 조합을 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q7. Spark 4.0에서 바뀐 것](/dataengineering/interview-spark-4/)    
다음: [Q9. UDF가 느린 이유](/dataengineering/interview-udf/)
