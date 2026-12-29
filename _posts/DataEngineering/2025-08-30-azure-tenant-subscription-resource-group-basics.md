---
title:  "[DE/Azure] Tenant, Subscription, Resource Group부터 VNet, NSG, RBAC, Storage까지"
excerpt: "Azure 리소스 관리 계층(Tenant, Subscription, Resource Group, Resource)과 VNet, Subnet, NSG, RBAC, SKU, Storage 종류를 한 번에 정리"

categories:
  - Infra
tags:
  - [Azure, Resource Group, RBAC, Virtual Network, Storage Account]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/azure-tenant-subscription-resource-group-basics/

date: 2025-08-30
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Azure Resource Manager 개요](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)    
[Azure RBAC 개요](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)    
[Virtual Network 개요](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)    
[네트워크 보안 그룹](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)    
[Storage 소개](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- 이 글의 회사·카드 비유는 이해를 돕기 위한 **제 나름의 비유**이며 공식 정의와 다릅니다. 공식 정의는 각 절에 따로 적었습니다.
- 이 개념을 실제로 쓰는 사례는 [Automation Account와 Runbook, Python 패키지 업로드](/dataengineering/azure-automation-account-runbook-python-packages/) 글을 참고하세요.

# 1. 상황

Azure를 처음 쓰면 Tenant, Subscription, Resource Group, Resource가 한꺼번에 나와 무엇이 무엇을 담는지 헷갈립니다. 관리 계층과 네트워크·권한·스토리지 기본 용어를 한 번에 잡아 둡니다.

# 2. 리소스 관리 계층

| 계층 | 이해용 비유 | 설명 |
|---|---|---|
| Tenant | 회사 | 조직의 계정·인증을 담는 단위(Microsoft Entra 디렉터리) |
| Management Group | 사업부 묶음 | Subscription을 묶어 정책·권한을 한 번에 적용 |
| Subscription | 부서 카드 | 사용량 청구와 리소스 생성의 단위 |
| Resource Group | 프로젝트 | 같은 수명주기의 리소스를 담는 컨테이너 |
| Resource | 실제 자원 | VM, DB, Storage, VNet 등 |

- 공식 문서는 관리 범위를 **Management Group, Subscription, Resource Group, Resource** 네 단계로 설명하고, 하위 단계는 상위 단계의 설정(예: 정책)을 **상속**합니다.
- Resource Group은 수명주기를 같이 하는 리소스를 담습니다. 한 리소스는 **하나의 Resource Group에만** 속하고, 프로젝트가 끝나면 그룹을 삭제해 안의 리소스를 모두 지울 수 있습니다.
- Subscription별 비용은 해당 Subscription에서 확인합니다. (공식 문서로 직접 확인하지 못함, 확인 필요)
- Subscription은 **하나의 Tenant만 신뢰**하고, 한 Tenant는 여러 Subscription의 신뢰를 받을 수 있습니다. (공식 문서)

# 3. 네트워크·권한 용어

| 용어 | 설명 |
|---|---|
| VNet (Virtual Network) | Azure 리소스끼리, 인터넷·온프레미스와 안전하게 통신하기 위한 사설 네트워크 기본 단위 |
| Subnet | VNet을 용도별로 나눈 작은 네트워크 |
| NSG (Network Security Group) | 보안 규칙으로 리소스로 들어오고 나가는 트래픽을 허용·거부 |
| RBAC | 역할(Role)로 누가 어떤 리소스에 무엇을 할 수 있는지 정의 |
| SKU | 사양·요금 등급을 고르는 옵션 (공식 문서로 확인하지 못함, 확인 필요) |

- **NSG**: 저는 "누가(IP) 어떤 포트로 접근할 수 있는지"를 정하는 것으로 이해하고 있는데, 공식 문서도 규칙 단위로 인바운드·아웃바운드 트래픽을 허용·거부한다고 설명합니다.
- **RBAC**: 접근은 **보안 주체(사용자·그룹·서비스 주체·Managed Identity) + 역할 정의 + 범위(scope)** 로 이루어진 **역할 할당**으로 부여됩니다. 범위는 Management Group, Subscription, Resource Group, Resource 네 단계입니다. "읽기/쓰기/삭제"는 역할 정의가 담는 권한(action)의 예입니다.

# 4. Storage Account의 데이터 서비스

| 서비스 | 쉽게 풀어 쓰면 | 공식 문서 설명 |
|---|---|---|
| Blob | 이미지·동영상·백업 같은 비정형 파일을 그대로 저장 | 텍스트·바이너리 비정형 데이터를 대규모로 저장하는 객체 저장소 |
| File | 여러 서버가 공유 폴더처럼 접근(SMB) | 완전 관리형 파일 공유. SMB, NFS, REST로 접근 |
| Queue | 애플리케이션 간 비동기 메시지 전달 | 컴포넌트 간 비동기 메시지 큐잉 |
| Table | 스키마 없는 반정형 데이터를 빠르고 저렴하게 저장 | 스키마 없는 NoSQL 키/속성 저장소 |

- Table Storage는 많은 종류의 애플리케이션에서 접근이 빠르고 비용 효율적이며, 같은 양의 데이터라면 보통 기존 SQL보다 저렴하다고 공식 문서가 설명합니다.

# 5. 주의점

- Resource Group 삭제는 안의 리소스를 모두 지우므로, 수명주기가 다른 리소스는 다른 그룹에 둡니다. 실수 방지에는 리소스 잠금(lock)이 있습니다.
- 비유는 입문용입니다. 실제 설계에서는 Tenant(인증), Subscription(청구·한도), Resource Group(수명주기)의 역할이 다름을 기억합니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 관리 범위 4단계와 하위 상속, Resource Group 삭제 시 안의 리소스 삭제, 리소스는 하나의 그룹에만 속함 | 공식 문서 | Azure Resource Manager 개요 (직접 테스트 아님) |
| RBAC의 보안 주체·역할 정의·범위, 역할 할당 | 공식 문서 | Azure RBAC 개요 (직접 테스트 아님) |
| VNet, NSG 설명 | 공식 문서 | Virtual Network 개요, NSG 개요 (직접 테스트 아님) |
| Blob/File/Queue/Table 용도 | 공식 문서 | Storage 소개 (직접 테스트 아님) |
| 회사·카드·프로젝트 비유 | 제 나름의 비유 | 비유이며 공식 정의 아님 |
| Tenant와 Subscription의 신뢰 관계, Table Storage의 비용·속도 | 공식 문서 | Microsoft Entra, Azure Table Storage 문서 |
| Subscription 비용 확인, SKU 정의 | 내가 아는 내용 | 공식 문서로는 확인하지 못함 (확인 필요) |

# 한 줄 정리

Tenant가 조직, Subscription이 청구 단위, Resource Group이 수명주기 단위이며, 그 안의 Resource는 VNet·NSG로 네트워크를, RBAC로 권한을 통제합니다.

# 🔗 참고
- [Azure Resource Manager 개요](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure RBAC 개요](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Virtual Network 개요](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [네트워크 보안 그룹](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Storage 소개](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction)
