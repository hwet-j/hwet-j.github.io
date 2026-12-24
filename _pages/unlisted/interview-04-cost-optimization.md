---
title:  "[DE/면접] Q4. 비용 최적화는 어떻게 하겠습니까"
layout: single
permalink: /dataengineering/interview-cost-optimization/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 4
excerpt_text: "측정, 컴퓨트 선택, Spot, 증분 처리, 작업당 비용"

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
[Cost optimization best practices](https://docs.databricks.com/aws/en/lakehouse-architecture/cost-optimization/best-practices) · [EC2 Spot Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)
{: .notice--warning}

# 한 줄로

**돈이 어디서 나가는지 먼저 재고, 노는 자원을 없애고, 같은 일을 더 적게 하게 만듭니다.**

# 1. 비용의 구조

Databricks classic compute는 대략 **DBU 요금 + 클라우드 인프라 요금(EC2 등) + 스토리지와 네트워크**로 나뉩니다. serverless는 인프라가 요금에 포함되는 구조입니다. (요금 체계는 계약과 클라우드마다 달라 확인 필요)

# 2. 순서

1. **측정**: 태그, 사용량 시스템 테이블로 팀·Job별 비용을 봅니다.
2. **낭비 제거**: 유휴 클러스터, 과한 크기
3. **단가 낮추기**: 컴퓨트 유형, Spot, 약정
4. **일의 양 줄이기**: 전체 재처리를 증분으로, 파일 구조 개선
5. **확인**: 전후의 작업당 비용과 시간 비교

# 3. 방법 상세

## 3-1. 컴퓨트 고르기

| 용도 | 권장 |
|---|---|
| 스케줄 배치 | **Job compute** (all-purpose보다 저렴) |
| SQL, BI | SQL warehouse (Photon 기본), serverless 검토 |
| 탐색 개발 | all-purpose + 자동 종료 |

## 3-2. 노는 시간 없애기

- 대화형 클러스터에 **auto termination**을 설정합니다.
- autoscaling을 켭니다. 단, 셔플이 많은 작업은 늘었다 줄었다가 오히려 손해일 수 있어 측정합니다. (일반적인 주의)
- compute policy로 최대 노드 수와 인스턴스 타입을 제한합니다.

## 3-3. 단가

| 선택 | 내용 | 주의 |
|---|---|---|
| Spot 인스턴스 | EC2 여유 용량을 On-Demand보다 싸게 | 회수될 수 있음. 중단을 견디는 작업에. 드라이버는 On-Demand 권장 (일반적 권고) |
| Savings Plans, Reserved | 1년·3년 약정 | 꾸준한 사용량에만 |
| 최신 런타임 | 성능 개선이 비용 절감으로 | 업그레이드 검증 필요 |
| Photon | 빨라지면 총비용 감소 | 단가가 다르므로 **측정** |

## 3-4. 일의 양 줄이기

- 매번 전체를 다시 만드는 작업을 **증분**(Auto Loader, `MERGE`, streaming table, MV 증분 갱신)으로 바꿉니다.
- 작은 파일은 `OPTIMIZE`, 조회 패턴에 맞춰 **Liquid Clustering**
- 필요한 컬럼만 읽고 필터를 일찍 적용
- 셔플, skew, spill을 Spark UI로 확인해 조인 방식을 조정
- 오래된 데이터는 보존 정책과 VACUUM, 스토리지 클래스

# 4. 판단 기준: 작업당 비용

```
작업당 비용 ≈ (노드 수 × 시간 × (DBU 단가 + 인프라 단가))
```

노드를 늘려 시간이 그 이상 줄면 **총비용이 줄 수도** 있습니다. 그래서 "작게 = 저렴"이 아닙니다.

# 5. 답변 예시

> 먼저 태그와 사용량 데이터로 어느 Job이 비용을 만드는지 확인합니다. 그다음 유휴 클러스터 제거, all-purpose에서 job compute 전환처럼 코드 변경 없는 것부터 적용합니다. 이후 전체 재처리를 증분으로 바꾸고, 파일 크기와 클러스터링을 정리해 읽는 양을 줄입니다. 중단을 견디는 작업에는 spot을 씁니다. 효과는 작업당 비용과 실행 시간으로 전후 비교합니다.

# 6. 꼬리 질문

**Q. 노드를 늘렸는데 안 빨라지면?** 병렬로 나눌 수 없는 구간(데이터 쏠림, 단일 태스크 쓰기, 소스 병목)이 있는지 봅니다.

**Q. spot이 회수되면?** Spark는 잃은 태스크를 다시 실행합니다. 셔플 데이터가 사라지면 다시 계산해 시간이 늘 수 있습니다.

**Q. 실시간 작업 비용은?** 지연 요구를 다시 확인해, 분 단위로 충분하면 `availableNow`를 스케줄로 돌려 상시 클러스터를 없앱니다.

# 7. 스스로 점검

- 비용을 줄이기 전에 무엇을 측정할지 말할 수 있나
- Spot의 위험을 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q3. Spark transformation과 action](/dataengineering/interview-transformation-action/)    
다음: [Q5. 실시간 데이터 처리는 어떻게 하겠습니까](/dataengineering/interview-realtime-processing/)
