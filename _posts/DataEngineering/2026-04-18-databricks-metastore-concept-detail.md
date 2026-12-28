---
title:  "[DE/Metastore] 메타스토어란: 메타데이터, 카탈로그 계층, 관리형·외부 테이블"
excerpt: "메타스토어가 저장하는 정보, Metastore > Catalog > Schema > Table 계층, 관리형과 외부 테이블 차이, Unity Catalog와 레거시 Hive metastore의 구분"

categories:
  - Databricks
tags:
  - [Unity Catalog, Metastore, Governance, Hive Metastore]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-metastore-concept-detail/

date: 2026-04-18
last_modified_at: 2026-12-28
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Unity Catalog 개요](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/)    
[Unity Catalog 관리형 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/managed)    
[Unity Catalog 외부 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/external)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- 용어 한 줄 정의는 [Unity Catalog 메타스토어](/dataengineering/term-unity-catalog-metastore/) 글에 있습니다. 이 글은 그 개념을 풀어서 정리한 상세 버전입니다.
- 접근 구성 요소는 [Storage Credential](/dataengineering/term-storage-credential/), [External Location](/dataengineering/term-external-location/) 글을 참고하세요.

# 1. 상황

데이터 플랫폼이 커지면 테이블이 어디 있는지, 컬럼 구조가 무엇인지, 누가 접근할 수 있는지를 한곳에서 관리하지 않으면 팀마다 같은 데이터를 다르게 해석하고 권한 요청이 복잡해집니다. 이 역할을 하는 것이 메타스토어입니다.

# 2. 메타스토어란

메타스토어는 **데이터 자체가 아니라 데이터에 대한 메타데이터를 관리하는 중앙 저장소**입니다. 실제 데이터의 주소록, 설명서, 권한 관리표 역할을 합니다.

| 저장하는 정보 | 예 |
|---|---|
| 구조 | 카탈로그·스키마·테이블 이름, 컬럼과 타입, 파티션, 설명 |
| 위치 | 데이터 파일 경로, 외부 스토리지 경로 |
| 권한 | 누가 읽고 쓸 수 있는지, 어떤 그룹이 접근하는지 |
| 기타 | 생성·수정 시각, 소유자, 포맷, 테이블 유형 |

- 공식 문서 기준 Unity Catalog에서 메타스토어는 UC 자산을 담는 최상위 컨테이너이고, 스토리지 자격 증명·외부 위치·연결·공유 같은 객체도 메타스토어 바로 아래에 놓입니다.
- 도서관 비유로 보면 책은 데이터 파일, 서지 정보는 메타데이터, 도서 목록 시스템은 메타스토어, 대출 권한은 접근 권한입니다.

# 3. 계층 구조

```
Metastore > Catalog > Schema > Table / View
```

- UC의 이름 체계는 **`catalog.schema.object` 3단계**입니다. 테이블, 뷰, 볼륨, 함수, 모델 등이 같은 방식으로 이름 붙습니다(공식 문서).
- 카탈로그는 도메인·프로젝트·조직 단위 큰 분류, 스키마는 그 안의 세부 분류입니다.
- 한 UC 메타스토어에 여러 카탈로그를 둘 수 있습니다.

## 3-1. 3단계 이름으로 쓰기

테이블 이름은 `카탈로그.스키마.테이블` 3단계로 씁니다. 예를 들면 다음과 같습니다.

| 항목 | 값 |
|---|---|
| 카탈로그 | `sales` |
| 스키마 | `retail` |
| 테이블 | `orders` |
| 전체 이름 | `sales.retail.orders` |
| 컬럼 | `order_id`, `customer_id`, `amount`, `created_at` |
| 권한 | 분석팀 읽기, 운영팀 쓰기 |

# 4. 관리형 테이블과 외부 테이블

| 구분 | 관리형(Managed) | 외부(External) |
|---|---|---|
| 데이터 위치 | 스키마·카탈로그의 관리형 저장 위치 | 등록된 External Location의 사용자 스토리지 |
| UC의 책임 | 거버넌스와 파일 수명주기·최적화 | **거버넌스(메타데이터)만** |
| 테이블 삭제 | `DROP TABLE` 후 복구 기간(기본 7일)이 지나면 데이터 파일 삭제 | 메타데이터만 삭제, **데이터 파일은 그대로** |

- 공식 문서는 관리형 테이블을 기본이자 권장 유형으로 설명하고, 외부 테이블은 JSON·Avro처럼 관리형을 못 쓰는 기존 데이터나 비 Databricks 클라이언트의 직접 접근이 필요한 경우에 권장합니다.
- 외부 시스템이 스토리지 파일에 직접 접근하면 UC 권한이 적용되지 않는다는 점에 주의해야 합니다.

# 5. 두 가지 메타스토어

| | UC 메타스토어 | 레거시 Hive metastore |
|---|---|---|
| 수준 | 계정 수준, 같은 리전의 워크스페이스가 공유 | 워크스페이스 기본 |
| 이름 체계 | `catalog.schema.object` | 기본적으로 `schema.table` 중심 (확인 필요) |
| 현재 위치 | 표준 | 레거시 |

- UC는 Azure 기준 2023-11-09 이후 생성된 워크스페이스에서 자동 활성화됩니다(공식 문서). 이전 워크스페이스는 업그레이드가 필요합니다.
- "메타스토어는 데이터베이스보다 넓은 범위"라는 표현은 제가 이해하려고 쓰던 말이고 공식 문서 용어는 아닙니다. 데이터베이스(스키마)는 메타스토어 안의 한 계층이라고 이해하면 정확합니다. (확인 필요)

# 6. 실무에서 자주 보는 점

1. 테이블이 어떤 스토리지 경로를 쓰는지 확인합니다. (`DESCRIBE DETAIL`, 카탈로그 탐색기 등)
2. 데이터가 있어도 권한이 없으면 접근할 수 없습니다. 메타스토어 권한 설정을 먼저 봅니다.
3. 실제 파일 구조와 등록된 스키마가 다르면 오류가 납니다.
4. 외부 테이블이나 외부 위치를 쓸 때는 Storage Credential과 External Location 설정이 필요합니다.
5. 같은 메타스토어를 공유하면 여러 워크스페이스가 같은 데이터 정의를 씁니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 메타스토어는 UC 자산의 최상위 컨테이너, 3단계 이름 체계 | 공식 문서 | Unity Catalog 개요 (직접 테스트 아님) |
| 외부 테이블 삭제 시 데이터 파일 유지 | 공식 문서 | 외부 테이블 문서 (직접 테스트 아님) |
| 관리형은 기본·권장, UC가 저장·최적화 책임, 삭제 후 복구 기간(기본 7일) 뒤 파일 삭제 | 공식 문서 | 관리형 테이블 문서 (직접 테스트 아님) |
| 메타스토어가 저장하는 정보 목록, 도서관 비유, 실무 점검 항목 | 내가 아는 내용 | 일반적인 설명이며 공식 문서와는 일부만 대조함 |
| Hive 이름 체계 | 공식 문서 | Unity Catalog 워크스페이스에서는 `hive_metastore.schema.table`로 접근 |

# 한 줄 정리

메타스토어는 데이터가 아니라 데이터의 구조·위치·권한을 중앙에서 관리하는 곳이며, UC에서는 Metastore > Catalog > Schema > Table 3단계 이름 체계로 관리형과 외부 테이블을 함께 다룹니다.

# 🔗 참고
- [Unity Catalog 개요](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/)
- [관리형 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/managed)
- [외부 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/external)
