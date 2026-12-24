---
title: "[DE/용어] 내부 이동(Lateral Movement)"
categories:
  - Security
permalink: /dataengineering/term-lateral-movement/
tags:
  - Glossary
  - Ransomware
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[human-operated ransomware](https://learn.microsoft.com/en-us/security/ransomware/human-operated-ransomware)
{: .notice--warning}

# 한 줄 정의

처음 침투한 장비에서 **다른 장비와 계정으로 옮겨 가는 단계**입니다.

# 정리

| 구분 | 내용 |
|---|---|
| 통로 | RDP, SMB 파일 공유, SSH, 원격 관리 도구 |
| 재료 | 탈취한 비밀번호, 토큰, 키 |
| 방어 | 관리자 계정 분리, 네트워크 분리, MFA |
| 탐지 | 평소에 없던 장비 사이 로그인 |

# 주의할 점

한 대의 감염이 전체 감염이 되는 지점이라 여기서 끊는 것이 중요합니다.

# 관련 용어

- [RaaS (Ransomware as a Service)](/dataengineering/term-raas/)
- [EDR (Endpoint Detection and Response)](/dataengineering/term-edr/)
- [랜섬웨어 전체 정리](/dataengineering/ransomware-attack-detection-response-recovery/)

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 도구·모드의 동작 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 정의와 비교 | 일반적인 설명 | 단순화한 정리 |
