---
title:  "[DE/레퍼런스] Databricks 네트워크의 세 연결 지점 (Inbound / Classic / Outbound)"
excerpt: "사용자→Databricks, Control plane↔Classic compute, Serverless→내 리소스로 나눠 보안하는 방식"

categories:
  - Network
tags:
  - [Reference, Databricks, Networking, Inbound, Outbound]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-network-inbound-outbound/

date: 2026-12-02
last_modified_at: 2026-12-29
---

레퍼런스 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[Databricks: Networking](https://docs.databricks.com/aws/en/security/network/)    
[Databricks: Network reference architecture overview](https://docs.databricks.com/aws/en/security/network/deployment-architecture/)
{: .notice--warning}

# 1. 한 줄 정의
Databricks 네트워크는 **세 연결 지점**으로 나뉘며 **각각 독립적으로 보안**합니다. (공식 문서)

| 번호 | 연결 | 문서 용어 | 주요 수단 |
|---|---|---|---|
| ① | 사용자·애플리케이션 → Databricks | **Inbound** | IP access list, context-based ingress control, 프런트엔드 PrivateLink |
| ② | Control plane ↔ Classic compute plane | **Classic** | SCC, 고객 관리형 VPC, 백엔드 PrivateLink |
| ③ | Serverless compute plane → 내 리소스 | **Outbound** | 서버리스 egress 제어, NCC, 서버리스 PrivateLink |

# 2. 문서의 3단계 아키텍처
**Managed security**(기본) → **Hardened connectivity**(ingress·egress 강화) → **Isolated environment**(모두 프라이빗).

# 3. 주의
- **방향 용어는 문서 용례를 기준**으로 읽습니다. ①은 "사용자에서 Databricks로 들어옴", ③은 "서버리스에서 내 쪽으로 나감"입니다.
- IP access list와 프런트엔드 PrivateLink는 **Enterprise**, context-based ingress는 **Premium 이상**에서 씁니다.
- 2026-12-17 이후 만든 계정은 상용 리전의 Enterprise에서 **네트워크 통제를 설정하지 않으면 API 접근이 기본으로 거부**됩니다. 기존 계정에는 2027-03-15부터 적용됩니다. (공식 문서)
- 기본적으로 사용자는 **어떤 IP에서든** 접속할 수 있습니다.

# 4. 한 줄 정리
- **① 사용자→Databricks(Inbound), ② Control↔Classic, ③ Serverless→내 리소스(Outbound)** 를 따로 보안한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 세 연결 지점의 정의와 3단계 아키텍처 | 공식 문서 | Networking, Network reference architecture overview (직접 테스트 아님) |
| 요금제 조건, 신규 계정의 API 접근 기본 거부 | 공식 문서 | Databricks 네트워크 문서, 릴리스 노트 (직접 테스트 아님) |

# 관련 용어
[컴퓨트 플레인(Classic vs Serverless)](/dataengineering/term-compute-plane/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/), [NCC](/dataengineering/term-ncc/), [고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/)

## 🔗 참고
- [Databricks: Networking](https://docs.databricks.com/aws/en/security/network/)
- [Databricks: Network reference architecture overview](https://docs.databricks.com/aws/en/security/network/deployment-architecture/)
