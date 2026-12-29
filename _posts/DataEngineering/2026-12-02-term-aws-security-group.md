---
title:  "[DE/용어] 보안 그룹 (Security group)"
excerpt: "리소스에 연결해 허용 트래픽을 제어하는 AWS의 가상 방화벽"

categories:
  - AWS
tags:
  - [Glossary, Security Group, Networking]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-aws-security-group/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[AWS: Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)    
[Databricks: Customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
{: .notice--warning}

# 1. 한 줄 정의
**보안 그룹**은 연결된 리소스(예: EC2)로 **들어오고 나가는 허용 트래픽을 제어하는 가상 방화벽**입니다. 규칙은 **인바운드(출발지·포트·프로토콜)** 와 **아웃바운드(목적지·포트·프로토콜)** 로 나뉩니다. VPC를 만들면 **기본 보안 그룹**이 함께 생깁니다. (AWS 문서)

# 2. Databricks에서
- 워크스페이스는 **보안 그룹 1~5개**가 필요합니다. 워크스페이스마다 **서브넷과 SG를 따로** 쓰는 것을 권장합니다.
- 필수 규칙: 같은 SG 간 **TCP/UDP 전체 허용**(내부 트래픽), egress **443, 3306, 53, 8443·8445, 8444** 등.
- 노드의 **호스트 방화벽**이 별도로 있어, 같은 VPC의 다른 클러스터·워크스페이스 트래픽은 SG가 허용해도 **차단**됩니다. VPC 밖에서 오는 트래픽에는 호스트 방화벽이 적용되지 않으므로 **내 SG와 route table로 제어**합니다.
- 백엔드 PrivateLink에서는 **클래식 컴퓨트용 SG와 PrivateLink endpoint용 SG를 분리**하는 것을 권장합니다.

# 3. 한 줄 정리
- **SG = 리소스 단위 가상 방화벽**이다. Databricks는 워크스페이스에 1~5개의 SG와 필수 포트 규칙을 요구한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 보안 그룹의 동작 | 공식 문서 | Security groups, Customer-managed VPC (직접 테스트 아님) |
| Databricks 워크스페이스의 규칙 요건 | 공식 문서 | Security groups, Customer-managed VPC (직접 테스트 아님) |

# 관련 용어
[고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/)

## 🔗 참고
- [AWS: Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Databricks: Customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
