---
title:  "[DE/레퍼런스] AWS Kinesis와 Databricks 요구사항"
excerpt: "Kinesis Data Streams가 무엇이며, Databricks 클래식 워크스페이스가 왜 Kinesis에 닿아야 하는지"

categories:
  - AWS
tags:
  - [Reference, Kinesis, Databricks, Networking]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-aws-kinesis-databricks/

date: 2026-12-02
last_modified_at: 2026-12-29
---

레퍼런스 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[AWS: Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)    
[Databricks: Customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
{: .notice--warning}

# 1. 한 줄 정의
**Amazon Kinesis Data Streams**는 **대량의 데이터 레코드를 실시간으로 수집·처리**하는 AWS 서비스입니다. 소비자(consumer)가 스트림에서 레코드를 읽어 대시보드·알림·다른 AWS 서비스로 보냅니다. (AWS 문서)

# 2. Databricks에서의 요구사항 (공식 문서)
- **고객 관리형 VPC의 워크스페이스는 Kinesis에 반드시 닿아야 합니다.** 문서: Kinesis 엔드포인트는 **"소프트웨어를 관리·모니터링하는 데 필요한 로그를 수집"** 하는 데 쓰입니다.
- 연결: **Kinesis VPC interface endpoint**(`com.amazonaws.<region>.kinesis-streams`)를 워크스페이스 서브넷에 만들고 **워크스페이스 SG**를 붙입니다.
- 예외: **us-west-1** 워크스페이스는 대상 Kinesis 스트림이 us-west-2에 있는 **교차 리전**이라 이 규칙의 예외입니다.
- 방화벽·프록시로 egress를 제한하는 경우 **Kinesis 리전 URL을 허용**해야 합니다.

# 3. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "내가 Kinesis를 쓰지 않으니 필요 없다" | Databricks **내부 로그 수집용으로 필요** |
| "NAT가 있으면 endpoint는 불필요" | Option 1에서는 NAT로도 가능하지만, **NAT를 없애는 Option 2에서는 endpoint가 필수** |

# 4. 한 줄 정리
- Databricks 클래식 클러스터는 **Kinesis로 로그를 보내야 하므로** NAT를 쓰거나 **Kinesis interface endpoint**를 만들어야 한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Kinesis Data Streams의 역할 | 공식 문서 | Amazon Kinesis Data Streams, Customer-managed VPC (직접 테스트 아님) |
| 클래식 워크스페이스가 Kinesis에 접근해야 하는 요건 | 공식 문서 | Amazon Kinesis Data Streams, Customer-managed VPC (직접 테스트 아님) |

# 관련 용어
[STS와 Cross-account 역할](/dataengineering/term-aws-sts-cross-account-role/), [VPC 엔드포인트와 PrivateLink](/dataengineering/term-aws-vpc-endpoint-privatelink/), [고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/)

## 🔗 참고
- [AWS: Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [Databricks: Customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
