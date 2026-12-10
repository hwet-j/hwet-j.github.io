---
title:  "[DE/용어] 컨테이너 이미지의 태그와 digest"
excerpt: "태그는 바뀔 수 있는 별칭이고 digest는 바뀌지 않는 식별자. 재현 가능한 배포에 digest를 쓰는 이유"

categories:
  - Databricks
tags:
  - [Glossary, Container Image, Docker, Artifact Registry]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-container-image-tag-digest/

date: 2026-12-10
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Artifact Registry](https://docs.databricks.com/aws/en/artifact-registry/)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[Artifact Registry: Docker 이미지를 Unity Catalog에서 관리](/newtech/databricks-artifact-registry/) 글에서 태그와 digest가 나옵니다. 이 글은 두 용어의 차이를 정리합니다.

# 1. 한 줄 정의

**태그(tag)** 는 이미지 버전을 가리키는 **바뀔 수 있는 별칭**이고, **digest**는 특정 버전을 가리키는 **바뀌지 않는 식별자**(내용 기반)입니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

태그는 **"최신본"이라고 적힌 스티커**입니다. 스티커는 다른 파일로 옮겨 붙일 수 있습니다. digest는 **파일의 지문**이라서, 같은 지문은 항상 같은 내용입니다.

# 3. 용어 정리 (Databricks 공식 문서 기준)

| 용어 | 설명 |
|---|---|
| Tag | `catalog.schema.artifact:tag` 형식의 변경 가능한 별칭. 태그를 다시 푸시하면 가리키는 버전이 바뀔 수 있다 |
| Digest | 특정 버전의 불변·내용 기반 식별자. 삭제할 때도 알고리즘 접두어를 포함한 전체 digest를 쓰며, 콜론은 `%3A`로 인코딩한다 |
| Artifact version | 불변. 민감 정보를 푸시했다면 폐기·교체하고 해당 버전을 삭제해야 한다 |

# 4. 선택 기준

- 재현 가능한 배포가 중요하면 `latest` 같은 가변 태그를 피하고, 워크로드가 허용하면 digest로 참조하라고 문서가 권고한다.
- Artifact Registry에서는 태그만 따로 삭제할 수 없고, 버전을 삭제해야 그 버전을 가리키는 태그가 함께 사라진다.
- Docker 일반 동작(레지스트리별 digest 계산 방식 등)은 이 환경에서 Docker 공식 문서에 접근하지 못해 확인하지 못했다. (확인 필요)

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 태그는 가변, digest는 불변, digest 참조 권고 | 공식 문서 | Artifact Registry 개요, 직접 테스트 아님 |
| 2 | 버전 삭제 시 태그 함께 삭제 | 공식 문서 | Get started의 삭제 절 |
| 3 | Docker 일반 동작 | 확인 못함 | Docker 공식 문서 접근 불가 (확인 필요) |

# 6. 한 줄 정리

태그는 옮겨 붙일 수 있는 이름표이고 digest는 내용에 묶인 지문이므로, 같은 이미지를 반드시 다시 쓰려면 digest로 참조한다.

# 관련 용어
[Unity Catalog 테이블 권한](/dataengineering/term-uc-table-privileges/), [Unity Catalog 볼륨](/dataengineering/term-uc-volume/), [서비스 프린시펄](/dataengineering/term-service-principal/)
