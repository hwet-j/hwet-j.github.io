---
title:  "[DE/용어] 서버리스 컴퓨트 객체 (Serverless compute object)"
excerpt: "서버리스 워크로드의 권한 경계를 정하는 리소스. 기본 객체 둘과 사용자 지정 객체, Can Use와 Can Manage"

categories:
  - Databricks
tags:
  - [Glossary, Serverless Compute, Permission, Lakeflow Jobs]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-serverless-compute-object/

date: 2026-11-30
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Manage serverless compute](https://docs.databricks.com/aws/en/compute/serverless/manage-serverless-compute)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[서버리스 컴퓨트 속도 제한(Rate limits)](/newtech/databricks-serverless-compute-rate-limits/) 글은 이 객체에 크기(오토스케일 상한)를 붙이는 기능입니다. 이 글은 그 바탕이 되는 객체 자체를 설명합니다.

# 1. 한 줄 정의

**서버리스 컴퓨트 객체**는 서버리스 워크로드를 **누가 실행할 수 있는지(권한 경계)** 를 정하는 내장 리소스입니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

회사 **회의실 예약 권한**과 비슷합니다. "이 회의실을 쓸 수 있는 사람"이 객체의 권한이고, 속도 제한은 그 회의실에 붙인 **최대 인원 표지판**에 해당합니다.

# 3. 용어 정리 (공식 문서)

| 항목 | 설명 |
|---|---|
| Default Interactive Compute | 노트북, Databricks Connect를 관장. 워크스페이스에 자동 생성 |
| Default Automated Compute | Job, Lakeflow 파이프라인을 관장. 워크스페이스에 자동 생성 |
| 기본 권한 | 모든 워크스페이스 사용자에게 기본으로 Can Use. 기존 워크로드는 변경 없이 동작 |
| Can Use | 이 컴퓨트에서 워크로드 실행 |
| Can Manage | 실행에 더해 설정·권한 편집 (워크스페이스 관리자는 기본 보유) |
| 사용자 지정 객체 | 크기(속도 제한)를 가진 automated 객체를 따로 생성 (속도 제한은 Beta) |

# 4. 동작과 주의점

- 기본 객체는 **이름 변경·삭제가 안 된다.**
- 관리자가 사용자·그룹을 객체에서 빼면 그 사용자의 UI에서 Serverless compute 옵션이 사용 불가로 보인다.
- 컴퓨트를 지정하지 않은 워크로드는 Default Automated Compute로 실행되고, 접근 권한이 없으면 실행에 실패한다.
- 시스템이 시작하는 백그라운드 컴퓨트는 서버리스 접근 통제에서 제외된다.
- 권한을 빼기 전에 실행 중인 워크로드를 확인한다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 기본 객체 둘, 권한 수준, 기본 권한 | 공식 문서 | Manage serverless compute, 직접 테스트 아님 |
| 2 | 권한 제거 시 UI·실행 동작 | 공식 문서 | 같은 페이지, 직접 테스트 아님 |

# 6. 한 줄 정리

서버리스 컴퓨트 객체는 서버리스 워크로드의 실행 권한을 묶는 단위이며, 기본으로 Interactive와 Automated 두 개가 있다.

# 관련 용어
[컴퓨트 플레인](/dataengineering/term-compute-plane/), [DBU](/dataengineering/term-dbu/), [오토스케일](/dataengineering/term-autoscaling/), [서비스 프린시펄](/dataengineering/term-service-principal/), [Unity Catalog 테이블 권한](/dataengineering/term-uc-table-privileges/)
