---
title:  "[DE/면접] Q19. 데이터 모델링은 어떻게 합니까"
layout: single
permalink: /dataengineering/interview-data-modeling/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 19
excerpt_text: "grain, 스타 스키마, 더할 수 있는 숫자, SCD, 넓은 테이블"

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
[Data modeling](https://docs.databricks.com/aws/en/transform/data-modeling)
{: .notice--warning}

# 한 줄로

분석용 모델링은 **"한 행이 무엇을 뜻하는가(grain)"를 먼저 정하고**, 숫자(팩트)와 설명(디멘션)을 나누는 일입니다.

# 1. 운영 DB와 분석 모델의 차이

| | 운영 DB (OLTP) | 분석 (OLAP) |
|---|---|---|
| 목적 | 한 건을 빠르고 정확하게 변경 | 많은 행을 읽어 집계 |
| 구조 | 정규화(중복 제거) | 조인을 줄인 구조 |
| 예 | 주문 1건 저장 | 월별·지역별 매출 |

# 2. 스타 스키마

```
            dim_date
               │
dim_customer ─ fact_order_item ─ dim_product
               │
            dim_store
```

| 구분 | 내용 | 예 |
|---|---|---|
| 팩트 | 일어난 일과 숫자 | 수량, 금액 |
| 디멘션 | 누가, 무엇을, 어디서 | 고객, 상품, 매장 |

디멘션을 다시 나눠 정규화하면 **스노우플레이크 스키마**입니다. Databricks 문서는 3정규형처럼 많이 정규화한 모델을 권하지 않고, 스타나 스노우플레이크가 조인이 적어 잘 맞는다고 설명합니다.

# 3. 설계 순서

1. **업무 과정** 고르기: 주문, 결제, 배송 중 무엇인가
2. **grain** 정하기: "주문 한 건"인가 "주문 안의 상품 한 줄"인가
3. **디멘션** 정하기
4. **숫자** 정하기

grain이 섞이면 숫자가 틀립니다. 주문 단위의 배송비를 상품 줄마다 넣으면, 상품이 3개인 주문은 배송비가 3번 더해집니다.

# 4. 더할 수 있는 숫자인가

| 종류 | 예 | 주의 |
|---|---|---|
| 모두 더할 수 있음 | 판매 금액, 수량 | 없음 |
| 일부만 | 재고, 계좌 잔액 | 날짜로 더하면 안 됨 |
| 더할 수 없음 | 할인율, 평균 단가 | 분자와 분모를 저장하고 계산 |

# 5. 바뀌는 정보: SCD

고객이 서울에서 부산으로 이사했을 때 과거 매출은 어느 지역일까요?

| 방식 | 저장 | 과거 매출 |
|---|---|---|
| Type 1 | 덮어쓰기 | 부산으로 바뀜 |
| Type 2 | 새 행 추가, 유효 기간 기록 | 당시 지역(서울) 유지 |

```sql
SELECT f.order_id, c.region
FROM fact_order f
JOIN dim_customer c
  ON  f.customer_id = c.customer_id
  AND f.order_dt >= c.valid_from
  AND f.order_dt <  coalesce(c.valid_to, DATE'9999-12-31');
```

자세한 내용은 [SCD Type 1과 Type 2](/dataengineering/term-scd-type-1-2/)에 있습니다.

# 6. 넓은 테이블 하나로 만들면 안 되나

| | 스타 스키마 | 넓은 테이블 |
|---|---|---|
| 조회 | 조인 필요 | 간단함 |
| 디멘션 수정 | 한 곳만 수정 | 많은 행을 다시 써야 함 |
| 알맞은 곳 | 여러 분석이 함께 쓰는 기준 | 특정 대시보드 전용 |

둘 중 하나가 아니라, **기준은 스타 스키마로 두고 필요한 곳에 넓은 테이블을 만드는** 구성이 흔합니다. (일반적인 설명)

# 7. 답변 예시

> 먼저 분석하려는 업무와 grain을 정합니다. 매출 분석이라면 주문 상품 한 줄을 grain으로 잡고, 고객·상품·날짜 디멘션을 연결합니다. 과거 시점의 속성이 필요한 고객 지역은 Type 2로 이력을 남기고, 오타 수정처럼 과거가 필요 없는 값은 Type 1로 둡니다. 자주 쓰는 대시보드는 그 위에 집계 테이블을 따로 만듭니다.

# 8. 꼬리 질문

**Q. 대리 키(surrogate key)를 왜 쓰나?** Type 2에서는 같은 고객이 여러 행이라 원래 키만으로는 어느 시점인지 구분할 수 없습니다. 소스 시스템의 키가 바뀌거나 겹칠 때도 유용합니다.

**Q. 디멘션보다 팩트가 먼저 도착하면?** "알 수 없음" 행에 연결해 두고 나중에 고치거나, 임시 디멘션 행을 만든 뒤 채웁니다. 조인에서 조용히 빠지게 두지 않습니다.

**Q. 지표 정의가 팀마다 다르면?** 모델보다 합의가 먼저입니다. 정의를 문서로 남기고 한 곳에서 계산합니다.

# 9. 스스로 점검

- 내가 쓰는 테이블의 한 행이 무엇인지 한 문장으로 말할 수 있나
- 조인 뒤에 금액이 부풀어 오르는 이유를 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q18. 데이터 품질은 어떻게 관리합니까](/dataengineering/interview-data-quality/)    
다음: [Q20. Spark 작업이 느리거나 OOM이 나면](/dataengineering/interview-slow-job/)
