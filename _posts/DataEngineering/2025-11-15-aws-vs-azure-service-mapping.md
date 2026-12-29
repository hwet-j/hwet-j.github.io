---
title:  "[DE/클라우드 비교] AWS와 Azure 구조와 서비스 대응표"
excerpt: "AWS와 Azure의 계정 계층과 컴퓨트, 네트워크, 스토리지, 배포 도구를 이름만 다르고 역할이 비슷한 것끼리 짝지어 정리"

categories:
  - Infra
tags:
  - [AWS, Azure, Cloud Comparison]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/aws-vs-azure-service-mapping/

date: 2025-11-15
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Azure for AWS professionals(서비스 대응표)](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/services)    
[계정·조직 구조 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/accounts)    
[컴퓨트 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/compute)    
[네트워킹 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/networking)    
[스토리지 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/storage)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- Azure 쪽 용어는 [Azure 기초 글](/dataengineering/azure-tenant-subscription-resource-group-basics/)을 참고하세요.
- AWS 네트워크 용어는 [Security Group](/dataengineering/term-aws-security-group/), [라우팅과 게이트웨이](/dataengineering/term-aws-routing-gateways/) 글을 참고하세요.
- 실제 사용 사례는 [Automation Account와 Runbook](/dataengineering/azure-automation-account-runbook-python-packages/), [Bicep](/dataengineering/azure-bicep-vscode-deploy/) 글을 참고하세요.
- 이 글은 **이해를 위해 짝지어 본 정리**입니다. 이름이 대응되어도 기능과 제한이 완전히 같지는 않습니다.

# 1. 상황

AWS를 먼저 익힌 상태에서 Azure를 배우면 "이건 AWS의 무엇인가?"를 계속 찾게 됩니다. 이름만 다르고 역할이 비슷한 것끼리 짝지어 두면 이해가 빠릅니다.

# 2. 계정 계층

| AWS | Azure | 비고 |
|---|---|---|
| Management Account / Organization | Tenant (Microsoft Entra 디렉터리) | Azure는 별도 관리 계정 대신 **Tenant 수준에서 중앙 관리** |
| Organizational Unit (OU) | Management Group | 정책을 묶어서 적용 |
| Account | **Subscription** | 논리·청구 경계 (공식 문서: AWS 계정의 Azure 대응은 Subscription) |
| (없음, 선택적 Resource Groups) | **Resource Group** | Azure는 리소스를 반드시 Resource Group에 둬야 함 |
| Resource (S3, EC2, VPC) | Resource (ADLS, VM, VNet) | |

- 계층을 "Tenant > Directory > Subscription"으로 적기도 하는데, 여기서 Directory는 Tenant에 딸린 Microsoft Entra 디렉터리로 이해됩니다. (확인 필요)
- AD(Active Directory)의 User, Group, OU는 Azure에서는 Microsoft Entra ID가 맡습니다. AWS의 IAM과 IAM Identity Center에 대응됩니다(공식 대응표).

# 3. 컴퓨트

| AWS | Azure | 한 줄 비교 |
|---|---|---|
| EC2 | Virtual Machines | 가상 서버 |
| Auto Scaling | Virtual Machine Scale Sets, App Service autoscaling | 부하에 따라 인스턴스 수 조절 |
| Lambda | Azure Functions | 서버리스 코드 실행 (이 글에서 공식 문서로 확인하지 못함, 확인 필요) |
| Lightsail | App Service 또는 VM(B-series) | 공식 문서: **전용 대응 서비스는 없음** |
| Elastic Beanstalk | App Service | 웹 앱 관리형 호스팅 |
| ECS | Azure Container Apps | 컨테이너 오케스트레이션 (공식 대응표 기준) |
| WorkSpaces | Azure Virtual Desktop | 가상 데스크톱 |

# 4. 네트워크

| AWS | Azure | 한 줄 비교 |
|---|---|---|
| VPC | Virtual Network (VNet) | 격리된 사설 네트워크 |
| Security Group + Network ACL | NSG(+ Application Security Group) | Azure는 NSG를 서브넷이나 NIC에 적용 |
| Route table | Route table | 같은 개념 |
| Route 53 | Azure DNS + Traffic Manager | AWS는 한 서비스가 DNS와 라우팅 둘 다 담당, Azure는 둘로 나뉨 |
| Direct Connect | ExpressRoute | 전용 회선 |
| Site-to-Site VPN | VPN Gateway | |
| Elastic Load Balancing | Load Balancer(L4), Application Gateway(L7) | NLB와 ALB로 나뉘는 것과 유사 |
| CloudFront | Azure Front Door | CDN |
| Transit Gateway | Azure Virtual WAN (공식 문서: 복잡한 피어링에 사용) | 허브 연결 |

- 서브넷 위치 차이(공식 문서): AWS의 서브넷은 **하나의 가용 영역**에 묶이고, Azure의 서브넷은 **리전 전체 가용 영역에 걸칩니다.**

# 5. 스토리지

| AWS | Azure | 한 줄 비교 |
|---|---|---|
| S3 | Blob Storage | 객체 스토리지 |
| EBS | Managed Disks | VM용 블록 스토리지 (스토리지 계정과 별개) |
| EFS, FSx | Azure Files | SMB/NFS 공유 스토리지 |
| DynamoDB 등 | Table Storage | NoSQL 키/속성 저장소 |
| SQS 등 | Queue Storage | 메시지 큐. 기본적인 작업 큐는 Queue Storage, 순서·주제 구독 같은 기능이 필요하면 Service Bus (공식 비교 문서) |
| Glacier | Blob 아카이브/콜드 티어 | 아카이브 (아래 참고) |
| Storage Gateway | Data Box Gateway, Azure File Sync | 하이브리드 스토리지 |
| Snowball | Data Box | 오프라인 대용량 전송 |
| S3 ACL, 버킷 정책 | Azure Storage 방화벽, SAS, RBAC | 접근 제어 방식이 다름 |

- Glacier는 하나로 매핑되지 않습니다. 공식 문서 기준 Azure **archive** 티어는 Glacier Flexible Retrieval과 Deep Archive에 해당하고, **cold** 티어는 Glacier Instant Retrieval에 해당합니다.
- Snowball Edge는 신규 고객에게 닫혀 있다고 공식 문서가 명시합니다. (Snowball을 새로 쓰기 전에 현재 상태를 확인해야 합니다)

# 6. 코드형 인프라(IaC)와 CLI

| 구분 | AWS | Azure |
|---|---|---|
| 선언형 IaC | CloudFormation, CDK | ARM 템플릿, **Bicep** |
| CLI | **AWS CLI**, AWS Tools for PowerShell | Azure CLI, Azure PowerShell |
| 브라우저 셸 | CloudShell | Cloud Shell |
| 자동화 | Systems Manager | Automation |
| 범용 IaC | Terraform, Ansible 등 클라우드 공통 도구 | 동일 |

- "AWS는 자체 도구가 없고 Azure만 Azure CLI가 있다"고 알기 쉬운데, 공식 대응표에는 **AWS CLI와 CloudFormation이 있습니다.**
- BGP는 **Border Gateway Protocol**의 약자입니다. (일반 지식)

# 7. 주의점

- 한 서비스가 여러 서비스로 쪼개지거나(Route 53, Glacier), 대응 서비스가 없는 경우(Lightsail)가 있습니다.
- AWS Lightsail, Beanstalk 같은 단순 호스팅 서비스는 제품 정책이 바뀔 수 있어 현재 상태를 확인한 뒤 사용합니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 계정 계층 대응(Subscription ≈ AWS 계정, Tenant 중앙 관리) | 공식 문서 | 계정·조직 구조 비교 (직접 테스트 아님) |
| 컴퓨트·네트워크·스토리지 대응표 | 공식 문서 | 각 비교 문서 (직접 테스트 아님) |
| 서브넷 위치 차이, Glacier 티어 대응, Snowball Edge 신규 고객 제한 | 공식 문서 | 네트워킹, 스토리지 비교 |
| AWS CLI, CloudFormation 존재 | 공식 문서 | 서비스 대응표 |
| 서비스 설명(EC2, Lambda, ELB 등) | 내가 아는 내용 | 이해한 대로 요약한 것이며 공식 문서로 서비스마다 확인하지는 못함 |
| SQS ↔ Queue Storage, Service Bus | 공식 문서 | Azure for AWS professionals의 메시징 비교 |
| Lambda ↔ Functions, BGP 표기 | 일반 지식 | 공식 문서로 확인하지 못함 (확인 필요) |

# 한 줄 정리

AWS 계정은 Azure Subscription, OU는 Management Group, VPC는 VNet, S3는 Blob, EBS는 Managed Disks처럼 짝지어 이해하되, Route 53과 Glacier처럼 일대일이 아닌 경우와 AWS CLI 같은 도구는 헷갈리기 쉬우니 공식 대응표로 확인합니다.

# 🔗 참고
- [Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/services)
- [계정·조직 구조 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/accounts)
- [컴퓨트 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/compute)
- [네트워킹 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/networking)
- [스토리지 비교](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/storage)
