---
title:  "[DE/용어] SCIM (사용자와 그룹 프로비저닝)"
excerpt: "IdP의 사용자·그룹을 Databricks에 자동으로 만들고 지우는 표준"

categories:
  - Security
tags:
  - [Glossary, Databricks, SCIM, IdP]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-scim-provisioning/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[Databricks: SCIM](https://docs.databricks.com/aws/en/admin/users-groups/scim/)
{: .notice--warning}

# 1. 한 줄 정의
**SCIM(System for Cross-domain Identity Management)** 은 사용자 프로비저닝을 자동화하는 **오픈 표준**입니다. IdP(예: 회사 로그인 시스템)에서 **사용자를 만들고, 권한 수준을 주고, 퇴사·불필요 시 접근을 회수**합니다. (공식 문서)

# 2. 핵심

| 항목 | 내용 |
|---|---|
| 수단 | IdP의 **SCIM 프로비저닝 커넥터** 또는 **SCIM API** 직접 호출 |
| 권장 수준 | **계정 수준 SCIM**으로 모든 사용자를 생성·수정·삭제. 워크스페이스 할당은 Databricks에서 관리 (워크스페이스는 **identity federation** 활성 필요) |
| 레거시 | **워크스페이스 수준 SCIM**(Public Preview). 계정 수준으로 마이그레이션 권장 |
| 대안 | **Automatic identity management**: Entra ID와 Okta 지원. 서비스 프린시펄과 중첩 그룹은 Entra ID만 동기화(SCIM은 미지원) |
| 확장 | 계정 SCIM 2.1로 title, department, costCenter 같은 속성을 프로비저닝(**Beta**) |

# 3. SSO와의 차이 (해석)

| | SSO | SCIM |
|---|---|---|
| 역할 | **로그인(인증)** | **사용자·그룹 수명주기 동기화** |

# 4. 한 줄 정리
- **SCIM = IdP의 사용자·그룹을 Databricks에 자동 동기화**한다. 계정 수준을 쓴다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| SCIM의 정의, 계정 수준 권장, automatic identity management | 공식 문서 | SCIM (직접 테스트 아님) |
| SSO와의 차이 | 추정/해석 | 두 기능의 문서를 비교한 설명 |

# 관련 용어
[SSO](/dataengineering/term-sso-single-sign-on/), [Account console](/dataengineering/term-databricks-account-console/)

## 🔗 참고
- [Databricks: SCIM](https://docs.databricks.com/aws/en/admin/users-groups/scim/)
