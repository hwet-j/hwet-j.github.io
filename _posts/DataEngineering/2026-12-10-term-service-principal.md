---
title:  "[DE/용어] 서비스 프린시펄 (Service principal)"
excerpt: "자동화·프로그램 접근을 위한 전용 ID. 사용자 계정 대신 Job·CI/CD가 사용"

categories:
  - Security
tags:
  - [Glossary, Service Principal, Authentication, Unity Catalog]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-service-principal/

date: 2026-12-10
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Service principals](https://docs.databricks.com/aws/en/admin/users-groups/service-principals)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[Databricks Account console](/dataengineering/term-databricks-account-console/)에서 관리하는 ID이며, [Jobs 테이블 업데이트 트리거](/dataengineering/term-job-table-update-trigger/)의 Run as 주체로 자주 쓰입니다.

# 1. 한 줄 정의

**서비스 프린시펄**은 자동화와 프로그램 접근을 위한 **전용 ID**입니다. 자동화 도구·스크립트·CI/CD가 개별 사용자 자격 증명에 의존하지 않고 API로만 Databricks 리소스에 접근하게 합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**사람 대신 일하는 직원 전용 출입증**입니다. 담당자가 퇴사해도 출입증은 그대로 쓸 수 있습니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 접근 방식 | API 전용. 사용자 계정보다 안전 |
| 권한 부여 | 사용자와 같은 방식으로 Unity Catalog 권한, 계정·워크스페이스 관리자 역할, 그룹 멤버십 부여 가능 |
| Run as | 사용자·그룹·서비스 프린시펄이 서비스 프린시펄로 Job을 실행하게 허용 가능. 담당자가 떠나도 Job이 실패하지 않음 |
| 주요 사용처 | CI/CD, 스케줄 Job, 시스템 연동, 자동 테스트, 코드형 인프라(Terraform, ARM, Bundles) |
| 인증 | OAuth(M2M). OAuth on-behalf-of로 시크릿 없이 서비스 프린시펄로 동작도 가능 |

# 4. 주의점

- ID 연합(identity federation)이 켜진 워크스페이스를 기준으로 한 설명이다. 레거시 워크스페이스는 문서가 별도로 안내한다.
- 서비스 프린시펄에 필요한 UC 권한을 명시적으로 줘야 Job이 데이터를 읽는다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 정의, 사용처, 권한, Run as 이점 | 공식 문서 | Service principals 페이지(최종 수정 2026-11-11), 직접 테스트 아님 |

# 6. 한 줄 정리

서비스 프린시펄은 사람 대신 자동화가 쓰는 API 전용 ID이며, Job의 Run as에 쓰면 담당자 변경에 영향받지 않는다.

# 관련 용어
[Unity Catalog 테이블 권한](/dataengineering/term-uc-table-privileges/), [SCIM](/dataengineering/term-scim-provisioning/), [SSO](/dataengineering/term-sso-single-sign-on/), [Databricks Account console](/dataengineering/term-databricks-account-console/), [Jobs 테이블 업데이트 트리거](/dataengineering/term-job-table-update-trigger/)
