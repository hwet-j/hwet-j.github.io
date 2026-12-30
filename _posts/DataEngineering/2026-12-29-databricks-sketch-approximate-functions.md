---
title:  "[DE/Databricks] 스케치와 근사 집계 함수: 왜 빠르고 언제 써야 하나"
excerpt: "HLL, Theta, Tuple, KLL, Top-K 스케치와 비트맵 함수가 조회를 빠르게 만드는 원리, 그리고 상황별 선택 기준"

categories:
  - Databricks
tags:
  - [HyperLogLog, SQL, Performance]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-sketch-approximate-functions/

date: 2026-12-29
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-29)    
[Databricks 내장 함수 목록](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-functions-builtin-alpha) ·
[Apache DataSketches: The Challenge](https://github.com/apache/datasketches-website/blob/master/docs/Background/TheChallenge.md) ·
[Sketch Elements](https://github.com/apache/datasketches-website/blob/master/docs/Background/SketchElements.md)
{: .notice--warning}

# 0. 이 글을 읽기 전에

여러 함수를 비교해 고르는 글입니다. 일·7일·30일 고유 사용자 수를 실제로 적재하고 조회하는 방법은 [HyperLogLog 스케치로 고유 사용자 수 집계하기](/dataengineering/databricks-hll-rolling-unique-users/)에 있습니다.

# 1. 상황: 더할 수 없는 지표가 느리다

매출 합계는 일별로 저장해 두고 더하면 월 합계가 됩니다. 그런데 아래 지표는 그렇게 되지 않습니다.

| 지표 | 일별 결과를 합칠 수 있나 | 이유 |
|---|---|---|
| 합계, 건수, 최댓값 | 가능 | 더하거나 비교하면 됨 |
| **고유 개수** | 불가 | 여러 날 온 사람이 중복됨 |
| **중앙값, p95** | 불가 | 일별 p95의 평균은 전체 p95가 아님 |
| **인기 상위 N개** | 불가 | 날마다 11등인 항목은 일별 상위 10에 없음 |

그래서 기간이나 조건이 바뀔 때마다 원본을 다시 읽게 되고, 조회가 느려집니다. **스케치(sketch)** 는 이런 지표도 미리 계산해 두고 합칠 수 있게 만든 작은 요약 데이터입니다. 대신 결과가 **근삿값**입니다.

# 2. 왜 빠른가

빨라지는 이유는 세 가지이고, 효과의 크기가 서로 다릅니다.

## 2-1. 모든 값을 기억하지 않는다

정확한 고유 개수를 세려면 지금까지 나온 값을 전부 들고 있어야 합니다. Spark에서는 서로 다른 값을 노드끼리 주고받는 **셔플**도 커집니다. 스케치는 값을 해시해서 **작은 요약만** 남기므로, 메모리와 셔플이 크게 줄어듭니다. HLL 스케치는 기본 설정에서 값이 1억 개여도 약 4KB입니다.

## 2-2. 나눠 만들고 합칠 수 있다

스케치는 **합쳐도 정확도가 더 나빠지지 않습니다.** 그래서 노드마다 자기 데이터로 스케치를 만들고 마지막에 작은 스케치만 모으면 됩니다. 날짜별로 만들어 둔 것을 나중에 합쳐도 같은 원리입니다.

## 2-3. 저장해 두면 원본을 읽지 않는다 (효과가 가장 큼)

```
[저장 안 함]  조회할 때마다  원본 3,000만 행 ─────────────> 결과
[저장함]      하루 한 번     원본 ──> 일별 스케치 저장
              조회할 때마다           스케치 30행 ──합치기──> 결과
```

로컬 Spark에서 30일치 3,000만 행의 고유 사용자 수를 구해 본 결과입니다.

| 방법 | 조회 시간 | 읽는 데이터 | 결과 |
|---|---|---|---|
| `COUNT(DISTINCT)` | 4.88초 | 원본 약 200MB | 2,999,862 (정확) |
| `approx_count_distinct` | 0.66초 | 원본 약 200MB | 3,059,405 (오차 2.0%) |
| 원본에서 바로 HLL 계산 | 0.57초 | 원본 약 200MB | 3,001,357 (오차 0.05%) |
| **저장해 둔 일별 스케치 병합** | **0.09초** | **스케치 약 0.1MB** | 3,001,357 (위와 같음) |

근사 함수로 바꾸기만 해도 빨라지지만 **원본은 여전히 다 읽습니다.** 스케치를 저장해야 읽는 양 자체가 줄어듭니다. 데이터가 커질수록 이 차이가 중요합니다. 스케치 크기는 원본이 늘어도 거의 그대로이기 때문입니다.

# 3. 함수 한눈에 보기

| 알고 싶은 것 | 함수 묶음 | 결과 | 저장 후 합치기 | 지원 버전 |
|---|---|---|---|---|
| 고유 개수 | **HLL** `hll_*` | 근사 | 가능 | DBR 13.3 LTS 이상 |
| 고유 개수 + 교집합·차집합 | **Theta** `theta_*` | 근사 | 가능 | DBR 18.0 이상 |
| 고유 개수 + 키별 값 | **Tuple** `tuple_*` | 근사 | 가능 | DBR 18.1 이상 |
| 중앙값, p95, p99 | **KLL** `kll_*` | 근사 | 가능 | DBR 18.0 이상 |
| 자주 나온 상위 N개 | **Top-K** `approx_top_k_accumulate` 등 | 근사 | 가능 | DBR 18.1 이상 |
| 정수 ID의 고유 개수 | **비트맵** `bitmap_*` | **정확** | 가능 | DBR 13.3 LTS 이상 |
| 고유 개수 (한 번만) | `approx_count_distinct` | 근사 | 불가 | 버전 표기 없음 |
| 분위수 (한 번만) | `approx_percentile` | 근사 | 불가 | 버전 표기 없음 |
| 상위 N개 (한 번만) | `approx_top_k` | 근사 | 불가 | DBR 10.4 LTS 이상 |

스케치 함수는 대부분 **만들기 → 합치기 → 읽기** 세 단계로 짝을 이룹니다.

| 종류 | 만들기 | 여러 행 합치기 | 값 읽기 |
|---|---|---|---|
| HLL | `hll_sketch_agg` | `hll_union_agg` | `hll_sketch_estimate` |
| Theta | `theta_sketch_agg` | `theta_union_agg`, `theta_intersection_agg` | `theta_sketch_estimate` |
| KLL | `kll_sketch_agg_double` | `kll_merge_agg_double` | `kll_sketch_get_quantile_double` |
| Top-K | `approx_top_k_accumulate` | `approx_top_k_combine` | `approx_top_k_estimate` |

KLL은 입력 타입에 따라 이름 끝이 `_bigint`, `_float`, `_double`로 나뉘고, Tuple은 `_integer`, `_double`로 나뉩니다.

`count_min_sketch`라는 함수도 있습니다. 값별 등장 횟수를 추정하는 자료구조를 만들지만, SQL 함수 목록에 그 결과를 읽거나 합치는 짝 함수가 없어 SQL만으로는 활용하기 어렵습니다.

# 4. 종류별 원리와 쓰는 상황

## 4-1. HLL: 고유 개수만 필요할 때

값을 해시하면 0과 1이 무작위로 섞인 숫자가 됩니다. 앞쪽에 0이 연속으로 많이 나오는 일은 드물기 때문에, **0이 길게 이어진 값을 봤다면 서로 다른 값이 많았다**고 추정할 수 있습니다. 동전을 던져 앞면이 10번 연속 나온 적이 있다면 꽤 많이 던졌을 거라고 짐작하는 것과 같습니다.

한 번의 우연에 흔들리지 않도록 값을 여러 칸(기본 4,096개)에 나눠 담고 칸마다 가장 긴 기록만 남깁니다. 합칠 때는 칸마다 더 큰 쪽을 고르면 됩니다. 같은 값은 항상 같은 해시가 되므로 중복은 저절로 무시됩니다.

- **쓰는 상황:** DAU·WAU·MAU, 페이지별 방문자 수, 광고 도달 수
- **안 맞는 상황:** 교집합이 필요할 때

## 4-2. Theta: 겹치는 사용자를 볼 때

해시값을 0과 1 사이에 고르게 흩뿌린 뒤 **작은 값부터 일정 개수만** 남깁니다. 남은 값들이 촘촘할수록 전체가 많다고 추정합니다. 줄 선 사람들의 간격과 줄의 길이로 인원을 어림하는 방식입니다. 실제 해시값을 갖고 있어 두 스케치에 **공통으로 있는 값**을 찾을 수 있습니다.

```sql
-- 지난주와 이번 주에 모두 온 사용자 수 (재방문)
SELECT theta_sketch_estimate(theta_intersection(last_week, this_week)) AS returning_users
FROM (
  SELECT
    theta_union_agg(user_sketch) FILTER (WHERE log_date BETWEEN DATE '2026-04-01' AND DATE '2026-04-07') AS last_week,
    theta_union_agg(user_sketch) FILTER (WHERE log_date BETWEEN DATE '2026-04-08' AND DATE '2026-04-14') AS this_week
  FROM analytics.daily_user_theta
);
```

- **쓰는 상황:** 재방문·리텐션, 앱과 웹을 모두 쓴 사용자, 캠페인을 봤지만 구매하지 않은 사용자
- **주의:** 전체에 비해 **교집합이 작으면 오차가 커집니다.** 10만 명짜리 두 집합에서 겹치는 사람이 5만 명일 때는 48,118로 약 4% 차이였지만, 1,000명일 때는 1,237로 약 24% 차이가 났습니다.
- 크기는 HLL보다 큽니다. (기본 설정에서 약 26KB, HLL은 약 4KB)

## 4-3. Tuple: 고유 키에 값을 함께 붙일 때

Theta처럼 키를 남기면서 키마다 숫자(합계, 최솟값, 최댓값)를 같이 저장합니다.

- **쓰는 상황:** 고유 구매자 수와 구매 금액의 분포를 함께 어림할 때
- **주의:** `tuple_sketch_summary_double`의 합계는 **전체 합계가 아닐 수 있습니다.** 키 10만 개의 실제 합이 7,350,000인 데이터에서 297,678이 나왔습니다. 스케치에 남은 키의 값만 더하기 때문으로 보입니다. 키가 1,000개일 때는 정확히 맞았습니다. 전체 금액은 일반 `SUM`으로 따로 저장하는 편이 안전합니다.

## 4-4. KLL: 중앙값과 p95를 합칠 때

값의 일부를 골라 순서대로 정리해 두고, 양이 늘면 솎아 내면서 전체 분포를 유지합니다.

```sql
SELECT kll_sketch_get_quantile_double(
         kll_merge_agg_double(latency_sketch), array(0.5, 0.95)) AS p50_p95
FROM analytics.daily_latency_sketch
WHERE log_date BETWEEN DATE '2026-04-01' AND DATE '2026-04-07';
```

7일치 응답 시간 70만 건으로 비교하면 일별 p95의 평균이 왜 틀리는지 보입니다.

| 방법 | p95 |
|---|---|
| 정확한 값 | 123.23 |
| 일별 KLL 스케치 병합 | 121.94 |
| 일별 p95의 평균 | 111.47 |

- **쓰는 상황:** 응답 시간 p95·p99, 주문 금액 중앙값, 서비스 수준(SLA) 지표
- **주의:** 오차는 값이 아니라 **순위** 기준입니다. 기본 설정(k=200)의 순위 오차는 약 1.33%라서, p95를 물으면 대략 p93.7~p96.3 사이의 값이 나옵니다. p99처럼 끝쪽은 값이 급격히 변하므로 k를 올려야 합니다.

## 4-5. Top-K: 인기 항목을 볼 때

정해진 개수의 항목만 추적하면서 자주 나오는 것을 남기고 드문 것을 버립니다.

- **쓰는 상황:** 인기 상품·검색어·페이지, 가장 많이 난 오류 코드, 조인 전에 쏠린 키 찾기
- **정확도:** 고유 항목 수가 `maxItemsTracked`(기본 10,000)보다 적으면 횟수가 정확합니다. 넘으면 횟수마다 최대 `2 × 전체 행 수 / maxItemsTracked`만큼 틀릴 수 있습니다.
- **주의:** 추적 수를 너무 줄이면 요청한 개수보다 적게 나옵니다. 추적 수를 100으로 줄이고 상위 3개를 요청했더니 2개만 나왔습니다.
- 항목 간 횟수가 비슷하면 순위가 의미 없을 수 있습니다. 상위 몇 개가 뚜렷하게 많은 데이터에 어울립니다.

## 4-6. 비트맵: 정확한 값이 필요한데 빨라야 할 때

숫자마다 자리를 하나씩 정해 두고, 그 숫자가 나오면 자리를 1로 켭니다. 켜진 자리를 세면 고유 개수가 되므로 **근삿값이 아니라 정확한 값**입니다. 한 묶음이 32,768개 숫자를 4,096바이트로 담습니다.

```sql
-- 저장: 날짜와 묶음 번호별로 비트맵 하나
SELECT log_date,
       bitmap_bucket_number(user_id) AS bucket,
       bitmap_construct_agg(bitmap_bit_position(user_id)) AS bits
FROM raw.app_usage_log
GROUP BY log_date, bitmap_bucket_number(user_id);

-- 조회: 묶음별로 합친 뒤 개수를 더한다
SELECT SUM(cnt) AS unique_users
FROM (
  SELECT bucket, bitmap_count(bitmap_or_agg(bits)) AS cnt
  FROM analytics.daily_user_bitmap
  WHERE log_date BETWEEN DATE '2026-04-01' AND DATE '2026-04-07'
  GROUP BY bucket
);
```

3일치로 나눠 저장한 뒤 합친 결과가 `COUNT(DISTINCT)`와 똑같은 197,775였습니다.

- **쓰는 상황:** 순번으로 만든 정수 ID, 정확도가 필요한 고유 개수
- **안 맞는 상황:** UUID 같은 문자열, 값이 넓게 흩어진 숫자. 묶음마다 4,096바이트를 쓰므로 흩어질수록 저장 공간이 커집니다.

# 5. 상황별 선택

```
정확한 값이 꼭 필요한가?
 ├─ 예 ─ 촘촘한 정수 ID의 고유 개수 ──> 비트맵
 │       그 밖 ────────────────────> COUNT(DISTINCT), percentile
 └─ 아니오
     한 번만 조회하나?
      ├─ 예 ──> approx_count_distinct / approx_percentile / approx_top_k
      └─ 아니오 (기간·조건을 바꿔 반복 조회) ──> 스케치 저장
           ├─ 고유 개수 ───────────> HLL
           ├─ 교집합·차집합 ───────> Theta
           ├─ 분위수 ──────────────> KLL
           └─ 상위 N개 ────────────> Top-K
```

| 상황 | 추천 | 이유 |
|---|---|---|
| 대시보드에서 기간을 바꿔 가며 MAU 조회 | HLL 저장 | 스케치 몇 줄만 읽음 |
| 이번 달에 다시 온 사용자 수 | Theta 저장 | 교집합이 필요함 |
| 주간 응답 시간 p95 | KLL 저장 | 일별 p95는 합칠 수 없음 |
| 데이터를 처음 살펴보는 중 | `approx_*` 함수 | 저장 없이 바로 확인 |
| 정산, 과금, 감사 | 정확한 함수 | 오차를 설명하기 어려움 |

# 6. 쓰지 않는 편이 나은 경우

- **그룹마다 데이터가 적을 때.** 스케치가 원본보다 커질 수 있습니다. 8바이트 ID 기준으로 HLL 스케치는 값이 100개일 때 1,036바이트로 원본(800바이트)보다 컸고, 1만 개일 때는 4,136바이트로 원본(80,000바이트)의 약 5%였습니다.
- **차원을 지나치게 잘게 나눌 때.** 날짜 × 국가 × 기기 × 페이지처럼 조합이 늘면 스케치 행도 그만큼 늘어 이점이 줄어듭니다. 실제로 조회하는 조합만 저장합니다.
- **개별 값을 다시 꺼내야 할 때.** 스케치에서 사용자 목록을 뽑거나 특정 사용자만 지울 수 없습니다.
- **이미 충분히 빠를 때.** 관리할 테이블과 오차 설명이 늘어나는 만큼의 이득이 없습니다.
- **나중에 새 조건이 생길 때.** 저장할 때 나누지 않은 기준으로는 거를 수 없습니다. 원본은 따로 보관합니다.

# 7. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 함수의 기능, 지원 버전, 기본값, Top-K 오차 | 공식 문서 | Databricks SQL 함수 문서 |
| 스케치는 작고, 나눠 만들어 합칠 수 있으며 근삿값임 | 공식 문서 | Apache DataSketches (The Challenge, Sketch Elements) |
| Theta 추정 원리, KLL의 순위 오차 1.33% | 공식 문서 | Apache DataSketches (Inverse Estimate, KLL Accuracy and Size) |
| 조회 시간, 크기, 오차, 병합 결과 | 직접 테스트 | 오픈소스 Spark 4.3.0, 4코어 로컬, 임의로 만든 데이터. 시간은 여러 번 잰 중앙값. Databricks에서는 시험하지 않음 |
| `tuple_sketch_summary_double`이 전체 합보다 작음 | 직접 테스트 | 같은 환경. 남은 키만 더한다는 이유는 추정 |
| HLL의 동전 비유, 셔플이 줄어드는 설명 | 일반적인 설명 | 단순화한 정리 |
| 상황별 선택, 쓰지 않는 편이 나은 경우 | 추정/해석 | 문서와 테스트 결과를 바탕으로 한 판단 |

# 8. 한 줄 정리

스케치가 빠른 가장 큰 이유는 **더할 수 없는 지표를 합칠 수 있는 작은 요약으로 저장해, 조회할 때 원본을 읽지 않기** 때문입니다. 고유 개수는 HLL, 겹치는 사용자는 Theta, 분위수는 KLL, 인기 항목은 Top-K, 정확한 정수 고유 개수는 비트맵을 고릅니다.

# 관련 용어
[HyperLogLog 스케치로 고유 사용자 수 집계하기](/dataengineering/databricks-hll-rolling-unique-users/), [Databricks 캐시 총정리](/dataengineering/databricks-cache-types/), [replaceWhere](/dataengineering/term-replacewhere/)

## 🔗 참고
- [approx_count_distinct](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_count_distinct)
- [approx_percentile](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_percentile)
- [approx_top_k](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_top_k), [approx_top_k_accumulate](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_top_k_accumulate), [approx_top_k_combine](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_top_k_combine)
- [hll_sketch_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_sketch_agg)
- [theta_sketch_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/theta_sketch_agg), [theta_intersection](https://docs.databricks.com/aws/en/sql/language-manual/functions/theta_intersection)
- [tuple_sketch_agg_double](https://docs.databricks.com/aws/en/sql/language-manual/functions/tuple_sketch_agg_double), [tuple_sketch_summary_double](https://docs.databricks.com/aws/en/sql/language-manual/functions/tuple_sketch_summary_double)
- [kll_sketch_agg_double](https://docs.databricks.com/aws/en/sql/language-manual/functions/kll_sketch_agg_double), [kll_merge_agg_double](https://docs.databricks.com/aws/en/sql/language-manual/functions/kll_merge_agg_double)
- [bitmap_construct_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/bitmap_construct_agg), [count_min_sketch](https://docs.databricks.com/aws/en/sql/language-manual/functions/count_min_sketch)
- [KLL Accuracy and Size](https://github.com/apache/datasketches-website/blob/master/docs/KLL/KLLAccuracyAndSize.md)
