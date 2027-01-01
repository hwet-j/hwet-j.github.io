---
title:  "[DE/용어] Spark cache (CACHE TABLE, cache(), persist())"
excerpt: "DataFrame이나 쿼리 결과를 메모리에 올려 재사용하는 Spark의 캐시와 Databricks에서의 권장 사항"

categories:
  - Databricks
tags:
  - [Glossary, Cache, Spark Cache, CACHE TABLE]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-spark-cache/

date: 2026-11-20
last_modified_at: 2027-01-01
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-20)    
[Optimize performance with caching on Databricks](https://docs.databricks.com/aws/en/optimizations/disk-cache)    
[CACHE TABLE](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-aux-cache-cache-table)    
[Serverless compute limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations)
{: .notice--warning}

# 0. 이 글을 읽기 전에

Spark를 써 본 분이라면 `df.cache()`나 `CACHE TABLE`을 알 것입니다. 이 글은 그 **Spark의 캐시**가 Databricks에서 어떻게 취급되는지, **[Disk cache](/dataengineering/term-disk-cache/)와 무엇이 다른지** 설명합니다.

# 1. 한 줄 정의

**Spark cache**는 DataFrame/RDD나 테이블·쿼리 결과를 **메모리(또는 저장 수준에 따라 디스크)에 블록으로 보관**해서 이후 재사용하는 Apache Spark의 캐싱입니다. **직접 코드(또는 SQL)로 지정**해야 합니다.

# 2. 사용 방법

```python
df.cache()                       # 기본 저장 수준으로 캐시 (지연 평가: 처음 사용할 때 채워짐)
df.persist()                     # 저장 수준을 지정할 수 있는 방식
df.unpersist()                   # 해제
```

```sql
CACHE TABLE main.sales.orders;                          -- 즉시 캐시
CACHE LAZY TABLE main.sales.orders;                     -- 처음 사용할 때 캐시
CACHE TABLE recent_orders AS SELECT * FROM main.sales.orders WHERE order_dt >= '2026-05-01';
CACHE TABLE t OPTIONS ('storageLevel' = 'MEMORY_AND_DISK');
```

- 문법: `CACHE [ LAZY ] TABLE table_name [ OPTIONS ( 'storageLevel' [ = ] value ) ] [ [ AS ] query ]`
- 쿼리를 캐시하면 **그 쿼리에 대한 임시 뷰**가 만들어집니다. 원본 파일의 스캔을 줄이는 것이 목적입니다.
- `storageLevel` 값: `NONE`, `DISK_ONLY`, `DISK_ONLY_2`, `MEMORY_ONLY`, `MEMORY_ONLY_2`, `MEMORY_ONLY_SER`, `MEMORY_ONLY_SER_2`, `MEMORY_AND_DISK`, `MEMORY_AND_DISK_2`, `MEMORY_AND_DISK_SER`, `MEMORY_AND_DISK_SER_2`, `OFF_HEAP`
- 캐시된 데이터는 **클러스터의 모든 Spark 세션이 공유**합니다.

# 3. Disk cache와의 차이 (공식 문서 표)

| 항목 | Disk cache | Spark cache |
|---|---|---|
| 저장 | 워커 **로컬 파일** | **메모리 블록**(저장 수준에 따름) |
| 대상 | **Parquet 테이블** | **모든 DataFrame/RDD** |
| 시작 | **자동** (첫 읽기) | **수동**, 코드 변경 필요 |
| 제거 | LRU·파일 변경 시 자동 | LRU, `unpersist`로 수동 |
| 사용 가능 | 특정 노드 타입에서 기본 활성 | 항상 사용 가능 |

Spark cache가 **더 낫게** 쓰일 수 있는 경우: **서브쿼리의 임의 결과**나 **Parquet 이외 형식(CSV, JSON, ORC)** 을 저장해야 할 때. 단 공식 문서는 **"경험칙으로 Spark caching은 피하라"** 고 합니다. 잘못된 위치에 쓰면 **메모리를 모두 소모하고 쿼리를 크게 느리게** 할 수 있습니다.

# 4. 주의할 점

- **워커가 해제(decommission)되면 그 워커의 Spark cache가 사라집니다.** 오토스케일링을 켜면 캐시가 **불안정**해지고, Spark가 누락된 파티션을 **원본에서 다시 읽어야** 합니다.
- 메모리를 직접 점유하므로 **캐시가 많으면 다른 작업과 경쟁**합니다.
- 수동 관리라서 **`unpersist`를 빠뜨리면** 계속 메모리를 차지합니다.
- 같은 Spark 애플리케이션에서 쓴 변경은 캐시에 반영되지만, **다른 클러스터나 외부에서 쓴 변경은 감지하지 못해** 예전 값이 보일 수 있습니다. Spark 문서는 `REFRESH TABLE`이 캐시를 무효화한다고 설명하지만, 로컬의 Delta 테이블에서는 `REFRESH TABLE`로 바뀌지 않았고 `UNCACHE TABLE` 뒤에 새 값이 보였습니다(110행 → 110행 → 1,110행). Parquet 테이블은 문서대로 `REFRESH TABLE`만으로 새 값이 보였습니다(100행 → 1,100행). (직접 테스트: 오픈소스 Spark 4.0.1, Delta 4.0.0. Databricks에서는 시험하지 않음) Disk cache는 파일 변경을 자동으로 감지합니다.

# 5. 서버리스 컴퓨트에서는?

| API | 서버리스 동작 (공식 문서) |
|---|---|
| `df.cache()`, `df.persist()`, `df.unpersist()` | **Public Preview**, **서버리스 환경 버전 5 이상**에서 지원. 컴플라이언스 보안 프로필이 켜진 워크스페이스에서는 **사용 불가** |
| `df.checkpoint()` | **지원 안 됨 → 예외** |
| `spark.catalog.cacheTable()`, `uncacheTable()`, `clearCache()` | **지원 안 됨 → 예외** |
| `CACHE TABLE`, `UNCACHE TABLE` | **지원 안 됨 → 예외** |

- 서버리스에서의 `df.cache()`/`persist()`는 **즉시 계산해서 세션 동안의 고정 스냅샷으로 저장**하고, `persist()`는 **저장 수준 인자를 무시**하는 등 클래식과 **동작이 다릅니다.**
- 일부 문서에는 "서버리스에서 DataFrame 캐시 API가 지원되지 않는다"는 이전 서술이 남아 있어 **문서마다 설명이 다를 수 있습니다.** 사용하는 클라우드·워크스페이스 기준으로 확인하세요. 중간 결과를 재사용해야 하면 **Delta 테이블에 저장**하는 방법이 안전합니다.

# 6. 자주 하는 오해

| 오해 | 실제 |
|---|---|
| "캐시는 무조건 빨라진다" | 메모리를 소모해 **오히려 느려질 수 있음** |
| "Databricks에서도 `CACHE TABLE`을 기본으로 쓰자" | 문서는 **자동 Disk cache를 권장**, Spark cache는 피하라고 함 |
| "데이터가 바뀌면 캐시도 항상 갱신" | 같은 애플리케이션의 쓰기만 반영. **외부에서 바뀐 데이터는 감지 못 함** |
| "서버리스에서도 `CACHE TABLE`이 된다" | **예외 발생** |

# 7. 한 줄 정리

- Spark cache = **DataFrame·쿼리 결과를 메모리에 올리는 수동 캐시**. 임의의 서브쿼리와 비 Parquet 형식도 담을 수 있지만 **메모리 문제와 불안정성**이 있다.
- Databricks는 **Parquet·Delta 반복 읽기에는 Disk cache**를 권장하고 Spark caching은 **피하라**고 한다.
- **서버리스**에서는 `CACHE TABLE`·`cacheTable`·`checkpoint`가 **예외**, `df.cache()`는 **Preview로 동작이 다르다.**

# 로컬에서 직접 테스트한 결과

6,000,000행에 해시 계산과 집계를 하는 쿼리를 반복했습니다.

| 상태 | 걸린 시간 |
|---|---|
| 캐시 없음 | 1.54초 (1.41~1.78) |
| `cache()` 후 첫 실행 | **5.59초** (5.46~5.90) |
| `cache()` 후 다음 실행 | 0.85초 (0.70~0.95) |

![cache 전후 집계 시간](/assets/images/local-tests/cache.png)

- 첫 실행은 캐시를 만드느라 오히려 3배 넘게 걸렸습니다. 모든 컬럼을 캐시한 이 시험에서는 약 4초를 더 쓰고 매번 0.7초쯤 아꼈습니다.
- 캐시는 759MB를 차지했습니다. Parquet 파일(283MB)에 없는 해시 컬럼까지 담은 크기이고, 원본 컬럼 4개만 캐시하면 351MB였습니다.

캐시할 컬럼만 바꿔 다시 재 봤습니다. 번갈아 9번씩 만든 결과입니다.

| 캐시한 컬럼 | 메모리 | 캐시를 만드는 첫 실행 |
|---|---|---|
| 전체와 해시 (5개) | 759MB | 4.57초 (4.42~5.31) |
| 쿼리에 필요한 것만 (3개) | **471MB** | **3.11초** (2.91~3.45) |

![캐시한 컬럼에 따른 메모리와 첫 실행 시간](/assets/images/local-tests/cache-columns.png)

- 다음 실행 시간은 두 경우가 비슷했습니다. 캐시가 없을 때(1.59초)와 비교하면 전체 컬럼은 **약 4번**, 필요한 컬럼만 담으면 **약 2번** 다시 읽어야 본전입니다. 캐시하기 전에 `select`로 줄이는 것이 좋습니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 시간은 Spark를 새로 띄워 시험 전체를 4번 반복한 값의 중앙값이고, 괄호는 최소~최대입니다. 캐시할 컬럼을 바꾼 표는 3번 새로 띄워 쟀습니다. 이미지는 그중 한 번의 출력입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| `CACHE TABLE` 문법과 저장 수준, Disk cache 비교표 | 공식 문서 | Optimize performance with caching on Databricks, CACHE TABLE, Serverless compute limitations (직접 테스트 아님) |
| 서버리스 미지원 | 공식 문서 | Optimize performance with caching on Databricks, CACHE TABLE, Serverless compute limitations (직접 테스트 아님) |
| 같은 애플리케이션의 쓰기는 반영, 외부 쓰기는 `UNCACHE TABLE` 뒤에 보임 | 직접 테스트 | 오픈소스 Spark 4.0.1, Delta 4.0.0 (로컬). Databricks에서는 시험하지 않음 |
| 캐시 전후 시간, 캐시가 차지한 메모리 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 관련 용어
[Disk cache](/dataengineering/term-disk-cache/), [SQL 쿼리 결과 캐시](/dataengineering/term-sql-result-cache/)

## 🔗 참고
- [Optimize performance with caching on Databricks](https://docs.databricks.com/aws/en/optimizations/disk-cache)
- [CACHE TABLE](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-aux-cache-cache-table)
- [Serverless compute limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations)
