---
title: "[DE/용어] Spot 인스턴스"
categories:
  - Databricks
permalink: /dataengineering/term-spot-instance/
tags:
  - Glossary
  - EC2
  - Cost Optimization
toc: true
toc_sticky: true
last_modified_at: 2026-12-28
---

확인일: 2026-12-24    
[Spot 중단](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html) · [Databricks 컴퓨트 설정](https://docs.databricks.com/aws/en/compute/configure)
{: .notice--warning}

# 한 줄 정의

**Spot 인스턴스**는 EC2의 남는 용량을 저렴하게 쓰는 대신, 필요해지면 **회수될 수 있는** 인스턴스입니다.

| 항목 | On-Demand | Spot |
|---|---|---|
| 가격 | 정가 | 대체로 저렴, 변동 |
| 중단 | 없음(일반 운영 기준) | 가능 |
| 적합 | 드라이버, 마감이 빠듯한 작업 | 재실행 가능한 배치의 워커 |

# 회수되면

- AWS는 중단 전에 **중단 알림**을 보냅니다. 알림을 받는다는 보장에 기대지 않고 중단을 견디게 설계합니다.
- Spark는 잃은 태스크를 다시 실행합니다. 셔플 데이터가 사라지면 앞 단계를 다시 계산해 시간이 늘 수 있습니다.

# Databricks에서

컴퓨트 설정에서 spot 사용 여부를 선택합니다. spot을 켜도 **드라이버(첫 인스턴스)는 항상 On-Demand**입니다. 풀을 쓸 때는 드라이버용으로 On-Demand 풀을 고릅니다.

Real-time mode처럼 중단에 민감한 스트리밍에는 쓰지 않습니다.

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Driver와 Executor](/dataengineering/term-driver-executor/) | 드라이버와 워커의 차이 |
| [Instance store와 EBS](/dataengineering/term-instance-store-ebs/) | 회수 시 로컬 데이터 |
| [vCPU와 코어](/dataengineering/term-vcpu-core/) | 노드의 자원 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 특성 비교 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법 | 일반적인 설명 | 단순화한 정리 |
