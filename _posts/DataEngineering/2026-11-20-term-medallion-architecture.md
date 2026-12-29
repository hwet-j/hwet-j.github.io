---
title:  "[DE/용어] 메달리온 아키텍처 (Bronze / Silver / Gold)"
excerpt: "데이터를 원본 → 정제 → 집계 순서로 단계별로 품질을 높여 가는 설계 패턴"

categories:
  - DataEngineering
tags:
  - [Glossary, Databricks, Medallion, Bronze, Silver, Gold]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-medallion-architecture/

date: 2026-11-20
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-20)    
[What is the medallion lakehouse architecture?](https://docs.databricks.com/aws/en/lakehouse/medallion)
{: .notice--warning}

# 0. 이 글을 읽기 전에

"원본 데이터를 어디에 두고, 어디서 정제하고, 누구에게 무엇을 보여줄까?"에 대한 **계층화 설계 패턴**입니다.

# 1. 한 줄 정의

**메달리온 아키텍처**는 데이터가 레이크하우스를 흐르면서 **품질이 점진적으로 개선되도록 계층으로 나누는 설계 패턴**입니다. 계층은 **Bronze(원본) → Silver(검증) → Gold(보강/집계)** 입니다. 다단계 변환(multi-hop) 아키텍처라고도 부릅니다. 문서는 이 패턴을 **권장 모범 사례이지만 필수는 아니라**고 합니다.

# 2. 계층별 역할 (공식 문서)

| | Bronze | Silver | Gold |
|---|---|---|---|
| 하는 일 | **원본 데이터 수집** | **정제와 검증** | **차원 모델링과 집계** |
| 사용자 | 데이터 엔지니어, 데이터 운영, 컴플라이언스·감사 | 데이터 엔지니어, 데이터 분석가, 데이터 과학자 | 비즈니스 분석가·BI 개발자, 데이터 과학자·ML 엔지니어, 경영진, 운영팀 |

```
클라우드 스토리지·Kafka·SaaS ─▶ [Bronze: 원본 그대로] ─▶ [Silver: 정제·검증·조인] ─▶ [Gold: 비즈니스용 집계]
```

# 3. Bronze에서 지켜야 할 것

- Bronze는 **검증되지 않은 원본 데이터**를 담습니다. 예시 아키텍처에서도 **bronze에서는 데이터 정리나 검증을 수행하지 않습니다.**
- 원본을 **그대로 보존**하면 문제가 생겼을 때 **다시 처리(reprocessing)** 하거나 **감사**할 수 있습니다.
- 그래서 `_rescued_data`처럼 **원본에 맞지 않은 데이터를 보존하는 컬럼**이 bronze에서 유용합니다. (→ _rescued_data 글)

# 4. Silver에서 하는 일

- 데이터 **정리와 검증**을 수행합니다. 문서 예시: **null을 제거하고 유효하지 않은 레코드를 격리(quarantine)** 하며, 정제한 데이터셋을 **조인**해 새 데이터셋을 만듭니다.
- Silver는 **상세 정보를 유지하면서 정제된** 데이터셋이라 분석가와 데이터 과학자도 사용합니다.
- 반복되는 이상 데이터의 처리 규칙을 **silver 단계의 공통 모듈**에 두면 **bronze를 건드리지 않고** 일관되게 관리할 수 있습니다.

# 5. Gold

- **비즈니스 사용자**를 위한 계층으로, silver·bronze보다 **데이터셋 수가 적고** **집계·모델링**된 결과를 담습니다. (예: 고객별 지출, 일별 성과, 경영진용 요약)

# 6. 어디에 쓰나

| 상황 | 설명 |
|---|---|
| 원본이 **자주 바뀌거나 깨지는** 로그 | Bronze에 원본 보존, Silver에서 규칙으로 정제 |
| 같은 원본을 **여러 용도**로 사용 | Silver를 공통 기반으로 여러 Gold 생성 |
| **감사·재처리**가 필요 | Bronze 원본이 근거 |

# 7. 자주 하는 오해

| 오해 | 실제 |
|---|---|
| "Bronze에서도 정제하는 게 효율적이다" | 문서의 예시는 **bronze에서 정리·검증을 하지 않음** (원본 보존) |
| "반드시 3계층이어야 한다" | **필수가 아님**(모범 사례) |
| "Gold가 항상 가장 중요하다" | 사용자에 따라 **Silver**가 분석의 중심일 수 있음 |

# 8. 한 줄 정리

- 메달리온 아키텍처 = **원본(Bronze) → 정제·검증(Silver) → 집계(Gold)** 로 품질을 단계적으로 높이는 패턴.
- **Bronze는 원본 보존**, **정제 규칙은 Silver**에 둔다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Bronze·Silver·Gold의 역할과 권장 사항 | 공식 문서 | What is the medallion lakehouse architecture? (직접 테스트 아님) |
| 어디에 쓰나 | 일반적인 설명 | 일반적인 활용 예 |

# 관련 용어
[_rescued_data](/dataengineering/term-rescued-data-column/), [Auto Loader](/dataengineering/term-auto-loader/)

## 🔗 참고
- [What is the medallion lakehouse architecture?](https://docs.databricks.com/aws/en/lakehouse/medallion)
