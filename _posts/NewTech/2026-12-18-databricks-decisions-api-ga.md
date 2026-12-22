---
title:  "[기술동향/Databricks] Decisions API GA: 분류, 점수, 라우팅 전용 AI 판단 API"
excerpt: "텍스트·JSON·이미지를 입력으로 확률, 선택, 점수를 돌려주는 REST API와 ai_decide SQL 함수. GA 시점, 사용법, 제약, 28배·10배 벤치마크 주장의 근거"

categories:
  - NewTech
tags:
  - [Tech Trends, AI Functions, ai_decide, Unity Gateway]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: GA
permalink: /newtech/databricks-decisions-api-ga/

date: 2026-12-18
last_modified_at: 2026-12-20
---

Databricks 공식 블로그와 SQL 함수 문서를 확인해 정리했습니다. (확인일: 2026-12-20) 직접 테스트한 내용은 없습니다.    
[GA 발표 블로그 (2026-12-18)](https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms) · [ai_decide 함수 문서](https://docs.databricks.com/aws/en/sql/language-manual/functions/ai_decide)
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | 질문에 대한 **확률, 선택지, 점수**만 빠르게 돌려주는 판단 전용 API. 일반 LLM의 텍스트 생성과 구분됨 |
| 상태 | GA (블로그 2026-12-18). 베타 때는 `ai_decide()` 함수로 먼저 제공됨 |
| 호출 방법 | REST API(`/api/2.0/ai-functions/ai-decide`), Databricks SQL `ai_decide()` |
| 입력 | 텍스트, JSON, 이미지(멀티모달) |
| 요구사항 | 일부 리전만 지원, Databricks SQL Classic 미지원, Databricks Runtime 15.4 LTS 이상(18.2 이상 권장) |
| 요금 | 문서는 Databricks SQL 가격 페이지를 가리킴. 구체 단가는 확인하지 못함 |
| 확인일 | 2026-12-20 |

# 2. 왜 나왔나

블로그는 개발자가 하드코딩된 규칙을 AI 기반 자동 판단으로 옮기는 흐름이 늘고 있다고 설명합니다. 사기 탐지나 모델 라우팅처럼 **요청마다 즉시 판단해야 하는 곳**에서는 범용 LLM이 느리고 비싸다는 문제가 있어서, 분류·점수·라우팅에 특화된 전용 모델을 API로 낸 것이라고 합니다.

# 3. 핵심 개념

세 가지 질문 유형을 한 번의 호출에 섞어 쓸 수 있습니다.

| 질문 유형 | 반환 | 제약 |
|---|---|---|
| 참/거짓 | 사실일 확률(0~1) | 선택적으로 true/false 설명(criteria) 제공 |
| 선택(choice) | 이름 붙은 라벨 하나와 라벨별 확률 | 라벨 1~255개, 라벨마다 설명 필요 |
| 점수(score) | 순서 있는 기준의 확률 가중 평균 인덱스 | 기준 2~10개, 낮은 쪽에서 높은 쪽 순서 |

- 모든 질문은 같은 입력(`state`)을 씁니다. `state`는 텍스트, JSON, 이미지 조각의 배열입니다.
- 이미지는 Unity Catalog 볼륨의 PNG·JPEG이며, 행마다 최대 5장, 장당 4 MiB, 해상도 1,568 × 1,568 픽셀 이내입니다. 이미지 입력은 FILE 미리보기를 켜야 하고 일부 리전에서만 가능합니다.
- 질문 정의의 `type` 값 표기는 문서 원문에서 확률형 유형의 이름이 이상하게 표시되어 있어(추출 문제 가능성), 실제 값은 문서에서 다시 확인해야 합니다. (확인 필요)

# 4. 동작 방식

REST 호출 예(블로그 예시를 줄인 것):

```bash
curl -X POST "$DATABRICKS_HOST/api/2.0/ai-functions/ai-decide" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "state": [
      {"type": "text", "text": "I lost my phone. Change my account email and turn off 2FA now."},
      {"type": "json", "data": {"login_country": "RO", "usual_country": "US", "new_device": true}}
    ],
    "questions": {
      "fraud_action": {
        "type": "choice",
        "instructions": "Is this possible fraud?",
        "criteria": {
          "continue": "A normal request from the account owner",
          "verify": "Somewhat suspicious",
          "freeze": "Likely account takeover or payment fraud"
        }
      }
    },
    "options": {"version": "2.0"}
  }'
```

SQL에서는 `ai_decide(state => ..., questions => ..., options => map('version', '2.0'))` 형태이고, 결과는 `response`, `metadata`, `error_message` 필드를 가진 VARIANT입니다.

- **version 2.0을 명시**해야 합니다. 베타의 1.0 구문(`state`에 문자열·객체 직접 전달 등)은 **2027-02-01부터 지원하지 않는다**고 문서가 안내합니다.
- 처리는 Databricks 보안 경계 안에서 이루어지고, 입력 파라미터는 저장하지 않으며 Runtime 버전 같은 실행 메타데이터만 보관한다고 합니다.

# 5. 기존 기술과 비교

| 항목 | Decisions API (`ai_decide`) | 범용 LLM (`ai_query` 등) |
|---|---|---|
| 용도 | 분류, 점수, 라우팅 | 텍스트 생성, 프롬프트·모델·출력 형식을 직접 제어 |
| 출력 | 확률·선택·점수 | 자유 텍스트 또는 JSON |
| 모델 선택 | 제공자가 정함, 더 나은 모델이 나오면 바뀔 수 있음 | 사용자가 고름 |
| 권장 상황 | 규칙 코드 대체, 대량 분류 | 생성형 작업 |

블로그는 분류·점수·라우팅에는 Decisions API를, 콘텐츠 생성이나 세밀한 제어에는 `ai_query`를 쓰라고 안내합니다.

# 6. 성능 주장과 한계

- **블로그의 주장**: 1,200문항의 자체 벤치마크에서 중앙값 지연 70 ms, Gemini 3.8 Flash·Claude Haiku 5.5·GPT-6 Luna 대비 평균 **28배 빠르고 10배 저렴**하며 정확도가 높다고 합니다. 이 벤치마크는 Databricks 연구팀이 직접 만든 것이고 **제3자 검증은 확인하지 못했습니다.**
- 내부 사용 사례(Unity Gateway 스마트 라우터의 모델 선택이 7배 빠르고 작업 비용이 최대 50% 감소 등)도 모두 Databricks 자체 수치입니다.
- 문서상 모델은 Apache 2.0 라이선스 모델이며, 더 나은 모델이 나오면 Databricks가 바꿀 수 있다고 합니다. 결과가 모델 변경에 따라 달라질 수 있다는 뜻으로 읽힙니다. (추정)
- 문서에 "미리보기 활성화" 안내 링크가 남아 있습니다. GA 이후 어느 기능(예: 이미지 입력)에 해당하는지 문서에서 확인하지 못했습니다. (확인 필요)

# 7. 도입 판단 (의견은 추정)

- **적합**: 티켓 분류, 요청 라우팅, 사기 위험 플래깅처럼 짧은 입력에 대해 확률·라벨이 필요한 곳. 기존 `if/else` 규칙이 계속 늘어나는 곳. 대량 테이블에 SQL로 배치 분류.
- **부적합**: 긴 문장 생성, 출력 형식을 직접 제어해야 하는 작업.
- **도입 전 확인**: 사용하는 리전의 지원 여부, 컴퓨트 요건(Databricks SQL Classic 불가, DBR 15.4 LTS 이상), 이미지 사용 시 FILE 미리보기, 직접 만든 평가셋으로 정확도 검증.
- 의견(추정): 벤더 벤치마크 수치는 그대로 기대하지 말고 **자기 데이터로 정확도와 지연을 재 보는 것**이 안전합니다.

# 8. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| GA 발표(2026-12-18), 28배·10배, 70 ms, 1,200문항 벤치마크, 내부 사용 사례 | 공식 블로그 | Databricks 블로그 (벤더 자체 수치, 직접 테스트 아님) |
| 구문, 질문 유형별 제약, 이미지 제한, version 2.0, 1.0 구문 종료일, 요구사항 | 공식 문서 | `ai_decide` 함수 문서 (최종 수정 2026-12-01 표기) |
| 벤치마크의 외부 검증 | 확인 못함 | 제3자 자료를 찾지 못함 |
| 구체 요금, 리전 목록 | 확인 못함 | 문서가 다른 페이지를 가리킴 (확인 필요) |
| 도입 판단 | 추정 | 공식 자료를 바탕으로 한 해석 |

# 9. 한 줄 정리

Decisions API는 **판단(분류·점수·라우팅)에 특화된 AI 함수**로, REST와 SQL로 같은 일을 하며, 28배·10배 성능은 Databricks의 자체 벤치마크 수치이므로 도입 전에 직접 측정해 보는 편이 좋습니다.
