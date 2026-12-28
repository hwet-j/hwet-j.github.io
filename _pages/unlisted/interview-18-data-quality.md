---
title:  "[DE/면접] Q18. 데이터 품질은 어떻게 관리합니까"
layout: single
permalink: /dataengineering/interview-data-quality/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 18
excerpt_text: "검사 항목과 위치, 중단과 격리, 제약 조건의 함정, 소스 대조"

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
[Expectations](https://docs.databricks.com/aws/en/ldp/expectations) · [Constraints](https://docs.databricks.com/aws/en/tables/constraints) · [Data quality monitoring](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-quality-monitoring)
{: .notice--warning}

# 한 줄로

**작업이 성공한 것과 데이터가 맞는 것은 다릅니다.** 무엇을 검사할지, 틀렸을 때 멈출지 넘길지를 정하는 것이 핵심입니다.

# 1. 무엇을 검사하나

| 항목 | 질문 | 예 |
|---|---|---|
| 최신성 | 제때 들어왔나 | 마지막 `order_dt`가 어제인가 |
| 완전성 | 빠진 것이 없나 | 소스와 건수가 같은가 |
| 유일성 | 중복이 없나 | `order_id`가 한 번씩만 있나 |
| 유효성 | 값이 규칙에 맞나 | `amount >= 0`, 상태값이 정해진 목록 안 |
| 참조 일관성 | 연결이 맞나 | 주문의 고객이 고객 테이블에 있나 |
| 정합성 | 다른 시스템과 맞나 | 매출 합계가 정산 시스템과 같은가 |

# 2. 어디에서 검사하나

| 위치 | 검사 | 실패하면 |
|---|---|---|
| 수집 직후 | 스키마, 건수, 최신성 | 알림, 맞지 않는 행 격리 |
| 정제 | 중복, 필수값, 형식 | 격리하거나 제외 |
| 제공 직전 | 합계 대조, 전일 대비 급변 | **공개하지 않고 멈춤** |

# 3. 틀렸을 때 선택

| 방식 | Databricks 파이프라인 expectation | 언제 |
|---|---|---|
| 기록만 | 기본값(warn) | 영향이 작고 추이를 보고 싶을 때 |
| 제외 | `ON VIOLATION DROP ROW` | 틀린 행이 일부이고 없어도 될 때 |
| 중단 | `ON VIOLATION FAIL UPDATE` | 틀린 숫자가 나가면 안 될 때 |
| 격리 | 별도 테이블로 분리 | 나중에 고쳐서 다시 넣어야 할 때 |

```sql
CREATE OR REFRESH STREAMING TABLE orders_silver (
  CONSTRAINT valid_id     EXPECT (order_id IS NOT NULL) ON VIOLATION DROP ROW,
  CONSTRAINT valid_amount EXPECT (amount >= 0)
) AS SELECT * FROM STREAM(orders_bronze);
```

조용히 버리면 **누락을 아무도 모릅니다.** 제외한 건수를 꼭 남깁니다.

# 4. 제약 조건의 함정

Databricks에서 `NOT NULL`과 `CHECK`는 강제되지만, **기본 키·외래 키·고유 제약은 정보용이라 강제되지 않습니다.** 기본 키를 선언해도 중복이 들어갑니다. 직접 확인해야 합니다.

```sql
SELECT order_id, count(*) AS cnt
FROM SALES.ORDERS
GROUP BY order_id
HAVING count(*) > 1;
```

# 5. 소스와 대조하기

```sql
SELECT coalesce(s.order_dt, t.order_dt) AS order_dt, s.cnt AS src_cnt, t.cnt AS tgt_cnt
FROM (SELECT order_dt, count(*) AS cnt FROM SRC.ORDERS   GROUP BY order_dt) s
FULL OUTER JOIN
     (SELECT order_dt, count(*) AS cnt FROM SALES.ORDERS GROUP BY order_dt) t
  ON s.order_dt <=> t.order_dt
WHERE coalesce(s.cnt, 0) <> coalesce(t.cnt, 0);
```

건수가 같아도 값이 다를 수 있으므로 금액 합계처럼 중요한 컬럼도 함께 비교합니다. `<=>`는 NULL끼리도 같다고 보는 비교입니다. 비교하는 동안 소스가 바뀌면 차이가 나므로 **기준 시각을 맞춥니다.**

# 6. 답변 예시

> 품질은 최신성, 완전성, 유일성, 유효성으로 나눠 봅니다. 수집 직후에는 건수와 스키마를, 정제 단계에서는 키 중복과 필수값을, 제공 직전에는 소스 합계와의 차이를 확인합니다. 모든 검사로 멈추면 운영이 안 되므로, 틀린 숫자가 나가면 안 되는 검사만 중단하고 나머지는 격리하고 알립니다. 격리한 건수도 지표로 봅니다.

# 7. 꼬리 질문

**Q. 검사 기준값은 어떻게 정하나?** 처음에는 막지 않고 기록만 하며 정상 범위를 본 뒤 기준을 정합니다. Databricks의 이상 탐지는 과거 커밋 간격과 행 수로 최신성과 완전성의 정상 범위를 예측합니다.

**Q. 알림이 너무 많으면?** 받는 사람이 할 일이 없는 알림은 없애거나 보고서로 돌립니다. 무시되는 알림은 없는 것과 같습니다.

**Q. 현업이 먼저 틀린 숫자를 발견했다면?** 고친 뒤 **같은 오류를 잡는 검사를 추가**하는 데까지가 대응입니다.

# 8. 스스로 점검

- 기본 키를 선언했는데 왜 중복이 생기는지 설명할 수 있나
- 멈출 검사와 넘길 검사를 구분한 기준이 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q17. 멱등성과 백필을 설명해 주세요](/dataengineering/interview-idempotency-backfill/)    
다음: [Q19. 데이터 모델링은 어떻게 합니까](/dataengineering/interview-data-modeling/)
