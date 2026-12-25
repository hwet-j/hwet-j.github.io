---
title:  "[DE/면접] Q23. Parquet을 쓰는 이유와 파일 관리"
layout: single
permalink: /dataengineering/interview-file-format/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 23
excerpt_text: "행 저장과 컬럼 저장, 작은 파일, 파티션 기준"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-25
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-25)    
[Parquet Files](https://spark.apache.org/docs/latest/sql-data-sources-parquet.html) · [When to partition](https://docs.databricks.com/aws/en/tables/partitions)
{: .notice--warning}

# 한 줄로

분석에는 **컬럼 단위로 저장하는 Parquet**이 유리합니다. 포맷만큼 **파일 크기와 배치**가 조회 속도를 좌우합니다.

# 1. 행 저장과 컬럼 저장

```
행 저장(CSV, Avro)   : [1,서울,100][2,부산,200][3,서울,300]
컬럼 저장(Parquet)   : [1,2,3][서울,부산,서울][100,200,300]
```

`SELECT sum(amount)`는 컬럼 저장이면 `amount`만 읽습니다. 비슷한 값끼리 모여 있어 압축도 잘됩니다.

| 포맷 | 특징 | 알맞은 곳 |
|---|---|---|
| CSV | 사람이 읽기 쉬움, 타입 정보 없음 | 외부와 주고받기 |
| JSON | 중첩 구조, 크고 느림 | API, 로그 원본 |
| Avro | 행 저장, 스키마 포함 | Kafka 메시지처럼 한 건씩 쓰는 곳 |
| Parquet | 컬럼 저장, 압축, 통계 | 분석 테이블 |
| Delta, Iceberg | **Parquet 파일 + 변경 기록** | 수정·동시 쓰기가 있는 테이블 |

Delta와 Iceberg는 파일 포맷이 아니라 파일을 관리하는 **테이블 포맷**입니다.

# 2. Parquet이 읽는 양을 줄이는 방법

| 방법 | 내용 |
|---|---|
| 컬럼 선택 | 필요한 컬럼만 읽음. `SELECT *`를 피하는 이유 |
| 필터 푸시다운 | 묶음(row group)의 최솟값·최댓값을 보고 건너뜀 |
| 압축 | Spark의 기본 코덱은 snappy. zstd는 대체로 더 작게 압축(실제 비율은 데이터마다 다름) |

최솟값·최댓값은 **비슷한 값이 모여 있어야** 효과가 있습니다. 날짜가 뒤섞여 있으면 모든 묶음의 범위가 넓어 건너뛸 수 없습니다.

# 3. 작은 파일 문제

1GB를 1KB 파일 100만 개로 저장하면, 읽는 시간보다 **파일 목록을 확인하고 여는 시간**이 더 걸립니다.

| 원인 | 대응 |
|---|---|
| 짧은 주기로 자주 쓰기 | 쓰는 주기를 늘림, 주기적으로 합치기 |
| 지나치게 잘게 나눈 파티션 | 파티션 기준을 바꿈 |
| 셔플 파티션 수만큼 파일 생성 | 쓰기 최적화(optimized writes) |

```sql
OPTIMIZE SALES.ORDERS;
```

# 4. 파티션을 나눌까

Databricks 문서의 기준입니다.

| 테이블 크기 | 권장 |
|---|---|
| 1TB 미만 | 파티션을 나누지 않음 |
| 1TB ~ 100TB | 파티션 대신 Liquid Clustering |
| 100TB 이상 | 도움이 될 수 있으나 Liquid Clustering을 먼저 확인 |

파티션을 나눈다면 하나에 최소 1GB가 들어가야 합니다. `customer_id`처럼 값의 종류가 많은 컬럼으로 나누면 작은 파일이 쏟아집니다.

# 5. 답변 예시

> 분석 테이블은 Parquet 기반인 Delta로 저장합니다. 필요한 컬럼만 읽고, 파일 통계로 불필요한 파일을 건너뛸 수 있기 때문입니다. 파티션은 습관적으로 나누지 않고, 테이블 크기와 조회 조건을 보고 정합니다. 1TB보다 작으면 나누지 않고 클러스터링을 검토합니다. 자주 쓰는 테이블은 작은 파일이 쌓이므로 파일 수와 평균 크기를 확인하고 합칩니다.

# 6. 꼬리 질문

**Q. 압축한 CSV가 느린 이유는?** gzip으로 압축한 파일은 중간부터 읽을 수 없어 파일 하나를 태스크 하나가 처리합니다. (일반적인 설명)

**Q. Avro는 언제 쓰나?** 한 건씩 쓰고 스키마 변경을 관리해야 하는 메시지 전달에 알맞습니다.

**Q. 작은 파일인지 어떻게 확인하나?** `DESCRIBE DETAIL`의 `numFiles`와 `sizeInBytes`로 평균 크기를 계산합니다.

더 자세한 내용은 [조회 성능과 파일 배치·압축](/dataengineering/table-read-performance-layout-and-compression/)에 있습니다.

# 7. 스스로 점검

- 테이블 포맷과 파일 포맷의 차이를 말할 수 있나
- 파티션을 나누면 오히려 느려지는 경우를 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q22. 운영 DB의 변경을 어떻게 가져옵니까 (CDC)](/dataengineering/interview-cdc/)    
다음: [Q24. Airflow를 설명해 주세요](/dataengineering/interview-airflow/)
