---
title:  "[DE/면접] Q7. Spark 4.0에서 바뀐 것"
layout: single
permalink: /dataengineering/interview-spark-4/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 7
excerpt_text: "ANSI 기본, VARIANT, Spark Connect, 이후 버전"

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
[Spark 4.0.0 Release](https://spark.apache.org/releases/spark-release-4-0-0.html) · [SQL Migration Guide](https://spark.apache.org/docs/latest/sql-migration-guide.html)
{: .notice--warning}

# 한 줄로

4.0의 핵심은 **ANSI SQL 모드 기본 적용**, **VARIANT 타입**, **Spark Connect 강화**, **스트리밍 상태 처리 개선**입니다.

# 1. 플랫폼 변화

| 항목 | 4.0.0 (2025-05-23) |
|---|---|
| Java | JDK 17 기본, 8과 11 제거 |
| Scala | 2.13 기본, 2.12 제거 |

기존에 2.12로 빌드한 jar는 다시 빌드해야 합니다.

# 2. 가장 조심할 것: ANSI 모드

`spark.sql.ansi.enabled`가 기본으로 켜졌습니다. 표준 SQL처럼 **잘못된 데이터에서 NULL을 주는 대신 오류를 냅니다.**

```sql
SELECT CAST('abc' AS INT);   -- ANSI: 오류
SELECT 1 / 0;                -- ANSI: 오류
SELECT try_cast('abc' AS INT);  -- NULL
SELECT try_divide(1, 0);        -- NULL
```

업그레이드 때 할 일은 **데이터에 형식이 안 맞는 값이 있는지** 찾고, 의도적으로 NULL을 원하면 `try_` 함수를 쓰는 것입니다. 설정을 끄는 것은 임시 방편입니다.

# 3. SQL의 새 기능

| 기능 | 설명 |
|---|---|
| VARIANT | JSON처럼 구조가 자주 바뀌는 반정형 데이터를 효율적으로 저장·조회 |
| SQL UDF | SQL만으로 함수 정의 |
| Session variable | 세션 변수 |
| Pipe syntax | 파이프 연산자(&#124;&gt;)로 `FROM` 뒤에 필터, 선택 등을 순서대로 이어 씀 |
| Collation | 문자열 비교 규칙(대소문자 무시 등) |

# 4. PySpark, Streaming, Connect

| 영역 | 내용 |
|---|---|
| PySpark | Python Data Source API, Python UDTF, plotting API |
| Streaming | `transformWithState`(Arbitrary State API v2), State Data Source(상태 조회·디버깅) |
| Connect | 1.5MB 경량 클라이언트 `pyspark-client`, `spark.api.mode`로 전환 |

# 5. 이후 버전

| 버전 | 대표 변화 |
|---|---|
| 4.1.0 (2025-12-16) | Declarative Pipelines, Real-Time Mode(무상태), SQL Scripting GA |
| 4.2.0 (2026-07-14) | Geospatial 타입, Auto CDC(SCD 1) |
| 4.3.0 (2026-10-30) | 상태 있는 Real-Time Mode, Auto CDC SCD Type 2 |

자세한 내용은 [Spark 4.0~4.3 정리](/newtech/spark-4-releases-4-0-to-4-3/)를 봅니다.

# 6. Databricks Runtime과의 관계

DBR 16.4 LTS는 Spark 3.5.2, 17.3 LTS는 4.0.0 기반입니다. "4.0을 써 봤다"고 하려면 그에 해당하는 런타임을 써 본 것이어야 합니다.

# 7. 답변 예시

> 가장 영향이 큰 변화는 ANSI 모드가 기본이 된 것입니다. 형변환 실패나 0으로 나누기가 NULL 대신 오류가 되어, 업그레이드 전에 데이터와 SQL을 점검해야 합니다. 그 밖에 반정형 데이터를 위한 VARIANT, 임의 상태 처리를 위한 transformWithState, Spark Connect 개선이 있습니다. 또 JDK 17과 Scala 2.13이 기본이라 라이브러리 호환성도 확인해야 합니다.

# 8. 꼬리 질문

**Q. VARIANT와 STRING으로 JSON 저장의 차이는?** STRING은 읽을 때마다 파싱해야 하지만 VARIANT는 파싱된 이진 형태로 저장해 조회가 유리합니다.

**Q. Spark Connect의 장점은?** 클라이언트가 드라이버 JVM과 분리되어 가볍게 원격 접속할 수 있고 버전 결합이 느슨해집니다.

# 9. 스스로 점검

- ANSI 때문에 깨질 수 있는 SQL 두 가지를 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q6. checkpoint를 설명해 주세요](/dataengineering/interview-checkpoint/)    
다음: [Q8. ACID를 설명해 주세요](/dataengineering/interview-acid/)
