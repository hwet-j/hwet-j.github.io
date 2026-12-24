---
title: "[DE/용어] vCPU, 코어, 스레드, 슬롯"
categories:
  - Databricks
permalink: /dataengineering/term-vcpu-core/
tags:
  - Glossary
  - Cluster
  - EC2
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[EC2 CPU 옵션](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-optimize-cpu.html) · [Spark Configuration](https://spark.apache.org/docs/latest/configuration.html)
{: .notice--warning}

# 한 줄 정의

**코어**는 CPU의 물리 연산 장치, **vCPU**는 클라우드가 제공하는 가상 CPU 단위, **슬롯**은 Spark가 태스크를 동시에 돌리는 자리입니다.

# 관계

```
m5.xlarge  = 코어 2 × 코어당 스레드 2 = 4 vCPU
m5d.4xlarge = 코어 8 × 2 = 16 vCPU
Graviton    = vCPU 1개가 코어 1개
```

# Spark의 태스크 수

태스크 하나가 쓰는 코어는 `spark.task.cpus`(기본 1)입니다.

```
동시 태스크 ≈ 워커 수 × 익스큐터 코어 ÷ spark.task.cpus
```

같은 16 vCPU라도 CPU 종류와 세대에 따라 처리 속도가 다릅니다.

관련: [클러스터 노드 타입 읽는 법](/dataengineering/cluster-node-type-guide/)

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Instance store와 EBS](/dataengineering/term-instance-store-ebs/) | 노드의 다른 자원인 디스크 |
| [Spot](/dataengineering/term-spot-instance/) | 노드 구매 방식 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
