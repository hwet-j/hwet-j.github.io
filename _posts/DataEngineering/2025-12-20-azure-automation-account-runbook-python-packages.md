---
title:  "[DE/Azure Automation] Automation Account와 Runbook, Python 패키지 업로드"
excerpt: "Azure Automation Account의 역할, Managed Identity로 코드에 계정 정보 없이 VM ON/OFF를 자동화하는 방법, Python 3.10 Runbook에 .whl 패키지를 올릴 때 의존성까지 받는 방법"

categories:
  - Infra
tags:
  - [Azure, Automation Account, Runbook, Managed Identity, Python]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/azure-automation-account-runbook-python-packages/

date: 2025-12-20
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Azure Automation 소개](https://learn.microsoft.com/en-us/azure/automation/automation-intro)    
[Python 3 패키지 관리](https://learn.microsoft.com/en-us/azure/automation/python-3-packages)    
[Runtime Environment 관리](https://learn.microsoft.com/en-us/azure/automation/manage-runtime-environment)    
[Automation 보안 개요(Managed Identity)](https://learn.microsoft.com/en-us/azure/automation/automation-security-overview)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- 개념·제약(Managed Identity 권장, Python 3.10 wheel 전용 등)은 **공식 문서로만 확인**했고 직접 테스트는 아닙니다.
- 생성 절차와 `pip download` 명령은 **직접 작업하며 기록한 절차와 화면**에 근거합니다. 아래 "이 글의 근거" 표 참고.

# 1. 상황

Azure VM을 정해진 시간에 켜고 끄거나, 정기 스크립트를 클라우드에서 돌려야 합니다. (이 글의 작업에서 Runbook은 아래 "중계 릴레이" 용도로도 사용했습니다.) 스크립트를 VM이나 로컬 PC에 두면 계정·비밀번호를 코드에 넣어야 하고 서버 관리도 따로 필요합니다.

# 2. 핵심 개념

## 2-1. Automation Account

- Runbook, 스케줄, 권한(자격 증명·ID)을 담는 **컨테이너**입니다.
- 계정에 **Managed Identity**를 붙이면 Runbook 코드에 ID·비밀번호를 넣지 않고 Azure 리소스(예: VM 시작/중지)를 제어할 수 있습니다.
- 공식 문서 기준 Runbook 인증은 Managed Identity가 **권장·기본 방식**입니다. 비밀을 발급·교체할 필요가 없기 때문입니다.

## 2-2. Runbook

- Automation Account 안에서 **실제로 실행되는 스크립트**입니다. PowerShell, Python 등으로 작성하며 스케줄로 실행할 수 있습니다. 웹훅 실행은 PowerShell Runbook에서 쓰고, **Python Runbook은 웹훅 실행을 지원하지 않습니다**(공식 문서).

| 구분 | 역할 |
|---|---|
| Automation Account | 실행 환경·권한·스케줄을 담는 그릇 |
| Managed Identity | 코드에 비밀 없이 Azure 리소스에 접근하기 위한 ID |
| Runbook | 실행할 스크립트(예: VM ON/OFF) |

## 2-3. Runbook을 중계 릴레이로 사용한 구성

Runbook은 VM 제어만이 아니라 **알림 중계 역할**로 사용했습니다.

1. Databricks가 Runbook의 **webhook**으로 요청을 보낸다.
2. Runbook이 받은 정보를 가공한다.
3. 가공한 내용을 **Telegram**으로 알림 전송한다.

- 이 구성은 업무에서 구성해 본 경험을 바탕으로 적었고, 세부 구현(페이로드 형식, 인증, 실패 처리)은 아직 정리하지 못했습니다. 정리되는 대로 보강하겠습니다.
- webhook은 클라이언트가 **HTTP POST**로 호출하면 연결된 Runbook을 시작합니다. 보낸 데이터는 `WebhookData` 매개변수로 받습니다. **URL 안에 보안 토큰이 들어 있어** 추가 인증 없이 실행되므로 비밀번호처럼 보관하고, 만료일도 관리해야 합니다. (공식 문서)
- webhook으로 시작할 수 있는 것은 PowerShell Runbook입니다. Python Runbook은 지원하지 않습니다. (공식 문서)

# 3. 테스트 절차

## 3-1. Automation Account 생성

Azure 포털의 Automation Accounts 목록에서 **Create**로 만듭니다.

![Automation Accounts 목록의 Create 버튼](/assets/images/azure-automation/automation-account-create.png)

## 3-2. Runbook 생성

계정 안의 Runbooks에서 **Create a runbook**으로 만듭니다. 언어와 런타임 버전은 만든 뒤 바꿀 수 없습니다(공식 문서).

![Runbooks 목록과 Create a runbook](/assets/images/azure-automation/runbooks-create.png)

## 3-3. Python 패키지 업로드

Python packages 메뉴에서 `.whl` 파일을 올립니다.

![Python packages 화면](/assets/images/azure-automation/python-packages.png)

# 4. 문제: 패키지를 올렸는데 import가 실패하는 경우

## 4-1. 원인

- Python 3.10 Runbook은 **기본 설치된 패키지가 없습니다.**
- Python 3.10은 **wheel(.whl) 파일만** 지원합니다.
- 패키지 하나만 올리면 안 되고 **의존 패키지도 모두** 올려야 합니다. 예: `requests`는 `urllib3`, `certifi`, `idna`, `charset-normalizer`가 필요합니다.
- wheel 파일명의 `cp310`(Python 3.10)과 `manylinux_x86_64`(Linux 64비트 샌드박스)가 맞아야 합니다.

## 4-2. 변경 전 (일반 pip)

```bash
pip install requests
# 또는 로컬 환경(Windows 등)에 맞는 wheel이 내려받아져 Azure에서 맞지 않을 수 있음
```

## 4-3. 변경 후 (대상 플랫폼 지정 다운로드)

```bash
pip download requests --dest . --only-binary=:all: \
  --platform manylinux2014_x86_64 \
  --python-version 3.10 --implementation cp --abi cp310
```

- `--dest .`가 현재 폴더에 받습니다. `requests`와 의존 패키지 wheel이 함께 내려옵니다.
- 내려받은 `.whl`을 **모두** Python packages에 업로드합니다.
- wheel이 없는 패키지는 문서상 64비트 Linux + Python 3.10.x 환경에서 소스로 빌드해야 합니다.

# 5. 주의점

- Python 2.7, 3.8은 더 이상 지원되지 않으므로 **3.10만** 권장됩니다(공식 문서). 만든 Runtime Environment의 언어·버전은 바꿀 수 없으므로, 버전을 올릴 때는 **새 Runtime Environment를 만들어 Runbook에 연결**합니다.
- 공식 문서의 "의존성 포함 패키지 가져오기" 절은 Python 3.8 Runbook 스크립트용이라 3.10에는 그대로 쓰지 않습니다.
- Managed Identity를 쓰려면 대상 리소스(VM 등)에 맞는 역할 할당이 별도로 필요합니다. (확인 필요: 사용 중인 구독의 필요 역할)
- Runtime Environment 기능은 일부 리전(Brazil Southeast, Gov 클라우드)에서 쓸 수 없다고 문서에 나옵니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| Automation Account는 Runbook·스케줄·권한의 컨테이너 | 공식 문서 | Azure Automation 소개 (직접 테스트 아님) |
| Managed Identity가 Runbook 인증의 권장·기본 방식 | 공식 문서 | Automation 보안 개요 (직접 테스트 아님) |
| Python 3.10은 기본 패키지 없음, wheel만 지원, `cp310` + `manylinux_x86_64` | 공식 문서 | Python 3 패키지 관리 (직접 테스트 아님) |
| Python 2.7·3.8 미지원 | 공식 문서 | Python 3 패키지 관리, 포털 배너 |
| `requests` 의존 패키지(urllib3, certifi, idna, charset-normalizer) | 공식 패키지 정보 | PyPI의 requests 2.34.2 |
| `pip download` 플래그 조합 | 내가 아는 내용 + 공식 문서 | 문서의 cp310·manylinux 요건과 일치. 실행 결과는 기록 없음 |
| Databricks → Runbook webhook → 가공 → Telegram 알림 중계 구성 | 업무 경험 | 구현 세부와 실행 결과는 기록 없음 (확인 필요) |
| 생성 절차(계정, Runbook, 패키지 업로드) | 직접 작업한 화면 | 포털 화면 확인. 포털 버전·날짜 기록 없음 |
| Managed Identity로 VM ON/OFF 가능 | 내가 아는 내용 | 실제 VM ON/OFF 실행 결과는 기록 없음 (확인 필요) |

# 한 줄 정리

Automation Account는 Runbook과 권한을 담는 그릇이고, Managed Identity를 쓰면 코드에 비밀 없이 VM을 제어할 수 있으며, Python 3.10 Runbook에는 `cp310` Linux wheel과 의존 패키지를 모두 올려야 합니다.

# 🔗 참고
- [Azure Automation 소개](https://learn.microsoft.com/en-us/azure/automation/automation-intro)
- [Python 3 패키지 관리](https://learn.microsoft.com/en-us/azure/automation/python-3-packages)
- [Runtime Environment 관리](https://learn.microsoft.com/en-us/azure/automation/manage-runtime-environment)
- [Automation 보안 개요](https://learn.microsoft.com/en-us/azure/automation/automation-security-overview)
