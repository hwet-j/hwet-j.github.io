---
title:  "[DE/Architecture] Databricks on AWS 구조 이해하기: Control plane과 Compute plane부터 VPC와 PrivateLink까지"
excerpt: "Databricks와 AWS가 어떻게 나뉘어 있는지, 클러스터가 어느 네트워크에서 돌고 어디로 통신하는지를 VPC·서브넷·NAT·엔드포인트·STS·Kinesis·SCIM·SSO·Unity Catalog 순서로 초보자 눈높이에서 정리"

categories:
  - Infra
tags:
  - [Databricks, AWS, Networking, Architecture, VPC, PrivateLink, Unity Catalog]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-aws-architecture-network-basics/

date: 2026-12-02
last_modified_at: 2026-12-28
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture) ·
[Networking](https://docs.databricks.com/aws/en/security/network/) ·
[Network reference architecture overview](https://docs.databricks.com/aws/en/security/network/deployment-architecture/) ·
[Classic compute plane networking](https://docs.databricks.com/aws/en/security/network/classic/) ·
[Configure a customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc) ·
[Classic private connectivity (PrivateLink)](https://docs.databricks.com/aws/en/security/network/classic/privatelink) ·
[Serverless compute plane networking](https://docs.databricks.com/aws/en/security/network/serverless-network-security/) ·
[Create a workspace (credential configuration)](https://docs.databricks.com/aws/en/admin/account-settings-e2/credentials) ·
[SCIM](https://docs.databricks.com/aws/en/admin/users-groups/scim/) ·
[SSO](https://docs.databricks.com/aws/en/security/auth/single-sign-on/) ·
[Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/) ·
[AWS VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
{: .notice--warning}

> 이 글은 **네트워크·아키텍처 경험이 적은 독자**를 위한 입문 정리입니다.    
> 모든 내용은 **공식 문서(Databricks, AWS) 대조**이며 **직접 구축·측정한 테스트 결과는 없습니다.** 비유와 흐름 설명은 문서의 요소를 이어 붙인 **설명용 해석**이고 "해석"으로 표시했습니다. (11장 근거 표)    
> 참고한 Databricks 레퍼런스 아키텍처 페이지(`databricks-industry-solutions.github.io`)는 **13장**에서 따로 설명합니다. 이 페이지는 **네트워크 구조도가 아니라 업종별(항공) 데이터 플랫폼 구조도**라서, 이 글의 나머지(네트워크·계정 구조)와 **층이 다릅니다.**

# 1. 상황

Databricks와 AWS를 함께 쓰는 환경에서 일하는데, 다음 용어들이 한꺼번에 나와 구조가 그려지지 않습니다.

> Compute plane, Control plane, Serverless, Unity Catalog, Account Console, Subnet, AZ, NAT, Gateway, Route, Cluster, SCIM, SSO, Inbound, Outbound, VPC, EC2, Metastore, PrivateLink, Public, STS, Kinesis

이 글은 이 용어들을 **"누가 어느 계정에 두고, 무엇이 무엇과 통신하는가"** 라는 하나의 그림으로 묶습니다.

# 2. 한 장으로 보는 큰 그림

```
 [사용자 브라우저 / REST API / BI 도구]
          │  ① 사용자 → Databricks   (문서 용어: Inbound)
          ▼
 ┌────────────────────── Databricks 계정 (Databricks가 운영) ───────────────────────┐
 │  Control plane : 웹 UI, REST API, 노트북·Job 관리, 클러스터 관리 ...                 │
 │  Serverless compute plane : 서버리스 컴퓨트가 도는 곳                                │
 │  (Account console · Unity Catalog 메타스토어 · 계정 단위 설정도 여기서 관리)           │
 └──────────▲───────────────────────────────────────▲────────────────────────────┘
            │ ② Control plane ↔ Classic compute plane   │ ③ Serverless → 내 리소스
            │    (HTTPS 443, SCC relay)                  │    (문서 용어: Outbound)
 ┌──────────┴────────── 내 AWS 계정 ──────────────────────┴───────────────────────────┐
 │  VPC ── 프라이빗 서브넷 A (AZ-a) / 프라이빗 서브넷 B (AZ-b)                          │
 │          └ EC2 인스턴스 = Classic 클러스터의 driver / worker                         │
 │  퍼블릭 서브넷 ── NAT gateway ──▶ Internet gateway ──▶ 인터넷                        │
 │  S3 : 워크스페이스 저장소 버킷, 내 데이터                                              │
 │  IAM : Databricks가 EC2를 띄울 때 쓰는 cross-account 역할 (STS로 임시 자격 발급)         │
 └─────────────────────────────────────────────────────────────────────────────────┘
```

- 점선 안쪽 이름은 Databricks 공식 문서의 구분입니다. **번호 ①②③은 문서가 말하는 "세 개의 연결 지점"** 입니다. (3장)
- **핵심 한 줄**: Databricks는 **"뇌(Control plane)"는 Databricks 계정**에, **"일하는 몸(Compute plane)"은 Classic이면 내 AWS 계정, Serverless면 Databricks 계정**에 둡니다.

# 3. Databricks 구조 (공식 문서)

## 3-1. 계정, 워크스페이스, 메타스토어

| 객체 | 설명 | 근거 |
|---|---|---|
| **Databricks 계정(account)** | 조직 전체를 관리하는 **최상위 단위**. 사용자·그룹·서비스 프린시펄, SCIM·SSO, 워크스페이스, Unity Catalog 메타스토어, 사용량·정책을 관리 | 공식 문서 |
| **워크스페이스(workspace)** | 사용자가 **수집, 탐색, 예약 Job, ML 학습** 같은 컴퓨트 작업을 하는 협업 환경. 한 계정에 여러 개 | 공식 문서 |
| **Unity Catalog 메타스토어** | 테이블·모델 같은 데이터 자산의 **중앙 거버넌스 시스템**. `catalog.schema.object` 3단계 이름. 같은 리전의 여러 워크스페이스에 **하나의 메타스토어를 연결**해 같은 데이터 뷰를 공유 | 공식 문서 |

## 3-2. Control plane과 Compute plane

| 구분 | 위치 | 하는 일 |
|---|---|---|
| **Control plane** | **Databricks 계정**(내 클라우드 계정 아님) | Databricks가 관리하는 백엔드 서비스. **웹 애플리케이션이 여기** |
| **Classic compute plane** | **내 AWS 계정**의 VPC | 클래식 컴퓨트(클러스터)의 리소스가 **내 VPC 안**에서 실행 |
| **Serverless compute plane** | **Databricks 계정** | 서버리스 컴퓨트가 Databricks 계정의 네트워크 안에서 실행. 워크스페이스와 **같은 AWS 리전**에 만들어짐 |

- 이 구분의 상세(Classic vs Serverless, SCC, VPC peering)는 용어 글 [컴퓨트 플레인: Classic vs Serverless](/dataengineering/term-compute-plane/)에도 정리돼 있습니다.
- **EC2**: AWS의 가상 서버입니다(AWS 문서: "클라우드의 가상 서버"). Classic 클러스터의 노드 하나하나가 EC2 인스턴스입니다. (노드가 EC2라는 사실은 Databricks 문서가 "classic compute resources are in your AWS account"로 서술하고, EC2 정의는 AWS 문서. 노드=EC2 연결은 해석)
- **클러스터**: Classic 컴퓨트의 단위로, 여러 노드(EC2)로 이루어집니다. 서버리스는 사용자가 클러스터를 만들지 않고 **Databricks가 자동 할당**합니다.

## 3-3. 워크스페이스 저장소

| 종류 | 내용 |
|---|---|
| **Classic 워크스페이스** | **내 AWS 계정의 S3 버킷**(workspace storage bucket)이 필요. 워크스페이스 시스템 데이터(쿼리 결과, Job 실행 결과, 클러스터 로그 등), (자동 활성화된 경우) UC 워크스페이스 카탈로그, 레거시 DBFS가 들어감. **이 버킷을 삭제·수정하면 안 됨** (삭제하면 워크스페이스 복구 불가) |
| **Serverless 워크스페이스** | Databricks가 관리하는 **default storage** 사용. 내 클라우드 저장소를 연결할 수도 있음 |

# 4. "세 개의 연결 지점": Inbound / Classic / Outbound

공식 문서는 Databricks 네트워크를 **세 연결 지점**으로 나눠 각각 따로 보안을 설정합니다.

| 번호 | 연결 | 문서 용어 | 주요 수단 |
|---|---|---|---|
| ① | 사용자·애플리케이션 → Databricks | **Inbound** | IP access list, context-based ingress control, 프런트엔드(inbound) PrivateLink |
| ② | Control plane ↔ Classic compute plane | **Classic** | **SCC(Secure cluster connectivity)**, 고객 관리형 VPC, 백엔드 PrivateLink |
| ③ | Serverless compute plane → 내 리소스 | **Outbound** | 서버리스 egress 제어, NCC, 서버리스 PrivateLink(private endpoint) |

- **주의**: "Inbound/Outbound"는 **누구 기준인지** 따라 헷갈립니다. 문서에서는 **"사용자 → Databricks = Inbound"**, **"서버리스 컴퓨트 → 내 스토리지 = Outbound"** 로 씁니다. 이 문서 용례를 기준으로 읽으세요.
- ①에서 IP access list와 프런트엔드 PrivateLink는 **Enterprise**, context-based ingress는 **Premium 이상**에서 씁니다.
- 2026-12-17 이후 만든 계정은 상용 리전의 Enterprise에서 **네트워크 통제를 설정하지 않으면 API 접근이 기본으로 거부**됩니다. 기존 계정에는 2027-03-15부터 적용됩니다. (공식 문서)
- 기본값: 사용자와 애플리케이션은 **어떤 IP에서든** Databricks에 접속할 수 있습니다. 그래서 IP access list 등으로 제한합니다.

## 4-1. 문서의 3단계 아키텍처

| 단계 | 의미 |
|---|---|
| **Managed security** | 출발점. Databricks 관리 인프라와 안전한 기본값. 위에 Unity Catalog 제어를 얹음 |
| **Hardened connectivity** | Managed security 위에 **ingress·egress를 강화**. 공용 엔드포인트를 없애지 않고도 감사·접근 통제가 필요한 조직용 |
| **Isolated environment** | Hardened 위에 **모든 접근을 프라이빗**으로. 금융·의료·공공처럼 데이터 유출 방지가 엄격한 산업용 |

- "대부분의 조직은 완전 프라이빗으로 가기 전에 ingress와 egress를 먼저 강화한다"고 문서가 안내합니다. 기능별 적용 매트릭스는 원문 표를 확인하세요.

# 5. AWS 네트워크 기초 (Databricks 이해에 필요한 만큼)

| 용어 | 한 줄 정의 (AWS 문서) | Databricks와의 관계 |
|---|---|---|
| **VPC** | AWS 리소스를 띄우는 **논리적으로 격리된 가상 네트워크**. 데이터센터 네트워크와 비슷 | 클래식 클러스터가 **도는 네트워크**. 기본은 Databricks가 만든 VPC, 직접 만들면 **customer-managed VPC** |
| **Region / AZ(가용 영역)** | Region은 지리적으로 분리된 지역, **AZ는 Region 안의 격리된 여러 위치** | 워크스페이스 서브넷은 **서로 다른 AZ에 최소 2개** |
| **Subnet** | VPC 안의 **IP 주소 범위**. 이 안에 EC2 등을 만든다 | 클러스터 노드가 이 안에 생김 |
| **Public subnet** | **인터넷 게이트웨이로 가는 직접 경로**가 있는 서브넷 | NAT gateway를 **여기에** 둠 |
| **Private subnet** | 인터넷 게이트웨이로 **직접 경로가 없는** 서브넷. 인터넷에 나가려면 별도 장치 필요 | 워크스페이스 서브넷은 **반드시 private** |
| **Route table / Route** | 서브넷·게이트웨이의 트래픽이 **어디로 갈지** 정하는 규칙 모음. 각 route는 **목적지(CIDR)와 대상(target)** | 워크스페이스 서브넷의 `0.0.0.0/0`을 NAT 등으로 보냄 |
| **Internet gateway (IGW)** | VPC와 **인터넷 사이 통신**을 가능하게 하는 VPC 구성요소 | NAT gateway의 출구 |
| **NAT gateway** | **private subnet의 인스턴스가 밖으로 나가게** 하되 **밖에서 먼저 접속하지 못하게** 하는 서비스 | 클러스터가 인터넷/AWS 공용 엔드포인트로 **나가는** 길 |
| **Security group** | 리소스에 연결해 **허용 트래픽(인바운드/아웃바운드)을 제어하는 가상 방화벽** | 워크스페이스에 1~5개 |
| **Gateway endpoint** | **IGW나 NAT 없이** S3·DynamoDB에 연결. PrivateLink를 쓰지 **않음**, **추가 비용 없음** | **S3 gateway endpoint** |
| **Interface endpoint / PrivateLink** | VPC를 서비스에 **마치 VPC 안에 있는 것처럼 사설로** 연결. IGW, NAT, 공인 IP 불필요 | **STS·Kinesis interface endpoint**, 백엔드 PrivateLink |

## 5-1. "Gateway"가 세 가지라서 헷갈립니다

| 이름 | 방향 | 용도 |
|---|---|---|
| **Internet gateway** | VPC ↔ 인터넷 | 퍼블릭 서브넷의 인터넷 출입구 |
| **NAT gateway** | private subnet → 인터넷 (나가기만) | 프라이빗 노드의 인터넷 접근 |
| **S3 gateway endpoint** | VPC → S3 (AWS 내부 경로) | 인터넷을 거치지 않고 S3 접근 |

## 5-2. "Public"이 나오는 네 가지 의미

| 표현 | 의미 |
|---|---|
| Public subnet | IGW로 직접 가는 경로가 있는 서브넷 |
| Public IP | 인터넷에서 접근 가능한 IP. **SCC 클러스터 노드는 공인 IP가 없음** |
| Public endpoint | Databricks 웹/API 등의 공용 주소. 기본은 **어느 IP에서든 접속 가능** |
| Public internet | 공용 인터넷. **Control plane ↔ 서버리스 plane은 공용 인터넷이 아니라 클라우드 백본**을 쓴다고 문서에 명시 |

# 6. Classic 워크스페이스의 VPC 요구사항 (고객 관리형 VPC)

Databricks가 VPC를 만들어 주는 기본 방식 대신 **내가 VPC를 만들어 등록**할 수 있습니다. **워크스페이스를 처음 만들 때** 지정해야 하며, **기존 워크스페이스의 Databricks 관리형 VPC를 고객 관리형으로 바꿀 수는 없습니다.** (고객 관리형 VPC끼리 다른 VPC로 옮기는 것은 가능)

| 항목 | 요구사항 |
|---|---|
| 서브넷 수 | **워크스페이스당 최소 2개**, 각각 **서로 다른 AZ**. AZ당 1개만 지정 가능 |
| 서브넷 크기 | 넷마스크 **/17 ~ /26**. 노드당 **IP 2개**(관리 트래픽용 1, Spark용 1) → 서브넷 인스턴스 수는 사용 가능 IP의 절반 |
| 서브넷 성격 | **private**. 외부 접근은 **NAT gateway + IGW**(또는 고객 관리 장비)로 |
| NAT | **자기 전용 서브넷**에 두고 `0.0.0.0/0`을 IGW(또는 고객 장비)로 라우팅 |
| 라우팅 | 워크스페이스 서브넷의 route table에서 `0.0.0.0/0`이 **NAT gateway 또는 프록시 장비**를 향해야 함 |
| DNS | VPC에 **DNS hostnames, DNS resolution 둘 다 활성화** |
| Security group | **1~5개**. 같은 SG 간 TCP/UDP 전체 허용 + 아래 포트로의 egress |
| Network ACL | 어떤 트래픽도 **deny하면 안 됨**(워크스페이스 생성 때 검증) |
| 등록 | **VPC ID, 서브넷 ID, SG ID**를 Databricks에 **network configuration**으로 등록. **한 network configuration은 다른 워크스페이스에 재사용 불가** |

## 6-1. Security group이 열어야 하는 아웃바운드 포트

| 포트 | 용도 |
|---|---|
| 443 | Databricks 인프라, 클라우드 데이터 소스, 라이브러리 저장소 |
| 3306 | **레거시 Hive metastore** |
| 53 | 커스텀 DNS 사용 시 DNS |
| 6666 | **SCC** (PrivateLink 사용 시에만 필요) |
| 2443 | FIPS 암호화 (compliance security profile 사용 시) |
| 5432 | Classic compute plane → Lakebase |
| 8443, 8445 | compute plane → control plane API 내부 호출 |
| 8444 | **Unity Catalog 로깅·리니지** 스트리밍 |
| 8446–8451 | 향후 사용 예약 |

- 클러스터 노드에는 **호스트 수준 방화벽**이 따로 있어, **같은 클러스터의 노드**와 VPC 안에서 오는 **소수의 필요한 포트**(예: REST API용 443) 외에는 **다른 클러스터·다른 워크스페이스에서 온 트래픽을 차단**합니다. VPC 밖(피어링 VPC, 트랜짓 게이트웨이, 온프레미스)에서 오는 트래픽에는 이 방화벽이 적용되지 않으므로 **내 SG와 route table로 제어**해야 합니다.
- Databricks가 VPC를 대신 만들어 주는 방식은 **앞으로 폐지될 예정**이며 고객 관리형 VPC가 필수가 됩니다. 날짜는 문서에 없습니다. (공식 문서)

# 7. 클러스터가 꼭 닿아야 하는 AWS 서비스: STS, S3, Kinesis, RDS

문서: **고객 관리형 VPC의 워크스페이스가 닿아야 하는 AWS 서비스는 네 가지: STS, S3, Kinesis, RDS.**

| 서비스 | 문서의 설명 | 권장 연결 |
|---|---|---|
| **S3** | 루트 S3 버킷 접근에 필요 (`s3.amazonaws.com:443` 허용) | **S3 gateway endpoint** (같은 리전 버킷). 다른 리전 버킷은 S3 전역 URL 또는 IGW 경로 필요 |
| **STS** | 필수 (`sts.amazonaws.com:443` 전역 URL, 리전 URL은 **VPC endpoint 사용**) | **STS interface endpoint** (`com.amazonaws.<region>.sts`) |
| **Kinesis** | **필수.** "소프트웨어를 관리·모니터링하는 데 필요한 **로그를 수집**하는 데 쓰인다" | **Kinesis interface endpoint** (`com.amazonaws.<region>.kinesis-streams`) |
| **RDS** | **레거시 Hive metastore를 쓸 때만** 필요. **Unity Catalog 메타스토어에는 해당 없음** | RDS용 VPC endpoint는 없음. 외부 Hive metastore나 Glue로 대체 가능 |

## 7-1. STS가 뭔가요? (AWS 문서 + Databricks 문서)

- **AWS STS(Security Token Service)** 는 신뢰하는 사용자에게 **짧은 수명의 임시 보안 자격 증명**을 발급하는 서비스입니다. 몇 분에서 몇 시간까지만 유효하고 만료되면 AWS가 더 이상 인식하지 않습니다.
- Databricks에서의 대표적 사용: **워크스페이스를 만들 때 내 AWS 계정에 cross-account IAM 역할을 만들고**, 신뢰 대상을 **Databricks의 AWS 계정**으로 두고 **External ID로 내 Databricks 계정 ID를 요구**합니다. 이 **credential configuration이 Databricks가 내 AWS 계정에 컴퓨트 리소스를 띄울 권한**을 줍니다. (역할을 **맡는(assume)** 과정에 STS가 쓰임은 AWS의 일반 동작에서 도출한 해석)
- 클러스터 서브넷에서 STS에 닿아야 하는 구체적 이유는 Databricks 문서에 서술이 없습니다. (미확인)
- 외부 로케이션 글의 **self-assuming IAM 역할**, **external ID**도 같은 STS 기반 개념입니다. (관련: [External Location](/dataengineering/term-external-location/))

# 8. PrivateLink: 공용 인터넷 없이 연결하기

**AWS PrivateLink**는 VPC를 서비스에 **IGW·NAT·공인 IP 없이 사설 연결**하는 기술입니다. Databricks에서는 **두 방향**으로 씁니다.

| 종류 | 연결 | 필요한 것 |
|---|---|---|
| **프런트엔드(inbound) PrivateLink** | 사용자(내 네트워크) → Control plane | 사용자 접근이 공용 IP를 지나지 않게 함 |
| **백엔드(classic) PrivateLink** | Classic compute plane → Control plane | **VPC endpoint 2개**: **SCC relay용**, **워크스페이스(REST API)용** |
| **서버리스(outbound) PrivateLink** | 서버리스 compute plane → 내 리소스 | **NCC의 private endpoint 규칙** |

- 프런트엔드·백엔드 PrivateLink는 **고객 관리형 VPC가 필수**입니다. **서버리스 전용 워크스페이스와 서버리스 PrivateLink는 필요 없음**.
- 만든 VPC endpoint는 Databricks 계정 콘솔에 **VPC endpoint registration으로 등록**해야 합니다. 등록 후 **수정 불가**(삭제 후 재등록).
- **리전 불일치 주의**: 백엔드 endpoint의 리전은 워크스페이스 리전과 같아야 합니다. 프런트엔드 General Access는 다른 리전에서도 됩니다. **검증은 워크스페이스를 만들 때와 PrivateLink 설정을 바꿀 때** 이뤄집니다.
- 워크스페이스가 RUNNING이 된 뒤에도 **약 20분 후**에 클러스터를 만들라고 문서가 안내합니다.

## 8-1. 백엔드 PrivateLink에서 AWS 서비스 연결 방식 선택

| 방식 | 구성 | 특징 |
|---|---|---|
| **Option 1 (권장)** | **NAT + IGW** 유지 + S3·STS·Kinesis VPC endpoint(선택) | 일반적 사용. 인터넷 경로도 남음 |
| **Option 2 (엄격한 에어갭)** | **NAT·IGW 제거**, S3·STS·Kinesis VPC endpoint **필수** | 컴퓨트가 공용 인터넷에 접근 불가. 인터페이스 엔드포인트용 별도 프라이빗 서브넷(최소 /27) 필요 |

- 검증 방법(문서): 클래식 컴퓨트 노트북에서 워크스페이스 REST API 호스트를 조회했을 때 **해석된 주소가 VPC endpoint의 사설 IP와 같아야** 합니다. 공용 주소로 해석되면 DNS 설정이 잘못된 것이고, **API 호출이 성공해도 트래픽이 공용 인터넷으로 나갈 수 있습니다.**

# 9. 서버리스 컴퓨트의 네트워크

- 서버리스는 **Databricks 계정의 serverless compute plane**에서 돌고, **서버리스 컴퓨트 리소스에도 공인 IP가 없습니다.**
- **Control plane ↔ 서버리스 plane**은 **항상 클라우드 네트워크 백본**을 쓰고 공용 인터넷을 거치지 않습니다.
- 서버리스가 **내 리소스**(S3, RDS, 내 VPC의 서비스 등)에 닿는 방식은 **리소스의 위치·구성·종류**에 따라 **S3 게이트웨이 엔드포인트, 사설 IP, 공인 IP** 중 하나입니다.
- **NCC(Network Connectivity Configuration)**: **계정 수준의 리전 단위 구성**으로 private endpoint 생성을 관리합니다. 한 NCC를 같은 리전의 여러 워크스페이스에 붙일 수 있고, 규칙은 연결된 모든 워크스페이스에 적용됩니다. (관련: [NCC](/dataengineering/term-ncc/), [서버리스 아웃바운드 IP](/dataengineering/term-serverless-outbound-ip/))
- 서버리스 → 고객 리소스 연결 비용(private endpoint 시간당·GB당)과 **교차 리전 egress 비용**이 있습니다. 비용 부담을 줄이려면 **워크스페이스를 리소스와 같은 리전**에 만드는 것을 권장합니다.
- 옛 **고정 IP 목록은 폐기**되었고, 기존 값을 쓰는 방화벽 규칙은 **403 Forbidden**을 낼 수 있어 새 방법으로 이전해야 합니다.

# 10. 계정·아이덴티티·거버넌스

| 용어 | 한 줄 정의 | 근거·포인트 |
|---|---|---|
| **Account console** | **계정 관리자**가 계정 수준 설정(워크스페이스, 사용자, 메타스토어, 네트워크, 크리덴셜 등)을 관리하는 곳. **Account API**로도 가능. 계정 ID는 계정 콘솔에서 확인 | 공식 문서 |
| **SSO** | **로그인(인증)** 을 회사 IdP로 처리. **SAML 2.0 또는 OIDC** 지원. 대부분 계정은 **unified login**이 기본(하나의 SSO 설정이 계정과 모든 워크스페이스에 적용). 잠금 방지용 **긴급 접근 사용자 최대 20명**. **JIT 프로비저닝**으로 첫 로그인 시 사용자 자동 생성 가능 | 공식 문서 |
| **SCIM** | IdP의 사용자·그룹을 Databricks에 **자동 생성·갱신·삭제(프로비저닝)** 하는 표준. **계정 수준 SCIM 권장**, 워크스페이스 수준은 레거시. 대안으로 **automatic identity management**(Entra ID와 Okta 지원. 서비스 프린시펄과 중첩 그룹은 Entra ID만 지원하고 SCIM은 미지원) | 공식 문서 |
| **Unity Catalog** | 데이터·AI 자산의 **통합 거버넌스 계층**. 접근 제어, 리니지, 감사 로그. **2023-11-08 이후 만든 워크스페이스는 자동 활성화** | 공식 문서 |
| **Metastore** | UC에서 **계정에 만들고 워크스페이스에 연결**하는 최상위 컨테이너. **같은 리전**의 여러 워크스페이스에 연결 가능 | 공식 문서 |

- **SSO ≠ SCIM**: SSO는 **"누구인지 확인(로그인)"**, SCIM은 **"사용자 목록과 그룹을 맞춤(수명주기)"** 입니다. 문서도 SSO 설정 후 SCIM 또는 automatic identity management로 사용자·그룹을 동기화하라고 안내합니다. (둘의 역할 차이 요약은 해석)
- **"메타스토어"가 두 가지**입니다: **① Unity Catalog 메타스토어**(계정 수준, 현재 표준) **② 레거시 Hive metastore**(RDS 기반, 포트 3306 규칙이 이를 위한 것). 이름은 같지만 **다른 것**입니다.

# 11. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 계정·워크스페이스·메타스토어, Control/Classic/Serverless plane 위치, 워크스페이스 저장소 | **공식 문서(Databricks)** | High-level architecture |
| 세 연결 지점(Inbound/Classic/Outbound), 3단계 아키텍처, Enterprise 플랜 요건 | **공식 문서(Databricks)** | Networking, Network reference architecture overview, Front-end networking |
| SCC(열린 포트·공인 IP 없음, HTTPS 443, relay), 호스트 방화벽, VPC peering | **공식 문서(Databricks)** | Classic compute plane networking, Customer-managed VPC |
| 서브넷 2개·AZ·/17~/26·IP 2개/노드, NAT·라우팅·DNS·SG·NACL, 포트 표, 등록 방식 | **공식 문서(Databricks)** | Configure a customer-managed VPC |
| STS·S3·Kinesis·RDS 요건과 Kinesis 용도(로그 수집) | **공식 문서(Databricks)** | Customer-managed VPC(regional endpoints, firewall) |
| cross-account IAM 역할(신뢰 대상, External ID, 컴퓨트 시작 권한) | **공식 문서(Databricks)** | Create a workspace(credential configuration) |
| 백엔드 PrivateLink(엔드포인트 2개, Option 1/2, 검증) | **공식 문서(Databricks)** | Classic private connectivity, Manage VPC endpoint registrations |
| 서버리스 네트워크, NCC, 비용, 고정 IP 폐기 | **공식 문서(Databricks)** | Serverless compute plane networking |
| SCIM, SSO, Account console, Unity Catalog | **공식 문서(Databricks)** | 각 페이지 |
| VPC, Region/AZ, subnet, route table, IGW, NAT, SG, gateway endpoint, PrivateLink, EC2, STS 정의 | **공식 문서(AWS)** | AWS VPC·EC2·IAM 사용자 가이드 |
| 그림(2장)과 노드=EC2 연결, STS assume 과정, SSO·SCIM 역할 요약, 그림의 번호 대응 | **해석** | 문서 요소를 이어 붙인 설명용. 정확한 내부 동작이 아님 |
| 클러스터 서브넷의 STS 접근 이유 | **미확인** | Databricks 문서에 용도 서술 없음 |
| 공유 페이지의 구성(원천, 수집, 메달리온, 소비자, 에이전트) | **공식 아님(Databricks Industry Solutions 공개 샘플, 공식 문서 아님)** | 화면이 JS로 그려지는 페이지라서 **화면이 읽는 데이터 파일(`architectures/airlines.yaml`)을 직접 열람**해 구성을 확인함. **렌더링된 그림과 한국어 UI 문구는 직접 보지 못함** |
| 13장의 "이 구조도 위에서 네트워크 개념이 어디에 나타나는가" | **해석** | 공식 문서의 연결 지점 구분(2·4장)을 공유 페이지 구성에 겹쳐 본 설명용 |
| 직접 구축·테스트·측정 결과 | **없음** | 환경·버전: 기록해 두지 않았습니다 |

# 12. 내 환경에서 확인할 것 (질문 체크리스트)

"우리 환경은 어느 그림인가"를 알려면 다음을 확인합니다. **메뉴 이름은 버전에 따라 다를 수 있어** 정확한 위치는 최신 문서를 확인하세요.

| 질문 | 확인 위치 | 의미 |
|---|---|---|
| 워크스페이스가 **Classic인가 Serverless 전용인가** | 계정 콘솔의 워크스페이스 상세 | 컴퓨트가 어느 계정에서 도는지 |
| **고객 관리형 VPC**를 쓰는가 | 워크스페이스의 network configuration 존재 여부 | 서브넷·NAT·SG를 내가 설계했는지 |
| **PrivateLink**를 쓰는가 | 계정 콘솔 **Security → Networking → VPC endpoints**(문서 안내) | Option 1/2, 인터넷 경로 유무 |
| 워크스페이스 서브넷의 **route table `0.0.0.0/0` 대상** | AWS 콘솔 VPC → Route tables | NAT인지, 방화벽 장비인지, 없는지 |
| **STS·Kinesis·S3 endpoint**가 있는가 | AWS 콘솔 VPC → Endpoints | NAT 없이도 동작하는 구성인지 |
| **IP access list / ingress 정책**이 있는가 | 워크스페이스·계정 설정 | 사용자 접근 제한 수준 |
| **NCC**가 연결돼 있는가 | 계정 콘솔 | 서버리스 → 내 리소스 연결 경로 |
| **SSO / SCIM** 설정 | 계정 콘솔 | 로그인·사용자 동기화 방식 |
| **UC 메타스토어**와 리전 | 계정 콘솔 | 워크스페이스가 같은 메타스토어를 공유하는지 |

# 13. 참고한 레퍼런스 아키텍처 페이지 읽는 법

## 13-1. 이 페이지는 무엇인가 

- 제목: **"Databricks Reference Architecture for Airlines on AWS"**. 설명: 항공사의 **예약·수익 관리, 네트워크·승무원 계획, 공항 턴어라운드·정비**를 다루는 구조.
- 화면은 **업종(industry)·클라우드(cloud) 값에 따라 YAML 데이터 파일을 읽어 그리는 단일 페이지 앱**입니다. 이 글에서는 그 데이터(`airlines.yaml`)의 **구조**를 확인했습니다. (그림 자체는 보지 못함)
- 성격: **업종 예시 데이터 플랫폼 구조도**입니다. VPC·서브넷·PrivateLink 같은 **네트워크 구성은 나오지 않습니다.** (데이터에 해당 항목이 없음) 그래서 이 글의 2~9장과 **보는 층이 다릅니다.**
- 이름에 나오는 **Amadeus, Sabre, AMOS 같은 제품명은 항공 업종의 원천 시스템 예시**이며 내 환경이 아닙니다.

## 13-2. 구조도의 칸과 의미

| 페이지의 칸(데이터 키) | 내용 (항공 예시) | 일반화하면 |
|---|---|---|
| **Sources** (`sources`) | 예약·수익, 네트워크·승무원, 공항 운영, 정비·화물, 상업·로열티, 연합(Federation) 소스, **데이터 형식**(PNR, NDC, AIDX, SSIM) | **원천 시스템과 데이터 형식**. 각 원천마다 **배치/스트림, 용량, 주기**가 적혀 있음 (예: 50~150GB/일, 초당 1~5천 이벤트) |
| **Cloud integrations** (`cloud_integrations`) | **Cloud ETL**(수집 단계), 3rd party(SITA 메시징, A-CDM, NDC API) | **원천 → 플랫폼으로 들여오는 수집 경로** |
| **Medallion** (`medallion`) | **Bronze**: 원본 그대로(재현 가능), **Silver**: 비행 구간·승객 여정·기체를 하나의 엔터티로 정합, **Gold**: 정시율, RASK/CASK, 턴어라운드 등 계약된 데이터 상품 | 원본 → 정제 → 서빙 3단계 (용어 글: [메달리온 아키텍처](/dataengineering/term-medallion-architecture/)) |
| **Pipelines** (`pipelines`) | **Business**(경영진, 수익, 네트워크 계획 등 업무 역할)와 **Technical**(**데이터 엔지니어**, 데이터 사이언티스트, 앱 개발자: Lakeflow Connect, Lakeflow Designer 등 사용) | **누가 무엇으로 만드는가** |
| **Consumers** (`consumers`) | BI 도구, 파트너 배포 API, 운영 시스템 **쓰기 반영(writeback)**, 규제 보고, 데이터 상품·공유, **Databricks Apps**, AI/BI 대시보드, 에이전트 하니스 | **결과를 쓰는 곳** |
| **Agent use cases** (`agent_usecases`) | Genie 에이전트와 업무 사례(IROPS 복구, 예측 정비 등) | 위 데이터 위에서 돌아가는 AI 활용 |

- 이 구조는 **"데이터가 어디서 와서(Sources) 어떻게 들어오고(Integrations) 어떤 단계를 거쳐(Medallion) 누가 쓰는가(Consumers)"** 를 보여 줍니다. 이 글의 **Control plane/Compute plane**은 그 가운데 **"Databricks가 어디서 돌아가는가"** 에 해당합니다. (해석)

## 13-3. 이 구조도 위에 네트워크 개념을 겹쳐 보기 (해석)

| 구조도의 요소 | 겹쳐 볼 네트워크 개념 | 이 글의 위치 |
|---|---|---|
| **Sources → Cloud ETL**(원천이 내 네트워크·SaaS에 있음) | **내 컴퓨트에서 바깥으로 나가는 경로**. Classic이면 **NAT/route/방화벽/PrivateLink**, 서버리스면 **NCC private endpoint·egress 제어** | 4·6·8·9장 |
| **Pipelines의 Data Engineers**(Lakeflow, 수집) | 노트북·Job이 **Classic 클러스터(내 VPC)** 인지 **서버리스**인지 | 3·9장 |
| **Medallion의 데이터 저장**(S3, Unity Catalog) | S3 접근(**S3 gateway endpoint**), UC **메타스토어와 권한** | 7·10장 |
| **Consumers의 BI·앱**(사용자가 들어옴) | **Inbound**: IP access list, 프런트엔드 PrivateLink, SSO | 4·8·10장 |
| **사용자·팀** | **SSO·SCIM·Account console** | 10장 |

- 이전에 다룬 **SFTP 서버 접속 Source IP** 문제는 이 표의 "Sources → 수집" 줄이 **Classic이냐 서버리스냐에 따라 달라지는** 대표 사례입니다. (관련: [컴퓨트 플레인](/dataengineering/term-compute-plane/), [서버리스 아웃바운드 IP](/dataengineering/term-serverless-outbound-ip/))

# 14. 한 줄 정리

- **Control plane은 Databricks 계정, Classic compute는 내 AWS 계정(EC2, VPC), Serverless compute는 Databricks 계정**이다.
- Classic은 **프라이빗 서브넷 2개(서로 다른 AZ) + NAT/IGW(또는 PrivateLink) + SG** 위에서 돌고, 클러스터는 **SCC로 공인 IP 없이 Control plane에 연결**한다. 꼭 닿아야 하는 AWS 서비스는 **STS, S3, Kinesis(+레거시는 RDS)** 이다.
- **Inbound/Classic/Outbound 세 연결 지점**을 따로 보안하고, 사설 연결은 **PrivateLink**(프런트엔드, 백엔드, 서버리스)로 한다.
- **SSO는 로그인, SCIM은 사용자·그룹 동기화, Account console은 계정 관리, Unity Catalog 메타스토어는 데이터 거버넌스**다.

# 관련 용어
[컴퓨트 플레인(Classic vs Serverless)](/dataengineering/term-compute-plane/), [NCC](/dataengineering/term-ncc/), [서버리스 아웃바운드 IP](/dataengineering/term-serverless-outbound-ip/), [External Location](/dataengineering/term-external-location/), [Storage Credential](/dataengineering/term-storage-credential/), [고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/), [AWS 서브넷·가용 영역](/dataengineering/term-aws-subnet-availability-zone/), [AWS 라우팅과 게이트웨이](/dataengineering/term-aws-routing-gateways/), [보안 그룹](/dataengineering/term-aws-security-group/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/), [STS와 Cross-account 역할](/dataengineering/term-aws-sts-cross-account-role/), [AWS Kinesis](/dataengineering/term-aws-kinesis-databricks/), [SCIM](/dataengineering/term-scim-provisioning/), [SSO](/dataengineering/term-sso-single-sign-on/), [Account console](/dataengineering/term-databricks-account-console/), [Unity Catalog 메타스토어](/dataengineering/term-unity-catalog-metastore/)

## 🔗 참고
- [Databricks: High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture)
- [Databricks: Networking](https://docs.databricks.com/aws/en/security/network/)
- [Databricks: Network reference architecture overview](https://docs.databricks.com/aws/en/security/network/deployment-architecture/)
- [Databricks: Classic compute plane networking](https://docs.databricks.com/aws/en/security/network/classic/)
- [Databricks: Configure a customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
- [Databricks: Configure classic private connectivity](https://docs.databricks.com/aws/en/security/network/classic/privatelink)
- [Databricks: Manage VPC endpoint registrations](https://docs.databricks.com/aws/en/security/network/classic/vpc-endpoints)
- [Databricks: Serverless compute plane networking](https://docs.databricks.com/aws/en/security/network/serverless-network-security/)
- [Databricks: Front-end networking](https://docs.databricks.com/aws/en/security/network/front-end/)
- [Databricks: Create a workspace (credential configuration)](https://docs.databricks.com/aws/en/admin/account-settings-e2/credentials)
- [Databricks: Sync users and groups using SCIM](https://docs.databricks.com/aws/en/admin/users-groups/scim/)
- [Databricks: Configure SSO](https://docs.databricks.com/aws/en/security/auth/single-sign-on/)
- [Databricks: Manage your account](https://docs.databricks.com/aws/en/admin/account-settings/)
- [Databricks: Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/)
- [Databricks Industry Solutions: Reference Architecture for Airlines on AWS (공식 문서 아님, 공개 샘플)](https://databricks-industry-solutions.github.io/databricks-reference-architecture/app/share/airlines_aws.html)
- [AWS: What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS: Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [AWS: Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [AWS: Internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [AWS: NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [AWS: Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [AWS: Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/userguide/vpce-gateway.html)
- [AWS: What is AWS PrivateLink?](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [AWS: Regions and Availability Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
- [AWS: Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [AWS: Temporary security credentials (STS)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
- [AWS: Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
