---
title:  "[DE/용어] 오토스케일 (Autoscaling)"
excerpt: "컴퓨트가 부하에 따라 워커 수를 최소·최대 범위에서 자동 조절하는 기능"

categories:
  - Databricks
tags:
  - [Glossary, Autoscaling, Compute, Serverless Compute]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-autoscaling/

date: 2026-11-30
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Compute configuration reference](https://docs.databricks.com/aws/en/compute/configure)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[서버리스 컴퓨트 객체](/dataengineering/term-serverless-compute-object/)에 붙는 속도 제한이 제한하는 대상이 이 오토스케일입니다.

# 1. 한 줄 정의

**오토스케일**을 켜면 최소·최대 워커 수를 지정하고, Databricks가 **작업에 필요한 워커 수를 그 범위 안에서 선택**합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**부하에 따라 계산대 수를 늘리고 줄이는 마트**입니다. 손님이 적으면 최소 계산대, 많으면 최대 계산대까지 엽니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 설정 | Enable autoscaling을 켜고 Min, Max 워커 수 입력 |
| 선택 주체 | Databricks가 작업에 필요한 워커 수를 선택 |
| 서버리스 | 서버리스 자동화 워크로드는 속도 제한(Beta) 객체로 executor 오토스케일 상한을 정할 수 있음. 하드 비용 상한은 아님 |

# 4. 주의점

- 오토스케일 범위가 넓을수록 비용 변동 폭도 커진다. 속도 제한은 그 폭을 줄이는 수단이지 총비용을 보장하지 않는다.
- 클래식 컴퓨트의 축소 조건은 방식에 따라 다르다. **최적화 오토스케일**은 활용도가 낮은 상태가 Job 컴퓨트에서 40초, all-purpose에서 150초 이어지면 줄인다. **표준 오토스케일**은 노드의 90%가 10분간 바쁘지 않고 컴퓨트가 30초 이상 유휴일 때 줄인다. (공식 문서)

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 설정 방식 | 공식 문서 | Compute configuration reference, 직접 테스트 아님 |
| 2 | 서버리스 상한 | 공식 문서 | Manage serverless compute, 직접 테스트 아님 |
| 3 | 축소 조건 | 공식 문서 | Compute configuration reference, 직접 테스트 아님 |

# 6. 한 줄 정리

오토스케일은 워커 수를 최소·최대 범위에서 자동 조절하며, 서버리스에서는 속도 제한으로 그 상한을 정할 수 있다.

# 관련 용어
[서버리스 컴퓨트 객체](/dataengineering/term-serverless-compute-object/), [DBU](/dataengineering/term-dbu/), [컴퓨트 플레인](/dataengineering/term-compute-plane/)
