---
title:  "[DE/면접] Q13. Spark 클러스터 실행 구조 (driver, worker)"
layout: single
permalink: /dataengineering/interview-cluster-architecture/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 13
excerpt_text: "드라이버, 익스큐터, job·stage·task, 싱글 노드"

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
[Cluster Mode Overview](https://spark.apache.org/docs/latest/cluster-overview.html) · [Compute configuration](https://docs.databricks.com/aws/en/compute/configure)
{: .notice--warning}

# 한 줄로

**드라이버가 계획하고 나눠 주면, 워커의 익스큐터가 실행**합니다.

# 1. 구성

```
            Driver (SparkContext, 계획, 스케줄링)
              │  태스크 전달 / 결과·상태 수신
   ┌──────────┼──────────┐
 Worker 1   Worker 2   Worker 3
 Executor   Executor   Executor
 Task Task  Task Task  Task Task
```

| 용어 | 뜻 |
|---|---|
| Application | 드라이버와 익스큐터로 이뤄진 Spark 프로그램 |
| Cluster manager | 자원을 배정(Standalone, YARN, Kubernetes) |
| Worker node | 코드를 실행할 수 있는 노드 |
| Executor | 워커에서 태스크를 실행하고 데이터를 보관하는 프로세스 |
| Job | action 하나로 생기는 작업 묶음 |
| Stage | 셔플 경계로 나눈 job의 부분 |
| Task | 익스큐터에 보내는 최소 작업 단위. 파티션 하나 |

- 애플리케이션마다 익스큐터가 따로라서 서로 격리됩니다. 데이터를 나누려면 외부 저장소를 거칩니다.
- 드라이버는 워커와 계속 통신하므로 네트워크가 가까워야 합니다.

# 2. 실행 과정

```
1. 드라이버 시작, 클러스터 매니저에 자원 요청
2. 익스큐터 생성, 코드 배포
3. action → job → stage → task
4. 드라이버가 익스큐터에 태스크 배정 (데이터가 가까운 곳 우선)
5. 실패한 태스크는 다시 실행
6. 결과를 저장하거나 드라이버로 반환
```

병렬로 동시에 도는 태스크 수는 **익스큐터들의 코어(슬롯) 합**이 상한입니다. 파티션이 1,000개이고 슬롯이 16개면 16개씩 처리합니다.

# 3. Databricks에서

| 클러스터 | 구성 |
|---|---|
| 멀티 노드 | 드라이버 1 + 워커 N |
| 싱글 노드 | 워커 없이 드라이버가 마스터와 워커 겸함. 논리 코어에서 드라이버용 1개를 뺀 만큼 스레드 |

싱글 노드는 작은 데이터나 단일 노드 라이브러리용입니다. 대용량 처리에는 멀티 노드를 권장합니다.

# 4. 크기를 정할 때

| 증상 | 살펴볼 것 |
|---|---|
| CPU가 놀고 있음 | 파티션이 적거나 skew, 소스 병목 |
| spill이 많음 | 메모리 부족. 파티션 늘리기, 메모리 최적화 노드 |
| 드라이버 OOM | `collect`, `toPandas`, 큰 broadcast, 드라이버 Python 로직 |
| 익스큐터 OOM | 태스크당 데이터 과다, 큰 그룹, pandas UDF |

# 5. 직접 겪은 것과 연결

싱글 노드(`m5d.4xlarge`)에서 큰 테이블 쓰기 중 드라이버가 종료된 일이 있었고, `repartition`을 빼고 워커 2대의 멀티 노드로 바꿔 처리했습니다. 두 가지를 동시에 바꿔 어느 쪽이 결정적이었는지는 분리하지 못했습니다.

# 6. 답변 예시

> Spark는 드라이버와 익스큐터 구조입니다. 드라이버가 실행 계획을 만들어 job, stage, task로 나누고 클러스터 매니저에게 받은 워커의 익스큐터에 태스크를 배정합니다. 동시 실행 수는 익스큐터 코어 합이 상한이고, 실패한 태스크는 재실행됩니다. 그래서 파티션 수와 코어 수를 함께 보고 크기를 정합니다.

# 7. 꼬리 질문

**Q. 드라이버가 죽으면?** 애플리케이션이 종료됩니다. 익스큐터가 죽으면 그 태스크를 다른 곳에서 다시 실행합니다.

**Q. client 모드와 cluster 모드?** 드라이버가 제출한 쪽에서 도는지, 클러스터 안에서 도는지의 차이입니다.

# 8. 스스로 점검

- job, stage, task를 구분해 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q12. Lakehouse를 설명해 주세요](/dataengineering/interview-lakehouse/)    
다음: [Q14. Databricks CI/CD와 Declarative Automation Bundles](/dataengineering/interview-cicd-bundles/)
