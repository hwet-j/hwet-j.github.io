---
title:  "[DE/면접] Q27. 개인정보와 권한은 어떻게 관리합니까"
layout: single
permalink: /dataengineering/interview-governance-privacy/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 27
excerpt_text: "그룹 권한, 마스킹, 삭제 요청 처리"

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
[Row filters and column masks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/) · [Deletion vectors](https://docs.databricks.com/aws/en/delta/deletion-vectors) · [VACUUM](https://docs.databricks.com/aws/en/delta/vacuum)
{: .notice--warning}

# 한 줄로

**필요한 사람에게 필요한 만큼만** 보이게 하고, 누가 봤는지 남기며, 지워야 할 때 정말 지울 수 있게 만드는 일입니다.

# 1. 네 가지로 나눠 생각하기

| 질문 | 수단 |
|---|---|
| 누가 볼 수 있나 | 권한(그룹 단위) |
| 어디까지 보이나 | 행 필터, 컬럼 마스킹 |
| 누가 봤나 | 감사 로그 |
| 언제 지우나 | 보존 기간, 삭제 절차 |

# 2. 권한

- 사람이 아니라 **그룹**에 줍니다. 부서 이동과 퇴사 때 빠뜨리지 않습니다.
- 운영 작업은 개인 계정이 아니라 [서비스 프린시펄](/dataengineering/term-service-principal/)로 실행합니다. 담당자가 떠나도 멈추지 않습니다.
- 조회 권한은 분석가에게, 쓰기 권한은 작업 계정에만 둡니다.

```sql
GRANT USE CATALOG ON CATALOG main TO `analysts`;
GRANT USE SCHEMA  ON SCHEMA main.sales TO `analysts`;
GRANT SELECT      ON TABLE main.sales.orders TO `analysts`;
```

테이블 권한만 주고 카탈로그와 스키마의 `USE` 권한을 빠뜨리면 조회되지 않습니다.

# 3. 개인정보 가리기

| 방법 | 내용 | 되돌릴 수 있나 |
|---|---|---|
| 수집하지 않기 | 필요 없으면 처음부터 제외 | 해당 없음 |
| 마스킹 | 조회할 때 일부를 가림. 원본은 남음 | 권한이 있으면 원본 조회 |
| 가명화 | 다른 값으로 바꾸고 대응표를 따로 보관 | 대응표가 있으면 가능 |
| 익명화 | 누구인지 알 수 없게 만듦 | 불가능해야 함 |

전화번호를 그냥 해시하는 것은 안전하지 않습니다. 가능한 번호를 모두 해시해 비교하면 찾을 수 있어, 비밀 값을 섞고 그 값을 따로 보관합니다. (일반적인 설명)

Unity Catalog의 컬럼 마스크 예:

```sql
CREATE FUNCTION main.sales.mask_phone(phone STRING)
RETURN CASE WHEN is_account_group_member('pii_readers') THEN phone
            ELSE concat('***-****-', right(phone, 4)) END;

ALTER TABLE main.sales.customers
ALTER COLUMN phone SET MASK main.sales.mask_phone;
```

테이블이 많으면 하나씩 거는 대신, 문서는 태그 기준으로 자동 적용되는 **ABAC 정책**을 권합니다.

# 4. 삭제 요청이 오면

`DELETE`만으로는 끝나지 않습니다.

```
1. 어디에 있나     : Bronze, Silver, Gold, 내보낸 파일, 백업
2. DELETE          : 현재 버전에서 사라짐
3. 파일에서 제거    : deletion vector를 쓰면 REORG TABLE ... APPLY (PURGE)
4. VACUUM          : 보존 기간이 지난 옛 파일 삭제
```

옛 파일은 보존 기간 안에는 time travel로 조회될 수 있고, 그 뒤에도 VACUUM 전까지 스토리지에 남습니다. 그래서 개인정보는 **여러 테이블에 복사하지 않고 한 곳에 두고 키로 연결**하는 설계가 유리합니다. 실제 삭제 기한과 예외는 법무·보안 담당자와 확인합니다.

# 5. 답변 예시

> 먼저 어떤 컬럼이 개인정보인지 분류하고, 필요 없는 것은 수집 단계에서 뺍니다. 필요한 것은 한 테이블에 모으고 나머지는 대체 키로 연결합니다. 권한은 그룹에 주고, 원본이 필요 없는 사용자에게는 마스킹된 값을 보여 줍니다. 삭제 요청은 원본부터 집계까지 어디에 있는지 계보로 확인하고, DELETE 뒤에 옛 파일까지 지워졌는지 확인합니다.

# 6. 꼬리 질문

**Q. 분석가가 원본을 요구하면?** 목적을 확인합니다. 대부분 식별이 아니라 중복 제거나 연결이 목적이라 대체 키로 충분합니다.

**Q. 개발 환경의 데이터는?** 운영 개인정보를 그대로 복사하지 않습니다. 가린 데이터나 만든 데이터를 씁니다.

**Q. 뷰로 가리는 것과 마스크의 차이는?** 뷰는 원본 테이블 권한을 막아야 의미가 있고, 마스크는 테이블 자체에 걸려 Unity Catalog를 거치는 조회에 적용됩니다. 스토리지 파일을 직접 읽는 경로는 따로 막아야 하고, 테이블 수준 마스크를 걸면 time travel을 쓸 수 없습니다.

# 7. 스스로 점검

- DELETE 뒤에도 데이터가 남는 이유를 설명할 수 있나
- 운영 작업이 누구의 권한으로 도는지 아나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q26. 장애가 나면 어떻게 대응합니까](/dataengineering/interview-incident/)    
다음: [Q28. 경험 질문은 어떻게 준비합니까 (3~7년차)](/dataengineering/interview-experience-questions/)
