---
title:  "[DE/용어] Deletion vectors"
excerpt: "행을 지우거나 바꿀 때 파일 전체를 다시 쓰지 않고 '표시'만 해 두는 기능"

categories:
  - Databricks
tags:
  - [Glossary, Delta Lake, Deletion Vectors, Performance]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-deletion-vectors/

date: 2026-11-19
last_modified_at: 2027-01-01
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-19)    
[Deletion vectors in Databricks](https://docs.databricks.com/aws/en/delta/deletion-vectors)    
[Row-level concurrency](https://docs.databricks.com/aws/en/optimizations/isolation/row-level-concurrency)
{: .notice--warning}

# 0. 이 글을 읽기 전에

"Delta에서 행 하나를 지우면 내부에서 무슨 일이 일어나지?"를 설명합니다. **[Delta 트랜잭션(ACID)](/dataengineering/term-delta-transaction-acid/)** 글의 "Delta 테이블 = 데이터 파일 + 트랜잭션 로그" 설명을 먼저 보시면 좋습니다.

# 1. 한 줄 정의

DELETE/UPDATE/MERGE 때 **행이 들어 있는 Parquet 파일 전체를 다시 쓰는 대신**, 그 행이 변경(삭제)됐다는 사실을 **메타데이터에 표시**해 두는 기능입니다. 읽을 때 그 표시를 적용해서 "현재 상태"를 계산합니다.

# 2. 먼저 알아야 할 배경: Parquet 파일은 수정하지 않는다

Delta 테이블의 데이터는 **Parquet 파일**에 저장되는데, Parquet 파일은 한 번 쓰면 **그 안의 행 하나만 고치는 것이 불가능한 구조**에 가깝습니다. (개념 설명) 그래서 행 하나를 지우려면 일반적으로:

```
① file_001.parquet (행 100,000개) 전체를 읽는다
② 지울 행 1개를 뺀 99,999개로 file_001' 를 새로 쓴다
③ 로그에 "file_001 삭제, file_001' 추가" 를 커밋한다
```

행 1개를 지우는데 **10만 행을 다시 쓰는** 셈입니다. 공식 문서도 "deletion vectors가 없으면 행 하나를 수정할 때 그 레코드가 든 파일 전체를 다시 써야 한다"고 설명합니다.

# 3. Deletion vectors가 하는 일

```
[없을 때]  file_001 (100,000행) ─ 행 1개 삭제 ─> file_001' (99,999행) 를 새로 씀  (무겁다)

[있을 때]  file_001 (100,000행) ─ 그대로 둠
           + deletion vector: "file_001 의 7번째 행은 삭제됨" 이라는 작은 표시만 기록 (가볍다)
```

- 쓰는 쪽: 큰 파일을 다시 쓰지 않고 **작은 표시**만 기록하므로 DELETE/UPDATE/MERGE가 빨라집니다.
- 읽는 쪽: 파일을 읽을 때 **표시를 적용**해서 삭제된 행을 걸러냅니다. 그래서 겉으로 보이는 결과는 같습니다.
- 이런 방식을 **소프트 삭제(soft-delete)** 라고 합니다. 행이 물리적으로 지워진 것이 아니라 논리적으로 가려진 상태입니다.

# 4. 왜 동시성 글에 나올까

Row-level concurrency의 **필수 조건**이 deletion vectors입니다. 변경이 "파일 교체"가 아니라 "행 표시"로 기록되기 때문에, 같은 파일의 서로 다른 행을 고치는 두 작업을 합칠 수 있습니다. 문서: "DBR 14.2 이상에서 deletion vectors가 있는 테이블은 row-level concurrency를 지원한다."

# 5. 버전과 호환성

| 항목 | 조건 |
|---|---|
| 모든 최적화를 포함해 **쓰기** | Databricks Runtime **14.3 LTS 이상** |
| **읽기** | Databricks Runtime **12.2 LTS 이상** |
| Photon 있는 DBR | MERGE/UPDATE/DELETE를 12.2 LTS 이상에서 지원 |
| Photon 없는 DBR | DELETE 12.2 LTS+, UPDATE 14.1+, MERGE 14.3 LTS+ |
| Delta 테이블 기본값 | 신규 테이블은 **워크스페이스 설정(Auto-Enable Deletion Vectors)에 따라 다름.** 기본값은 리전별로 다르고, 테이블 속성으로 직접 켤 수도 있음 |

- **프로토콜 업그레이드 경고**: deletion vectors를 켜면 테이블 프로토콜이 업그레이드되어, **deletion vectors를 지원하지 않는 클라이언트는 이 테이블을 읽을 수 없게 됩니다.** 외부 엔진(다른 Spark, 다른 도구)이 읽는 테이블이라면 사전에 호환성을 확인하세요.
- DBR 16.4 LTS 이상에서는 deletion vectors **테이블 기능을 제거(drop)** 해서 다른 클라이언트와 호환시킬 수 있습니다. (DBR 14.3 LTS 이상에서는 레거시 방식으로 가능)

# 5-1. 켜고 끄는 방법

```sql
-- 테이블 생성 시
CREATE TABLE main.l0.orders (
  order_dt DATE, order_id STRING, amount DECIMAL(18,2)
) TBLPROPERTIES ('delta.enableDeletionVectors' = true);

-- 기존 테이블
ALTER TABLE main.l0.orders SET TBLPROPERTIES ('delta.enableDeletionVectors' = true);
```

- materialized view / streaming table은 `ALTER`로 켜거나 끌 수 **없고**, **`CREATE` 문에서 지정**해야 합니다.

# 6. 소프트 삭제를 "진짜 삭제"로 만들기

deletion vectors는 행을 **논리적으로** 가릴 뿐이라, 물리 파일에는 삭제된 행이 **그대로 남아 있습니다.** 파일을 실제로 다시 쓰려면 다음 중 하나를 합니다.

| 방법 | 설명 |
|---|---|
| `OPTIMIZE` | 파일을 재작성(compaction)하면서 반영 |
| `REORG TABLE ... APPLY (PURGE)` | deletion vector 변경이 있는 **모든 데이터 파일을 재작성** |
| auto-compaction이 켜진 쓰기 | 쓰기 중 compaction이 일어나면서 반영 |

- 문서 주의: compaction은 deletion vector에 기록된 변경을 **엄격히 해소한다는 보장이 없습니다.** 대상 파일이 compaction 후보가 아니면 일부 변경이 물리적으로 반영되지 않을 수 있습니다.

## 옛 데이터를 물리적으로 완전히 지워야 할 때 (예: 개인정보 삭제 요청, 스토리지 비용)

purge 후에도 **이전 버전의 파일에는 옛 데이터가 남아 있습니다.** 완전히 지우려면:

1. `REORG TABLE ... APPLY (PURGE)` 실행
2. purge가 끝난 뒤 **VACUUM 보존 기간(기본 7일)이 지나면** `VACUUM`을 실행해 이전 버전의 파일을 물리적으로 제거

큰 테이블에서 purge 성능을 높이려면 `spark.databricks.delta.reorg.purgeMode`를 `rows`로 설정할 수 있습니다. (기본값 `all`은 모든 Parquet 파일 푸터를 스캔해서 느릴 수 있고, `rows`는 소프트 삭제된 행이 있는 파일만 처리)

# 6-1. Delta Lake(오픈소스) 문서와의 대조

[Delta Lake: Deletion vectors](https://docs.delta.io/latest/delta-deletion-vectors.html)와 대조한 내용입니다. 직접 테스트가 아니라 문서 비교입니다.

| 항목 | Delta Lake 문서 | Databricks 문서와 비교 |
|---|---|---|
| 지원 시작 버전 | SCAN 2.3.0, DELETE 2.4.0, UPDATE 3.0.0, MERGE 3.1.0 | Databricks는 Runtime 기준으로 서술 (대응 관계는 확인 필요) |
| 기본 활성화 | UPDATE와 MERGE는 3.1.0부터 활성화(지원)로 표시. 테이블 속성 `delta.enableDeletionVectors`는 명시적으로 설정 | Databricks: 워크스페이스 설정으로 신규 테이블 자동 활성화 가능 |
| 프로토콜 업그레이드 | 켜면 업그레이드되어 지원하지 않는 클라이언트는 읽기 불가 | 같음 |
| 기능 제거 | `DROP FEATURE`는 Delta Lake 4.0.0 이상 (3.0.0부터는 레거시 구현) | Databricks는 Runtime 16.4 LTS 이상 (레거시 14.3 LTS 이상) |
| 물리 적용 | DV 없는 DML, `OPTIMIZE`, `REORG ... APPLY (PURGE)`. UPDATE·MERGE·OPTIMIZE는 해소를 보장하지 않음 | 같음. Databricks는 auto compaction도 언급 |
| 물리 삭제 | purge 후 `VACUUM` | 같음 |

- Databricks 문서에만 있는 내용: **파티션 테이블에서 MERGE는 건드린 파일이 작으면 DV 대신 파일을 재작성**할 수 있습니다. (임계값 비공개) 비파티션 테이블이나 리퀴드 클러스터링 테이블은 DV를 씁니다. 확인은 `DESCRIBE HISTORY`의 `numTargetDeletionVectorsAdded`로 합니다.
- MV 증분 갱신과의 관계: MV 문서는 소스에 DV를 켜면 행 단위 변경이 적게 재작성되어 **변경분이 작게 유지**된다고 안내합니다. 짝이 되는 기능은 [Row tracking](/dataengineering/term-row-tracking/)입니다.

# 7. 제약

- Iceberg v2 읽기는 deletion vectors를 지원하지 않습니다. (Iceberg v3는 지원)
- deletion vectors를 쓰는 파일이 있는 테이블은 `GENERATE`로 매니페스트를 만들 수 없습니다. 먼저 `REORG TABLE ... APPLY (PURGE)`를 실행하고, 동시 쓰기가 없는지 확인한 뒤 `GENERATE`를 해야 합니다.
- deletion vectors가 켜진 테이블은 매니페스트의 **증분 생성**도 지원하지 않습니다.

# 8. 자주 하는 오해

| 오해 | 실제 |
|---|---|
| "DELETE했으니 데이터가 물리적으로 사라졌다" | deletion vectors가 있으면 **표시만** 된 상태. `REORG ... PURGE` + `VACUUM`까지 해야 물리 삭제 |
| "켜면 모든 도구에서 그대로 읽힌다" | 지원하지 않는 클라이언트는 **읽을 수 없게 됨**(프로토콜 업그레이드) |
| "켜기만 하면 동시성 문제가 해결된다" | row-level concurrency는 **DBR 14.3 LTS+ / 파티션 없음 / deletion vectors** 세 조건이 필요 (deletion vectors 문서는 14.2 이상, row-level concurrency 문서는 14.3 LTS 이상으로 적음) |
| "UPDATE/MERGE에는 효과가 없다" | DELETE뿐 아니라 UPDATE, MERGE도 가속 |

# 9. 한 줄 정리

- Parquet 파일은 일부 행만 고치기 어려워서, 보통 행 하나를 바꿔도 파일 전체를 다시 써야 한다.
- Deletion vectors는 **"이 행은 삭제됨" 표시만 기록**해서 DELETE/UPDATE/MERGE를 빠르게 하고, 읽을 때 표시를 적용한다.
- **Row-level concurrency의 필수 조건**이다.
- 켜면 **프로토콜이 올라가서** 미지원 클라이언트가 읽지 못할 수 있다. 활성화는 `delta.enableDeletionVectors` 속성.
- 물리 삭제는 `OPTIMIZE` / `REORG ... PURGE` 후 `VACUUM`.

# 로컬에서 직접 테스트한 결과

6,000,000행 가운데 모든 파일에 흩어진 0.1%(6,000행)를 `DELETE`로 지웠습니다.

| Deletion vectors | DELETE 시간 | 다시 쓴 데이터 | 삭제 후 조회 |
|---|---|---|---|
| 끔 | 3.60초 (3.48~3.86) | 275.2MB | 0.74초 (0.65~0.98) |
| 켬 | 3.09초 (2.74~3.37) | **0MB** | 1.29초 (1.10~1.62) |

![Deletion vectors를 켰을 때와 껐을 때의 DELETE 비교](/assets/images/local-tests/deletion-vectors.png)

- 끄면 0.1%를 지우려고 275.2MB를 다시 썼습니다. 켜면 데이터 파일은 그대로 두고 삭제 표시만 8개 추가했습니다.
- 대신 조회는 더 느렸습니다. 삭제 표시의 영향만 보려고 삭제 전후 테이블을 번갈아 다시 쟀습니다. (Spark를 2번 띄워 각 10회의 중앙값)

| Deletion vectors | 삭제 전 | 삭제 후 |
|---|---|---|
| 끔 | 0.62초, 0.65초 | 0.61초, 0.64초 |
| 켬 | 0.74초, 0.85초 | **1.01초, 1.11초** |

![DELETE 전후의 조회 시간](/assets/images/local-tests/dv-read.png)

- 켠 테이블만 삭제 뒤에 약 0.3초 느려졌습니다. **쓰기 비용을 읽기로 미루는 방식**이라는 점이 숫자로 보입니다. 다만 켠 테이블은 삭제 전에도 조금 느렸으므로, 앞 표의 차이가 모두 삭제 표시 때문은 아닙니다.
- `DELETE` 시간 차이가 크지 않은 것은 데이터가 작고 로컬 디스크를 썼기 때문일 수 있습니다. (추정)

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 첫 표의 시간은 Spark를 새로 띄워 시험 전체를 4번 반복한 값의 중앙값이고, 괄호는 최소~최대입니다. 이미지는 그중 한 번의 출력입니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 삭제 표시와 소프트 삭제, 지원 런타임 | 공식 문서 | Deletion vectors in Databricks, Row-level concurrency (직접 테스트 아님) |
| purge 뒤 보존 기간이 지나야 `VACUUM`으로 제거 | 공식 문서 | Deletion vectors in Databricks, Row-level concurrency (직접 테스트 아님) |
| 신규 테이블 기본값은 워크스페이스 설정이 정함 | 공식 문서 | Deletion vectors in Databricks, Row-level concurrency (직접 테스트 아님) |
| 오픈소스 Delta와의 차이 | 공식 문서 | Delta Lake 문서와 대조, 직접 테스트 아님 |
| DELETE가 다시 쓴 데이터 양, 삭제 후 조회 시간 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 관련 용어
[Row-level concurrency](/dataengineering/term-row-level-concurrency/), [격리 수준](/dataengineering/term-isolation-levels/), [Delta 트랜잭션(ACID)](/dataengineering/term-delta-transaction-acid/)

## 🔗 참고
- [Deletion vectors in Databricks](https://docs.databricks.com/aws/en/delta/deletion-vectors)
- [Row-level concurrency](https://docs.databricks.com/aws/en/optimizations/isolation/row-level-concurrency)
