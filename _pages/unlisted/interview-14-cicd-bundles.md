---
title:  "[DE/면접] Q14. Databricks CI/CD와 Declarative Automation Bundles"
layout: single
permalink: /dataengineering/interview-cicd-bundles/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 14
excerpt_text: "번들 구조, 명령, 배포 모드, CI/CD 흐름"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-24
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-24)    
[Declarative Automation Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/) · [Deployment modes](https://docs.databricks.com/aws/en/dev-tools/bundles/deployment-modes) · [CI/CD on Databricks](https://docs.databricks.com/aws/en/dev-tools/ci-cd/)
{: .notice--warning}

# 한 줄로

**Job과 파이프라인 설정, 코드를 파일로 만들어 Git에 두고, 자동으로 검증하고 환경별로 배포**합니다.

# 1. 용어

| 용어 | 뜻 |
|---|---|
| CI | 코드를 합칠 때마다 자동으로 빌드·테스트 |
| CD | 검증된 결과를 자동으로 배포 |
| IaC | 설정을 화면이 아니라 코드 파일로 관리 |
| Declarative Automation Bundles | Databricks 리소스와 코드를 YAML로 정의해 배포하는 도구. **이전 이름 Databricks Asset Bundles** |

# 2. 왜 필요한가

화면에서 Job을 직접 고치면 누가 무엇을 바꿨는지, dev와 prod가 같은지 알기 어렵습니다. 파일로 두면 리뷰, 이력, 되돌리기가 됩니다.

# 3. 구조 예

```
sales_etl/
  databricks.yml
  resources/sales_job.yml
  src/ingest.py
  tests/test_ingest.py
```

```yaml
bundle:
  name: sales_etl

variables:
  catalog:
    default: dev

include:
  - resources/*.yml

targets:
  dev:
    mode: development
    default: true
  prod:
    mode: production
    variables:
      catalog: prod
```

```yaml
resources:
  jobs:
    sales_job:
      name: sales_job
      tasks:
        - task_key: ingest
          notebook_task:
            notebook_path: ../src/ingest.py
            base_parameters:
              catalog: ${var.catalog}
```

`src/ingest.py`의 첫 줄에는 `# Databricks notebook source`가 있어야 노트북으로 인식됩니다. 일반 Python 파일이면 `spark_python_task`를 씁니다.

(컴퓨트 설정은 생략했습니다. 직접 실행해 보지 않은 예시입니다.)

# 4. 명령

```bash
databricks bundle validate
```

```bash
databricks bundle deploy -t dev
```

```bash
databricks bundle run -t dev sales_job
```

# 5. 배포 모드 차이

| development 모드 | production 모드 |
|---|---|
| 리소스 이름 앞에 `[dev 사용자]` 접두어 | 파이프라인이 `development: false`인지 검증 |
| 스케줄과 트리거 일시 중지 | 타깃에 지정한 Git 브랜치 검증 |
| 동시 실행 허용, 배포 잠금 해제 | 더 엄격한 검증 |

# 6. CI/CD 흐름

```
개발(브랜치) → PR → CI: 단위 테스트, bundle validate
  → main 병합 → dev/staging 배포, 통합 테스트
  → 승인 → prod 배포
```

도구는 GitHub Actions, Azure DevOps, Jenkins 등을 씁니다. 운영 배포는 사람 계정이 아닌 **서비스 프린시플**로 하고 비밀 값은 CI의 secret에 둡니다.

# 7. 답변 예시

**써 본 경우** (해당할 때만)

> [어떤 Job]을 번들로 정의해 [도구]에서 검증하고 타깃별로 배포했습니다.

**안 써 본 경우**

> 실무에 적용해 보지는 않았지만, Job과 코드를 YAML로 정의해 `bundle validate`, `deploy -t`로 환경별 배포하는 방식으로 이해하고 있습니다. 배포 모드로 dev에서는 스케줄이 멈추고, prod에서는 브랜치 검증을 하는 것까지 알고 있습니다.

작은 Job 하나를 직접 배포해 보면 답이 훨씬 구체적이 됩니다.

# 8. 꼬리 질문

**Q. 테스트는?** 변환 로직을 함수로 분리해 pytest로 단위 테스트하고, dev 타깃에서 작은 데이터로 통합 실행합니다.

**Q. 롤백은?** Git에서 이전 버전으로 되돌려 다시 배포합니다. 데이터 되돌리기(Delta `RESTORE`)는 별개로 생각해야 합니다.

**Q. Git folders와 차이는?** Git folders는 작업 공간에서 저장소를 연결해 개발하는 기능이고, 번들은 리소스까지 정의해 배포하는 방법입니다.

# 9. 스스로 점검

- dev와 prod 모드 차이를 두 가지 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q13. Spark 클러스터 실행 구조 (driver, worker)](/dataengineering/interview-cluster-architecture/)    
다음: [Q15. 테이블 history 조회](/dataengineering/interview-table-history/)
