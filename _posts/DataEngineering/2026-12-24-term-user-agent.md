---
title: "[DE/용어] User-Agent"
categories:
  - Security
permalink: /dataengineering/term-user-agent/
tags:
  - Glossary
  - Ransomware
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[ARTEX 방어 가이드](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)
{: .notice--warning}

# 한 줄 정의

HTTP 요청의 헤더로, 클라이언트가 **자신이 어떤 프로그램인지 적어 보내는 문자열**입니다.

# 정리

| 구분 | 내용 |
|---|---|
| 브라우저 | `Mozilla/5.0 ...` |
| curl | `curl/버전` |
| Go 라이브러리 | `Go-http-client/1.1` |
| Python requests | `python-requests/버전` |

# 주의할 점

보내는 쪽이 마음대로 바꿀 수 있어 신원 증명이 아닙니다. 다른 신호와 함께 봅니다.

# 관련 용어

- [IOC (Indicator of Compromise)](/dataengineering/term-ioc/)
- [EDR (Endpoint Detection and Response)](/dataengineering/term-edr/)
- [랜섬웨어 전체 정리](/dataengineering/ransomware-attack-detection-response-recovery/)

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 도구·모드의 동작 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 정의와 비교 | 일반적인 설명 | 단순화한 정리 |
