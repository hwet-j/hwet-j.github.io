---
title:  "[DE/용어] Unity Catalog 볼륨 (Volume)"
excerpt: "표 형태가 아닌 파일을 Unity Catalog로 거버넌스하는 객체. 관리형과 외부 볼륨, 테이블로 등록 불가"

categories:
  - Databricks
tags:
  - [Glossary, Unity Catalog, Volume, Governance]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-uc-volume/

date: 2026-12-08
last_modified_at: 2026-12-28
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[What are Unity Catalog volumes?](https://docs.databricks.com/aws/en/connect/unity-catalog/volumes)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[External Location](/dataengineering/term-external-location/)과 [Jobs 파일 도착 트리거](/dataengineering/term-job-file-arrival-trigger/)에서 파일 위치로 함께 나오는 개념입니다.

# 1. 한 줄 정의

**볼륨**은 **표가 아닌 데이터(비정형·반정형·정형 파일)** 를 Unity Catalog로 거버넌스하는 객체입니다. 클라우드 객체 스토리지 위치의 논리적 볼륨을 나타내며 파일의 접근·저장·거버넌스·정리를 돕습니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

테이블이 **정리된 서류 캐비닛**이라면 볼륨은 **이름표가 붙은 서랍(폴더)** 입니다. 서랍 안은 어떤 파일이든 넣을 수 있지만 칸막이(행·열)는 없습니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 관리형 볼륨 | 외부 볼륨 |
|---|---|---|
| 저장 위치 | 스키마의 UC 관리 스토리지 안 | 이미 있는 클라우드 객체 스토리지 경로에 등록 |
| 수명 주기 | UC가 레이아웃·삭제 관리(삭제 시 기본 7일 복구 기간) | 볼륨을 삭제해도 클라우드 스토리지의 데이터는 남음 |

**사용 예 (공식 문서)**

- 외부 시스템이 만든 원본 데이터의 랜딩 영역, 수집 스테이징 위치(Auto Loader, `COPY INTO`, CTAS)
- 분석가·ML 엔지니어의 파일 저장소, 이미지·오디오·PDF 같은 비정형 데이터, JAR·wheel 파일
- 로그·체크포인트 같은 운영 데이터

# 4. 주의점

- **볼륨의 파일을 UC 테이블로 등록할 수는 없다.** 볼륨은 경로 기반 접근용이고, 표 데이터는 테이블을 쓴다.
- 문서는 모든 비표 데이터의 접근 통제에 볼륨 사용을 권장한다.
- 개인용 `My Files` 볼륨은 Beta다. `FILE` 타입은 Databricks SQL과 DBR 19 이상에서 쓴다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 정의, 종류, 사용 예, 테이블 등록 불가 | 공식 문서 | What are Unity Catalog volumes?(최종 수정 2026-12-03), 직접 테스트 아님 |

# 6. 한 줄 정리

볼륨은 파일용 UC 객체이며, 관리형과 외부형이 있고 테이블로 등록할 수는 없다.

# 관련 용어
[External Location](/dataengineering/term-external-location/), [Storage Credential](/dataengineering/term-storage-credential/), [Unity Catalog 메타스토어](/dataengineering/term-unity-catalog-metastore/), [Jobs 파일 도착 트리거](/dataengineering/term-job-file-arrival-trigger/), [Auto Loader](/dataengineering/term-auto-loader/)
