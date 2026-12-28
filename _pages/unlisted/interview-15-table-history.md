---
title:  "[DE/면접] Q15. 테이블 history 조회"
layout: single
permalink: /dataengineering/interview-table-history/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 15
excerpt_text: "DESCRIBE HISTORY, time travel, RESTORE, 보존 기간"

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
[Work with table history](https://docs.databricks.com/aws/en/delta/history) · [VACUUM](https://docs.databricks.com/aws/en/delta/vacuum)
{: .notice--warning}

# 한 줄로

Delta 테이블은 **변경할 때마다 버전이 생기고**, `DESCRIBE HISTORY`로 누가 언제 무엇을 했는지 볼 수 있습니다.

# 1. 조회

```sql
DESCRIBE HISTORY SALES.ORDERS;
DESCRIBE HISTORY SALES.ORDERS LIMIT 1;   -- 마지막 작업
```

| 컬럼 | 내용 |
|---|---|
| version, timestamp | 버전과 시각 |
| userName | 실행한 사용자 |
| operation | WRITE, MERGE, UPDATE, DELETE, OPTIMIZE 등 |
| operationParameters | 모드, 조건 등 |
| operationMetrics | 추가·삭제한 행과 파일 수 등 |

Catalog Explorer의 History 탭에서도 볼 수 있습니다.

```sql
SELECT version, timestamp, operation, operationMetrics.numOutputRows
FROM (DESCRIBE HISTORY SALES.ORDERS)
WHERE operation = 'WRITE';
```

# 2. 과거 데이터 읽기 (time travel)

```sql
SELECT * FROM SALES.ORDERS VERSION AS OF 12;
SELECT * FROM SALES.ORDERS TIMESTAMP AS OF '2026-12-01';
```

# 3. 되돌리기

```sql
RESTORE TABLE SALES.ORDERS TO VERSION AS OF 12;
```

되돌리기 자체가 새 버전으로 기록됩니다.

# 4. 보존 기간 (중요)

| 설정 | 기본값 | 의미 |
|---|---|---|
| `delta.logRetentionDuration` | 30일 | history 보존 |
| `delta.deletedFileRetentionDuration` | 7일 | 삭제된 데이터 파일 보존 |

- history에 30일 전 기록이 보여도 **데이터 파일이 VACUUM으로 지워졌으면 읽을 수 없습니다.**
- DBR 18.0 이상(Unity Catalog 관리형 테이블은 12.2 LTS 이상)에서는 파일이 남아 있어도 `delta.deletedFileRetentionDuration`(기본 7일)보다 **오래된 버전은 조회가 차단**됩니다.
- 문서는 설정을 늘리지 않았다면 time travel은 **최근 7일** 범위로 쓰라고 합니다.
- Unity Catalog 관리형 테이블은 predictive optimization이 VACUUM을 자동 실행할 수 있습니다.
- history는 **장기 백업이 아닙니다.** 장기 보관은 deep clone이나 별도 백업을 씁니다.

# 5. 활용

| 상황 | 방법 |
|---|---|
| 건수가 이상함 | `operationMetrics`로 어느 작업이 몇 행을 바꿨는지 |
| 잘못 적재 | 직전 버전과 비교 후 `RESTORE` |
| OPTIMIZE 종류 확인 | `operationParameters`의 `clusterBy`, `zOrderBy`, `auto` |
| 감사 | 누가 언제 변경했는지 (접근 감사는 감사 로그가 별도) |

```sql
SELECT * FROM SALES.ORDERS VERSION AS OF 12
EXCEPT ALL
SELECT * FROM SALES.ORDERS VERSION AS OF 11;   -- 새로 생긴 행
```

# 6. 답변 예시

> `DESCRIBE HISTORY`로 버전별 작업 종류, 실행자, 처리 행 수를 확인했습니다. 적재 결과 검증이나 문제 버전 추적에 쓰고, 필요하면 time travel로 비교하거나 `RESTORE`합니다. 다만 VACUUM과 보존 기간 때문에 무한정 되돌릴 수는 없습니다.

# 7. 꼬리 질문

**Q. 쿼리 실행 이력과 다른가?** 다릅니다. 테이블 history는 테이블 변경 기록이고, 쿼리 이력은 Query History 화면에서 봅니다.

**Q. 보존 기간을 늘리면?** 저장 비용이 늘어납니다. 30일까지는 `delta.deletedFileRetentionDuration`만 늘리면 되고, 30일을 넘기려면 `delta.logRetentionDuration`도 함께 늘립니다. DBR 18.0부터는 로그 보존 기간이 파일 보존 기간보다 짧을 수 없습니다.

# 8. 스스로 점검

- history가 보이는데 time travel이 실패하는 이유를 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q14. Databricks CI/CD와 Declarative Automation Bundles](/dataengineering/interview-cicd-bundles/)    
다음: [Q16. 데이터 파이프라인을 설계해 보세요](/dataengineering/interview-pipeline-design/)
