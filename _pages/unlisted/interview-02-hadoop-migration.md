---
title:  "[DE/면접] Q2. Hadoop에서 Databricks로 마이그레이션한다면"
layout: single
permalink: /dataengineering/interview-hadoop-migration/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 2
excerpt_text: "고객에게 제안할 단계, 데이터·코드 전환, 위험과 검증"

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
[Migrate to Databricks](https://docs.databricks.com/aws/en/migration/) · [Adapt existing Spark code](https://docs.databricks.com/aws/en/migration/spark) · [HMS federation](https://docs.databricks.com/aws/en/query-federation/hms-federation-concepts) · [Convert to Delta Lake](https://docs.databricks.com/aws/en/delta/convert-to-delta)
{: .notice--warning}

# 한 줄로

**한 번에 옮기지 말고, 조사 → 작은 범위 검증 → 데이터와 코드를 단계로 이전 → 병행 운영 → 전환**을 제안합니다.

# 1. 먼저 배경: Hadoop과 Databricks는 구성이 다릅니다

| Hadoop 쪽 | 역할 | Databricks에서 대응 |
|---|---|---|
| HDFS | 저장 | 클라우드 객체 스토리지(S3, ADLS, GCS) |
| YARN | 자원 관리 | 클러스터, serverless compute |
| Hive Metastore | 테이블 정보 | Unity Catalog |
| Hive, Impala | SQL | Databricks SQL, Spark SQL |
| MapReduce | 배치 처리 | Spark로 재작성 |
| Oozie, Airflow 등 | 스케줄 | Lakeflow Jobs 또는 기존 Airflow 유지 |
| Ranger, Sentry | 권한 | Unity Catalog 권한 |

가장 큰 차이는 **저장과 계산의 분리**입니다. Hadoop은 데이터가 있는 서버에서 계산하지만, 클라우드에서는 스토리지에 두고 필요할 때 계산 자원을 띄웁니다. 그래서 "서버를 그대로 옮긴다"가 아니라 구조를 다시 잡아야 합니다.

# 2. 고객에게 먼저 물어볼 것

- 왜 옮기나(비용, 운영 인력, 성능, 장비 만료, 신규 요구)
- 데이터 크기와 증가량, 테이블·Job 수, 피크 시간
- 지켜야 할 SLA와 중단 가능 시간
- 보안·규제(개인정보, 리전, 네트워크)
- 사용 중인 엔진과 언어(Hive, Spark 버전, MapReduce, UDF jar)

# 3. 단계별 제안

| 단계 | 할 일 | 산출물 |
|---|---|---|
| 1. 평가 | 목록화, 사용 빈도, 의존 관계, 복잡도 분류 | 이전 대상과 우선순위 |
| 2. 설계 | 계정·워크스페이스, 네트워크, 카탈로그·스키마, medallion, 권한 | 목표 아키텍처 |
| 3. PoC | 대표 파이프라인 1~2개 이전, 성능·비용 측정 | 근거 있는 일정과 비용 |
| 4. 데이터 이전 | 초기 적재 + 증분 동기화 | 동기화된 테이블 |
| 5. 코드 전환 | SQL·Spark 수정, MapReduce 재작성, UDF 점검 | 전환된 파이프라인 |
| 6. 검증 | 건수·합계·샘플·결과 비교, 병행 운영 | 일치 보고서 |
| 7. 전환 | 소비자 전환, 롤백 기준, 구 시스템 종료 | 운영 이관 |

## 3-1. 데이터 옮기기

- HDFS의 파일을 객체 스토리지로 복사합니다. 도구는 환경에 따라 DistCp(Amazon EMR은 S3DistCp)나 AWS DataSync 같은 클라우드 전송 서비스를 씁니다.
- Parquet 테이블은 Delta로 바꿉니다. 제자리 변환은 `CONVERT TO DELTA`입니다.

```sql
CONVERT TO DELTA parquet.`s3://<bucket>/sales/orders` PARTITIONED BY (order_dt STRING);
```

- Hive Metastore 테이블은 **HMS federation**으로 Unity Catalog에서 먼저 조회하게 하고 점진적으로 옮기는 방법도 있습니다.

## 3-2. 코드 옮기기

- 기존 Spark 코드는 Databricks 문서상 **대부분 적은 수정**으로 동작합니다. 다만 Spark 버전이 오르면 동작이 바뀔 수 있어 마이그레이션 가이드를 봅니다. 4.0부터 ANSI 모드가 기본이라 형변환 실패가 NULL 대신 오류가 될 수 있습니다.
- Hive SQL은 함수, SerDe, 동적 파티션 설정 차이를 점검합니다.
- `saveAsTable`, `insertInto` 등 쓰기는 Delta 기준으로 정리합니다.
- Databricks는 소스 평가와 코드 변환 도구로 **Genie Migrate**를 안내합니다.

# 4. 방식 선택

| 방식 | 장점 | 단점 | 적합 |
|---|---|---|---|
| Lift and shift | 빠름, 위험 낮음 | 비효율이 그대로 | 장비 만료처럼 급할 때 |
| 재설계 | 비용·운영 개선 큼 | 시간과 검증 부담 | 오래된 핵심 파이프라인 |
| 혼합 | 균형 | 관리 복잡 | 대부분의 실제 프로젝트 |

# 5. 위험과 대응

| 위험 | 대응 |
|---|---|
| 결과 불일치(NULL, 정렬, 타입, 시간대) | 컬럼 단위 비교, 허용 오차 합의 |
| 증분 동기화 누락 | 워터마크·건수 대조, 재처리 절차 |
| 비용 초과 | PoC에서 작업당 비용 측정, 태그와 정책 |
| 권한 누락 | Ranger 정책을 목록화해 매핑 |
| 작은 파일 누적 | 이전 후 OPTIMIZE, 적재 크기 조정 |

# 6. 답변 예시

> 먼저 옮기는 목적과 현재 규모, SLA를 확인하겠습니다. 그다음 테이블과 Job을 사용 빈도와 복잡도로 분류해 우선순위를 정하고, 대표 파이프라인으로 PoC를 해서 성능과 비용 근거를 만들겠습니다. 데이터는 객체 스토리지로 초기 이관 후 증분 동기화하고, 테이블은 Delta와 Unity Catalog로 정리합니다. 코드는 Spark는 버전 차이를 점검하고 MapReduce는 재작성합니다. 병행 운영으로 결과를 대조한 뒤 전환하고 롤백 기준을 미리 정하겠습니다.

# 7. 꼬리 질문

**Q. 다운타임 없이 하려면?** 초기 이관 후 증분을 계속 반영해 두고, 읽는 쪽을 먼저 바꾼 뒤 쓰는 쪽을 전환합니다. 양쪽에 동시에 쓰는 방식은 정합성 관리 부담이 큽니다.

**Q. 검증은 어떻게?** 건수, 숫자 컬럼 합계, 키 중복, 샘플 행 비교, 업무 리포트 결과 비교 순으로 합니다.

**Q. 데이터가 수백 TB라 네트워크가 느리면?** 전용 회선과 온라인 전송 서비스(AWS DataSync는 HDFS 지원)를 먼저 검토합니다. 물리 전송 장비인 AWS Snowball Edge는 신규 고객에게 제공되지 않아, 필요하면 AWS Data Transfer Terminal이나 파트너 솔루션을 확인합니다.

# 8. 스스로 점검

- 저장과 계산 분리가 왜 핵심 차이인지 설명할 수 있나
- 7단계를 순서대로 말할 수 있나
- 검증 방법을 두 가지 이상 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q1. Spark를 설명해 주세요](/dataengineering/interview-spark-overview/)    
다음: [Q3. Spark transformation과 action](/dataengineering/interview-transformation-action/)
