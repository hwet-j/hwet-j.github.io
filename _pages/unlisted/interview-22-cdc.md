---
title:  "[DE/면접] Q22. 운영 DB의 변경을 어떻게 가져옵니까 (CDC)"
layout: single
permalink: /dataengineering/interview-cdc/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 22
excerpt_text: "수집 방식 비교, 순서·중복·삭제 처리, MERGE와 AUTO CDC"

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
[AUTO CDC](https://docs.databricks.com/aws/en/ldp/cdc) · [MERGE](https://docs.databricks.com/aws/en/delta/merge)
{: .notice--warning}

# 한 줄로

CDC는 운영 DB의 **INSERT·UPDATE·DELETE를 변경분만** 가져오는 방법입니다. 어려운 것은 가져오기가 아니라 **순서, 중복, 삭제** 처리입니다.

# 1. 가져오는 방식 비교

| 방식 | 삭제 감지 | 중간 변경 | 소스 부담 |
|---|---|---|---|
| 전체 복사 | 비교하면 가능 | 놓침 | 큼 |
| `updated_at` 조건 조회 | **안 됨** | 놓침 | 중간(인덱스 필요) |
| 로그 기반(MySQL binlog 등) | 됨 | 모두 잡음 | 작음 |

`updated_at` 방식은 간단하지만, 삭제를 모르고 **그 컬럼을 갱신하지 않는 수정**을 놓칩니다. 소프트 삭제(`is_deleted`)를 쓰는 시스템이면 삭제도 처리할 수 있습니다.

# 2. 전체 흐름

```
운영 DB → 변경 로그 → (Kafka 또는 파일) → Bronze: 변경 기록 그대로
                                          → Silver: 키별 최신 상태로 반영
```

처음에는 **초기 적재(스냅샷)** 가 필요합니다. 스냅샷을 뜨는 동안에도 변경이 생기므로, 시작 전에 로그 위치를 기록하고 그 위치부터 변경분을 이어 붙입니다. 겹치는 구간은 멱등하게 반영합니다.

# 3. 반영하기

한 묶음 안에 같은 키의 변경이 여러 건이면 **마지막 것만** 남긴 뒤 합칩니다.

```sql
MERGE INTO SALES.ORDERS t
USING (
  SELECT * FROM BRONZE.ORDERS_CDC
  WHERE batch_id = :batch_id
  QUALIFY ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY log_seq DESC) = 1
) s
ON t.order_id = s.order_id
WHEN MATCHED AND s.op = 'D' AND s.log_seq > t.log_seq THEN DELETE
WHEN MATCHED AND s.log_seq > t.log_seq THEN
  UPDATE SET t.status = s.status, t.amount = s.amount, t.log_seq = s.log_seq
WHEN NOT MATCHED AND s.op <> 'D' THEN
  INSERT (order_id, status, amount, log_seq) VALUES (s.order_id, s.status, s.amount, s.log_seq);
```

| 문제 | 이 코드의 처리 |
|---|---|
| 같은 키가 여러 건 | `ROW_NUMBER`로 마지막 하나만 |
| 늦게 온 옛 변경 | `log_seq`가 더 클 때만 반영 |
| 같은 묶음을 다시 실행 | `log_seq`가 같으면 아무 일도 없음 |
| 삭제 | `op = 'D'` |

남는 구멍도 있습니다. 행을 완전히 지우면 `log_seq`도 사라져, **삭제 뒤에 늦게 온 옛 UPDATE가 행을 되살릴 수 있습니다.** 삭제 표시만 해 두고 일정 기간 뒤 지우는 방법으로 막습니다.

# 4. 직접 짜지 않는 방법

Databricks 파이프라인의 `AUTO CDC`는 키와 순서 컬럼을 지정하면 순서가 뒤바뀐 변경을 처리하고 SCD Type 1과 Type 2를 만들어 줍니다.

```sql
CREATE FLOW orders_flow AS AUTO CDC INTO orders_silver
FROM STREAM(orders_cdc)
KEYS (order_id)
APPLY AS DELETE WHEN op = 'D'
SEQUENCE BY log_seq
STORED AS SCD TYPE 1;
```

# 5. 답변 예시

> 삭제와 중간 변경이 필요하면 로그 기반 CDC를, 삭제가 없고 하루 한 번이면 수정 시각 기준 조회를 고르겠습니다. 받은 변경은 Bronze에 그대로 남기고, 키별 마지막 변경만 골라 MERGE합니다. 순서는 도착 시각이 아니라 소스 로그의 순번으로 판단해 늦게 온 변경이 최신 값을 덮지 않게 합니다. 주기적으로 소스와 건수·합계를 대조합니다.

# 6. 꼬리 질문

**Q. 수집이 며칠 멈추면?** 소스의 로그 보존 기간이 지났으면 이어 읽을 수 없어 다시 스냅샷이 필요합니다. 그래서 지연과 보존 기간을 함께 감시합니다.

**Q. 소스에 컬럼이 추가되면?** Bronze는 받아들이고, Silver는 확인 후 반영합니다. 타입 변경은 자동으로 넘기지 않습니다.

**Q. 왜 도착 시각으로 순서를 정하면 안 되나?** 네트워크나 재시도로 늦게 도착한 옛 변경이 더 최신으로 보입니다.

더 자세한 내용은 [CDC](/dataengineering/term-change-data-capture/)와 [MySQL binlog](/dataengineering/term-mysql-binlog/)에 있습니다.

# 7. 스스로 점검

- 수정 시각 방식이 놓치는 것을 두 가지 말할 수 있나
- 삭제된 행이 되살아나는 경우를 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q21. SQL 문제: 윈도우 함수](/dataengineering/interview-sql-window/)    
다음: [Q23. Parquet을 쓰는 이유와 파일 관리](/dataengineering/interview-file-format/)
