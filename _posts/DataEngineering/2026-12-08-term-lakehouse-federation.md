---
title:  "[DE/용어] Lakehouse Federation (쿼리 페더레이션과 카탈로그 페더레이션)"
excerpt: "데이터를 옮기지 않고 외부 DB·카탈로그를 Unity Catalog에서 읽기 전용으로 조회하는 기능. 자주 조회하는 용도에는 비효율적"

categories:
  - Databricks
tags:
  - [Glossary, Lakehouse Federation, Query Federation, Unity Catalog]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-lakehouse-federation/

date: 2026-12-08
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
[Connect to external databases and catalogs](https://docs.databricks.com/aws/en/query-federation/)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[MySQL → Delta 증분 적재를 변경이 있을 때만 실행하는 방법](/dataengineering/mysql-delta-event-driven-incremental-trigger/) 글에서 "페더레이션으로 자주 조회하는 방식은 맞지 않는다"는 판단의 근거가 되는 개념입니다.

# 1. 한 줄 정의

**Lakehouse Federation**은 외부 데이터에 **읽기 전용**으로 접근하게 하는 Databricks의 페더레이션 플랫폼입니다. 두 종류가 있습니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**다른 도서관의 책을 대출하지 않고 그 자리에서 열람**하는 방식입니다. 책을 가져오지 않으니 편하지만 매번 그 도서관을 직접 찾아가야 합니다.

# 3. 핵심 정리 (공식 문서)

| 구분 | 쿼리 페더레이션 | 카탈로그 페더레이션 |
|---|---|---|
| 대상 | 외부 관계형 DB (JDBC) | 외부 카탈로그(Hive Metastore, AWS Glue, Snowflake 등)의 데이터 |
| 실행 | 쿼리가 외부 DB로 pushdown되어 Databricks와 원격 컴퓨트 양쪽에서 실행 | 객체 스토리지를 Databricks 컴퓨트에서 직접 읽음. 쿼리 페더레이션보다 비용·성능에 유리 |
| 쓰기 | 지원 안 함(읽기 전용) | 지원 안 함(읽기 전용) |
| 거버넌스 | Unity Catalog foreign catalog, 테이블 수준 접근 제어 | 동일 |
| 적합한 용도 | 운영 DB에 대한 ad hoc 보고, BI, PoC | UC로 점진 이전하거나 장기 하이브리드 유지 |

# 4. 주의점

- 쿼리 페더레이션은 조회할 때마다 외부 DB에 쿼리가 간다. 조회가 잦으면 원천 DB에 부하가 간다. (본문 글의 판단과 같은 방향이며, 부하 정도는 확인 못함)
- 원천이 Lakehouse Federation과 Lakeflow Connect를 모두 지원하면, 데이터 양이 많거나 낮은 지연이 필요할 때 문서는 **Lakeflow Connect를 권장**한다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 두 종류와 비교 표 | 공식 문서 | Connect to external databases and catalogs, 직접 테스트 아님 |
| 2 | Lakeflow Connect 권장 조건 | 공식 문서 | 같은 페이지 |
| 3 | 원천 DB 부하 정도 | 확인 못함 | (확인 필요) |

# 6. 한 줄 정리

Lakehouse Federation은 외부 데이터를 옮기지 않고 읽는 읽기 전용 접근이며, 자주 읽을 데이터는 옮겨 두는 편이 맞다.

# 관련 용어
[Lakeflow Connect](/dataengineering/term-lakeflow-connect/), [Jobs SQL 조건 트리거](/dataengineering/term-job-sql-condition/), [CDC(Change Data Capture)](/dataengineering/term-change-data-capture/), [Unity Catalog 메타스토어](/dataengineering/term-unity-catalog-metastore/)
