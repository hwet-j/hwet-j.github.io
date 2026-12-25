---
title:  "[DE/면접] Q17. 멱등성과 백필을 설명해 주세요"
layout: single
permalink: /dataengineering/interview-idempotency-backfill/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 17
excerpt_text: "재실행해도 같은 결과, 기간 교체와 MERGE, 백필 절차"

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
[Selective overwrite](https://docs.databricks.com/aws/en/delta/selective-overwrite) · [MERGE](https://docs.databricks.com/aws/en/delta/merge) · [Backfill jobs](https://docs.databricks.com/aws/en/jobs/backfill-jobs)
{: .notice--warning}

# 한 줄로

**멱등성**은 같은 작업을 몇 번 실행해도 결과가 같은 성질이고, **백필**은 과거 기간을 다시 채우는 일입니다. 멱등하지 않으면 백필은 데이터를 망가뜨립니다.

# 1. 왜 묻나

작업은 반드시 두 번 실행됩니다. 자동 재시도, 사람이 누른 재실행, 과거 재처리 때문입니다.

```
1차 실행: 100건 INSERT → 완료 직전에 연결 끊김 → "실패"로 표시
재시도  : 100건 INSERT → 테이블에는 200건
```

# 2. 쓰기 방식별 비교

| 방식 | 다시 실행하면 | 쓰는 곳 |
|---|---|---|
| `INSERT` (append) | **중복** | 그대로는 위험. 뒤에서 중복 제거 필요 |
| 전체 덮어쓰기 | 같음 | 작은 테이블 |
| 기간 덮어쓰기 (`REPLACE WHERE`) | 같음 | 날짜별 배치 |
| `MERGE` (키 기준) | 같음 (소스에 키 중복이 없을 때) | 수정이 있는 데이터 |

# 3. 바꾸는 방법

변경 전: 재실행하면 중복되고, 실행한 날에 따라 결과가 달라집니다.

```sql
INSERT INTO SALES.ORDERS_DAILY
SELECT order_dt, count(*) AS cnt, sum(amount) AS amount
FROM SALES.ORDERS
WHERE order_dt = current_date() - 1
GROUP BY order_dt;
```

변경 후: 처리할 날짜를 **밖에서 받고**, 그 날짜만 교체합니다.

```sql
INSERT INTO SALES.ORDERS_DAILY
REPLACE WHERE order_dt = :run_date
SELECT order_dt, count(*) AS cnt, sum(amount) AS amount
FROM SALES.ORDERS
WHERE order_dt = :run_date
GROUP BY order_dt;
```

핵심은 두 가지입니다.

1. **날짜를 매개변수로**: `current_date()`를 코드에 넣으면 지난 날짜를 다시 돌릴 수 없습니다.
2. **읽는 범위와 쓰는 범위를 같게**: 읽은 만큼만 정확히 교체합니다.

`REPLACE WHERE`는 조건에 맞는 행을 원자적으로 교체합니다. 값 기준으로 바꿀 때는 `REPLACE USING`도 있습니다. 기존의 동적 파티션 덮어쓰기(`partitionOverwriteMode`)는 문서에서 레거시로 안내합니다.

# 4. 백필 절차

| 순서 | 할 일 |
|---|---|
| 1 | 범위 확정: 어느 기간, 어느 테이블, 아래로 이어지는 테이블은 무엇인지 |
| 2 | 하루치만 먼저 실행하고 기존 값과 비교 |
| 3 | 기간을 나눠 실행. 소스와 클러스터 부하를 보며 동시 실행 수 제한 |
| 4 | 건수·합계를 소스와 대조 |
| 5 | 하위 테이블 재처리, 사용자에게 변경 사실 공유 |

- Databricks Jobs의 백필은 기간을 간격으로 나눠 **매개변수만 바꾼 실행을 여러 개** 만듭니다. 문서는 작업이 그 매개변수를 처리할 수 있어야 한다고 설명합니다.
- 정기 실행과 백필이 **같은 날짜를 동시에** 쓰지 않게 합니다.

# 5. 답변 예시

> 모든 배치는 처리 기간을 매개변수로 받고, 그 기간만 교체하도록 만듭니다. 수정이 들어오는 데이터는 키 기준 MERGE를 쓰되 소스를 먼저 중복 제거합니다. 이렇게 해 두면 백필은 새 코드가 아니라 같은 작업을 날짜만 바꿔 여러 번 실행하는 일이 됩니다. 하루치로 먼저 검증하고, 동시 실행 수를 제한해 나눠 돌린 뒤 건수와 합계를 대조합니다.

# 6. 꼬리 질문

**Q. MERGE면 항상 멱등인가?** 아닙니다. `amount = t.amount + s.amount`처럼 더하는 갱신은 다시 실행하면 또 더해집니다. 소스에 같은 키가 여러 건이면 어느 행을 쓸지 모호해 오류가 날 수 있습니다.

**Q. 외부 API로 보내는 작업은?** 되돌릴 수 없으므로 요청마다 고유 키를 보내 상대가 중복을 거르게 하거나, 보낸 기록을 남기고 확인 후 보냅니다. (일반적인 방법)

**Q. 과거 기준 정보로 다시 계산해야 하면?** 당시 값이 필요하므로 [SCD Type 2](/dataengineering/term-scd-type-1-2/) 이력이 있어야 합니다. 현재 값으로 다시 계산하면 과거 보고서와 숫자가 달라집니다.

# 7. 스스로 점검

- 내가 만든 작업을 지금 두 번 실행하면 어떻게 되는지 말할 수 있나
- 코드에 `current_date()`가 들어 있는 곳이 어디인지 아나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q16. 데이터 파이프라인을 설계해 보세요](/dataengineering/interview-pipeline-design/)    
다음: [Q18. 데이터 품질은 어떻게 관리합니까](/dataengineering/interview-data-quality/)
