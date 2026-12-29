---
title:  "[DE/용어] AWS 라우팅과 게이트웨이 (Route table, IGW, NAT gateway)"
excerpt: "트래픽 경로를 정하는 route table과, 인터넷 출입을 담당하는 IGW·NAT gateway의 차이"

categories:
  - AWS
tags:
  - [Glossary, Networking, NAT, Route Table]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-aws-routing-gateways/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[AWS: Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)    
[AWS: Internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)    
[AWS: NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
{: .notice--warning}

# 1. 한 줄 정의

| 용어 | 정의 (AWS 문서) |
|---|---|
| **Route table** | VPC의 "트래픽 컨트롤러". 서브넷·게이트웨이의 트래픽이 **어디로 갈지** 정하는 **route(규칙)** 모음. route = **목적지(CIDR/prefix list) + 대상(target)** |
| **Internet gateway** | VPC와 **인터넷 사이 통신**을 가능하게 하는 수평 확장·고가용성 VPC 구성요소 |
| **NAT gateway** | **private subnet의 인스턴스가 VPC 밖으로 나가게** 하되 **밖에서 먼저 접속하지 못하게** 하는 서비스 |

# 2. 함께 쓰는 모양 (공식 문서 요소의 조합)
```
private subnet (클러스터)  ──route 0.0.0.0/0──▶  NAT gateway (public subnet)
NAT gateway               ──route 0.0.0.0/0──▶  Internet gateway ──▶ 인터넷
```
- **zonal(기존 방식) public NAT gateway는 public subnet에 만들고 Elastic IP가 필요**하며, 트래픽은 IGW로 보냅니다. **regional NAT gateway**는 public subnet 없이 VPC 단위로 만들고 여러 AZ로 확장됩니다. (AWS 문서)
- `0.0.0.0/0`은 "모든 목적지"(quad-zero)입니다. Databricks 문서는 워크스페이스 서브넷의 `0.0.0.0/0`이 **NAT gateway 또는 프록시 장비**를 향해야 한다고 요구합니다.

# 3. "Gateway" 세 가지 비교

| 이름 | 방향 | 용도 |
|---|---|---|
| Internet gateway | VPC ↔ 인터넷 | 퍼블릭 서브넷의 인터넷 출입구 |
| NAT gateway | private → 인터넷 (나가기만) | 프라이빗 노드의 외부 접근 |
| Gateway VPC endpoint (S3 등) | VPC → S3/DynamoDB | IGW·NAT 없이 AWS 내부 경로 |

# 4. 한 줄 정리
- **route table이 경로를 정하고, 프라이빗 노드는 NAT gateway를 거쳐 IGW로 나간다.** NAT는 "나가기만", IGW는 "양방향 출입구"다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 라우트 테이블, IGW, NAT gateway(zonal·regional)의 역할 | 공식 문서 | AWS Route tables, Internet gateway, NAT gateways (직접 테스트 아님) |
| 함께 쓰는 모양 | 추정/해석 | 문서 요소를 조합한 그림 |

# 관련 용어
[AWS 서브넷·가용 영역](/dataengineering/term-aws-subnet-availability-zone/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/), [고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/)

## 🔗 참고
- [AWS: Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [AWS: Internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [AWS: NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
