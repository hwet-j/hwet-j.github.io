---
title:  "[DE/용어] Unity Catalog 메타스토어"
excerpt: "데이터·AI 자산의 중앙 거버넌스 컨테이너. 레거시 Hive metastore와는 다름"

categories:
  - Databricks
tags:
  - [Glossary, Unity Catalog, Metastore, Governance]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-unity-catalog-metastore/

date: 2026-12-02
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-02)    
[Databricks: Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/)    
[Databricks: High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture)
{: .notice--warning}

# 1. 한 줄 정의
**Unity Catalog(UC)** 는 데이터·AI를 위한 **통합 거버넌스 계층**으로, 테이블을 조회하거나 모델을 호출할 때 **접근 제어, 리니지 추적, 감사 로깅**을 자동으로 수행합니다. **메타스토어**는 UC 자산을 담는 **최상위 컨테이너**입니다. (공식 문서)

# 2. 핵심

| 항목 | 내용 |
|---|---|
| 이름 체계 | `catalog.schema.object` **3단계** |
| 위치 | **Databricks 계정**에 만들고 워크스페이스에 **연결**. **같은 리전**의 여러 워크스페이스가 **하나의 메타스토어**를 공유 |
| 자산 | 테이블, 뷰, 볼륨, 함수, 모델 등 **securable object** (권한을 GRANT) |
| 관리형 vs 외부 | **managed**: 거버넌스와 파일 수명주기를 UC가 관리, **external**: 거버넌스만 UC |
| 활성화 | **2023-11-08 이후 생성한 워크스페이스는 자동 활성화** |

# 3. "메타스토어"가 두 가지입니다

| | UC 메타스토어 | 레거시 Hive metastore |
|---|---|---|
| 수준 | **계정 수준** | 워크스페이스 기본 |
| 네트워크 | 별도 RDS 불필요 | **RDS**에 접속(SG 3306 규칙이 이를 위한 것) |
| 현재 | **표준** | 레거시 |

# 4. 한 줄 정리
- **메타스토어 = UC 거버넌스의 최상위 컨테이너(계정 수준, 같은 리전의 워크스페이스에 연결)**. 레거시 Hive metastore(RDS)와는 별개다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 계정에 만들어 워크스페이스에 연결하는 최상위 컨테이너 | 공식 문서 | Unity Catalog, High-level architecture (직접 테스트 아님) |
| Hive metastore와의 구분 | 일반적인 설명 | 이름이 같은 두 개념의 비교 |

# 관련 용어
[External Location](/dataengineering/term-external-location/), [Storage Credential](/dataengineering/term-storage-credential/), [Account console](/dataengineering/term-databricks-account-console/), [고객 관리형 VPC](/dataengineering/term-customer-managed-vpc/)

## 🔗 참고
- [Databricks: Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/)
