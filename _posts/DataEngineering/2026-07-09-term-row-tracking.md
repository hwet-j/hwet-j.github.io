---
title:  "[DE/용어] Row tracking (Delta)"
excerpt: "Delta 테이블의 각 행에 안정적인 행 ID와 마지막 변경 버전을 부여하는 기능. MV 증분 갱신의 전제 조건"

categories:
  - Databricks
tags:
  - [Glossary, Delta Lake, Row Tracking, Incremental Refresh]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-row-tracking/

date: 2026-07-09
last_modified_at: 2026-12-29
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-23)    
[Delta Lake: Row tracking](https://docs.delta.io/latest/delta-row-tracking.html)    
[Databricks: Row tracking](https://docs.databricks.com/aws/en/tables/features/row-tracking)    
[Databricks Runtime 17.2 릴리스 노트](https://docs.databricks.com/aws/en/release-notes/runtime/17.2)    
[Databricks: Incremental refresh for materialized views](https://learn.microsoft.com/en-us/azure/databricks/optimizations/incremental-refresh)
{: .notice--warning}

# 0. 이 글을 읽기 전에

MV가 왜 소스의 "변경된 행"을 알 수 있는지 궁금할 때 보는 글입니다. 사례는 [MV Full Recompute 사례](/dataengineering/databricks-mv-full-recompute-cases/) 글을 참고하세요.

# 1. 한 줄 정의

Delta 테이블의 각 행에 **행 ID(`row_id`)** 와 **마지막으로 삽입·수정된 테이블 버전(`row_commit_version`)** 을 붙여 행 단위 변경 계보를 추적하는 기능입니다.

# 2. 핵심

| 항목 | 내용 |
|---|---|
| 행 ID | 테이블 안에서 유일. **MERGE나 UPDATE로 수정해도 같은 ID 유지** |
| 행 커밋 버전 | 행이 마지막으로 삽입·수정된 버전. MERGE나 UPDATE 때 새 버전으로 바뀜 |
| 읽는 법 | 숨겨진 `_metadata` 컬럼에서 `_metadata.row_id`, `_metadata.row_commit_version`을 직접 선택 |
| 켜는 법 | `delta.enableRowTracking = true` (새 테이블은 CREATE 때, 기존 테이블은 ALTER). **DBR 17.2 이상에서는 새로 만드는 Unity Catalog 관리형 Delta 테이블에 기본으로 켜집니다.** 그 외 Delta 테이블은 직접 켜야 하고, Iceberg v3 테이블은 기본 포함 |
| 버전 | Delta Lake 3.2.0 이상(기존 비어 있지 않은 테이블에 켜기는 3.3.0 이상), Databricks Runtime 14.0 이상 |
| MV와의 관계 | MV의 일부 증분 갱신(조인, UNION ALL, SELECT 표현식 등)에 필요 |

```sql
SELECT _metadata.row_id, _metadata.row_commit_version, *
FROM SALES.ORDERS;

ALTER TABLE SALES.ORDERS SET TBLPROPERTIES (delta.enableRowTracking = true);
```

# 3. 운영에서 알아야 할 점 (공식 문서)

| 주의 | 내용 |
|---|---|
| 프로토콜 | 켜면 **writer protocol 7**을 쓰고, 속성을 false로 바꿔도 내려가지 않음. 해당 기능을 모르는 클라이언트는 쓰기 불가 |
| 기존 테이블에 켜기 | 기존 모든 행에 ID와 버전을 부여하느라 **새 버전이 여러 개 생기고 오래 걸릴 수 있음** |
| 연속 쓰기 중 켜기 | ALTER가 메타데이터를 바꿔 **동시 쓰기가 `MetadataChangedException`으로 실패**. 스트리밍 쓰기를 멈추고 켜야 함 (Databricks 문서) |
| 저장 | 숨겨진 메타데이터 컬럼에 저장되어 **테이블 크기가 늘 수 있음**. INSERT만 한 경우 등은 로그 메타데이터로 추적 |
| 복제 | Clone은 별도 이력이라 **원본과 행 ID가 일치하지 않음** |
| 끄기 | 끄면 행이 건드려질 때마다 **새 ID와 버전**이 붙어 ID가 더는 믿을 수 없음. 기능 제거는 Databricks에서는 `DROP FEATURE`(DBR 16.3 이상)로 가능하고, 오픈소스 Delta는 테이블을 다시 만들어야 함 |
| CDF | **Change data feed를 읽는 동안에는 row ID 메타 필드를 읽을 수 없음** |

- 문서 비교: Delta 문서는 MERGE·UPDATE에서 행 ID가 유지된다고 설명하고, Databricks MV 문서는 `INSERT OVERWRITE`, `replaceWhere`, 동적 파티션 Overwrite는 **행을 새 ID로 다시 쓴다**고 설명합니다. 로컬에서도 UPDATE는 행 ID를 유지했고 `INSERT OVERWRITE`는 새 ID를 부여했습니다. (로컬 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0)

# 3-1. 기본값 변화와 Streaming Table

| 항목 | 내용 | 근거 |
|---|---|---|
| 새 UC 관리형 Delta 테이블 | DBR 17.2 이상에서 row tracking이 **기본으로 켜짐**. 기존 테이블은 영향 없이 현재 설정 유지 | Databricks 문서, DBR 17.2 릴리스 노트 |
| 파이프라인이 만드는 MV, Streaming Table | Unity Catalog 파이프라인이 만드는 MV와 Streaming Table에도 **파이프라인이 켬** | Databricks 문서 |
| 자동 업그레이드 | UC 관리형 Delta 테이블은 자동 업그레이드로 켜질 수 있음 | Databricks 문서 |
| 그 외 Delta 테이블 | 직접 켜야 함 | Databricks 문서 |
| MV 증분 갱신의 전제 | 증분 갱신 일부는 **조회되는 소스에 row tracking이 켜져 있어야** 함. Delta 테이블(MV, Streaming Table, UC 관리형 테이블 포함)에서 쓸 수 있는 기능 | MV 증분 갱신 문서 |

- 현재 문서에서 Streaming Table은 row tracking을 쓸 수 있는 Delta 테이블로 설명됩니다. **과거에 Streaming Table에서 지원되지 않았는지**를 직접 밝히는 공식 문서는 찾지 못했습니다. (확인 필요)
- 다만 DBR 17.2 이전에는 기본값이 꺼져 있었으므로, 그 시기에 만든 테이블(소스 테이블 포함)은 켜지 않은 상태일 수 있습니다. 이 경우 MV 증분 갱신이 전체 재계산으로 돌아갈 수 있어 소스의 `delta.enableRowTracking` 설정을 확인해야 합니다. 이 부분은 문서 내용으로 추론한 것이며 직접 확인하지는 않았습니다. (확인 필요)
- 연속 쓰기(Streaming) 대상 테이블에 기존 테이블 설정을 켤 때는 쓰기를 멈추고 켜야 합니다. (3장 표 참고)

# 4. 한 줄 정리

- Row tracking은 **"같은 행인지"를 알려 주는 안정된 행 ID**를 제공하며, MERGE·UPDATE는 ID를 보존하고 Overwrite는 새 ID를 부여해 MV 증분 갱신의 변경분 크기를 좌우한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 행 ID, 커밋 버전, 활성화, 버전, 저장, 끄기, CDF 제한 | 공식 문서 | Delta Lake 문서 (직접 테스트 아님) |
| DBR 17.2 이상 새 UC 관리형 테이블 기본 활성화, 파이프라인의 MV·ST 활성화 | 공식 문서 | Databricks Row tracking 문서, DBR 17.2 릴리스 노트 (직접 테스트 아님) |
| 과거 Streaming Table 미지원 여부 | 확인하지 못함 | 공식 문서에서 해당 서술을 찾지 못함 (확인 필요) |
| 연속 쓰기 중 ALTER 실패, Clone ID 불일치, DBR 14.0 이상 | 공식 문서 | Databricks 문서 (직접 테스트 아님) |
| MV 증분 갱신에 필요, Overwrite는 새 ID | 공식 문서 | MV Incremental refresh 문서 |
| 기능 제거 방법의 차이 | 공식 문서 | Databricks Drop table features 문서, Delta Lake 문서 |

# 관련 용어
[MV 증분 갱신](/dataengineering/term-mv-incremental-refresh/), [Deletion Vectors](/dataengineering/term-deletion-vectors/), [Delta 프로토콜](/dataengineering/term-delta-protocol/)

## 🔗 참고
- [Delta Lake: Row tracking](https://docs.delta.io/latest/delta-row-tracking.html)
- [Databricks: Row tracking](https://learn.microsoft.com/en-us/azure/databricks/delta/row-tracking)
