---
title:  "[DE/Azure Bicep] VS Code에서 Bicep 설치하고 배포하기"
excerpt: "Azure 리소스를 코드로 배포하는 Bicep의 개념과 VS Code 확장 설치, 에디터에서 배포하는 흐름"

categories:
  - Infra
tags:
  - [Azure, Bicep, Infrastructure as Code, VS Code]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/azure-bicep-vscode-deploy/

date: 2025-08-30
last_modified_at: 2026-12-24
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Bicep란?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)    
[Bicep 도구 설치](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install)    
[Visual Studio Code로 Bicep 배포](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-vscode)
{: .notice--warning}

# 0. 이 글을 읽기 전에

Resource Group, Subscription 같은 용어는 [Tenant, Subscription, Resource Group 기초](/dataengineering/azure-tenant-subscription-resource-group-basics/) 글을 먼저 보면 편합니다.

# 1. 상황

포털에서 클릭으로 만든 리소스는 같은 구성을 다시 만들기 어렵습니다. 선언형 코드로 배포하면 같은 구성을 반복해서 만들 수 있습니다.

# 2. Bicep란

- Azure 전용 **IaC(코드형 인프라) 언어**입니다. 원하는 리소스를 선언형 파일로 적으면 Azure Resource Manager가 순서에 맞게 생성·갱신합니다.
- 상태 파일을 따로 관리하지 않고, 새 리소스 타입과 API 버전을 바로 쓸 수 있다고 공식 문서가 설명합니다.
- ARM 템플릿(JSON)과 같은 선언형 계열이며, Bicep는 더 간결한 문법을 제공합니다.

# 3. 사용 순서

## 3-1. VS Code 설치

- VS Code가 꼭 필요한 것은 아니지만 문서가 권장하는 에디터입니다. (Visual Studio도 가능)
- 리소스를 편하게 확인하려면 Azure Resources 확장(`ms-azuretools.vscode-azureresourcegroups`)도 설치합니다. (확인 필요)

## 3-2. Bicep 확장 설치

확장 탭에서 `bicep`을 검색해 설치합니다. `.bicep` 파일을 열었을 때 우측 하단 언어 모드가 Bicep로 바뀌면 설치된 것입니다. 확장은 자체 언어 서버를 포함해, Azure CLI가 쓰는 Bicep CLI와 버전이 다를 수 있습니다.

## 3-3. VS Code에서 배포

`.bicep` 파일을 에디터에서 바로 배포할 수 있습니다(배포 대상 Resource Group 등을 선택). 상세 단계는 공식 문서 "Visual Studio Code로 Bicep 배포"를 참고하세요.

# 4. 주의점

- 배포 방식으로 Azure CLI도 쓸 수 있고, Azure CLI는 필요할 때 Bicep CLI를 자동 설치합니다(버전 2.20.0 이상 필요).
- 배포 전에 대상 Subscription과 Resource Group을 확인합니다. Resource Group 삭제는 안의 리소스를 모두 삭제합니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Bicep는 Azure의 선언형 IaC 언어, 상태 파일 불필요 | 공식 문서 | Bicep 개요 (직접 테스트 아님) |
| VS Code 확장 설치와 확인 방법, Azure CLI 2.20.0 이상 | 공식 문서 | Bicep 도구 설치 (직접 테스트 아님) |
| VS Code가 권장 에디터이며 에디터에서 배포 가능 | 공식 문서 + 내가 아는 내용 | 배포 절차의 실제 실행 결과는 기록 없음 |
| Azure Resources 확장 설치 | 내가 아는 내용 | 문서로는 확인하지 못함 (확인 필요) |

# 한 줄 정리

Bicep는 Azure 리소스를 선언형 코드로 배포하는 언어이고, VS Code에 Bicep 확장을 설치하면 에디터에서 바로 검증·배포할 수 있습니다.

# 🔗 참고
- [Bicep란?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [Bicep 도구 설치](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install)
- [Visual Studio Code로 Bicep 배포](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-vscode)
