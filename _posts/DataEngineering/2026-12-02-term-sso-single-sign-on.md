---
title:  "[DE/용어] SSO (Single Sign-On)"
excerpt: "회사 IdP로 Databricks 로그인을 처리하는 방식과 unified login"

categories:
  - Security
tags:
  - [Glossary, Databricks, SSO, Authentication, IdP]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-sso-single-sign-on/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[Databricks: Configure SSO](https://docs.databricks.com/aws/en/security/auth/single-sign-on/)
{: .notice--warning}

# 1. 한 줄 정의
**SSO**는 계정 콘솔과 워크스페이스 **로그인(인증)** 을 회사 IdP로 처리하는 방식입니다. **SAML 2.0 또는 OpenID Connect(OIDC)** 를 지원합니다. (공식 문서)

# 2. 핵심

| 항목 | 내용 |
|---|---|
| **Unified login** | 하나의 SSO 설정이 **계정과 모든 워크스페이스**에 적용. 대부분 계정은 기본 활성. **2023-06-21 이후 생성**했거나 **2024-12-12 이전에 SSO를 설정하지 않았다면 자동 활성(비활성 불가)** |
| 계정 수준 SSO 활성 시 | 관리자 포함 **모든 사용자가 SSO로 로그인** |
| **긴급 접근** | 잠금 방지를 위해 **최대 20명**이 사용자명·비밀번호+보안 키로 로그인 |
| **JIT 프로비저닝** | 첫 로그인 시 사용자 계정 자동 생성 |
| 사용자·그룹 동기화 | **Automatic identity management** 또는 **SCIM** 권장 |

# 3. 한 줄 정리
- **SSO = 로그인을 IdP에 맡기는 것**. 사용자·그룹 목록 동기화는 SCIM 또는 automatic identity management가 맡는다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 지원 프로토콜과 설정 위치 | 공식 문서 | Configure SSO (직접 테스트 아님) |

# 관련 용어
[SCIM](/dataengineering/term-scim-provisioning/), [Account console](/dataengineering/term-databricks-account-console/)

## 🔗 참고
- [Databricks: Configure SSO](https://docs.databricks.com/aws/en/security/auth/single-sign-on/)
