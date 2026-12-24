---
title:  "[DE/면접] Q12. Lakehouse를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-lakehouse/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 12
excerpt_text: "레이크와 웨어하우스의 결합, 메달리온 구조"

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
[What is a data lakehouse](https://docs.databricks.com/aws/en/lakehouse/) · [Medallion architecture](https://docs.databricks.com/aws/en/lakehouse/medallion)
{: .notice--warning}

# 한 줄로

레이크하우스는 **데이터 레이크의 저렴함과 유연함 + 데이터 웨어하우스의 신뢰성과 관리**를 합친 구조입니다.

# 1. 배경

| 구분 | 데이터 웨어하우스 | 데이터 레이크 |
|---|---|---|
| 저장 | 전용 형식, 비싼 편 | 객체 스토리지, 저렴 |
| 데이터 | 정형 중심 | 정형, 반정형, 비정형 |
| 신뢰성 | 트랜잭션, 스키마 | 약함 |
| 주 용도 | BI | ML, 원본 보관 |

둘을 따로 두면 **같은 데이터를 두 번 저장**하고, 옮기는 파이프라인과 불일치가 생깁니다.

# 2. 구성

```
BI · SQL · ML · AI          ← 같은 데이터를 함께 사용
Unity Catalog               ← 권한, 계보, 검색 (거버넌스)
Delta Lake / Iceberg        ← 트랜잭션, 스키마, 이력 (테이블 형식)
객체 스토리지 (S3 등)       ← 실제 파일
```

계산 자원(Spark, SQL warehouse)은 저장과 **분리**되어 필요할 때 띄웁니다.

# 3. 메달리온 구조

데이터 품질을 단계로 올리는 설계 패턴입니다. 권장 사항이지 필수는 아닙니다.

| 계층 | 내용 | 사용자 |
|---|---|---|
| Bronze | 원본 그대로 | 데이터 엔지니어, 감사 |
| Silver | 정제·검증, 상세 유지 | 엔지니어, 분석가, 과학자 |
| Gold | 차원 모델, 집계 | BI, 경영진 |

Bronze를 남겨 두면 **로직이 바뀌어도 원본에서 다시 만들 수 있습니다.**

# 4. 장점과 주의

| 장점 | 주의 |
|---|---|
| 중복 저장과 이동 감소 | 파일 관리(작은 파일, VACUUM, 클러스터링) 필요 |
| 하나의 거버넌스 | 권한·카탈로그 설계가 먼저 필요 |
| 저장·계산 분리로 확장 | 지연이 매우 짧은 트랜잭션 서비스(OLTP)는 별도 DB가 적합 |
| 열린 파일 형식 | 외부 엔진 호환은 테이블 기능에 따라 다름 |

# 5. 답변 예시

> 레이크하우스는 객체 스토리지의 데이터 레이크에 Delta Lake로 트랜잭션과 스키마 관리를, Unity Catalog로 거버넌스를 더한 구조입니다. 웨어하우스와 레이크를 따로 운영하며 생기는 중복과 불일치를 줄이고 BI와 ML이 같은 데이터를 씁니다. 보통 Bronze, Silver, Gold로 품질을 단계적으로 올립니다.

# 6. 꼬리 질문

**Q. Delta와 Parquet의 차이는?** Delta는 Parquet 파일에 트랜잭션 로그를 더한 것이라 ACID, 시간 여행, MERGE, 스키마 강제가 됩니다.

**Q. 웨어하우스는 이제 필요 없나?** 요구에 따라 다릅니다. 기존 웨어하우스를 함께 쓰거나 query federation으로 연결하기도 합니다.

# 7. 스스로 점검

- 레이크만 있을 때의 문제를 두 가지 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q11. 브로드캐스트 조인](/dataengineering/interview-broadcast-join/)    
다음: [Q13. Spark 클러스터 실행 구조 (driver, worker)](/dataengineering/interview-cluster-architecture/)
