---
title:  "[DE/용어] VPC 엔드포인트와 PrivateLink"
excerpt: "인터넷·NAT 없이 VPC를 서비스에 사설로 연결하는 방법과 Databricks에서의 쓰임"

categories:
  - AWS
tags:
  - [Glossary, PrivateLink, VPC Endpoint, Databricks]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-aws-vpc-endpoint-privatelink/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[AWS: What is AWS PrivateLink?](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)    
[AWS: Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/userguide/vpce-gateway.html)    
[Databricks: Classic private connectivity](https://docs.databricks.com/aws/en/security/network/classic/privatelink)
{: .notice--warning}

# 1. 한 줄 정의

| 종류 | 정의 (AWS 문서) |
|---|---|
| **AWS PrivateLink** | VPC를 서비스·리소스에 **마치 VPC 안에 있는 것처럼 사설로 연결**하는 기술. **IGW, NAT, 공인 IP, Direct Connect, VPN 불필요** |
| **Interface endpoint** | PrivateLink 기반 VPC endpoint |
| **Gateway endpoint** | **S3·DynamoDB**에 IGW/NAT 없이 연결. **PrivateLink를 쓰지 않음**, **추가 비용 없음** |

# 2. Databricks에서의 쓰임

| 용도 | 내용 |
|---|---|
| 프런트엔드 PrivateLink | 사용자 → Control plane을 공용 IP 없이 |
| **백엔드 PrivateLink** | Classic compute → Control plane. **endpoint 2개**: **SCC relay용**, **워크스페이스(REST API)용** |
| AWS 서비스 접근 | **S3 gateway endpoint**, **STS·Kinesis interface endpoint** |
| 서버리스 PrivateLink | 서버리스 → 내 리소스. **NCC의 private endpoint 규칙** |

- 백엔드 PrivateLink는 **고객 관리형 VPC 필수**. endpoint는 계정 콘솔에 **registration으로 등록**(**수정 불가**), **리전은 워크스페이스와 일치**.
- **Option 1(권장)**: NAT+IGW 유지 + S3·STS·Kinesis endpoint(선택). **Option 2(에어갭)**: NAT·IGW 제거 + 세 endpoint **필수**.
- 검증: 노트북에서 워크스페이스 호스트가 **VPC endpoint의 사설 IP로 해석**되는지 확인. 공용 주소면 DNS 설정이 틀린 것입니다.

# 3. 한 줄 정리
- **PrivateLink는 인터넷을 거치지 않는 사설 연결**이다. S3는 gateway endpoint, STS·Kinesis·Databricks 연결은 interface endpoint로 만든다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| interface endpoint와 gateway endpoint | 공식 문서 | What is AWS PrivateLink?, Gateway endpoints, Classic private connectivity (직접 테스트 아님) |
| 클래식 PrivateLink의 endpoint 구성과 DNS 확인 | 공식 문서 | What is AWS PrivateLink?, Gateway endpoints, Classic private connectivity (직접 테스트 아님) |

# 관련 용어
[AWS 라우팅과 게이트웨이](/dataengineering/term-aws-routing-gateways/), [고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/), [NCC](/dataengineering/term-ncc/), [STS와 Cross-account 역할](/dataengineering/term-aws-sts-cross-account-role/)

## 🔗 참고
- [AWS: What is AWS PrivateLink?](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [AWS: Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/userguide/vpce-gateway.html)
- [Databricks: Classic private connectivity](https://docs.databricks.com/aws/en/security/network/classic/privatelink)
