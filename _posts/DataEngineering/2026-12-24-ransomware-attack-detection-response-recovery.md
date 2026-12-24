---
title: "[DE/Security] 랜섬웨어 — 공격 방식, 영향, 탐지, 대응, 복구, 예방"
categories:
  - Security
permalink: /dataengineering/ransomware-attack-detection-response-recovery/
tags:
  - Ransomware
  - Incident Response
  - Backup
  - Logging
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Microsoft ARTEX 분석](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/) · [ARTEX 방어 가이드](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) · [human-operated ransomware](https://learn.microsoft.com/en-us/security/ransomware/human-operated-ransomware) · [랜섬웨어 방어 안내](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware) · [Controlled folder access](https://learn.microsoft.com/en-us/defender-endpoint/controlled-folders) · [SMB](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3) · [CISA StopRansomware](https://www.cisa.gov/stopransomware/ransomware-guide) · [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) · [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) · [SSE-C](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html) · [Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html) · [Delta VACUUM](https://docs.databricks.com/aws/en/delta/vacuum)
{: .notice--warning}

# 0. 먼저 결론

- 랜섬웨어는 **데이터를 못 쓰게 만들거나 빼낸 뒤 돈을 요구하는 공격**입니다.
- Windows만의 문제가 아닙니다. Linux 서버, 가상화 서버, 클라우드 저장소, 데이터베이스도 대상입니다.
- 감염 여부는 **문자열 하나가 아니라 행동의 흐름**으로 판단합니다.
- 최후의 방어선은 **공격자가 지울 수 없는 백업**과, 실제로 복원해 본 경험입니다.

# 이 글에 나오는 말

아래 풀이는 처음 읽는 사람을 위해 줄여 쓴 일반적인 설명입니다. (확인 필요)

| 말 | 쉬운 뜻 |
|---|---|
| 암호화 / 복호화 | 키 없이는 못 읽게 바꾸는 것 / 다시 읽을 수 있게 되돌리는 것 |
| [RaaS](/dataengineering/term-raas/) | 랜섬웨어를 빌려주고 수익을 나누는 방식 |
| 피싱 | 믿을 만한 곳처럼 꾸며 파일을 열거나 비밀번호를 넣게 만드는 속임수 |
| RDP | 다른 Windows PC의 화면에 접속해 조작하는 원격 데스크톱 |
| VPN | 밖에서 회사 내부망에 접속하는 통로 |
| SMB | Windows의 파일·프린터 공유 방식 |
| 백도어 | 나중에 다시 들어오려고 몰래 만들어 둔 뒷문 |
| [내부 이동](/dataengineering/term-lateral-movement/) | 처음 뚫은 장비에서 다른 장비로 옮겨 가는 것 |
| ESXi | 한 장비에서 가상 서버 여러 대를 돌리는 VMware의 소프트웨어 |
| 섀도 복사본 | Windows가 남겨 두는 특정 시점의 파일 복사본 |
| [User-Agent](/dataengineering/term-user-agent/) | 접속한 프로그램이 스스로 적어 보내는 이름 |
| [IOC](/dataengineering/term-ioc/) | 침해를 의심하게 하는 흔적 |
| 웹셸 | 웹 서버에 심어 두고 웹 요청으로 명령을 실행하는 파일 |
| 리버스 셸 | 감염된 서버가 공격자에게 먼저 접속해 명령을 받는 방식 |
| SSRF | 서버를 속여 공격자가 원하는 주소로 대신 요청하게 만드는 취약점 |
| [EDR](/dataengineering/term-edr/) | PC·서버의 동작을 지켜보고 이상 행동을 탐지·차단하는 도구 |
| MFA | 비밀번호에 휴대폰 승인 같은 확인을 하나 더하는 로그인 |
| WAF | 웹 요청을 검사해 공격을 거르는 방화벽 |
| [불변 백업](/dataengineering/term-immutable-backup/) | 정해진 기간에는 고치거나 지울 수 없는 백업 |
| IAM 역할 | AWS에서 필요할 때 임시 권한을 받아 쓰는 방식 |
| SSE-C | 요청할 때 보낸 키로 S3가 객체를 암호화하는 방식 |

# 1. 랜섬웨어란

Ransom(몸값) + software. 파일이나 시스템을 암호화해 사용할 수 없게 하고, 복호화 대가를 요구합니다.

| 갈취 방식 | 내용 | 백업으로 해결되나 |
|---|---|---|
| 암호화 | 파일, 디스크를 잠금 | 온전한 백업이 있으면 복구 가능 |
| 유출 협박(이중 갈취) | 먼저 빼내고 공개하겠다고 협박 | **해결 안 됨** |
| 파괴, 삭제 | 데이터와 백업을 삭제 | 분리·불변 백업이 있어야 함 |

| 유형 | 특징 |
|---|---|
| 자동 확산형 | 피싱, 악성 파일로 퍼짐 |
| 사람이 조작하는 공격(human-operated) | 공격자가 침투 후 내부를 살피며 피해가 큰 곳을 골라 암호화 |
| RaaS | 랜섬웨어를 만든 쪽과 침투하는 쪽이 나뉜 [서비스형 구조](/dataengineering/term-raas/) |

# 2. 공격 흐름

```
① 초기 침투 → ② 거점 유지·탐지 회피 → ③ 계정 탈취
→ ④ 내부 이동 → ⑤ 데이터 유출 → ⑥ 백업 무력화 → ⑦ 암호화·협박
```

| 단계 | 흔한 방법 |
|---|---|
| 초기 침투 | 피싱 메일, 외부에 열린 원격 접속(RDP, VPN), 패치 안 된 웹·장비 취약점, 유출된 비밀번호 |
| 거점 유지 | 백도어, 원격 제어 도구, 예약 작업·서비스 등록, 새 계정 |
| 계정 탈취 | 메모리의 자격 증명, 설정 파일과 `.env`의 키 |
| [내부 이동](/dataengineering/term-lateral-movement/) | 파일 공유, 원격 관리 기능, 관리자 계정 재사용 |
| 유출 | 압축 후 외부 저장소로 전송 |
| 백업 무력화 | 백업 서버·스냅샷 삭제, 복원 기능 끄기 |
| 암호화 | 업무 시간 밖에 한꺼번에 실행 |

침투부터 암호화까지 시간 차가 있는 경우가 많습니다. **암호화 전에 잡을 기회**가 그 사이에 있습니다.

# 3. 영향 범위

| 대상 | 영향 |
|---|---|
| PC | 문서, 사진, 데스크톱 파일 |
| 파일 서버, 네트워크 드라이브 | 연결된 사용자 권한으로 **공유 폴더까지** 암호화 |
| 동기화 폴더 | 암호화된 파일이 클라우드에 그대로 동기화될 수 있음(버전 기록이 있으면 되돌림) |
| 데이터베이스 | 데이터 파일 암호화, 테이블 삭제 |
| 가상화 서버(ESXi 등) | 가상 디스크 암호화 시 그 위의 **서버 전체**가 중단 |
| 클라우드 | 탈취한 키로 객체 삭제·재암호화, 스냅샷 삭제 |
| 백업 | 같은 계정·네트워크에 있으면 함께 손상 |
| 업무 | 서비스 중단, 개인정보 유출 신고, 고객 통지, 신뢰 손실 |

## 3-1. Windows가 취약해서인가, 파일이 취약해서인가

절반씩 맞습니다.

**Windows가 자주 거론되는 이유** (일반적인 설명)

- 사용자와 업무 PC가 많아 Windows용 공격 도구가 많이 만들어져 있습니다.
- 기업에서는 계정이 중앙(Active Directory)에서 관리되어, **관리자 계정 하나를 뺏기면 여러 대**에 퍼질 수 있습니다.
- 파일 공유(SMB), 원격 데스크톱(RDP)처럼 편리한 기능이 내부 이동 통로가 됩니다.
- 오래된 프로토콜인 SMBv1이 남아 있으면 위험합니다. Microsoft는 사용 중지를 권하며, Windows 11과 Windows Server 2019 이후에는 기본 설치되지 않습니다.

**"Windows라서 걸리고 Linux는 안전하다"는 틀렸습니다.** Linux와 ESXi를 겨냥한 암호화 도구가 있고, 클라우드 저장소 공격은 운영체제와 무관하게 **권한**만 있으면 됩니다.

**파일이 취약하다는 말의 뜻**

파일 자체의 결함이 아닙니다. 프로그램은 **실행한 사용자의 권한**을 그대로 가지므로, 내가 고칠 수 있는 파일은 내 계정으로 실행된 악성 프로그램도 고칠 수 있습니다. 그래서 대책은 파일 형식이 아니라 **권한 최소화와 백업 분리**입니다.

# 4. 감염되었는지 아는 방법

## 4-1. 눈에 보이는 증상

| 증상 | 설명 |
|---|---|
| 확장자가 바뀌고 열리지 않음 | 암호화 |
| 협박 메모 파일, 바탕화면 변경 | 암호화 후 단계 |
| CPU·디스크 사용량 급증 | 대량 암호화 중일 수 있음 |
| 백신·로깅이 꺼짐 | 탐지 회피 |
| 백업 작업 실패, 스냅샷이 사라짐 | 백업 무력화 |

협박 메모를 봤다면 이미 늦은 단계입니다. 아래 흔적을 먼저 봅니다.

## 4-2. Windows 이벤트 로그

| 이벤트 ID | 로그 | 의미 |
|---|---|---|
| 1102 | Security | 감사 로그가 지워짐 |
| 4625 | Security | 로그인 실패(반복되면 무차별 대입) |
| 4624 (유형 10) | Security | 원격 데스크톱 로그인 성공 |
| 4720, 4732 | Security | 계정 생성, 로컬 그룹에 추가 |
| 4698 | Security | 예약 작업 생성 |
| 7045 | System | 서비스 설치 |

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102,4720,4732,4698; StartTime=(Get-Date).AddDays(-7)}
```

감사 정책이 꺼져 있으면 일부 이벤트는 남지 않습니다. 섀도 복사본 삭제 명령(`vssadmin delete shadows` 등)이 실행 기록에 있으면 강한 경고 신호입니다. (일반적으로 알려진 내용)

## 4-3. 웹 서버 로그와 User-Agent

[User-Agent](/dataengineering/term-user-agent/)는 접속한 프로그램이 **스스로 적어 보내는 이름**입니다.

| 문자열 | 정체 | 해석 |
|---|---|---|
| `artex-enrich/*` | ARTEX가 새 웹 자산의 제목을 확인할 때 쓰는 값 | 발견 시 조사 |
| `norma/*` | ARTEX 에이전트의 웹 가져오기 도구 | 발견 시 조사 |
| `Go-http-client/1.1`, `/2.0` | **Go 언어 HTTP 라이브러리의 기본값** | 정상 도구도 사용. 단독으로는 증거 아님 |
| `curl/*`, `Wget/*`, `python-requests/*` | 일반 도구 | 평소에 없던 경로·빈도일 때 의심 |

```bash
zgrep -hiE 'artex-enrich/|norma/|Go-http-client/' /var/log/nginx/access.log*
```

**왜 검사하나:** 자동화 공격 도구가 기본값을 바꾸지 않은 채 다니는 경우가 있어 빠르게 걸러낼 수 있습니다. 반대로 값을 바꾸면 피할 수 있으므로 **"없으면 안전"이 아닙니다.**

## 4-4. ARTEX란

- AI 에이전트 여러 개가 정찰과 공격 시도를 나눠 수행하는 **AI 침투 테스트 플랫폼**입니다. 2026년 7월 오픈소스로 공개됐고, 10월에 원 개발자가 코드를 내렸으나 복제본이 남아 있습니다.
- Microsoft는 금전 목적 공격 그룹(Storm-3358)이 금융 분야 대상에 악용했다고 발표했습니다. 인터넷에 열린 시스템을 훑고, 파일 업로드·SSRF 취약점을 이용해 원격 제어 도구를 심었습니다.
- **ARTEX는 랜섬웨어가 아닙니다.** 확인한 Microsoft 글 두 편에는 랜섬웨어와의 연결이 없습니다.

Microsoft는 가장 믿을 만한 신호를 **행동**이라고 설명합니다.

| 볼 것 | 예 |
|---|---|
| 웹 서버 프로세스가 셸을 실행 | `httpd`, `w3wp.exe`, `php-fpm` → `bash`, `cmd.exe`, PowerShell |
| 업로드·웹 디렉터리의 새 스크립트 | 웹셸 |
| 비밀 파일을 짧은 시간에 연속 읽기 | `/etc/shadow`, `.env`, 키 파일 |
| 서버에서 밖으로 나가는 낯선 접속 | 파일 공유·webhook 서비스, 리버스 셸 |

이런 흔적을 [IOC](/dataengineering/term-ioc/)라고 합니다.

## 4-5. AI를 쓰는 공격이 다른 점

- 정찰에서 침투 시도까지 **속도가 빠르고** 막히면 방법을 바꿔 시도합니다.
- 특정 문자열 차단만으로는 멈추기 어렵습니다(Microsoft).
- ESXi를 노린 랜섬웨어 조직이 AI 코딩 도구를 침투 작업에 썼다는 보안업체 분석도 있습니다. (확인 필요)

## 4-6. 클라우드와 데이터 플랫폼

| 로그 | 볼 것 |
|---|---|
| AWS CloudTrail | 낯선 위치의 키 사용, 정책 변경, 대량 삭제, 백업·버전 설정 변경 |
| S3 | 대량 `DeleteObject`, 객체 재작성(데이터 이벤트 로깅 필요) |
| Databricks 감사 로그 | 새 토큰, 권한 변경, 대량 DROP·DELETE |
| Delta `DESCRIBE HISTORY` | 누가 언제 `DELETE`, `OVERWRITE`, `VACUUM`을 했는지 |

# 5. 감염되었을 때 대응

순서가 중요합니다. CISA 가이드의 흐름을 바탕으로 정리했습니다.

| 순서 | 할 일 |
|---|---|
| 1 | **격리**: 감염 시스템의 네트워크를 끊음. 공격자가 눈치채지 않게 전화 등 별도 수단으로 연락 |
| 2 | 네트워크에서 분리할 수 없을 때 전원 차단 검토(메모리 증거가 사라짐) |
| 3 | **증거 보존**: 대표 장비의 디스크 이미지와 메모리, 로그, 협박 메모, 암호화 파일 샘플 |
| 4 | 범위 확인: 어느 계정·서버·데이터가 영향받았나, 유출 흔적이 있나 |
| 5 | 탈취 가능성이 있는 **계정·키 전부 교체**, 세션 만료 |
| 6 | 신고와 외부 도움 |
| 7 | 침투 경로를 막은 뒤 복구 |

## 하지 말아야 할 것

- 암호화된 파일이나 협박 메모 삭제
- 증거를 남기기 전에 포맷·재설치
- 침투 경로를 모른 채 백업 복원(다시 감염)
- 같은 관리자 비밀번호로 계속 작업

## 몸값

CISA 가이드는 **지불하지 말 것을 강하게 권합니다.** 지불해도 복구나 유출 자료 삭제가 보장되지 않고, 다음 공격의 자금이 됩니다.

## 국내 신고

| 항목 | 내용 |
|---|---|
| 침해사고 신고 | 정보통신서비스 제공자는 **알게 된 때부터 24시간 이내** 과학기술정보통신부 또는 KISA에 신고 (확인 필요) |
| 상담 | KISA **118**, 보호나라 (확인 필요) |
| 개인정보 유출 | 개인정보보호법에 따른 통지·신고(72시간)를 별도 확인 (확인 필요) |

법령은 2026년에 개정이 있었으므로 최신 조문을 확인합니다.

# 6. 복구

```
침투 경로 차단 → 깨끗한 환경 준비 → 백업 무결성 확인 → 우선순위 순 복원 → 감시 강화
```

1. **백업이 감염 전 시점인지** 확인합니다. 공격자가 오래 머물렀다면 최근 백업에도 백도어가 있을 수 있습니다.
2. 기존 서버를 고치기보다 **새로 만들어** 복원합니다.
3. 계정·인증 서버 → 네트워크 → 핵심 업무 순으로 올립니다.
4. 복호화 도구가 있는지 [No More Ransom](https://www.nomoreransom.org)에서 확인합니다. 모든 랜섬웨어에 있는 것은 아닙니다. (확인 필요)
5. 복원 후 같은 흔적이 다시 나타나는지 지켜봅니다.

## 6-1. 데이터 플랫폼의 복구 수단과 한계

| 수단 | 되돌릴 수 있는 것 | 한계 |
|---|---|---|
| S3 Versioning | 덮어쓰기, 삭제 표시 | 버전까지 지울 권한이 있으면 무력화 |
| S3 Object Lock | 보존 기간 동안 버전 보호 | Versioning 필요. compliance 모드는 root도 삭제 불가 |
| AWS Backup Vault Lock | 백업 보호 | compliance 모드는 유예 기간 후 되돌릴 수 없음 |
| Delta time travel, `RESTORE` | 잘못된 변경·삭제 | 데이터 파일 기본 보존 7일. `VACUUM`으로 지워지면 불가 |

**Delta time travel은 백업이 아닙니다.** 쓰기 권한을 뺏기면 테이블 삭제나 `VACUUM`도 가능할 수 있습니다. 별도 계정·별도 권한의 복사본이 필요합니다.

# 7. 예방과 방어

## 7-1. 우선순위

| 순위 | 대책 | 막는 것 |
|---|---|---|
| 1 | [불변·분리 백업](/dataengineering/term-immutable-backup/)과 복원 훈련 | 최종 피해 |
| 2 | 관리자 계정 분리, **MFA**, 최소 권한 | 계정 탈취, 확산 |
| 3 | 인터넷 노출 줄이기(RDP 비공개, VPN·장비 패치) | 초기 침투 |
| 4 | [EDR](/dataengineering/term-edr/)과 중앙 로그, 알림 | 암호화 전 탐지 |
| 5 | 네트워크 분리, 서버의 외부 접속 제한 | 내부 이동, 유출 |
| 6 | 메일 필터, 교육 | 피싱 |

순위는 일반적인 권고를 정리한 것입니다. 복구 수단을 먼저 확보하고, 뚫린다는 가정에서 피해 범위를 줄입니다.

## 7-2. 3-2-1 백업

사본 3개, 서로 다른 매체 2종, 1개는 떨어진 곳. 여기에 **삭제할 수 없는 사본 1개**와 **복원 시험**을 더합니다.

## 7-3. Windows

- **제어된 폴더 액세스(Controlled folder access)**: 신뢰하지 않는 앱이 보호 폴더를 바꾸지 못하게 합니다.
- **공격 표면 감소(ASR) 규칙**: 자격 증명 탈취 같은 동작을 차단합니다.
- SMBv1 제거, RDP를 인터넷에 직접 열지 않기

## 7-4. 서버와 웹

- 외부에 노출된 자산 목록을 만들고 패치
- WAF를 차단 모드로, 요청 속도 제한
- 웹 서버가 밖으로 나가는 통신 제한
- 업로드 디렉터리에서 실행 금지
- 코드와 설정의 평문 비밀 제거, 주기적 교체

## 7-5. 클라우드와 데이터 엔지니어링

| 점검 | 내용 |
|---|---|
| 장기 access key | 없애고 IAM 역할 사용 |
| 운영 데이터 삭제 권한 | 작업 계정에서 최소화 |
| 버전 관리·Object Lock | 백업 버킷에 적용 |
| SSE-C | 2026년 4월부터 새 버킷 등에서 기본 비활성. 쓰지 않으면 켜지 않음 |
| 노트북·저장소의 비밀 | secret 관리 기능으로 이동 |
| Databricks | 개인 토큰 최소화, service principal, 감사 로그 수집 |
| 알림 | 대량 삭제, 보존 기간 축소, 백업 설정 변경 |

SSE-C는 요청자가 가진 키로 암호화하는 방식이라, 탈취한 권한으로 객체를 **공격자만 아는 키**로 다시 쓰는 데 악용될 수 있습니다. (일반적으로 알려진 위험)

# 8. 점검 목록

- [ ] 백업에서 실제로 복원해 본 날짜가 있다
- [ ] 운영 계정이 백업을 지울 수 없다
- [ ] 관리자 계정에 MFA가 있다
- [ ] 인터넷에 열린 RDP·관리 화면이 없다
- [ ] 로그가 다른 곳에도 저장된다
- [ ] 감염 시 연락 순서와 신고 담당자가 정해져 있다

# 9. 관련 용어

| 용어 | 연결점 |
|---|---|
| [RaaS](/dataengineering/term-raas/) | 공격 조직의 분업 |
| [내부 이동](/dataengineering/term-lateral-movement/) | 피해가 커지는 단계 |
| [IOC](/dataengineering/term-ioc/) | 감염 흔적 |
| [User-Agent](/dataengineering/term-user-agent/) | 웹 로그의 단서 |
| [EDR](/dataengineering/term-edr/) | 행동 탐지 |
| [불변 백업](/dataengineering/term-immutable-backup/) | 복구의 마지막 수단 |

# 이 글의 근거

직접 테스트하거나 겪은 내용이 아닙니다.

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| ARTEX, User-Agent, 행동 신호 | 공식 문서 | Microsoft Security Blog 2026-11-06, 11-25 |
| 공격 단계, Windows 기능, SMBv1 | 공식 문서 | Microsoft Learn |
| S3, Backup, VACUUM | 공식 문서 | AWS, Databricks |
| "이 글에 나오는 말" 풀이 | 일반적인 설명 | 단순화한 정리 (확인 필요) |
| 대응 순서, 지불 권고 | 공공기관 자료(간접) | CISA 가이드를 검색 결과 요약으로 확인 |
| 24시간 신고, 118 | 공식 아님(간접) | 검색 결과의 법령 설명. 원문 확인 필요 |
| 이벤트 ID(1102 외), Windows가 표적이 되는 이유, 3-2-1, 우선순위 | 일반적인 설명 | 널리 알려진 내용 |
