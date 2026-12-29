---
title:  "[DE/용어] AWS VPC, 서브넷, 가용 영역 (AZ)"
excerpt: "VPC는 가상 네트워크, 서브넷은 그 안의 IP 범위, AZ는 리전 안의 격리된 위치"

categories:
  - AWS
tags:
  - [Glossary, VPC, Subnet, Networking]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-aws-subnet-availability-zone/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[AWS: What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)    
[AWS: Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)    
[AWS: Regions and Availability Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
{: .notice--warning}

# 1. 한 줄 정의

| 용어 | 정의 (AWS 문서) |
|---|---|
| **VPC** | AWS 리소스를 띄우는 **논리적으로 격리된 가상 네트워크**. 데이터센터의 전통적 네트워크와 비슷 |
| **Region** | 지리적으로 분리된 지역 |
| **AZ(가용 영역)** | **Region 안의 격리된 여러 위치** |
| **Subnet** | VPC 안의 **IP 주소 범위**. 이 안에 EC2 등을 만듦 |
| **Public subnet** | **인터넷 게이트웨이로 가는 직접 경로**가 있는 서브넷 |
| **Private subnet** | 인터넷 게이트웨이로의 **직접 경로가 없는** 서브넷 |

# 2. 포함 관계
```
Region ─ VPC ─ Subnet A (AZ-a) ─ EC2 ...
              └ Subnet B (AZ-b) ─ EC2 ...
```
- 서브넷 하나는 **하나의 AZ**에 속합니다. 그래서 가용성을 위해 **서로 다른 AZ에 서브넷을 여러 개** 둡니다. (AWS 공식 문서)

# 3. Databricks와의 관계
- 클래식 워크스페이스는 **서로 다른 AZ의 private 서브넷 최소 2개**가 필요하고 서브넷은 **/17~/26**입니다.
- AWS 문서는 보안을 위해 **private 서브넷 사용을 권장**합니다.

# 4. 한 줄 정리
- **VPC(네트워크) ⊃ 서브넷(IP 범위, 한 AZ에 속함)**. Databricks 클래식은 **다른 AZ의 private 서브넷 2개 이상**이 필요하다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 서브넷은 하나의 AZ에 속함 | 공식 문서 | What is Amazon VPC?, Subnets, Regions and Availability Zones (직접 테스트 아님) |
| Databricks는 서로 다른 AZ의 서브넷이 2개 이상 필요 | 공식 문서 | What is Amazon VPC?, Subnets, Regions and Availability Zones (직접 테스트 아님) |

# 관련 용어
[고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/), [AWS 라우팅과 게이트웨이](/dataengineering/term-aws-routing-gateways/)

## 🔗 참고
- [AWS: What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS: Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [AWS: Regions and Availability Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
