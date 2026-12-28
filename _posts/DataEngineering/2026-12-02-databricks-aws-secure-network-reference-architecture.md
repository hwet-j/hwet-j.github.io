---
title:  "[DE/Network] Databricks on AWS 보안 네트워크 구성도: 3단계 아키텍처와 통제 지점"
excerpt: "Inbound·Classic·Outbound 세 연결 지점별로 AWS와 Databricks의 보안 통제(VPC, SCC, PrivateLink, IP access list, 서버리스 egress 제어, NCC, 버킷 정책)를 하나의 구성도와 3단계 구성(Managed → Hardened → Isolated)으로 정리"

categories:
  - Network
tags:
  - [Databricks, AWS, Networking, Security, PrivateLink, VPC, Architecture]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-aws-secure-network-reference-architecture/

date: 2026-12-02
last_modified_at: 2026-12-28
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[Network reference architecture overview](https://docs.databricks.com/aws/en/security/network/deployment-architecture/) ·
[Classic compute plane networking](https://docs.databricks.com/aws/en/security/network/classic/) ·
[Customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc) ·
[Classic private connectivity](https://docs.databricks.com/aws/en/security/network/classic/privatelink) ·
[Inbound Private Link](https://docs.databricks.com/aws/en/security/network/front-end/front-end-private-connect) ·
[IP access lists](https://docs.databricks.com/aws/en/security/network/front-end/ip-access-list) ·
[Context-based ingress](https://docs.databricks.com/aws/en/security/network/front-end/context-based-ingress) ·
[Serverless egress control](https://docs.databricks.com/aws/en/security/network/serverless-network-security/network-policies) ·
[Serverless firewall configuration](https://docs.databricks.com/aws/en/security/network/serverless-network-security/serverless-firewall-config) ·
[Security overview](https://docs.databricks.com/aws/en/security/)
{: .notice--warning}

> 이 글은 **특정 업종이나 회사에 한정되지 않는 일반적인 Databricks on AWS 네트워크 구성도**를 **보안 통제 중심**으로 정리한 것입니다.    
> **공식 문서 대조**이며 **직접 구축·측정한 결과는 없습니다.** 구성도(ASCII)와 시나리오 흐름은 **공식 문서의 요소를 이어 붙인 설명용 해석**이고 그렇게 표시했습니다. 앞 글 [Databricks on AWS 구조 이해하기](/dataengineering/databricks-aws-architecture-network-basics/)의 개념을 알고 있다는 전제입니다. (11장 근거 표)

# 1. 목적

"안전한 Databricks 네트워크"를 **하나의 그림과 몇 개의 선택지**로 정리합니다. 질문은 세 가지입니다.

1. **누가(사용자), 어디서, 어떻게** Databricks에 들어오는가? (Inbound)
2. **클러스터와 Databricks 관리 영역**은 어떻게 연결되는가? (Classic)
3. **컴퓨트가 데이터와 외부 시스템**으로 어떻게 나가는가? (Outbound)

# 2. 한 장 구성도 (해석)

```
 ┌─ 사용자 네트워크 ──────────────────────────┐
 │ 브라우저 · BI · CI/CD · 사내망(VPN/Direct Connect)       │
 └───────────────┬──────────────────────────┘
                 │ ① INBOUND  : SSO(+MFA) · IP access list · context-based ingress
                 │              (격리 환경) 프런트엔드 PrivateLink ─ 전송(Transit) VPC
                 ▼
 ┌──────────────── Databricks 계정 (Databricks 운영) ─────────────────┐
 │  Control plane : 웹 UI · REST API · 스케줄러 · 클러스터 관리 · UC 메타데이터        │
 │  Serverless compute plane : 서버리스 노트북/Job/SQL 웨어하우스                    │
 │        │ ③ OUTBOUND : 서버리스 egress 제어(네트워크 정책) · NCC private endpoint    │
 └────────┼───────────────▲────────────────────────────────────────┘
          │                  │ ② CLASSIC : SCC relay(HTTPS 443) · (선택) 백엔드 PrivateLink
          ▼                  │
 ┌──────────── 내 AWS 계정 ────────────────────────────────────────┐
 │ ┌─ Workspace VPC (고객 관리형) ───────────────────────────────┐ │
 │ │  private subnet A (AZ-a) , private subnet B (AZ-b) : 클러스터 EC2                │ │
 │ │  workspace SG (같은 SG 간 허용) · NACL(deny 금지) · 호스트 방화벽                 │ │
 │ │  VPC endpoint subnet(별도) : Databricks(SCC·REST)·STS·Kinesis interface endpoint  │ │
 │ │  S3 gateway endpoint                                                              │ │
 │ │  (Option1) NAT GW ─ IGW ─ 인터넷 : egress 방화벽/프록시로 허용 도메인만            │ │
 │ │  (Option2 에어갭) NAT·IGW 없음 : 위 endpoint 로만 AWS 서비스 접근                  │ │
 │ └───────────────────────────────────────────────────────────┘ │
 │ S3 (워크스페이스 저장소 · 데이터) ─ 버킷 정책 · KMS · UC external location/credential │
 │ IAM : cross-account 역할(컴퓨트 시작) · UC 스토리지 역할(최소 권한)                  │
 └───────────────────────────────────────────────────────────────┘
```

- 번호 ①②③은 공식 문서의 **세 연결 지점**(Inbound / Classic / Outbound)입니다. 칸 안의 세부 배치는 문서의 요소를 합친 **설명용 구성**입니다.
- **핵심 원칙**: 각 연결 지점을 **따로** 보안합니다. 한 곳을 막았다고 다른 곳이 막히지 않습니다.

# 3. 3단계 보안 아키텍처 (공식 문서)

| 단계 | 의미 |
|---|---|
| **Managed security** | 출발점. Databricks 관리 인프라와 안전한 기본값. Unity Catalog 제어를 위에 얹음 |
| **Hardened connectivity** | Managed 위에 **ingress·egress 강화**. **공용 엔드포인트를 없애지 않고도** 감사·접근 통제가 필요한 조직용 |
| **Isolated environment** | Hardened 위에 **모든 접근을 프라이빗으로**. 금융·의료·공공 등 데이터 유출 방지가 엄격한 산업용 |

문서는 **Managed로 시작해 요구사항이 커질수록 통제를 쌓고**, 대부분의 조직은 **완전 프라이빗으로 가기 전에 ingress·egress를 먼저 강화**한다고 안내합니다.

## 3-1. 기능 적용 매트릭스 (문서의 표)

| 연결 | 기능 | Managed | Hardened | Isolated |
|---|---|---|---|---|
| Classic | Secure cluster connectivity (SCC) | O | O | O |
| Classic | 고객 관리형 VPC | O | O | O |
| Classic | 클래식 컴퓨트 PrivateLink(백엔드) | 선택 | O | O |
| Inbound | 워크스페이스 inbound PrivateLink | X | X | O |
| Inbound | 성능 집약 서비스용 inbound PrivateLink | X | X | O |
| Inbound | 워크스페이스 IP access list | X | O | O |
| Inbound | 계정 수준 IP access list | X | O | O |
| Inbound | OpenSharing IP access list | X | O | O |
| Outbound | 서버리스 egress 제어 | X | O | O |
| Outbound | 서버리스 PrivateLink(NCC private endpoint) | X | O | O |
| Outbound | 서버리스 stable IPs | O | O | O |
| Outbound | 외부 방화벽 | 선택 | 선택 | O |

- 표의 "서버리스 stable IPs"는 매트릭스에 있지만, 서버리스 네트워크 문서는 **예전 고정 IP 목록은 폐기**되었고 **새 방법("서버리스 컴퓨트의 아웃바운드 IP")으로 이전**해야 하며 기존 값은 **403 Forbidden**을 낼 수 있다고 안내합니다.
- 표에 보이듯 **고객 관리형 VPC는 Managed 단계부터** 기본 구성에 들어 있습니다.

# 4. ① Inbound: 사용자 → Databricks

| 통제 | 내용 (공식 문서) | 단계 |
|---|---|---|
| **SSO + MFA** | SAML 2.0/OIDC(Entra ID, Okta, AWS IAM Identity Center 등), **다중 인증** 설정 가능 | 전 단계 |
| **IP access list** | **허용·차단 IP/서브넷**으로 계정 콘솔·워크스페이스 접속을 제한. **기본은 모든 IP 허용**. 계정 콘솔은 UI/API, 워크스페이스는 REST API로 설정. **Enterprise 플랜** | Hardened~ |
| **Context-based ingress** | **누구(ID) + 어떤 요청 + 어디서(소스)** 를 조합한 허용·거부 규칙. 계정 수준 구성. 워크스페이스 정책과 계정 정책 모두 **GA**. 거부 로그를 **UC 시스템 테이블**에 남김. **Premium 이상** (private access 규칙 등 일부는 Enterprise) | Hardened~ |
| **프런트엔드(inbound) PrivateLink** | 사용자 트래픽을 **공용 인터넷 대신 VPC interface endpoint**로. 웹 앱, REST API, Apps, Databricks Connect API 대상. **Enterprise 플랜** | Isolated |

- **IP access list와 context-based ingress는 함께 적용**됩니다. **둘 중 하나라도 막으면 거부**입니다. Databricks는 IP access list에서 context-based ingress로 옮기는 것을 권장합니다.
- 2026-12-17 이후 만든 계정은 상용 리전의 Enterprise에서 **네트워크 통제를 설정하지 않으면 API 접근이 기본으로 거부**됩니다. 기존 계정에는 2027-03-15부터 적용됩니다. (공식 문서)
- **PrivateLink를 쓰면 IP access list는 공용 IP 요청에만** 적용됩니다. **PrivateLink로 들어오는 사설 IP는 IP access list로 막을 수 없고**, 특정 사설 IP를 막으려면 **AWS Network Firewall**을 쓰라고 문서가 안내합니다. PrivateLink 연결을 **등록된 endpoint로만** 제한하려면 **private access settings를 ENDPOINT 접근 수준**으로 바꿉니다.
- 프런트엔드 PrivateLink 요건: **전송(transit) VPC에서 시작**하는 endpoint(클래식이면 보통 컴퓨트 VPC와 **별도 VPC**), 사내망에서는 **Direct Connect 또는 VPN**으로 그 VPC에 연결, 사내 주소 공간에서 endpoint로 **TCP 443 허용**, 클래식 워크스페이스는 **고객 관리형 VPC 필수**.

# 5. ② Classic: Control plane ↔ 내 VPC

## 5-1. 기본: SCC

- **열린 인바운드 포트 없음, 클러스터에 공인 IP 없음.** 클러스터가 **HTTPS 443 보안 터널(SCC relay)** 로 Control plane에 연결합니다.

## 5-2. VPC 설계 (고객 관리형 VPC)

| 설계 요소 | 권장 |
|---|---|
| 서브넷 | **private**, **서로 다른 AZ 2개 이상**, /17~/26. **VPC endpoint용 별도 서브넷**(에어갭 시 최소 /27) 권장 |
| 라우팅 | `0.0.0.0/0` → **NAT gateway 또는 프록시/방화벽 장비** (Option 1). 에어갭(Option 2)은 NAT·IGW 제거 |
| Security group | 워크스페이스용 **1~5개**. 같은 SG 간 TCP/UDP 허용 + 필요한 egress 포트. **클래식 컴퓨트용 SG와 PrivateLink endpoint용 SG를 분리**(최소 권한) |
| NACL | **어떤 트래픽도 deny하지 않음**(생성 시 검증) |
| DNS | DNS hostnames·resolution **둘 다 활성화**. Private DNS name을 켜 endpoint가 **사설 IP로 해석**되게 |
| 호스트 방화벽 | 노드에 기본 적용: **같은 클러스터와 VPC 안의 필요한 포트만 허용**, 다른 클러스터·워크스페이스 트래픽 차단. **VPC 밖(피어링, 트랜짓 게이트웨이, 온프레미스)에는 적용되지 않으므로 내 SG·route table로 통제** |
| Egress 통제 | **외부 방화벽/프록시로 대부분 차단하고 Databricks가 필요한 도메인만 허용.** IP 대신 **도메인 이름으로 지정**하길 강력히 권장 |

## 5-3. 클러스터가 반드시 닿아야 하는 곳

| 대상 | 연결 방식 |
|---|---|
| Databricks 웹 앱·REST API | 443 (egress 허용 또는 백엔드 PrivateLink) |
| **SCC relay** | 443 (PrivateLink 사용 시 **6666**) |
| **S3** | **S3 gateway endpoint**(같은 리전). 루트 버킷용 `s3.amazonaws.com:443`은 허용 목록에 필요 |
| **STS** | **STS interface endpoint**(`com.amazonaws.<region>.sts`) |
| **Kinesis** | **Kinesis interface endpoint**(`com.amazonaws.<region>.kinesis-streams`). 로그 수집용 필수 |
| RDS | **레거시 Hive metastore** 사용 시에만 (UC에는 해당 없음) |

## 5-4. 백엔드 PrivateLink

- **endpoint 2개**: **SCC relay용**, **워크스페이스(REST API)용**. 계정 콘솔에 **VPC endpoint registration**으로 등록(수정 불가), **리전은 워크스페이스와 일치**.
- **Option 1(권장)**: NAT+IGW 유지, S3·STS·Kinesis endpoint는 선택. **Option 2(에어갭)**: NAT·IGW 제거, 세 endpoint **필수**.
- **검증**: 노트북에서 워크스페이스 호스트가 **VPC endpoint의 사설 IP로 해석**되는지 확인합니다. **공용 주소로 해석되면 DNS 오류**이고, API 호출이 성공해도 **트래픽이 공용 인터넷으로 나갈 수 있습니다.**
- 워크스페이스가 `RUNNING`이 된 뒤 **약 20분 후** 클러스터를 만들라고 문서가 안내합니다.

# 6. ③ Outbound: 서버리스 → 내 리소스

## 6-1. 서버리스 egress 제어 (네트워크 정책)

| 항목 | 내용 (공식 문서) |
|---|---|
| 목적 | 서버리스의 **아웃바운드를 통제해 데이터 유출 위험을 줄임**. **Enterprise 티어** |
| 정책 | **계정 수준 객체**. 한 정책을 여러 워크스페이스에 연결할 수 있고 **워크스페이스는 한 번에 하나의 정책**만 |
| 모드 | **Full Access**(제한 없음) / **Restricted Access**(허용 대상만) |
| Restricted 허용 대상 | **Unity Catalog external location**(해당 워크스페이스에서 접근 가능, UC 리전과 S3 버킷 리전이 같아야 함) + 정책에 **명시한 FQDN·S3 버킷** |
| 안전한 도입 | **dry-run 모드**로 새 정책의 영향을 먼저 평가한 뒤 적용 |
| 적용 대상 | 노트북, Lakeflow Jobs, SQL 웨어하우스, Lakeflow pipelines, Model Serving, Data Quality Monitoring, Apps(제한적) 등 |
| 주의 | 외부 모델·MCP 서버를 호출하는 경우 **Restricted면 그 DNS를 허용 목록에 추가**해야 함. Full Access여도 **다른 워크스페이스 API 접근은 별도 통제** |

## 6-2. 서버리스 → 내 리소스: 세 가지 연결 방식

| 연결 대상 | 방식 | 설명 |
|---|---|---|
| **AWS 관리형 리소스**(S3, KMS, DynamoDB, Glue, RDS, Lambda, Bedrock 등) | **NCC의 private endpoint** | 전용·비공개 연결로 **트래픽이 AWS 네트워크 안에 머묾**. S3는 **DNS 이름이 endpoint 서비스와 일치**해야 하고(`<bucket>.s3.<region>.amazonaws.com`), **레거시 전역 이름 `s3.amazonaws.com`은 미지원** |
| **내 VPC 안의 리소스**(DB 등) | **NLB 뒤 endpoint 서비스**에 대한 private endpoint | 동일 리전·교차 리전 지원. 리소스를 **private subnet**에 두고 endpoint 서비스로만 노출 |
| **방화벽으로 보호된 리소스** | **S3는 버킷 정책의 `aws:VpceOrgPaths` 조건**, 그 외는 **Databricks가 게시한 아웃바운드 IP 허용** | 사설 연결이 필요하면 IP 허용 대신 **아웃바운드 Private Link** 사용 |

- **NCC**: 계정 수준의 **리전 단위** 구성. 한 NCC를 같은 리전의 여러 워크스페이스에 연결. **계정당 리전별 NCC 20개, 리전별 private endpoint 30개**.
- **S3 버킷 정책 주의**: Unity Catalog가 **control plane에서 메타데이터 작업으로 내 버킷에 접근**하므로, 서버리스 endpoint만 허용하면 **UC 접근도 막힐 수 있어 UC를 함께 허용**해야 합니다.
- 비용: private endpoint **시간당·GB당**, **교차 리전 egress**. 리소스와 **같은 리전**에 워크스페이스를 두라고 권장합니다.

# 7. 데이터·아이덴티티 계층의 통제 (네트워크와 함께)

| 영역 | 통제 | 근거 |
|---|---|---|
| 스토리지 접근 | **UC external location + storage credential**(IAM 역할 **최소 권한**), 서버리스는 **UC로 데이터 유출 방어를 기본 제공** | 공식 문서 |
| 암호화 | **고객 관리형 키(CMK)**, **클러스터 워커 간 트래픽 암호화**, **자격 증명 마스킹**(로그·출력) | Security overview |
| 비밀 관리 | **UC secrets**, Spark 설정·환경 변수에 secret 사용 | Security overview |
| 인증·접근 제어 | SSO, **MFA**, ACL | Security overview |
| 컴플라이언스 | **Compliance security profile**(FIPS 사용 시 포트 2443 등) | Security overview, VPC 문서 |
| 감사 | context-based ingress **거부 로그**를 UC 시스템 테이블로 | Context-based ingress |

# 8. 3단계별 구성 예 (해석)

| | Managed security | Hardened connectivity | Isolated environment |
|---|---|---|---|
| ① Inbound | SSO·MFA, 공용 엔드포인트 | + IP access list, context-based ingress | + **프런트엔드 PrivateLink**(Transit VPC, VPN/Direct Connect) |
| ② Classic | SCC + 고객 관리형 VPC (PrivateLink 선택) | + **백엔드 PrivateLink**, 외부 방화벽(선택) | + **에어갭(Option 2)**: NAT·IGW 제거, S3·STS·Kinesis endpoint, **외부 방화벽** |
| ③ Outbound | 서버리스 기본(Full Access) | + **egress 제어(Restricted, dry-run → 적용)**, **NCC private endpoint** | + 모든 대상 사설 연결 + 외부 방화벽 |
| 데이터 | UC 권한, S3 버킷 정책 | + 버킷 정책에 VPCE 조건 | + KMS 등 AWS 서비스도 private endpoint |
| 운영 부담 | 낮음 | 중간 | **높음**(DNS·endpoint·허용 목록 관리) |

- 단계 간 이동은 **기능 매트릭스(3-1)** 의 O/X 변화를 기준으로 합니다. 표의 세부 조합(예: 어떤 데이터 통제를 어느 단계에 두는가)은 **설명용 해석**입니다.

# 9. 트래픽 흐름 시나리오 (해석)

| 시나리오 | 경로 | 보안 통제 지점 |
|---|---|---|
| 사용자가 웹 UI 접속 | 사용자 → (SSO) → Control plane | IP access list, ingress 정책, (Isolated) 프런트엔드 PrivateLink |
| 클러스터 시작 | Control plane → cross-account IAM 역할로 내 계정에 EC2 시작 → 노드가 SCC relay로 연결 | IAM 최소 권한, SCC(열린 포트 없음), SG |
| **클래식 노트북이 S3 읽기** | 노드 → **S3 gateway endpoint** → S3 | 버킷 정책, UC 권한, KMS |
| **서버리스 노트북이 S3 읽기** | 서버리스 → (NCC private endpoint 또는 S3 gateway) → S3 | **egress 정책(UC external location 허용)**, 버킷 정책(VPCE OrgPath) |
| **사내 SFTP/DB 접속**(Classic) | 노드 → NAT/방화벽 → 인터넷, 또는 **VPN·Direct Connect·피어링**으로 사설 경로 | route table, SG, egress 방화벽 허용 목록 |
| **사내 DB 접속**(서버리스) | 서버리스 → **NCC private endpoint → NLB** → 사내 리소스 | egress 정책, endpoint 서비스 허용 |

- 외부 서버가 **접속 Source IP를 허용 목록에 넣어야 하는 경우**, 클래식은 **NAT의 Elastic IP**, 서버리스는 **아웃바운드 IP 또는 Private Link**가 관건입니다. (관련: [서버리스 아웃바운드 IP](/dataengineering/term-serverless-outbound-ip/), [SFTP 접속 글](/dataengineering/databricks-sftp-network-source-ip/))

# 10. 설계 체크리스트와 흔한 함정

**설계 결정 (위에서 아래로)**

- [ ] 사용자는 어디서 오나? (사내 VPN만 / 인터넷 포함) → IP access list, ingress 정책, **프런트엔드 PrivateLink 필요 여부**
- [ ] 클래식이면 **고객 관리형 VPC**(**워크스페이스 생성 시점에만 지정 가능**)
- [ ] **NAT를 둘 것인가 에어갭인가?** → Option 1 / Option 2
- [ ] 서버리스를 쓰면 **egress 정책(Restricted + dry-run)**, 데이터 버킷은 **NCC 또는 VPCE 조건**
- [ ] 데이터 접근은 **UC + 최소 권한 IAM 역할**, 암호화(**KMS**) 요건
- [ ] 로그·감사: **ingress 거부 로그**, 정책 dry-run 결과 확인

**함정 (문서에 나온 것)**

| 함정 | 설명 |
|---|---|
| IP access list로 PrivateLink를 막으려 함 | **사설 IP 트래픽에는 적용되지 않음**. AWS Network Firewall 또는 private access settings(ENDPOINT) |
| endpoint 리전·DNS 오류 | 리전 불일치는 **워크스페이스를 만들 때나 PrivateLink 설정을 바꿀 때만 검증**. DNS가 공용으로 해석되면 **사설 연결이 아님** |
| 서브넷·network configuration 재사용 | **network configuration은 워크스페이스 간 재사용 불가**. 서브넷은 크기를 넉넉히 |
| 관리형 VPC → 고객 관리형 전환 | **불가**(처음부터 지정) |
| NACL에서 트래픽 deny | 워크스페이스 생성 때 **검증 실패** |
| 버킷 정책에 서버리스만 허용 | **UC(control plane) 접근도 허용**해야 함 |
| 레거시 stable IP 목록 사용 | **폐기**, 403 가능 |
| egress를 Restricted로 바로 적용 | **dry-run으로 먼저 평가** |
| 외부 모델·MCP 호출 | Restricted에서는 **DNS 허용 필요** |

# 11. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 세 연결 지점, 3단계 아키텍처, 기능 매트릭스 | **공식 문서(Databricks)** | Network reference architecture overview (매트릭스는 페이지의 표를 직접 추출) |
| Inbound 통제(IP access list, context-based ingress, 프런트엔드 PrivateLink, 요건, PrivateLink와의 관계, 요금제) | **공식 문서(Databricks)** | Front-end networking, IP access lists, Context-based ingress, Inbound Private Link |
| SCC, 고객 관리형 VPC 요건, SG 포트, 호스트 방화벽, egress 방화벽, STS·S3·Kinesis·RDS | **공식 문서(Databricks)** | Classic compute plane networking, Customer-managed VPC |
| 백엔드 PrivateLink(endpoint 2개, Option 1/2, 검증, 등록, 20분) | **공식 문서(Databricks)** | Classic private connectivity, Manage VPC endpoint registrations |
| 서버리스 egress 제어(모드, 허용 대상, dry-run, 적용 제품, 주의) | **공식 문서(Databricks)** | What is serverless egress control? |
| NCC private endpoint(AWS 리소스, NLB), 방화벽(VPCE OrgPath, 아웃바운드 IP), UC 허용, 한도, 비용 | **공식 문서(Databricks)** | Serverless compute plane networking 하위 페이지 |
| SSO·MFA·CMK·secrets·compliance 항목 | **공식 문서(Databricks)** | Security overview (목록 수준) |
| 2장 구성도, 8장 단계별 구성 예, 9장 시나리오 경로 | **해석** | 문서의 요소를 이어 붙인 설명용. **정확한 내부 동작이 아니며, 구성은 요구사항에 따라 달라짐** |
| 데이터 계층 통제의 단계 배치, 운영 부담 수준 | **해석/추정** | 문서에 단계별 서술이 없음 |
| 직접 구축·테스트·측정 결과 | **없음** | 환경·버전: 기록해 두지 않았습니다 |

# 12. 한 줄 정리

- **Inbound(사용자) / Classic(Control↔내 VPC) / Outbound(서버리스→내 리소스)** 세 곳을 **따로** 보안한다.
- **Managed → Hardened(IP·egress 통제, 백엔드 PrivateLink) → Isolated(전부 프라이빗, 에어갭, 외부 방화벽)** 순으로 **필요한 만큼만** 쌓는다.
- **PrivateLink를 쓰면 DNS가 사설 IP로 해석되는지**, **IP access list는 사설 트래픽에 안 먹는다는 점**, **버킷 정책에 UC도 허용**해야 한다는 점을 꼭 확인한다.

# 관련 용어
[Databricks 네트워크 세 연결 지점](/dataengineering/term-network-inbound-outbound/), [컴퓨트 플레인](/dataengineering/term-compute-plane/), [고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/), [NCC](/dataengineering/term-ncc/), [서버리스 아웃바운드 IP](/dataengineering/term-serverless-outbound-ip/), [보안 그룹](/dataengineering/term-aws-security-group/), [STS와 Cross-account 역할](/dataengineering/term-aws-sts-cross-account-role/)

## 🔗 참고
- [Databricks: Network reference architecture overview](https://docs.databricks.com/aws/en/security/network/deployment-architecture/)
- [Databricks: Networking](https://docs.databricks.com/aws/en/security/network/)
- [Databricks: Classic compute plane networking](https://docs.databricks.com/aws/en/security/network/classic/)
- [Databricks: Configure a customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
- [Databricks: Configure classic private connectivity](https://docs.databricks.com/aws/en/security/network/classic/privatelink)
- [Databricks: Inbound Private Link](https://docs.databricks.com/aws/en/security/network/front-end/front-end-private-connect)
- [Databricks: IP access lists](https://docs.databricks.com/aws/en/security/network/front-end/ip-access-list)
- [Databricks: Context-based ingress control](https://docs.databricks.com/aws/en/security/network/front-end/context-based-ingress)
- [Databricks: What is serverless egress control?](https://docs.databricks.com/aws/en/security/network/serverless-network-security/network-policies)
- [Databricks: Manage network policies](https://docs.databricks.com/aws/en/security/network/serverless-network-security/manage-network-policies)
- [Databricks: Private connectivity to AWS-managed resources](https://docs.databricks.com/aws/en/security/network/serverless-network-security/pl-aws-resources)
- [Databricks: Private connectivity to resources in your VPC](https://docs.databricks.com/aws/en/security/network/serverless-network-security/pl-to-internal-network)
- [Databricks: Serverless firewall configuration](https://docs.databricks.com/aws/en/security/network/serverless-network-security/serverless-firewall-config)
- [Databricks: Security](https://docs.databricks.com/aws/en/security/)
