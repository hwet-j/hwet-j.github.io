---
title: "[DE/용어] Instance store와 EBS"
categories:
  - Databricks
permalink: /dataengineering/term-instance-store-ebs/
tags:
  - Glossary
  - EC2
  - Storage
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Instance store](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html) · [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
{: .notice--warning}

# 한 줄 정의

**Instance store**는 서버에 물리적으로 붙은 임시 디스크, **EBS**는 네트워크로 연결하는 블록 스토리지입니다.

| 항목 | Instance store | EBS |
|---|---|---|
| 연결 | 호스트에 직접 | 네트워크 |
| 수명 | 중지·종료하면 사라짐 | 인스턴스와 별개로 유지 가능 |
| 이름의 표시 | `m5d`의 `d` | 별도 볼륨 |
| 적합 | 셔플, spill, 캐시 | 보존이 필요한 디스크 |

# S3와의 구분

| 저장소 | 용도 |
|---|---|
| Instance store | 계산 중 임시 데이터 |
| EBS | 서버의 디스크 |
| S3 | 테이블 데이터의 영구 보관 |

관련: [디스크 캐시](/dataengineering/term-disk-cache/)

# 관련 용어

| 용어 | 연결점 |
|---|---|
| [Spill](/dataengineering/term-spill/) | 로컬 디스크를 쓰는 동작 |
| [Shuffle](/dataengineering/term-shuffle/) | 셔플 파일 |
| [Spot](/dataengineering/term-spot-instance/) | 회수되면 로컬 데이터도 사라짐 |
| [vCPU와 코어](/dataengineering/term-vcpu-core/) | 노드의 다른 자원 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 정의, 설정 이름과 기본값 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 대응 방법, 비교 그림 | 일반적인 설명 | 단순화한 정리 |
