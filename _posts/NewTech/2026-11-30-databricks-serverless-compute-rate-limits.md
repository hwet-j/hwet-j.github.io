---
title:  "[기술동향/Databricks] 서버리스 컴퓨트 속도 제한(Rate limits): 작업 오토스케일 상한 설정 (Beta)"
excerpt: "Job·파이프라인용 서버리스 컴퓨트 객체를 만들고 Small~2X-Large 크기로 Spark executor의 오토스케일 상한을 정하는 기능. 비용 상한은 아님"

categories:
  - NewTech
tags:
  - [Tech Trends, Databricks, Serverless Compute, Rate Limit, Lakeflow Jobs]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: Beta
permalink: /newtech/databricks-serverless-compute-rate-limits/

date: 2026-11-30
last_modified_at: 2026-12-10
---

Databricks 공식 문서를 확인해 정리했습니다. (확인일: 2026-12-10, 문서 최종 수정 2026-11-17) 직접 테스트한 내용은 없습니다.    
[Manage serverless compute](https://docs.databricks.com/aws/en/compute/serverless/manage-serverless-compute#set-rate-limits-on-serverless-compute)
{: .notice--warning}
관련 용어: [서버리스 컴퓨트 객체](/dataengineering/term-serverless-compute-object/)


# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | 서버리스 **자동화 워크로드(Job, Lakeflow 파이프라인)** 가 Spark executor를 최대 어디까지 오토스케일할지 상한을 정하는 서버리스 컴퓨트 객체를 만든다 |
| 상태 | 속도 제한 기능은 **Beta** (공식 문서) |
| 활성화 | 워크스페이스 관리자가 Previews 페이지의 **Serverless Compute Rate Limit**를 켠다 |
| 크기 | Default 또는 Small ~ 2X-Large |
| 요금 | 문서에 별도 요금 언급 없음. 비용 상한이 아님(아래 참고) |
| 확인일 | 2026-12-10 |

# 2. 왜 나왔나 (해결하려는 문제)

- 서버리스는 부하에 따라 executor가 크게 늘 수 있어, 한 작업이 예상보다 많은 DBU를 쓰는 일이 생긴다.
- 작업별로 오토스케일 상한을 두어 폭주를 완화하려는 기능이다.

# 3. 핵심 개념·구성요소

**서버리스 컴퓨트 객체**는 서버리스 워크로드의 권한 경계를 정하는 리소스다. 워크스페이스에는 기본 객체 둘이 자동으로 있다.

| 기본 객체 | 대상 |
|---|---|
| Default Interactive Compute | 노트북, Databricks Connect |
| Default Automated Compute | Job, Lakeflow 파이프라인 |

- 권한 수준은 **Can Use**(워크로드 실행)와 **Can Manage**(크기·권한 편집)다.
- 기본 객체는 이름 변경·삭제·크기 편집이 안 된다. 크기를 가진 **사용자 지정 automated 객체**를 따로 만든다.

# 4. 동작 방식

크기별 대략적 executor 소비율은 다음과 같다. (공식 문서, 추정치)

| 크기 | executor 소비율(근사) |
|---|---|
| Small | 약 60 DBU/시간 |
| Medium | 약 120 DBU/시간 |
| Large | 약 240 DBU/시간 |
| X-Large | 약 480 DBU/시간 |
| 2X-Large | 약 960 DBU/시간 |

생성은 Compute → Serverless 탭 → Create serverless compute에서 이름과 크기를 정하고, 사용자·그룹에 Can Use를 부여한다. Job은 Compute 설정의 컴퓨트 정책(또는 Serverless compute 선택기)에서, 파이프라인은 Lakeflow 편집기에서 객체를 고른다. Jobs API는 job 클러스터에 `serverless_compute.policy_id`로 객체 ID를 지정한다.

# 5. 기존 기술과 비교

| 항목 | 기존 서버리스 Job | 속도 제한 적용 |
|---|---|---|
| executor 오토스케일 | 워크스페이스 기본 상한 | 객체 크기로 상한 지정 |
| 적용 대상 | Job, 파이프라인 | 동일 (노트북·Databricks Connect는 제외) |
| 비용 통제 | 별도 | **하드 상한 아님** |

# 6. 장점과 한계·주의점

- **비용 상한이 아니다.** 드라이버, REPL VM, GPU, 구체화 뷰·스트리밍 테이블 리프레시 비용은 제한하지 않고, 실제 사용량은 근사치를 넘을 수 있다.
- 한도는 워크로드마다 **독립적으로** 적용된다. 같은 객체를 쓰는 Job 둘은 각각 전체 상한을 받고, 한 Job 안의 서버리스 태스크들은 상한을 나눠 쓴다.
- 인터랙티브 워크로드(노트북, Databricks Connect)는 제한 대상이 아니다.
- 컴퓨트를 지정하지 않으면 Default Automated Compute로 돌고, 그 객체에 접근 권한이 없으면 Job이 실행되지 않는다.
- 시스템이 시작하는 백그라운드 컴퓨트는 서버리스 접근 통제에서 제외된다.
- 사용자가 권한을 잃으면 UI에서 서버리스 옵션이 사라지므로 접근을 빼기 전에 실행 중 워크로드를 확인한다.

# 7. 도입 판단

- **적합한 경우**: 팀·작업별로 서버리스 Job의 오토스케일 폭을 제한하고 싶을 때.
- **부적합한 경우**: 월 비용을 확실히 묶는 용도. 이 기능은 비용을 보장하지 않는다.
- **도입 전 확인할 것**: Previews 활성화, 제한 때문에 작업이 느려지는지(쿼리 기록의 `COMPUTE_SIZE` 인사이트로 영향 확인 가능), 접근 권한 설계.
- **의견(추정)**: 작은 크기로 시작해 `COMPUTE_SIZE` 인사이트를 보며 조정하는 방식이 무난하다.

# 8. 시작하기 (공식 문서 절차, 직접 실행 아님)

1. 관리자: Previews에서 Serverless Compute Rate Limit 활성화. (Previews 화면의 실제 항목명은 확인 필요)
2. Compute → Serverless 탭 → Create serverless compute → 이름, Size 선택 → Create.
3. 새 객체(Automated)의 Actions → Edit permissions에서 사용자에게 Can Use 부여.
4. Job의 Compute 설정에서 해당 객체를 선택.

# 9. 성숙도·로드맵 메모

- 문서가 Beta를 명시한다. 로드맵은 확인하지 못했다.
- 11월 30일 기준: "job compute용 서버리스 컴퓨트를 만들 수 있고, Previews에서 활성화하며 Size는 Default 또는 Small~2X-Large". 문서와 일치한다. 다만 이 "크기"는 컴퓨트 사양이 아니라 **오토스케일 상한**이라는 점에 유의한다.

# 10. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | Beta, Previews 설정으로 활성화 | 공식 문서 | Manage serverless compute, 직접 테스트 아님 |
| 2 | 크기별 DBU 근사값, 하드 상한 아님 | 공식 문서 | 같은 페이지 |
| 3 | Job·파이프라인에만 적용, 노트북 제외 | 공식 문서 | 같은 페이지 |
| 4 | 설정 방법(UI 절차) | 내가 아는 내용 + 공식 문서 | 화면 절차는 아는 대로 적었고 실제 화면에서 다시 확인하지는 않음 (확인 필요) |

# 11. 한 줄 정리

서버리스 속도 제한은 Job·파이프라인의 executor 오토스케일 상한을 크기로 정하는 Beta 기능이며, 비용을 묶어 주는 하드 상한은 아니다.
