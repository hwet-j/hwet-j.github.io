---
title:  "[DE/Azure Databricks] Private Link로 워크스페이스 배포하기: 구성요소와 접속 확인"
excerpt: "Azure Databricks를 VNet 주입과 Frontend/Backend Private Link로 배포할 때 필요한 NSG, Route Table, VNet, Access Connector, Workspace 구성요소와 외부 차단 후 접속 확인, 스토리지 연결 순서"

categories:
  - Network
tags:
  - [Azure, Azure Databricks, PrivateLink, VNet Injection, Access Connector, Unity Catalog]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/azure-databricks-private-link-deploy-overview/

date: 2026-12-11
last_modified_at: 2026-12-24
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Azure Databricks Private Link 개요](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link)    
[Classic compute plane Private Link (back-end)](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard)    
[Inbound Private Link (front-end)](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)    
[Managed identity로 Unity Catalog 스토리지 연결](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- Azure 리소스 계층(Resource Group 등)은 [Azure 기초 글](/dataengineering/azure-tenant-subscription-resource-group-basics/)을 참고하세요.
- Storage Credential과 External Location은 [Storage Credential](/dataengineering/term-storage-credential/), [External Location](/dataengineering/term-external-location/) 글을 참고하세요.
- Compute plane 개념은 [Compute Plane](/dataengineering/term-compute-plane/) 글을 참고하세요.

# 1. 상황

Azure Databricks 워크스페이스를 Private Link로 배포하고 인터넷 접속은 막으려 합니다. 필요한 Azure 리소스가 많아 약어와 역할이 헷갈립니다.

# 2. 구성요소 약어

| 약어 | 풀네임 | 역할 |
|---|---|---|
| RG | Resource Group | 리소스를 담는 컨테이너 |
| VNet | Virtual Network | 워크스페이스 컴퓨트가 배포되는 사설 네트워크 |
| NSG | Network Security Group | 서브넷 트래픽 허용·거부 규칙 |
| RT | Route Table | 서브넷 트래픽 경로 지정 |
| WS | Workspace (Databricks) | Databricks 워크스페이스 |
| BPL | Backend Private Link | 컴퓨트(classic compute plane) → 컨트롤 플레인 사설 연결 |
| FPL | Frontend Private Link | 사용자 → 워크스페이스 사설 연결 |
| ACSC | Access Connector for Azure Databricks | Unity Catalog가 스토리지에 접근할 때 쓰는 Managed Identity 연결 리소스 |

- 공식 문서의 용어로는 **Inbound(front-end)** 가 FPL, **Classic(back-end)** 이 BPL에 해당합니다.
- 워크스페이스를 만들면 Databricks가 **managed resource group**을 따로 만듭니다. 이름에 `managed` 접두사를 붙이길 권장합니다(공식 문서).

# 3. 연결 유형 (공식 문서)

| 유형 | 보호 대상 | 필요한 private endpoint |
|---|---|---|
| Inbound (front-end) | 사용자 → 워크스페이스·계정 콘솔 | `databricks_ui_api`, `browser_authentication` 등 |
| Classic (back-end) | classic 컴퓨트 → 컨트롤 플레인 | `databricks_ui_api` (워크스페이스 VNet) |
| Outbound (serverless) | 서버리스 컴퓨트 → 고객 Azure 리소스 | NCC private endpoint |

- Back-end Private Link는 Premium 플랜, **VNet injection**, Secure cluster connectivity(SCC) 환경이 전제입니다.
- front-end Private Link로 브라우저 SSO를 쓰려면 `browser_authentication` 엔드포인트가 필요합니다. Azure 리전·private DNS zone당 하나만 둘 수 있습니다.
- 완전 격리하려면 front-end, back-end, browser auth, NCC를 모두 구성합니다. 이 경우 workspace의 public network access를 끄고, NSG 규칙은 `NoAzureDatabricksRules`를 선택합니다(공식 문서의 조합 표 기준).

# 4. 배포 순서 (공식 문서의 신규 워크스페이스 절차 요약)

1. Resource Group 생성 (VNet과 같은 리전)
2. 고객 관리 VNet 생성(예: `10.10.0.0/16`)과 private endpoint 전용 서브넷
3. Databricks 워크스페이스 생성: SCC 사용, 자체 VNet(VNet injection), 워커용 서브넷 두 개
4. private endpoint 생성(`databricks_ui_api`) 및 private DNS zone 연결
5. (front-end 사용 시) transit VNet의 private endpoint와 browser auth 구성

NSG와 Route Table은 워크스페이스 서브넷에 연결합니다. 세부 값은 문서 절차를 따르세요.

# 5. 접속 확인: 공인 IP와 사설 IP

배포 후 이렇게 확인했습니다.

- 외부 접속을 차단한 상태에서 **인터넷으로** 워크스페이스에 접속하면 차단됩니다. 이때 워크스페이스 호스트가 공인 IP 대역(예: `20.x`)으로 해석됩니다.
- **VNet 안(또는 사설 경로)** 에서 접속하면 사설 IP(`10.x`)로 해석됩니다.

이는 사설 DNS zone이 사설 IP로 해석되는지 보는 방법으로 이해됩니다. (이 해석과 DNS 동작 설명은 공식 문서로 확인하지 못했습니다. 확인 필요)

# 6. 스토리지 연결 (Unity Catalog)

VNet 안의 VM에서 Databricks로 작업해 만들어 둔 스토리지 컨테이너 경로에 연결합니다.

1. 스토리지 계정 `dfs` 대상 private endpoint와 DNS(`privatelink.dfs.core.windows.net`)를 구성합니다. 해당 private DNS zone 레코드를 확인했습니다. (구성 세부는 확인 필요)
2. **Access Connector**를 만들고, 기본 시스템 할당 Managed Identity에 스토리지 계정 권한(문서상 Owner 또는 User Access Administrator가 부여)을 줍니다.
3. Databricks에서 **Storage Credential**(Access Connector 사용)과 **External Location**을 만듭니다.
4. 경로 형식 예: `abfss://<container>@<storage-account>.dfs.core.windows.net/<directory>`

# 7. 주의점

- 워크스페이스 network access를 끄면 인터넷에서는 보이지 않으므로, 접속용 경로(VPN, VM, transit VNet)를 먼저 준비합니다.
- `browser_authentication`은 리전별 하나이므로, 운영 환경에서는 전용 web auth 워크스페이스를 두라고 문서가 권고합니다.
- 서버리스에서 스토리지로 가는 경로는 BPL이 아니라 NCC private endpoint로 구성합니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| front-end, back-end, serverless 3가지 Private Link 유형과 필요한 엔드포인트 | 공식 문서 | Private Link 개요 (직접 테스트 아님) |
| back-end 전제(Premium, VNet injection, SCC), 신규 배포 절차 | 공식 문서 | Classic Private Link 문서 (직접 테스트 아님) |
| `browser_authentication`은 리전·DNS zone당 하나 | 공식 문서 | Private Link 개요 (직접 테스트 아님) |
| Access Connector와 Managed Identity로 UC 스토리지 연결 | 공식 문서 | Managed identity 문서 (직접 테스트 아님) |
| 외부 차단 시 인터넷 접속은 막히고 공인 `20.x`/사설 `10.x`로 구분됨 | 직접 확인 | 배포 후 확인한 관찰. 환경·절차 상세는 따로 기록해 두지 않았습니다 |
| 약어 목록과 스토리지 연결 순서 | 업무 경험 | 용어만 공식 문서와 대조함 |
| DNS 동작 해석 | 추정 | 공식 문서로 확인하지 못함 (확인 필요) |

# 한 줄 정리

Private Link 배포는 VNet, NSG, Route Table, Workspace에 FPL(사용자 접속)과 BPL(컴퓨트→컨트롤 플레인)을 더하는 작업이고, 스토리지는 Access Connector, Storage Credential, External Location 순으로 연결합니다.

# 🔗 참고
- [Azure Databricks Private Link 개요](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link)
- [Classic compute plane Private Link](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard)
- [Inbound Private Link](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)
- [Managed identity로 UC 스토리지 연결](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities)
