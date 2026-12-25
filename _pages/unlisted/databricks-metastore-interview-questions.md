---
title:  "[DE/면접] Databricks 메타스토어와 Unity Catalog 면접 질문"
layout: single
permalink: /dataengineering/databricks-metastore-interview-questions/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 102
excerpt_text: "메타스토어, 카탈로그 계층, 관리형·외부 테이블, Hive metastore 관련 면접 질문과 답변 포인트"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Unity Catalog 개요](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/)    
[관리형 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/managed)    
[외부 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/external)
{: .notice--warning}

# 0. 이 글을 읽기 전에

개념 설명은 [메타스토어 상세 정리](/dataengineering/databricks-metastore-concept-detail/) 글에 있습니다. 이 글은 면접에서 말할 수 있게 **질문과 답변 포인트**만 모았습니다.

# 1. 질문과 답변 포인트

## Q1. 메타스토어는 무엇인가요?

- 데이터가 아니라 **메타데이터(구조, 위치, 권한)** 를 중앙에서 관리하는 곳입니다.
- UC에서는 UC 자산을 담는 **최상위 컨테이너**입니다. (공식 문서)

## Q2. 메타스토어가 없으면 어떤 문제가 생기나요?

- 테이블 위치와 컬럼 구조를 일관되게 관리하기 어렵고, 권한 관리가 복잡해지며, 팀마다 같은 데이터를 다르게 해석할 수 있습니다. (일반적인 설명)

## Q3. Metastore, Catalog, Schema의 관계는?

- `Metastore > Catalog > Schema > Table/View`이며 이름은 `catalog.schema.object` 3단계입니다.
- 카탈로그는 도메인·프로젝트 단위, 스키마는 그 안의 테이블 묶음입니다.

## Q4. 관리형 테이블과 외부 테이블의 차이는?

- 관리형: UC가 거버넌스와 파일 수명주기·최적화를 관리하고, 공식 문서는 기본·권장 유형으로 설명합니다.
- 외부: 데이터는 External Location에 있고 UC는 거버넌스(메타데이터)만 관리합니다. 삭제해도 데이터 파일은 남습니다.
- 선택 기준: 기존 비호환 포맷(JSON, Avro)이나 외부 클라이언트 직접 접근이 필요하면 외부, 그 외에는 관리형을 권장합니다.

## Q5. 외부 테이블을 쓸 때 조심할 점은?

- 외부 시스템이 파일에 직접 접근하면 UC 권한이 적용되지 않습니다. 이 우회 접근을 별도로 통제해야 합니다.
- 접근에는 Storage Credential과 External Location이 필요합니다. ([Storage Credential](/dataengineering/term-storage-credential/), [External Location](/dataengineering/term-external-location/))

## Q6. UC 메타스토어와 Hive metastore의 차이는?

- UC는 계정 수준이고 같은 리전의 여러 워크스페이스가 공유합니다. Hive metastore는 레거시이며 워크스페이스 기본입니다.
- 오래된 워크스페이스는 UC로 업그레이드가 필요합니다. (Azure 기준 2023-11-09 이전 생성분)

## Q7. 데이터가 있는데 접근이 안 될 때 어디를 보나요?

- 메타스토어의 권한(GRANT)을 먼저 확인하고, 외부 위치라면 Storage Credential과 External Location 권한과 네트워크 경로를 확인합니다.
- 위치는 테이블 상세 정보(`DESCRIBE DETAIL`)로 확인합니다. (확인 필요)

## Q8. 메타스토어 설계에서 중요하게 보는 것은?

- 카탈로그를 환경·도메인 기준으로 나누고, 권한을 그룹 단위로 부여하며, 같은 메타스토어를 워크스페이스가 공유하게 해 데이터 정의를 일관되게 유지합니다. (일반 설계 의견, 추정)

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Q1, Q3, Q4, Q5, Q6 | 공식 문서 | Unity Catalog, 관리형·외부 테이블 문서 (직접 테스트 아님) |
| Q2 | 내가 아는 내용 | 일반적인 설명이며 공식 문서로 따로 확인하지는 않음 |
| Q7 일부, Q8 | 추정 | 일반 지식과 설계 의견 (확인 필요) |

# 한 줄 정리

"메타스토어는 데이터의 구조·위치·권한을 관리하는 UC의 최상위 컨테이너이고, 관리형은 UC가 파일까지, 외부는 거버넌스만 맡는다"로 시작해 선택 기준과 주의점으로 이어 가면 됩니다.

# 🔗 참고
- [Unity Catalog 개요](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/)
- [관리형 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/managed)
- [외부 테이블](https://learn.microsoft.com/en-us/azure/databricks/tables/external)
