---
title: "[DE/용어] 불변 백업(Immutable Backup)"
categories:
  - Security
permalink: /dataengineering/term-immutable-backup/
tags:
  - Glossary
  - Ransomware
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) · [Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
{: .notice--warning}

# 한 줄 정의

정해진 기간 동안 **수정하거나 삭제할 수 없는 백업**입니다.

# 정리

| 구분 | 내용 |
|---|---|
| S3 Object Lock governance | 특별 권한이 있으면 해제 가능 |
| S3 Object Lock compliance | root 포함 누구도 보호된 버전 삭제 불가 |
| Legal hold | 해제할 때까지 유지 |
| Vault Lock compliance | 유예 기간 후 설정 변경 불가 |

# 주의할 점

보존 기간을 길게 잡으면 비용이 늘고, compliance 모드는 되돌릴 수 없으므로 작은 범위에서 먼저 확인합니다.

# 관련 용어

- [EDR (Endpoint Detection and Response)](/dataengineering/term-edr/)
- [RaaS (Ransomware as a Service)](/dataengineering/term-raas/)
- [랜섬웨어 전체 정리](/dataengineering/ransomware-attack-detection-response-recovery/)

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 도구·모드의 동작 | 공식 문서 | 위 링크 (직접 테스트 아님) |
| 정의와 비교 | 일반적인 설명 | 단순화한 정리 |
