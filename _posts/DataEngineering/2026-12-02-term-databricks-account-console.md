---
title:  "[DE/용어] Databricks Account console"
excerpt: "Databricks 계정 수준 설정을 관리하는 계정 관리자용 콘솔"

categories:
  - Infra
tags:
  - [Glossary, Databricks, Account Console]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-databricks-account-console/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[Databricks: Manage your account](https://docs.databricks.com/aws/en/admin/account-settings/)    
[Databricks: High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture)
{: .notice--warning}

# 1. 한 줄 정의
**Account console**은 **계정 관리자(account admin)** 가 **계정 수준 구성**을 관리하는 곳입니다. **Account API**로도 같은 관리를 할 수 있습니다. (공식 문서)

# 2. 계정 수준에서 관리하는 것

| 영역 | 내용 |
|---|---|
| 아이덴티티·접근 | 사용자·그룹·서비스 프린시펄, **SCIM·SSO** 설정 |
| 워크스페이스 | 여러 리전에 걸쳐 **생성·수정·삭제** |
| **Unity Catalog 메타스토어** | 생성하고 워크스페이스에 연결 |
| 사용량 | 빌링, 컴플라이언스, 정책 |
| 네트워크·자격 | network configuration, VPC endpoint registration, credential(cross-account 역할), NCC 등 (해당 페이지에서 확인) |

# 3. 알아둘 점
- **계정 ID는 계정 콘솔에서만** 보입니다(워크스페이스 안에서는 안 보임). 사용자명 옆 화살표 메뉴에서 확인합니다.
- 처음 계정을 만든 사용자는 **계정 소유자(account owner)** 로, 권한은 계정 관리자와 같지만 **관리자 역할을 제거할 수 없습니다.** 이전하려면 Databricks 지원이 필요합니다.
- 계정이 여러 개면 **account switcher**로 전환합니다. **계정 닉네임**을 지정할 수 있습니다.

# 4. 한 줄 정리
- **워크스페이스 위의 계정 수준 관리 화면**이다. 사용자 동기화, 워크스페이스·메타스토어·네트워크 구성을 여기서 다룬다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 계정 수준에서 관리하는 대상과 권한 | 공식 문서 | Manage your account, High-level architecture (직접 테스트 아님) |

# 관련 용어
[SCIM](/dataengineering/term-scim-provisioning/), [SSO](/dataengineering/term-sso-single-sign-on/), [Unity Catalog 메타스토어](/dataengineering/term-unity-catalog-metastore/)

## 🔗 참고
- [Databricks: Manage your account](https://docs.databricks.com/aws/en/admin/account-settings/)
