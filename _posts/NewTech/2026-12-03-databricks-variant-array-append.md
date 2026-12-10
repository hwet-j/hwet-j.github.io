---
title:  "[기술동향/Databricks] variant_array_append: VARIANT 배열에 요소 추가 함수"
excerpt: "VARIANT의 지정 경로 배열 끝에 값을 추가하는 SQL 함수(DBR 19+). 경로 없음·타입 불일치 동작과 try_ 버전"

categories:
  - NewTech
tags:
  - [Tech Trends, Databricks, VARIANT, SQL Function, JSON]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: DBR 19+
permalink: /newtech/databricks-variant-array-append/

date: 2026-12-03
last_modified_at: 2026-12-10
---

Databricks 공식 문서를 확인해 정리했습니다. (확인일: 2026-12-10, 문서 최종 수정 2026-11-20) 직접 테스트한 내용은 없습니다.    
[variant_array_append function](https://docs.databricks.com/aws/en/sql/language-manual/functions/variant_array_append)
{: .notice--warning}
관련 용어: [VARIANT 타입](/dataengineering/term-variant-type/)


# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | `variant_array_append(variantExpr, path, val)`: VARIANT 안 지정 경로의 배열 끝에 `val`을 한 요소로 추가해 새 VARIANT를 반환 |
| 적용 대상 | Databricks SQL, Databricks Runtime 19 이상 |
| 릴리스 상태 | 문서에 Beta/Preview 표기 없음 (확인 필요) |
| 쌍을 이루는 함수 | `try_variant_array_append` (오류 대신 NULL) |
| 확인일 | 2026-12-10 |

# 2. 왜 나왔나 (해결하려는 문제)

- VARIANT 값 안의 배열을 수정하려면 값을 파싱해 다시 조립해야 했다. 이 함수는 경로만 지정해 배열 끝에 요소를 붙인다.

# 3. 핵심 개념·구성요소

- `variantExpr`: VARIANT 식
- `path`: 대상 배열을 가리키는 올바른 형식의 JSON 경로(문자열). 배열 인덱스는 0부터
- `val`: VARIANT로 캐스트 가능한 식
- 반환: VARIANT

# 4. 동작 방식

| 상황 | 결과 (공식 문서) |
|---|---|
| 경로가 없음 | `variantExpr` 그대로 반환 |
| 인자가 SQL NULL | SQL NULL 반환 |
| 대상이 배열이 아니거나 중간 타입 불일치 | `VARIANT_PATH_TYPE_MISMATCH` 오류 (NULL을 원하면 `try_variant_array_append`) |
| 경로 형식 오류 | `INVALID_VARIANT_PATH` |
| 결과가 VARIANT 크기 한도 초과 | `VARIANT_SIZE_LIMIT` |
| `val`이 배열 | 배열 자체가 **한 요소**로 추가되어 중첩 배열이 됨 |

# 5. 기존 기술과 비교

| 항목 | 값을 파싱해 재조립 | variant_array_append |
|---|---|---|
| 방법 | JSON을 풀어 수정 후 재생성 | 경로 지정으로 직접 추가 |
| 오류 처리 | 직접 구현 | 오류 조건 정의, `try_` 버전 제공 |

# 6. 장점과 한계·주의점

- 경로가 없으면 **오류 없이 원본이 반환**된다. 의도한 경로가 틀려도 조용히 지나갈 수 있어 결과 확인이 필요하다.
- 배열을 넘기면 펼쳐서 붙는 것이 아니라 중첩 배열이 된다.
- DBR 19 미만에서는 쓸 수 없다.

# 7. 도입 판단

- **적합한 경우**: 이벤트 목록 같은 VARIANT 배열에 요소를 누적하는 변환.
- **부적합한 경우**: 클러스터 런타임이 19 미만인 환경.
- **도입 전 확인할 것**: 런타임 버전, 경로 오타 시 조용히 무시되는 동작, 크기 한도.
- **의견(추정)**: 오류를 파이프라인에서 흡수해야 하면 `try_variant_array_append`를 쓴다.

# 8. 시작하기 (공식 예제, 직접 실행 아님)

```sql
SELECT variant_array_append(parse_json('[1, 2, 3]'), '$', 4);              -- [1,2,3,4]
SELECT variant_array_append(parse_json('{"a": [1, 2]}'), '$.a', 3);        -- {"a":[1,2,3]}
SELECT variant_array_append(parse_json('[1]'), '$', parse_json('[2, 3]')); -- [1,[2,3]]
SELECT variant_array_append(parse_json('{"a": 1}'), '$.missing', 2);       -- {"a":1}
```

# 9. 성숙도·로드맵 메모

- 사용자 메모(12월 3일)는 문서 링크만 있었다. 별도 로드맵 정보는 확인하지 못했다.

# 10. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 시그니처, DBR 19+, 반환·오류 조건 | 공식 문서 | variant_array_append 페이지, 직접 테스트 아님 |
| 2 | 예제 결과 | 공식 문서 | 같은 페이지의 예제를 그대로 인용 |
| 3 | 릴리스 상태 | 확인 못함 | 문서에 상태 표기를 찾지 못함 (확인 필요) |

# 11. 한 줄 정리

`variant_array_append`는 VARIANT 배열 끝에 값을 붙이는 함수이며, 없는 경로는 조용히 무시되고 배열을 넘기면 중첩되니 결과를 확인하고, 오류를 NULL로 받으려면 `try_` 버전을 쓴다.
