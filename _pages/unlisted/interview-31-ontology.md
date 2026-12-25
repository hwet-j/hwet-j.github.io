---
title:  "[DE/면접] Q31. 온톨로지를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-ontology/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 31
excerpt_text: "개념과 관계 정의, 지식 그래프·시맨틱 레이어와 구분, Unity Ontology, GraphRAG"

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
[Unity Ontology](https://docs.databricks.com/aws/en/unity-ontology/) · [Metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views) · [OWL 2 Primer](https://www.w3.org/TR/owl2-primer/)
{: .notice--warning}

# 한 줄로

온톨로지는 **우리 업무에 무엇이 있고 서로 어떤 관계인지**를 사람과 기계가 함께 쓸 수 있게 정의한 것입니다. AI가 "매출"이나 "활성 고객"을 **회사와 같은 뜻으로** 이해하게 하려고 다시 주목받습니다.

# 1. 왜 지금 필요한가

AI에게 "지난달 활성 고객 수"를 물으면 SQL은 그럴듯하게 만들어 줍니다. 문제는 뜻입니다.

| AI가 모르는 것 | 예 |
|---|---|
| 정의 | 활성은 로그인인가, 구매인가 |
| 기준 자료 | `customers`, `customers_v2`, `cust_final` 중 무엇이 맞나 |
| 규칙 | 환불은 매출에서 빼나, 테스트 계정은 제외하나 |
| 관계 | 고객과 계약은 1:1인가 1:N인가 |

사람은 옆자리에 물어보지만 AI는 **조용히 추측**합니다.

# 2. 구성

| 요소 | 뜻 | 예 |
|---|---|---|
| 클래스 | 종류 | 고객, 주문, 상품 |
| 개체 | 실제 하나 | 고객 1001 |
| 속성 | 개체의 값 | 가입일, 등급 |
| 관계 | 개체 사이의 연결 | 고객이 주문을 **한다** |
| 규칙 | 지켜야 할 것 | 주문에는 고객이 반드시 한 명 |

```
(고객 1001) ─주문한다→ (주문 501) ─포함한다→ (상품 A) ─속한다→ (분류: 가전)
```

W3C 표준인 OWL도 클래스, 속성, 개체로 온톨로지를 표현하고, 주로 RDF 문서로 주고받습니다. RDF는 `주어 - 관계 - 대상` 세 개를 한 묶음으로 적는 방식입니다.

# 3. 헷갈리는 말 구분

| 말 | 핵심 | 비유 |
|---|---|---|
| 용어집 | 말의 뜻 | 사전 |
| 분류 체계(taxonomy) | 상하 관계 | 도서관 분류표 |
| **온톨로지** | 종류, 관계, 규칙 | 설계도 |
| 지식 그래프 | 온톨로지에 맞춰 채운 **실제 데이터** | 설계도로 지은 건물 |
| 시맨틱 레이어 | 지표와 차원의 공통 정의 | 공식 계산식 |
| ERD | 테이블이 **저장되는** 구조 | 창고 배치도 |

요즘은 제품마다 "온톨로지"를 넓게 씁니다. 면접에서는 **"어떤 의미로 말씀하시는지"** 확인하고 답하는 편이 안전합니다.

# 4. Databricks의 Unity Ontology

2026년 12월 17일 릴리스 노트에서 Genie Ontology가 **Unity Ontology**로 이름이 바뀌었습니다. OWL 같은 표준 언어로 직접 설계하는 도구라기보다, **AI 에이전트가 함께 쓰는 업무 맥락**입니다.

| 구분 | 내용 | 우선순위 |
|---|---|---|
| Modeled knowledge | 사람이 정의하고 인증한 것. metric view, 도메인 등 | **높음** |
| Learned knowledge | 대시보드, 쿼리 등에서 자동으로 배운 것 | 낮음 |

- 사용자가 권한을 가진 자산에서 나온 내용만 보입니다.
- 문서는 **꼭 맞아야 하는 핵심 개념은 직접 정의하고, 나머지는 배우게 두라**고 권합니다.
- 다른 플랫폼의 에이전트도 MCP 도구로 쓸 수 있습니다.

지표를 직접 정의하는 예입니다.

```sql
CREATE OR REPLACE VIEW main.sales.orders_metrics
WITH METRICS LANGUAGE YAML AS $$
version: 1.1
comment: "주문 지표"
source: main.sales.orders
filter: is_test = false
fields:
  - name: Order Month
    expr: DATE_TRUNC('MONTH', order_dt)
measures:
  - name: Net Revenue
    expr: SUM(amount) - SUM(refund_amount)
    comment: "환불을 뺀 매출"
$$;

SELECT `Order Month`, MEASURE(`Net Revenue`)
FROM main.sales.orders_metrics
GROUP BY ALL;
```

누가 묻든, 사람이든 AI든 같은 계산식을 씁니다.

# 5. 만드는 순서

1. **답하고 싶은 질문**부터 모읍니다. 예: "이탈 위험이 큰 고객이 산 상품은?"
2. 질문에 나오는 개념과 관계를 뽑습니다.
3. 부서마다 다른 정의를 **합의**하고 책임자를 정합니다.
4. 실제 테이블과 연결합니다.
5. 처음 질문에 답할 수 있는지 확인하고 넓혀 갑니다.

처음부터 회사 전체를 그리면 끝나지 않습니다. 기술보다 3번이 가장 어렵습니다.

# 6. RAG와 함께 쓰기

| 방식 | 잘하는 질문 |
|---|---|
| 문서 검색(RAG) | "환불 규정이 뭐야" |
| 관계 따라가기(지식 그래프) | "A 부품이 들어간 제품을 산 고객은" |
| 지표 조회(시맨틱 레이어) | "지난달 순매출은" |

여러 단계를 거쳐야 하는 질문은 비슷한 문서를 찾는 것만으로 답하기 어렵습니다. 그래프와 검색을 합친 방식을 **GraphRAG**라고 부릅니다. 그래프를 만들고 유지하는 비용이 있어, 관계 질문이 실제로 많은지 먼저 봅니다. (일반적인 설명)

# 7. 답변 예시

> 온톨로지는 업무의 개념과 관계, 규칙을 정의한 것입니다. ERD가 데이터를 어떻게 저장하는지라면 온톨로지는 그것이 무엇을 뜻하는지입니다. AI가 데이터에 직접 질문하게 되면서, 지표 정의가 사람 머릿속에만 있으면 그럴듯하지만 틀린 답이 나옵니다. 저라면 가장 많이 묻는 질문 열 개에서 시작해 핵심 지표를 시맨틱 레이어에 정의하고 책임자를 정하겠습니다. 관계를 여러 번 따라가야 하는 질문이 많을 때 지식 그래프를 검토하겠습니다.

# 8. 꼬리 질문

**Q. 스타 스키마가 있으면 온톨로지가 필요 없나?** 겹치는 부분이 있습니다. 잘 설계한 디멘션과 지표 정의는 좋은 출발점입니다. 다만 규칙, 동의어, 여러 업무에 걸친 관계는 스키마에 드러나지 않습니다.

**Q. 정의가 바뀌면?** 코드처럼 버전을 관리하고 언제부터 바뀌었는지 남깁니다. 과거 보고서와 숫자가 달라지는 것도 알립니다.

**Q. 자동으로 만들 수 없나?** 초안은 가능합니다. 하지만 잘못된 쿼리에서 배운 정의도 섞이므로 핵심 지표는 사람이 확인합니다.

# 9. 스스로 점검

- 온톨로지, 지식 그래프, 시맨틱 레이어를 한 문장씩 구분할 수 있나
- 우리 회사에서 뜻이 갈리는 단어를 세 개 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 공식 문서 (간접) | W3C 문서는 원문을 직접 열지 못해 공식 사이트 검색 결과로 확인 |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q30. 임베딩과 벡터 검색](/dataengineering/interview-embedding-vector-search/)    
다음: [Q32. AI 에이전트와 MCP](/dataengineering/interview-ai-agent-mcp/)
