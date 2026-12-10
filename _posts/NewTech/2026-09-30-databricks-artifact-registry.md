---
title:  "[기술동향/Databricks] Artifact Registry: Docker 이미지를 Unity Catalog에서 관리"
excerpt: "컨테이너 이미지를 catalog.schema.artifact 이름으로 Unity Catalog에 저장하고 권한으로 통제하는 기능. 푸시·조회·삭제 방법과 제약"

categories:
  - NewTech
tags:
  - [Tech Trends, Databricks, Artifact Registry, Unity Catalog, Docker, Container Image]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: 상태 미표기
permalink: /newtech/databricks-artifact-registry/

date: 2026-09-30
last_modified_at: 2026-12-10
---

Databricks 공식 문서를 확인해 정리했습니다. (확인일: 2026-12-10, AWS 문서 기준, 문서 최종 수정 2026-11-24) 직접 테스트한 내용은 없습니다.    
[Artifact Registry](https://docs.databricks.com/aws/en/artifact-registry/) · [Get started](https://docs.databricks.com/aws/en/artifact-registry/get-started) · [Troubleshooting](https://docs.databricks.com/aws/en/artifact-registry/troubleshooting)
{: .notice--warning}
관련 용어: [컨테이너 이미지의 태그와 digest](/dataengineering/term-container-image-tag-digest/)


# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | Docker 이미지를 Unity Catalog의 관리 대상 자산으로 저장하고, UC 권한으로 게시·조회·사용을 통제하는 레지스트리 |
| 상태 | 문서에 Beta/Preview 표기가 보이지 않음 (확인 필요: 릴리스 상태를 문서에서 찾지 못했다) |
| 리전 | 워크스페이스와 UC 메타스토어가 같은 리전이어야 하며, 문서가 나열한 14개 리전에서만 사용 (ap-northeast-1/2, ap-south-1, ap-southeast-1/2, ca-central-1, eu-central-1, eu-west-1/2/3, sa-east-1, us-east-1/2, us-west-2) |
| 요금 | 현재 이 기능 사용에 대한 요금은 부과하지 않으며, 요금은 변경될 수 있고 과금 전에 안내한다고 문서에 명시 |
| CLI 요구 | Databricks CLI 1.26.0 이상, Docker CLI |
| 확인일 | 2026-12-10 |

# 2. 왜 나왔나 (해결하려는 문제)

- 커스텀 컨테이너 이미지를 쓰는 작업(예: AI Runtime 워크로드, 커스텀 컨테이너 Job)은 이미지를 외부 레지스트리(ECR 등)에 두고 따로 인증·권한을 관리해야 했다. (일반 지식, 문서 근거 아님 — 확인 필요)
- Artifact Registry는 이미지를 **Unity Catalog 안에서** 같은 권한 체계로 관리하게 한다. 이미지는 UC 메타스토어와 같은 리전에 저장된다.

# 3. 핵심 개념·구성요소

| 개념 | 설명 (공식 문서) |
|---|---|
| Artifact | UC에 저장된 이름 붙은 컨테이너 이미지. `catalog.schema.artifact` 3단계 이름 |
| Tag | 버전을 가리키는 **변경 가능한** 별칭 (`catalog.schema.artifact:tag`). 같은 태그를 다시 푸시하면 가리키는 버전이 바뀜 |
| Image digest | 특정 버전을 가리키는 **불변** 식별자. 재현 가능한 배포에는 `latest` 같은 가변 태그 대신 digest 사용 권장 |
| Image acceleration | 푸시한 이미지를 pull 지연이 짧은 형식으로 자동 변환하는 최적화 |

# 4. 동작 방식

1. 게시자가 이미지를 `catalog.schema.artifact:tag`로 태그해 워크스페이스 레지스트리에 푸시한다.
2. UC가 지정한 catalog·schema 아래에 저장하고, 권한으로 게시·조회·읽기를 통제한다.
3. 사용자는 Catalog Explorer 또는 CLI로 이미지·버전을 찾는다.
4. 지원되는 Databricks 워크로드(예: 커스텀 이미지를 쓰는 Job)에서 이미지를 참조한다. (문서가 명시한 사용처는 AI Runtime 워크로드뿐이며 그 외 지원 범위는 확인 필요)

최소 권한은 다음과 같다. (공식 문서)

| 작업 | 필요한 권한 |
|---|---|
| 새 artifact 푸시 | `USE CATALOG`, `USE SCHEMA`, `CREATE VOLUME` |
| 새 버전 푸시·태그 이동 | `USE CATALOG`, `USE SCHEMA`, `WRITE VOLUME` |
| artifact·버전 조회 | `USE CATALOG`, `USE SCHEMA`, `READ METADATA` |
| 워크로드에서 이미지 사용 | `USE CATALOG`, `USE SCHEMA`, `READ VOLUME` |
| 버전 삭제 | `USE CATALOG`, `USE SCHEMA`, `READ VOLUME`, `WRITE VOLUME` |
| 소유권 이전·권한 부여 | `USE CATALOG`, `USE SCHEMA`, 소유자 또는 `MANAGE` |

푸시 인증은 두 가지다.

- 사용자: `databricks auth login --host <workspace-url> --profile <profile>` 후 `databricks auth docker configure --profile <profile>`. 레지스트리 호스트명이 출력된다.
- 서비스 프린시펄(CI/CD): OAuth M2M으로 `all-apis` 스코프 토큰을 발급해 `docker login -u oauthtoken`으로 로그인한다. 호스트명은 `<workspace-id>.container.<region>.cloud.databricks.com` 형식으로 직접 만든다.

# 5. 기존 기술과 비교

| 항목 | 외부 레지스트리(예: ECR) | Artifact Registry |
|---|---|---|
| 권한 관리 | 클라우드 IAM·레지스트리 정책 | Unity Catalog 권한 |
| 이름 체계 | 레지스트리별 | `catalog.schema.artifact` |
| 거버넌스·감사 | 클라우드 쪽 로그 | 워크스페이스 감사 로그(`unityCatalog`)에 푸시·조회·삭제 기록 |
| Docker 클라이언트로 pull | 가능 | **불가** (지원되는 Databricks 워크로드에서만 사용) |

# 6. 장점과 한계·주의점

**한계 (공식 문서)**

- Docker나 다른 레지스트리 클라이언트로 이미지를 pull하거나 blob을 내려받을 수 없다.
- Docker 인증용 OAuth 토큰은 1시간 뒤 만료된다. 푸시가 길어지면 나중 레이어에서 인증 실패가 날 수 있어 재시도가 필요하다.
- 30 GB를 넘는 이미지는 image acceleration 변환이 안 되며, 변환 실패 상태는 표시되지 않는다.
- OCI 태그 목록·삭제 요청은 지원하지 않는다. 태그만 따로 지울 수 없고, 버전을 지워야 태그도 사라진다.
- 같은 digest에 태그가 10개를 넘으면 UI·CLI·API가 10개만 보여 준다.
- artifact 이름: 소문자·숫자·`_`·`-`만, 최대 124자, 시작과 끝은 문자·숫자, `_`는 연속 2개까지이고 `-` 옆에는 불가.

**주의**

- 이미지에 자격 증명을 넣지 않는다. 버전은 불변이므로 넣어 버렸다면 즉시 폐기·교체하고 해당 버전을 삭제해야 한다.
- 삭제는 영구적이고 Catalog Explorer에서는 못 한다. CLI로 Software Artifacts API를 호출한다.

# 7. 도입 판단

- **적합한 경우**: 커스텀 이미지를 Databricks 워크로드에서 쓰고, 이미지 접근도 UC 권한으로 한곳에서 통제하고 싶을 때.
- **부적합한 경우**: 이미지를 Databricks 밖(로컬, EKS 등)에서 pull해야 할 때. 지원되는 Databricks 워크로드에서만 쓸 수 있다.
- **도입 전 확인할 것**: 워크스페이스 리전이 지원 목록에 있는지, 메타스토어와 같은 리전인지, 사용하려는 워크로드가 "지원되는 워크로드"에 포함되는지, 과금 시작 공지.
- **의견(추정)**: 요금이 아직 없다고 명시되어 있어도 변경 가능성을 문서가 밝히므로, 운영 전환 전에 과금 안내를 확인하는 편이 안전하다.

# 8. 시작하기 (공식 예제, 직접 실행 아님)

```bash
databricks auth login --host <workspace-url> --profile <profile>
databricks auth docker configure --profile <profile>

docker tag <local-image>:<local-tag> \
  <registry-hostname>/<catalog>.<schema>.<artifact>:<tag>
docker push <registry-hostname>/<catalog>.<schema>.<artifact>:<tag>

databricks software-artifacts list-software-artifacts \
  schemas/<catalog>.<schema> --profile <profile>
```

# 9. 성숙도·로드맵 메모

- 사용자 메모(9월 30일 확인)에는 "Catalog UI에서는 안 보이고 CLI로만 확인되는 것 같다"고 적혀 있었다. 현재 공식 문서(2026-11-24 수정)는 Catalog Explorer에서 schema의 **Overview → Software artifacts**로 artifact와 버전을 조회·소유권 이전할 수 있다고 설명한다. 그 사이 UI가 추가됐을 가능성이 있으나 시점은 확인하지 못했다. (확인 필요) 삭제는 지금도 CLI/API만 가능하다.
- 사용자 메모는 "UC volume에 저장"이라고 표현했다. 문서는 이미지를 "Unity Catalog의 관리 대상 자산(governed asset)"으로 저장한다고 쓰고, 권한 이름에 `VOLUME`이 들어간다(`CREATE VOLUME` 등). 문서가 UC 볼륨 객체라고 직접 말하는 문장은 찾지 못했다. (확인 필요)

# 10. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 이미지를 UC `catalog.schema.artifact`로 저장, 권한으로 통제 | 공식 문서 | Artifact Registry 개요, 직접 테스트 아님 |
| 2 | 지원 리전, 이미지 30 GB·토큰 1시간·태그 10개 한계 | 공식 문서 | Limitations 절 |
| 3 | 최소 권한 표, CLI 1.26.0 이상, 인증 방법 | 공식 문서 | Get started |
| 4 | 현재 사용 요금 없음, 변경 가능 | 공식 문서 | 개요·Get started의 note |
| 5 | 9월 30일 시점에 Catalog UI에서 안 보였다 | 사용자 확인(메모) | 현재 문서와 다름 (확인 필요) |
| 6 | 릴리스 상태 | 확인 못함 | 문서에서 Beta/GA 표기를 찾지 못함 (확인 필요) |
| 7 | ECR 등 외부 레지스트리 사용이 기존 방식 | 추정(일반 지식) | 문서 근거 아님 (확인 필요) |

# 11. 한 줄 정리

Artifact Registry는 Docker 이미지를 UC 권한 아래 두는 기능이며, Databricks 워크로드에서만 쓸 수 있고 외부 pull은 안 된다. 토큰 1시간·삭제는 CLI·릴리스 상태 미표기를 확인하고 쓴다.
