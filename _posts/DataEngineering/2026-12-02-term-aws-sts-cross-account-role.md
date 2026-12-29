---
title:  "[DE/용어] STS와 Cross-account IAM 역할"
excerpt: "STS는 임시 자격 증명을 발급하는 AWS 서비스. Databricks는 cross-account 역할로 내 계정에 컴퓨트를 띄움"

categories:
  - AWS
tags:
  - [Glossary, STS, IAM, Databricks]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-aws-sts-cross-account-role/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[AWS: Temporary security credentials (STS)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)    
[Databricks: Create a workspace](https://docs.databricks.com/aws/en/admin/account-settings-e2/credentials)
{: .notice--warning}

# 1. 한 줄 정의
**AWS STS(Security Token Service)** 는 신뢰하는 사용자에게 **짧은 수명의 임시 보안 자격 증명**을 발급하는 서비스입니다. 몇 분~몇 시간만 유효하고 **만료되면 AWS가 더 이상 인식하지 않습니다.** (AWS 문서)

# 2. Databricks에서

| 항목 | 내용 (공식 문서) |
|---|---|
| **Cross-account IAM 역할** | 내 AWS 계정에 만드는 역할. **신뢰 대상은 Databricks의 AWS 계정**, **External ID는 내 Databricks 계정 ID** |
| **Credential configuration** | 이 역할로 **Databricks가 내 AWS 계정에 컴퓨트 리소스를 띄울 권한**을 얻음 |
| 네트워크 요건 | 고객 관리형 VPC의 워크스페이스는 **STS에 닿아야 함**: 전역 `sts.amazonaws.com:443` 허용, 리전 URL은 **STS interface endpoint** 권장 (`com.amazonaws.<region>.sts`) |

- 역할을 **맡을 때(assume)** STS가 쓰이는 것은 AWS 일반 동작에서의 해석입니다. **클러스터 서브넷의 STS 접근 이유**는 Databricks 문서에 서술이 없습니다. (미확인)
- Unity Catalog의 Storage Credential(IAM 역할 + External ID + self-assuming)도 같은 계열 개념입니다.

# 3. 한 줄 정리
- **STS = 임시 자격 증명 발급**. Databricks는 **cross-account 역할 + External ID**로 내 계정에 접근하고, VPC는 **STS endpoint**로 닿을 수 있어야 한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 임시 자격 증명과 cross-account 역할 | 공식 문서 | Temporary security credentials (STS), Create a workspace (직접 테스트 아님) |
| Databricks의 워크스페이스 생성 요건 | 공식 문서 | Temporary security credentials (STS), Create a workspace (직접 테스트 아님) |
| 클러스터 서브넷이 STS에 닿아야 하는 이유 | 확인하지 못함 | 문서에 서술 없음 |

# 관련 용어
[Storage Credential](/dataengineering/term-storage-credential/), [External Location](/dataengineering/term-external-location/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/)

## 🔗 참고
- [AWS: Temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
- [Databricks: Create a workspace (credential configuration)](https://docs.databricks.com/aws/en/admin/account-settings-e2/credentials)
