---
title:  "[DE/용어] 고객 관리형 VPC (Customer-managed VPC)"
excerpt: "Databricks가 만들어 주는 VPC 대신 내가 만든 VPC에 클래식 클러스터를 띄우는 방식과 요구사항"

categories:
  - Network
tags:
  - [Glossary, Databricks, AWS, VPC, Networking]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-customer-managed-vpc/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[Configure a customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
{: .notice--warning}

# 1. 한 줄 정의
**고객 관리형 VPC**는 Databricks가 만들고 관리하는 기본 VPC 대신 **내 AWS 계정에 직접 만든 VPC**에 클래식 클러스터를 띄우는 방식입니다. **워크스페이스를 처음 만들 때** 지정해야 하고, 기존 Databricks 관리형 VPC 워크스페이스를 고객 관리형으로 바꿀 수는 없습니다. (고객 관리형 VPC끼리 이동은 가능) Databricks가 VPC를 만들어 주는 방식은 **앞으로 폐지될 예정**이라 새로 만들 때는 고객 관리형을 고릅니다. (공식 문서, 날짜는 미정)

# 2. 왜 쓰나 (공식 문서)
- **낮은 권한**: Databricks가 cross-account IAM 역할로 요구하는 권한이 줄어듦
- **네트워크 운영 단순화**: 기본 /16 대신 **작은 서브넷**, 복잡한 VPC peering 회피
- **VPC 통합**: 여러 워크스페이스가 **하나의 VPC 공유** 가능
- **외부 접속 제한**: egress 방화벽·프록시로 허용 목록만 허용
- **PrivateLink 전제**: 프런트엔드·백엔드 PrivateLink는 **고객 관리형 VPC 필수** (서버리스 전용 워크스페이스, 서버리스 PrivateLink는 불필요)

# 3. 핵심 요구사항

| 항목 | 내용 |
|---|---|
| 서브넷 | 워크스페이스당 **최소 2개, 서로 다른 AZ**, **private**, 넷마스크 **/17~/26** |
| IP | 노드당 **2개**(관리 1, Spark 1) |
| 외부 접속 | **NAT gateway + IGW**(또는 고객 관리 장비). NAT는 **전용 서브넷**, route table의 `0.0.0.0/0`이 NAT·프록시 장비를 향함 |
| DNS | **DNS hostnames, DNS resolution** 모두 활성화 |
| Security group | **1~5개**. 같은 SG 간 전체 허용 + 443, 3306(레거시 Hive), 53, 8443·8445, 8444 등 egress |
| Network ACL | 트래픽을 **deny하면 안 됨** |
| 등록 | VPC ID·서브넷 ID·SG ID를 **network configuration**으로 등록 (**워크스페이스 간 재사용 불가**) |

# 4. 한 줄 정리
- **내가 만든 VPC에 클래식 클러스터를 띄우는 방식**이며, 서브넷 2개(다른 AZ)·NAT·DNS·SG 규칙을 내가 책임진다. PrivateLink의 전제 조건이다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 지정 시점, 장점, 서브넷과 보안 그룹 요건 | 공식 문서 | Configure a customer-managed VPC (직접 테스트 아님) |
| Databricks 관리형 VPC 생성 방식의 폐지 예정 | 공식 문서 | Databricks 릴리스 노트 (직접 테스트 아님) |

# 관련 용어
[AWS 서브넷·가용 영역](/dataengineering/term-aws-subnet-availability-zone/), [AWS 라우팅과 게이트웨이](/dataengineering/term-aws-routing-gateways/), [보안 그룹](/dataengineering/term-aws-security-group/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/)

## 🔗 참고
- [Configure a customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
