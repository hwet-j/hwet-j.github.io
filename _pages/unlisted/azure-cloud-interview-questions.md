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
last_modified_at: 2026-12-25
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-25)    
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

> **답변 예시:** Tenant는 회사의 계정과 로그인을 관리하는 단위, Subscription은 비용이 청구되는 단위, Resource Group은 함께 만들고 함께 지울 리소스를 묶는 폴더입니다. Tenant 아래에 Subscription이 여러 개 있고, 그 안에 Resource Group이 있습니다. 위에서 준 권한과 정책은 아래로 이어집니다.

**Q2. Resource Group을 삭제하면?**

- 안의 모든 리소스가 삭제됩니다. 한 리소스는 하나의 그룹에만 속하므로 수명주기가 다른 리소스는 분리합니다.

> **답변 예시:** 안에 있는 리소스가 모두 삭제됩니다. 그래서 서비스를 없앨 때는 편하지만 위험하기도 합니다. 저는 자주 지우는 테스트 자원과 오래 남아야 하는 스토리지를 다른 그룹에 두고, 중요한 그룹에는 삭제 잠금을 걸겠습니다.

**Q3. RBAC는 어떻게 동작하나요?**

- 보안 주체(사용자·그룹·서비스 주체·Managed Identity), 역할 정의, 범위(scope)로 이루어진 역할 할당으로 권한을 부여합니다.

> **답변 예시:** 누구에게, 어떤 역할을, 어느 범위에 줄지 세 가지를 정합니다. 예를 들어 데이터팀 그룹에 읽기 역할을 특정 Resource Group에만 줍니다. 범위를 Subscription으로 잡으면 아래 전체에 적용되므로 가능한 한 좁게 잡고, 사람보다 그룹에 줍니다.

**Q4. NSG와 VNet은?**

- VNet은 격리된 사설 네트워크, NSG는 규칙 기반으로 인바운드·아웃바운드 트래픽을 허용·거부합니다.

> **답변 예시:** VNet은 클라우드 안의 우리만의 사설 네트워크이고, NSG는 그 안에서 어떤 통신을 허용할지 정하는 규칙 목록입니다. 건물에 비유하면 VNet은 건물, NSG는 출입 규칙입니다. AWS의 VPC와 보안 그룹에 가깝지만, NSG는 거부 규칙도 쓸 수 있다는 점이 다릅니다.

## AWS와 비교

**Q5. AWS 계정에 대응하는 Azure 개념은?**

- Subscription입니다(공식 문서). AWS의 Management Account는 Azure에서 Tenant 수준 중앙 관리로 대응하고, OU는 Management Group에 대응합니다.

> **답변 예시:** Subscription이 가장 가깝습니다. 둘 다 비용과 리소스를 나누는 경계입니다. 다만 로그인과 계정 관리는 Azure에서 Tenant가 맡습니다. AWS의 조직 단위인 OU는 Management Group에 대응합니다.

**Q6. VPC와 VNet의 서브넷 차이는?**

- AWS 서브넷은 하나의 가용 영역에 묶이고, Azure 서브넷은 리전의 모든 가용 영역에 걸칩니다. (공식 문서)

> **답변 예시:** AWS 서브넷은 가용 영역 하나에 속하고, Azure 서브넷은 리전의 모든 가용 영역에 걸칩니다. 그래서 AWS에서는 가용 영역마다 서브넷을 만들지만 Azure에서는 그럴 필요가 없습니다. 대신 Azure에서는 리소스를 만들 때 어느 영역에 둘지 따로 정합니다. AWS 설계를 그대로 옮기면 서브넷만 불필요하게 늘어납니다.

**Q7. Route 53, Glacier, Lightsail은 Azure에서 어떻게 대응되나요?**

- Route 53은 Azure DNS와 Traffic Manager로 나뉘고, Glacier는 Blob의 archive와 cold 티어로 나뉩니다. Lightsail은 똑같은 서비스가 없어, 웹 앱이면 App Service, 서버가 필요하면 B 시리즈 VM을 검토합니다.

> **답변 예시:** 항상 하나씩 대응하지는 않습니다. Route 53은 이름 관리는 Azure DNS, 트래픽 분산은 Traffic Manager로 나뉩니다. Glacier처럼 오래 보관하는 용도는 Blob Storage의 cold와 archive 티어를 씁니다. Lightsail은 똑같은 서비스가 없어, 웹 앱이면 App Service, 서버가 필요하면 B 시리즈 VM을 검토합니다. 그래서 이전할 때는 이름보다 어떤 기능을 쓰고 있었는지를 먼저 정리합니다.

**Q8. 코드형 인프라(IaC) 도구는?**

- AWS는 CloudFormation과 CDK, Azure는 ARM 템플릿과 Bicep이며 Terraform처럼 클라우드 공통 도구도 있습니다. AWS에도 AWS CLI가 있습니다.

> **답변 예시:** AWS는 CloudFormation과 CDK, Azure는 ARM 템플릿과 Bicep이 있고, Terraform은 양쪽에 모두 쓸 수 있습니다. Azure만 쓴다면 상태 파일을 관리하지 않아도 되는 Bicep이 간단합니다. 여러 클라우드를 함께 쓴다면 도구를 통일할 수 있는 Terraform을 고르겠습니다.

## 자동화와 Bicep

**Q9. Automation Account와 Runbook은?**

- Automation Account는 Runbook, 스케줄, 권한의 컨테이너이고 Runbook은 실제 실행되는 스크립트입니다.

> **답변 예시:** Runbook은 자동으로 실행할 스크립트이고, Automation Account는 그 스크립트와 스케줄, 권한을 담는 공간입니다. 예를 들어 밤에 개발용 VM을 끄는 작업을 Runbook으로 만들고 스케줄을 연결합니다. 서버를 따로 두지 않고 간단한 운영 작업을 자동화할 때 알맞습니다.

**Q10. Runbook에서 비밀 없이 Azure를 제어하려면?**

- Managed Identity를 씁니다. 공식 문서가 권장하는 인증 방식이며 비밀을 발급·교체할 필요가 없습니다.

> **답변 예시:** Managed Identity를 씁니다. Automation Account 자체에 신원을 주고 필요한 역할만 할당하는 방식입니다. 비밀번호나 키가 코드에 없으니 유출되거나 만료되어 멈출 일이 없습니다. 권한은 Subscription 전체가 아니라 작업할 Resource Group에만 줍니다.

**Q11. Python Runbook에 외부 패키지를 쓰려면?**

- Python 3.10은 기본 패키지가 없고 wheel만 지원합니다. `cp310`과 Linux x86_64 wheel을 의존 패키지까지 함께 올려야 하며, `pip download`에 `--platform`, `--python-version`, `--abi` 옵션을 지정해 받습니다.

> **답변 예시:** 필요한 패키지를 wheel 파일로 받아 Automation Account에 올립니다. Python 3.10에는 기본 패키지가 없어서 의존 패키지도 함께 올려야 합니다. 주의할 점은 실행 환경이 Linux라는 것입니다. Windows PC에서 그냥 받으면 맞지 않는 파일이 될 수 있어, `cp310`과 Linux x86_64를 지정해 받습니다.

**Q12. Bicep이란?**

- Azure 선언형 IaC 언어입니다. 상태 파일 없이 Resource Manager가 순서대로 리소스를 생성하며 VS Code 확장으로 작성과 배포를 할 수 있습니다.

> **답변 예시:** Azure 리소스를 코드로 선언하는 언어입니다. 만드는 순서가 아니라 원하는 최종 상태를 적으면 Resource Manager가 순서를 맞춰 만들어 줍니다. 같은 파일을 여러 번 배포해도 달라진 부분만 바뀝니다. Terraform과 달리 상태 파일을 따로 보관하지 않아도 됩니다.

## 네트워크 보안

**Q13. Azure Databricks를 Private Link로 구성하려면?**

- Front-end(사용자→워크스페이스), Back-end(클라우드 컴퓨트→컨트롤 플레인), 서버리스용 NCC private endpoint가 있고 필요한 만큼 조합합니다. Back-end는 Premium, VNet injection, SCC가 전제입니다.
- 브라우저 SSO에는 `browser_authentication` 엔드포인트가 필요하며 리전·DNS zone당 하나입니다.

> **답변 예시:** 어느 구간을 사설로 만들지부터 정합니다. 사용자가 워크스페이스에 접속하는 구간, 클러스터가 컨트롤 플레인과 통신하는 구간, 서버리스가 우리 자원에 접근하는 구간이 따로 있습니다. 클러스터 구간은 Premium 요금제와 VNet injection, Secure Cluster Connectivity가 필요합니다. 사용자 구간에서는 브라우저 로그인을 위한 `browser_authentication` 엔드포인트와 DNS를 빠뜨리기 쉬워 먼저 확인합니다.

**Q14. Private Link 설정 후 어떻게 확인했나요?**

- 외부(인터넷) 접속이 차단되는지, 사설 경로에서만 접속되는지 확인했고, 인터넷에서는 공인 IP로, 내부에서는 사설 IP로 해석되는 것을 관찰했습니다. (직접 확인, 환경 기록 없음)

> **답변 예시:** 되는 것과 안 되는 것을 모두 확인했습니다. 내부망에서는 주소가 사설 IP로 해석되고 접속되는지, 인터넷에서는 접속이 차단되는지를 봤습니다. 인터넷에서 이름을 조회하면 공인 IP가 나오는데, 이름이 해석되는 것과 접속이 허용되는 것은 별개입니다. 그래서 DNS 결과만 보지 않고 실제 접속까지 확인했습니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Q1~Q13 | 공식 문서 | 각 연결 글의 근거 표 참고 (직접 테스트 아님) |
| Q14 | 직접 확인 | 접속 차단과 이름 해석 결과. 환경은 따로 기록해 두지 않음 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 | Q2, Q3, Q8의 선택 기준은 의견. Q4의 NSG 거부 규칙 비교, Q9의 예는 일반적인 설명 |

# 한 줄 정리

Azure 계층(Tenant, Subscription, Resource Group)과 AWS 대응, Managed Identity 기반 자동화, Private Link 구성을 "개념, 대응, 선택 기준, 직접 겪은 사례" 순서로 말할 수 있게 준비하면 됩니다.

# 🔗 참고
- [Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/services)
- [Azure Resource Manager 개요](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure Databricks Private Link](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link)
