---
title:  "[DE/면접] Azure와 AWS 클라우드 구조 면접 질문"
layout: single
permalink: /dataengineering/azure-cloud-interview-questions/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 103
excerpt_text: "Azure 리소스 계층, AWS와의 대응, Automation Runbook, Bicep, Databricks Private Link에 대한 면접 질문과 답변 포인트"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/services)    
[Azure Resource Manager 개요](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)    
[Azure Databricks Private Link](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link)
{: .notice--warning}

# 0. 이 글을 읽기 전에

각 답변의 상세 근거는 다음 글에 있습니다. 이 글은 면접에서 말할 수 있도록 질문별 포인트만 모았습니다.

- [Azure 기초](/dataengineering/azure-tenant-subscription-resource-group-basics/)
- [AWS와 Azure 서비스 대응표](/dataengineering/aws-vs-azure-service-mapping/)
- [Automation Account와 Runbook](/dataengineering/azure-automation-account-runbook-python-packages/)
- [Bicep](/dataengineering/azure-bicep-vscode-deploy/)
- [Private Link 배포](/dataengineering/azure-databricks-private-link-deploy-overview/)

# 1. 질문과 답변 포인트

## Azure 구조

**Q1. Tenant, Subscription, Resource Group의 차이는?**

- Tenant는 인증·ID 관리 단위(Microsoft Entra), Subscription은 청구와 리소스 생성 경계, Resource Group은 같은 수명주기의 리소스를 묶는 컨테이너입니다.
- 관리 범위는 Management Group, Subscription, Resource Group, Resource 4단계이고 하위는 상위 설정을 상속합니다. (공식 문서)

**Q2. Resource Group을 삭제하면?**

- 안의 모든 리소스가 삭제됩니다. 한 리소스는 하나의 그룹에만 속하므로 수명주기가 다른 리소스는 분리합니다.

**Q3. RBAC는 어떻게 동작하나요?**

- 보안 주체(사용자·그룹·서비스 주체·Managed Identity), 역할 정의, 범위(scope)로 이루어진 역할 할당으로 권한을 부여합니다.

**Q4. NSG와 VNet은?**

- VNet은 격리된 사설 네트워크, NSG는 규칙 기반으로 인바운드·아웃바운드 트래픽을 허용·거부합니다.

## AWS와 비교

**Q5. AWS 계정에 대응하는 Azure 개념은?**

- Subscription입니다(공식 문서). AWS의 Management Account는 Azure에서 Tenant 수준 중앙 관리로 대응하고, OU는 Management Group에 대응합니다.

**Q6. VPC와 VNet의 서브넷 차이는?**

- AWS 서브넷은 하나의 가용 영역에 묶이고, Azure 서브넷은 리전의 모든 가용 영역에 걸칩니다. (공식 문서)

**Q7. Route 53, Glacier, Lightsail은 Azure에서 어떻게 대응되나요?**

- Route 53은 Azure DNS와 Traffic Manager로 나뉘고, Glacier는 Blob의 archive와 cold 티어로 나뉩니다. Lightsail은 전용 대응 서비스가 없고 App Service나 VM으로 대체합니다.

**Q8. 코드형 인프라(IaC) 도구는?**

- AWS는 CloudFormation과 CDK, Azure는 ARM 템플릿과 Bicep이며 Terraform처럼 클라우드 공통 도구도 있습니다. AWS에도 AWS CLI가 있습니다.

## 자동화와 Bicep

**Q9. Automation Account와 Runbook은?**

- Automation Account는 Runbook, 스케줄, 권한의 컨테이너이고 Runbook은 실제 실행되는 스크립트입니다.

**Q10. Runbook에서 비밀 없이 Azure를 제어하려면?**

- Managed Identity를 씁니다. 공식 문서가 권장하는 인증 방식이며 비밀을 발급·교체할 필요가 없습니다.

**Q11. Python Runbook에 외부 패키지를 쓰려면?**

- Python 3.10은 기본 패키지가 없고 wheel만 지원합니다. `cp310`과 Linux x86_64 wheel을 의존 패키지까지 함께 올려야 하며, `pip download`에 `--platform`, `--python-version`, `--abi` 옵션을 지정해 받습니다.

**Q12. Bicep이란?**

- Azure 선언형 IaC 언어입니다. 상태 파일 없이 Resource Manager가 순서대로 리소스를 생성하며 VS Code 확장으로 작성과 배포를 할 수 있습니다.

## 네트워크 보안

**Q13. Azure Databricks를 Private Link로 구성하려면?**

- Front-end(사용자→워크스페이스), Back-end(클라우드 컴퓨트→컨트롤 플레인), 서버리스용 NCC private endpoint가 있고 필요한 만큼 조합합니다. Back-end는 Premium, VNet injection, SCC가 전제입니다.
- 브라우저 SSO에는 `browser_authentication` 엔드포인트가 필요하며 리전·DNS zone당 하나입니다.

**Q14. Private Link 설정 후 어떻게 확인했나요?**

- 외부(인터넷) 접속이 차단되는지, 사설 경로에서만 접속되는지 확인했고, 인터넷에서는 공인 IP로, 내부에서는 사설 IP로 해석되는 것을 관찰했습니다. (직접 확인, 환경 기록 없음)

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Q1~Q13 | 공식 문서 | 각 연결 글의 근거 표 참고 (직접 테스트 아님) |
| Q14, Runbook 중계 구조 | 직접 확인/설명 | 구현 세부와 결과 기록 없음 |

# 한 줄 정리

Azure 계층(Tenant, Subscription, Resource Group)과 AWS 대응, Managed Identity 기반 자동화, Private Link 구성을 "개념, 대응, 선택 기준, 직접 겪은 사례" 순서로 말할 수 있게 준비하면 됩니다.

# 🔗 참고
- [Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/services)
- [Azure Resource Manager 개요](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure Databricks Private Link](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link)
