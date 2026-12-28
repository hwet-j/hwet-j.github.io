---
title:  "[기술동향/Databricks] Genie Code CLI: 로컬 터미널에서 쓰는 Databricks 코딩 에이전트 (GA)"
excerpt: "내 PC의 터미널에서 로컬 파일과 Databricks 데이터·파이프라인·모델·앱을 한 대화로 다루는 코딩 에이전트. 2026-11-18 GA"

categories:
  - NewTech
tags:
  - [Tech Trends, Databricks, Genie Code, Coding Agent, CLI]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: GA
permalink: /newtech/databricks-genie-code-cli/

date: 2026-11-18
last_modified_at: 2026-12-28
---

Databricks 공식 문서와 릴리스 노트를 확인해 정리했습니다. (확인일: 2026-12-11) 직접 테스트한 내용은 없습니다.    
[Genie Code CLI](https://learn.microsoft.com/en-us/azure/databricks/genie-code/genie-code-cli)    
[릴리스 노트: GA (2026-11-18)](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/november#genie-code-cli-is-now-generally-available)    
[릴리스 노트: Beta (2026-10-06)](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/october#genie-code-cli-is-in-beta)    
[Genie Code](https://learn.microsoft.com/en-us/azure/databricks/genie-code/)
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | 로컬 터미널에서 실행하는 Databricks 전용 코딩 에이전트. 로컬 파일을 읽고 고치며 Databricks CLI로 데이터 탐색과 자산 배포를 수행 |
| 상태 | **GA** (2026-11-18 릴리스 노트). 2026-10-06에 Beta로 공개됨 |
| 버전·런타임·리전 | Unity Catalog 활성화, Partner-powered AI features(계정과 워크스페이스) 필요. 인증과 과금에 Databricks CLI 프로필 사용. macOS, Linux, Windows 지원. Designated Service이며 리전·Geo 설정에 따라 사용 불가 (일부 리전 제외: Azure West Central US, Qatar Central, AWS Jakarta, 정부 리전) |
| 제공 주체·요금 | Databricks. Genie pay-as-you-go 요금. 사용자별 월 무료 사용량 공유. 사람 사용자마다 월 150 DBU 무료(US East 기준 $10.50) |
| 확인일 | 2026-12-11 |

# 2. 왜 나왔나

- 터미널 코딩 에이전트는 로컬 파일과 명령 실행에는 강하지만, Databricks의 데이터, 파이프라인, 모델, 앱을 다루려면 스킬, MCP, 인증을 따로 구성해야 합니다.
- Genie Code CLI는 이를 **미리 구성한 상태**로 제공하는 것을 목표로 합니다. (공식 문서: "Databricks에 맞게 미리 구성")
- 모델은 Databricks가 제공하므로 **별도 모델 구독이 필요 없습니다.**

# 3. 핵심 개념·구성요소

| 구성요소 | 설명 (공식 문서) |
|---|---|
| 로컬 에이전트 | 내 컴퓨터에서 실행. 로컬 파일 읽기·수정, 명령 실행 |
| Databricks CLI 연동 | `databricks genie ask` 같은 `databricks genie` 명령으로 데이터 탐색과 질의 |
| 모델 | Databricks가 제공하고 Unity Gateway로 관리 |
| 스킬 | Databricks 에이전트 스킬 기본 설치(`~/.genie/skills/.system/`). 사용자 스킬은 `~/.genie/skills/`, 팀 공유는 저장소의 `.agents/skills/` |
| MCP | `genie mcp add`로 원격 또는 로컬 MCP 서버 연결, Databricks 관리형 MCP도 가능 |
| 프로젝트 지침 | 프로젝트 루트의 `AGENTS.md`를 시작할 때 읽음 |
| 가져오기 | `/import`로 Claude Code, Cursor 설정을 가져옴 |

# 4. 동작 방식

```
터미널에서 genie 실행 (프로젝트 디렉터리)
  -> Databricks CLI 프로필 선택(인증, 모델 접근, 과금에 사용)
  -> 프롬프트 입력
  -> 로컬: 파일 읽기·수정, 명령 실행 (Databricks 권한 통제 밖)
  -> 워크스페이스: 내 ID로 실행 (Unity Catalog 권한 적용)
```

- 워크스페이스 작업은 **내 Databricks ID**로 실행되어 Unity Catalog 권한이 적용됩니다. **로컬 작업(파일 편집, 명령 실행)은 Databricks가 통제하지 않습니다.** (공식 문서)
- Windows 11에서는 버전 0.5.1 이상에서 기본으로 Microsoft Execution Containers(MXC)로 로컬 명령을 격리합니다. (지원 기기에서만, 세부 조건은 문서 확인)

# 5. 기존 기술과 비교

| 항목 | 워크스페이스의 Genie Code | Genie Code CLI | 다른 코딩 에이전트 + Unity Gateway(`ug` CLI) |
|---|---|---|---|
| 실행 위치 | 워크스페이스(노트북, SQL 편집기 등) | 로컬 터미널 | 로컬 터미널 |
| 도구·스킬·지침 | 워크스페이스 기능 전체 | **별도**. 워크스페이스와 공유하지 않음 | 직접 구성 |
| 기능 범위 | 더 풍부한 완전판 | 워크스페이스 UI 기능 일부는 아직 없음 | 에이전트에 따라 다름 |
| 모델 | Databricks 제공 | Databricks 제공 | 사용하는 에이전트 설정에 따름 |
| 요금 | Genie pay-as-you-go | 같음. 같은 예산·무료 사용량 | |

- 공식 문서의 선택 기준: **이미 Databricks 스킬과 관리형 MCP를 설정한 다른 에이전트**가 있으면 `ug` CLI(예: `ug claude`)로 쓰고, 그렇지 않거나 **Databricks용 하니스 튜닝**이 필요하면 Genie Code CLI를 씁니다.

# 6. 장점과 한계·주의점

- 장점: 사전 구성(스킬, CLI 연동), 모델 구독 불필요, 기존 Genie 예산과 통합 관리, 사용량이 `system.billing.usage`에 `GENIE_CODE_CLI`로 기록됨(공식 문서).
- 한계: 워크스페이스 Genie Code의 모든 기능을 아직 포함하지 않음, 스킬은 **로컬 폴더에서만** 로드(워크스페이스 스킬은 내려받아야 함), 리전과 Geo 설정 제약, 파트너 AI 기능이 계정·워크스페이스 모두에서 켜져 있어야 함.
- 주의: 설치 안내가 `curl ... | bash` 형태의 스크립트 실행입니다. 설치 전에 스크립트 내용을 확인하세요. (일반 보안 원칙)
- 로컬 명령 실행은 Databricks의 통제 밖이므로 작업 디렉터리의 신뢰 확인 단계를 신중히 합니다.

# 7. 도입 판단

- **적합한 경우**: 로컬 스크립트·프로토타입을 만들며 Databricks 데이터와 파이프라인, 앱 배포까지 한 흐름으로 하고 싶을 때, 별도 모델 계약이 없을 때
- **부적합한 경우**: 노트북, 대시보드 등 워크스페이스 UI 기능이 핵심일 때(워크스페이스 Genie Code가 더 완전함), Designated Service 제약으로 리전에서 쓸 수 없을 때
- **도입 전 확인할 것**: 리전 가용성, 파트너 AI 기능 활성화, Unity Catalog 활성화, Databricks CLI 프로필, 예산 한도, 로컬 명령 실행 정책
- **의견(추정)**: 다른 코딩 에이전트를 이미 쓰는 팀은 `ug` CLI 방식과 비교해 선택하는 편이 낫습니다. 이 의견은 공식 문서의 선택 기준을 요약한 해석입니다.

# 8. 시작하기 (공식 문서, 직접 실행 아님)

```bash
# Linux 또는 macOS (설치 스크립트를 먼저 확인하세요)
curl -fsSL https://github.com/databricks/genie-code-cli/releases/latest/download/install.sh | bash
genie --version
cd my-project
genie
```

```bash
# MCP 서버 연결 예
genie mcp add <server-name> --url <server-url> --bearer-token-env-var <env-var-name>
```

# 9. 성숙도·로드맵 메모

- Beta(2026-10-06)에서 GA(2026-11-18)까지 약 6주입니다. (릴리스 노트 날짜 기준)
- 문서가 "아직 워크스페이스 기능을 모두 포함하지 않는다"고 명시하므로 기능은 계속 확장될 수 있습니다. 로드맵은 공개된 것이 없습니다.
- Genie Code 과금은 2026-07-08부터 pay-as-you-go로 문서에 안내됩니다.

# 9-1. 모델과 청구 (확인일 2026-12-11)

**기본 모델**

- Genie Code CLI는 Databricks가 제공하는 모델을 쓰며 별도 모델 구독이 필요 없습니다. 모델명은 CLI 문서에 없습니다.
- Partner-powered AI features 문서는 Genie Code 에이전트 기능을 **Azure OpenAI service 또는 Databricks, Inc.-hosted Models**가 처리한다고만 적습니다. 어떤 요청을 어느 쪽이 맡는지, 모델명이 무엇인지는 문서에 없습니다.
- 참고로 `ug claude`는 Unity Gateway로 다른 코딩 에이전트를 붙이는 경로이며 Genie Code CLI의 기본 모델과는 별개입니다.

**Genie 제품군 구분 (Partner-powered 문서 표 기준)**

| 기능 | 처리 모델(Partner-powered 켠 경우) |
|---|---|
| Genie Code 자동완성 | Azure Databricks |
| Genie Code 에이전트·비에이전트 | Azure OpenAI service 또는 Databricks-hosted Models |
| Genie Agents | Chat 모드는 Azure OpenAI 또는 Databricks-hosted, Agent 모드는 Databricks-hosted만 |
| Genie One | Azure OpenAI service 또는 Databricks-hosted Models |

- Genie Code CLI는 워크스페이스의 Genie Code와 **별개 경험**입니다. 도구, 스킬, 지침을 서로 공유하지 않고 워크스페이스 UI 기능을 모두 포함하지 않습니다.

**청구**

- 선택한 Databricks CLI 프로필의 Databricks 계정으로 청구되며, Genie Code와 같은 Genie pay-as-you-go 요금입니다. 사용자별 월 무료 사용량(150 DBU)은 Genie 제품과 공유합니다. Auto 같은 기본 모드가 아니라 **특정 모델을 직접 고르면** 그 모델 정가의 1.2배로 청구되고 무료 사용량도 적용되지 않습니다.
- 인증은 `databricks auth login`으로 만든 **OAuth U2M 프로필만** 지원합니다. M2M과 개인 액세스 토큰(PAT)은 쓸 수 없어 무인 자동화에는 맞지 않습니다.
- 예산은 다른 Genie 제품과 같은 Genie 예산으로 관리자가 관리합니다. 사용량은 `system.billing.usage`에서 `usage_metadata.genie.surface = 'GENIE_CODE_CLI'`로 조회합니다.
- Genie One과 Genie Agents는 2027-01-31까지 사용자(사람) 사용이 무료입니다. 서비스 프린시펄(자동화용 계정)은 제외되어 청구됩니다. Genie Code CLI에는 해당하지 않습니다. 출처: Genie Code 문서(Azure Databricks) 상단 Note, 다른 클라우드 문서는 확인하지 못함(확인 필요).
- Genie One 사용 중 Genie Code가 함께 동작하는 경우의 청구 방식은 문서에 없습니다(확인 필요). `system.billing.usage`의 `usage_metadata.genie.surface`로 직접 확인할 수 있습니다.
- 월 무료 사용량은 사람 사용자에게만 적용되고 서비스 프린시펄에는 적용되지 않습니다. 예산은 Unity Gateway 리소스 타입과 `databricks-product: genie` 태그로 만들며, 예산으로 무료 사용량을 없앨 수는 없습니다(Genie 예산 문서).

# 10. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | GA 2026-11-18, Beta 2026-10-06 | 공식 블로그·릴리스 노트 | Azure Databricks 릴리스 노트 2026년 11월, 10월 |
| 2 | 구성요소, 요구사항, 설치, 스킬, MCP, 지역 제약, 과금, FAQ | 공식 문서 | Genie Code CLI 문서 (직접 테스트 아님) |
| 3 | Genie Code의 pay-as-you-go 시작일 | 공식 문서 | Genie Code 문서 |
| 4 | 무료 사용량 150 DBU, 특정 모델 1.2배 | 공식 요금 페이지 | Genie 요금 페이지 (2026-12-28 확인) |
| 4-1 | 호스팅 제공자(Azure OpenAI 또는 Databricks-hosted), 모델명 비공개 | 공식 문서 | Partner-powered AI features 문서 (Azure Databricks 기준, AWS 문서는 읽지 못함) |
| 4-3 | Genie One·Agents 무료 기간(~2027-01-31), 청구·예산·시스템 테이블 | 공식 문서 | Genie Code, Genie Code CLI 문서 |
| 4-4 | 요구사항, 지역 제약, Genie One·Agents 무료 기간 | 공식 문서 | 2026-12-24 재확인 |
| 5 | 도입 판단 의견 | 추정 | 공식 문서 비교 기준을 요약한 해석 |

# 11. 한 줄 정리

Genie Code CLI는 Databricks 스킬과 CLI 연동이 사전 구성된 로컬 코딩 에이전트로, 2026-11-18 GA되었지만 워크스페이스 Genie Code의 모든 기능을 대체하지는 않는다.

# 🔗 참고
- [Genie Code CLI](https://learn.microsoft.com/en-us/azure/databricks/genie-code/genie-code-cli)
- [Genie Code](https://learn.microsoft.com/en-us/azure/databricks/genie-code/)
- [릴리스 노트 2026년 11월](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/november)
- [릴리스 노트 2026년 10월](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/october)
