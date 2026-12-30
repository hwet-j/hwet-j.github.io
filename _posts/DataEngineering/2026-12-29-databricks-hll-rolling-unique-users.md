---
title:  "[DE/Databricks] HyperLogLog 스케치로 일·주·월 고유 사용자 수 집계하기"
excerpt: "일별 고유 사용자 수는 더할 수 없습니다. 일별 HLL 스케치를 저장해 두고 합치는 방법과 오차, 적재 시 주의점"

categories:
  - Databricks
tags:
  - [HyperLogLog, SQL, Performance]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-hll-rolling-unique-users/

date: 2026-12-29
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-29)    
[hll_sketch_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_sketch_agg) ·
[hll_union_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_union_agg) ·
[hll_sketch_estimate](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_sketch_estimate) ·
[hll_union](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_union) ·
[approx_count_distinct](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_count_distinct)
{: .notice--warning}

# 1. 상황

국가별로 하루(DAU), 최근 7일, 최근 30일 고유 사용자 수를 매일 구해야 합니다. 원본은 사용 로그라 매우 큽니다.

고유 사용자 수는 **날짜별 결과를 더해서 구할 수 없습니다.** 월요일과 화요일에 모두 들어온 사람은 이틀 합계에서 두 번 세어지기 때문입니다. 그래서 `COUNT(DISTINCT)`로 7일, 30일 값을 구하려면 매일 7일치, 30일치 원본을 다시 읽어야 합니다.

로컬 Spark에서 만든 데이터로 비교하면 차이가 분명합니다. (30일, 300만 행)

| 방법 | 30일 고유 사용자 수 |
|---|---|
| `COUNT(DISTINCT)` (정확한 값) | 498,811 |
| 일별 고유 수를 30일치 더함 | 2,832,818 (약 5.7배) |
| 일별 HLL 스케치를 합침 | 502,066 (오차 약 0.7%) |

# 2. HyperLogLog와 스케치

**HyperLogLog(HLL)** 는 고유값의 개수를 적은 메모리로 **추정**하는 알고리즘입니다. 값을 모두 기억하는 대신 해시한 결과의 특징만 작은 이진 데이터에 남기는데, 이것을 **스케치(sketch)** 라고 합니다.

스케치가 유용한 이유는 **합칠 수 있기 때문**입니다. 월요일 스케치와 화요일 스케치를 합치면 이틀 동안의 고유 사용자 수를 추정할 수 있고, 양쪽에 모두 있는 사용자는 한 번만 셉니다.

```
원본 로그 ──(하루 한 번)──> 일별 스케치 ──(합치기)──> 1일 / 7일 / 30일 고유 수
  매우 큼                     작음                      원본을 다시 읽지 않음
```

조회가 빨라지는 이유는 세 가지입니다.

1. **값을 전부 들고 있지 않습니다.** 사용자가 아무리 많아도 스케치 하나는 기본 설정에서 약 4KB입니다.
2. **나눠 만들고 합칠 수 있습니다.** 합쳐도 정확도가 더 나빠지지 않아 노드별, 날짜별로 따로 계산할 수 있습니다.
3. **조회할 때 원본을 읽지 않습니다.** 30일 값도 국가마다 스케치 30개만 합치면 됩니다. 셋 중 효과가 가장 큽니다.

로컬에서 3,000만 행으로 재면 `COUNT(DISTINCT)`는 4.88초, 저장해 둔 스케치 병합은 0.09초였습니다. 자세한 원리와 Theta, KLL, Top-K, 비트맵 같은 비슷한 함수는 [스케치와 근사 집계 함수](/dataengineering/databricks-sketch-approximate-functions/) 글에 정리했습니다.

# 3. Databricks 함수 4개

네 함수 모두 Databricks SQL과 **Databricks Runtime 13.3 LTS 이상**에서 쓸 수 있고, 내부 구현은 Apache DataSketches 라이브러리입니다.

| 함수 | 하는 일 | 결과 |
|---|---|---|
| `hll_sketch_agg(expr [, lgConfigK])` | 원본 값으로 스케치를 만든다 (집계 함수) | BINARY |
| `hll_union_agg(expr [, allowDifferentLgConfigK])` | **여러 행**의 스케치를 하나로 합친다 (집계 함수) | BINARY |
| `hll_union(expr1, expr2 [, allowDifferentLgConfigK])` | **한 행에 있는 두 컬럼**의 스케치를 합친다 | BINARY |
| `hll_sketch_estimate(expr)` | 스케치를 고유 개수 추정치로 바꾼다 | BIGINT |

- 입력 타입은 `INT`, `BIGINT`, `STRING`, `BINARY`만 됩니다. `DATE`를 넣으면 타입 오류가 납니다.
- `NULL`은 세지 않습니다.
- `lgConfigK`는 정밀도입니다. 4~21의 상수이고 기본값은 12입니다.
- `hll_sketch_agg`와 `hll_union_agg`는 `OVER` 절을 붙여 윈도우 함수로도 쓸 수 있습니다.

```sql
-- 웹과 앱의 스케치가 두 컬럼에 있을 때
SELECT hll_sketch_estimate(hll_union(web_sketch, app_sketch)) AS total_users
FROM analytics.platform_daily_sketch;
```

# 4. 오차: "1.6%"는 최대 오차가 아니다

기본값에서 흔히 말하는 "오차 약 1.6%"는 **표준 오차**입니다. 모든 결과가 그 안에 들어온다는 뜻이 아니라서, 실제로는 더 크게 벗어나는 경우가 있습니다.

2만 명짜리 집합 200개로 재 본 결과입니다.

| `lgConfigK` | 스케치 크기 | 평균적인 오차(RMS) | 가장 큰 오차 | 1.6%를 넘은 비율 |
|---|---|---|---|---|
| 12 (기본값) | 약 4 KB | 1.47% | 4.51% | 29% |
| 14 | 약 16 KB | 0.66% | 2.12% | 2% |

- `lgConfigK`를 2 올리면 크기는 4배가 되고 오차는 약 절반이 됩니다.
- 하루 변화가 1~2%인 지표를 기본 정밀도로 보면 **실제 변화와 추정 오차를 구분하기 어렵습니다.** 그럴 때는 정밀도를 14 이상으로 올립니다.
- 정산이나 과금처럼 정확한 값이 필요한 곳에는 쓰지 않습니다.

# 5. 일별 스케치 테이블 만들고 적재하기

```sql
CREATE TABLE IF NOT EXISTS analytics.daily_user_sketch (
  log_date    DATE,
  country     STRING,
  user_sketch BINARY
)
CLUSTER BY (log_date)
COMMENT '국가별 일별 고유 사용자 HLL 스케치';
```

매일 전날 하루치를 넣습니다. 처음에는 단순 `INSERT`로 쓰기 쉽습니다.

```sql
-- 변경 전: 같은 날짜를 다시 실행하면 행이 하나 더 쌓인다
INSERT INTO analytics.daily_user_sketch
SELECT event_date, country, hll_sketch_agg(user_id)
FROM raw.app_usage_log
WHERE event_date = current_date() - INTERVAL 1 DAY
GROUP BY event_date, country;
```

같은 날짜가 두 번 들어가도 **합친 결과는 달라지지 않습니다.** 같은 사용자는 한 번만 세기 때문이고, 실제로 전체를 두 번 넣어 봐도 추정치는 502,066으로 같았습니다. 그래도 아래 문제는 남습니다.

- 행이 계속 늘어납니다.
- 원본에서 **잘못 들어온 데이터를 지우고 다시 돌려도** 예전 스케치가 남아 있어 결과에 계속 섞입니다. 스케치에서는 특정 사용자만 뺄 수 없습니다.

그래서 해당 날짜를 통째로 교체하는 방식이 안전합니다.

```sql
-- 변경 후: 그날 데이터를 지우고 새로 넣는 작업을 한 번에 처리
INSERT INTO analytics.daily_user_sketch
REPLACE WHERE log_date = DATE '2026-04-13'
SELECT event_date, country, hll_sketch_agg(user_id)
FROM raw.app_usage_log
WHERE event_date = DATE '2026-04-13'
GROUP BY event_date, country;
```

날짜는 Job 파라미터로 넘기면 재실행과 과거 날짜 백필에 같은 코드를 쓸 수 있습니다. 자세한 동작은 [replaceWhere](/dataengineering/term-replacewhere/) 글에 정리했습니다.

# 6. 1일·7일·30일 고유 사용자 수 조회

## 6-1. 날짜 목록과 조인하는 방법

기준 날짜마다 최근 30일치 스케치를 붙이고, `FILTER`로 기간을 나눕니다.

```sql
WITH date_spine AS (
  SELECT explode(sequence(
    current_date() - INTERVAL 90 DAY,
    current_date() - INTERVAL 1 DAY,
    INTERVAL 1 DAY)) AS target_date
)
SELECT
  d.target_date,
  s.country,
  hll_sketch_estimate(hll_union_agg(s.user_sketch)
    FILTER (WHERE s.log_date = d.target_date))                    AS users_1d,
  hll_sketch_estimate(hll_union_agg(s.user_sketch)
    FILTER (WHERE s.log_date >= d.target_date - INTERVAL 6 DAY))  AS users_7d,
  hll_sketch_estimate(hll_union_agg(s.user_sketch))               AS users_30d
FROM date_spine d
JOIN analytics.daily_user_sketch s
  ON s.log_date BETWEEN d.target_date - INTERVAL 29 DAY AND d.target_date
GROUP BY d.target_date, s.country;
```

당일을 포함하므로 7일은 `- 6 DAY`, 30일은 `- 29 DAY`입니다.

## 6-2. 윈도우 함수로 줄이는 방법

날짜·국가별로 행이 하나씩 있다면 조인 없이 쓸 수 있습니다. 로컬에서 두 쿼리의 결과가 같은 것을 확인했습니다.

```sql
SELECT
  log_date AS target_date,
  country,
  hll_sketch_estimate(user_sketch) AS users_1d,
  hll_sketch_estimate(hll_union_agg(user_sketch) OVER (
    PARTITION BY country ORDER BY log_date
    RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW))  AS users_7d,
  hll_sketch_estimate(hll_union_agg(user_sketch) OVER (
    PARTITION BY country ORDER BY log_date
    RANGE BETWEEN INTERVAL 29 DAY PRECEDING AND CURRENT ROW)) AS users_30d
FROM analytics.daily_user_sketch;
```

`ROWS`는 행 개수로 세기 때문에 중간에 빠진 날짜가 있으면 7일보다 넓은 기간을 합칩니다. `RANGE`는 실제 날짜로 계산합니다.

| 상황 | 선택 |
|---|---|
| 데이터가 없는 날도 결과에 나와야 한다 | 6-1 조인 방식 |
| 날짜·국가마다 행이 하나씩 있다 | 6-2 윈도우 방식 |
| 특정 하루만 확인한다 | 6-1에서 `date_spine`을 그 날짜 하나로 줄인다 |

# 7. 주의점

**조회 기간보다 스케치를 더 오래 보관해야 합니다.** 최근 90일의 30일 고유 수를 보려면 첫 기준일의 앞 29일까지 **총 119일치**가 필요합니다. 30일치만 적재하고 90일을 조회하면 앞쪽 날짜는 결과에 없거나 실제보다 작게 나옵니다. 오류가 나지 않아 놓치기 쉽습니다.

**국가별 값을 더해 전체를 구하면 안 됩니다.** 여러 국가에 기록이 있는 사용자가 중복됩니다. 모든 사용자가 두 국가에 나타나도록 만든 데이터에서 국가별 합은 40,506, 스케치를 합친 값은 20,253이었습니다. (정확한 값 20,000)

**사용자 ID의 타입을 통일합니다.** 같은 ID라도 숫자와 문자열은 다른 값으로 셉니다. ID 100개를 `BIGINT`와 `STRING`으로 각각 스케치로 만들어 합치니 200이 나왔습니다. `INT`와 `BIGINT`를 섞었을 때는 100으로 맞았습니다.

**정밀도는 처음에 정하고 바꾸지 않습니다.** `lgConfigK`가 다른 스케치를 합치면 `HLL_UNION_DIFFERENT_LG_K` 오류가 납니다. `allowDifferentLgConfigK`를 `true`로 주면 합쳐지지만 **더 작은 정밀도**로 맞춰집니다.

**오늘 날짜는 빼고 적재합니다.** 하루가 끝나지 않은 날을 넣으면 일부만 센 값이 저장됩니다.

# 8. 다른 방법과 비교

| 방법 | 정확도 | 저장해 두고 합치기 | 어울리는 경우 |
|---|---|---|---|
| `COUNT(DISTINCT)` | 정확 | 불가 | 정산, 데이터가 작을 때 |
| `approx_count_distinct` | 추정 (기본 최대 상대 표준편차 5%) | 불가 (숫자만 반환) | 한 번만 빠르게 확인할 때 |
| **HLL 스케치** | 추정 (기본 표준 오차 약 1.6%) | **가능** | 롤링 집계, 여러 차원으로 다시 묶을 때 |
| **Theta 스케치** | 추정 | 가능 | **교집합·차집합**이 필요할 때 |

HLL 스케치는 합집합 전용입니다. "앱과 웹을 모두 쓴 사용자"처럼 교집합이 필요하면 **Theta 스케치**(`theta_sketch_agg`, `theta_intersection`, `theta_difference`)를 씁니다. **Databricks Runtime 18.0 이상**이 필요합니다.

HLL로도 `A + B - 합집합`으로 교집합을 계산할 수는 있지만 오차가 큽니다. 실제 교집합이 1,000인 데이터에서 408이 나왔고, DataSketches 문서도 교집합이 필요하면 HLL을 권하지 않습니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 함수 문법, 입력 타입, 기본값, 지원 런타임 | 공식 문서 | Databricks의 HLL 함수 문서 4개 |
| Theta 스케치 함수와 지원 런타임 | 공식 문서 | theta_sketch_agg, theta_intersection, theta_difference (직접 테스트 아님) |
| 교집합에는 HLL을 권하지 않음 | 공식 문서 | Apache DataSketches의 HLL Sketch 문서 |
| 일별 합과 스케치 병합의 차이, 정밀도별 크기와 오차 | 직접 테스트 | 오픈소스 Spark 4.0.1 (로컬), 임의로 만든 데이터. Databricks에서는 시험하지 않음 |
| 타입이 섞일 때의 중복, 다른 정밀도의 병합 오류, 같은 날짜 재적재 | 직접 테스트 | 같은 환경 |
| 조인 방식과 윈도우 방식의 결과가 같음 | 직접 테스트 | 같은 환경, 45일·2개 국가 |
| `INSERT ... REPLACE WHERE` | 공식 문서 | INSERT 문서 (이 글의 적재 쿼리는 직접 테스트 아님) |
| 조회 시간 비교 | 직접 테스트 | 오픈소스 Spark 4.3.0, 4코어 로컬, 임의로 만든 데이터 |
| 정밀도 선택 기준, 스케치 보관 기간 | 추정/해석 | 오차와 기간 계산에서 도출 |

# 한 줄 정리

고유 사용자 수는 더할 수 없지만 **HLL 스케치는 합칠 수 있습니다.** 일별 스케치를 저장해 두면 원본을 다시 읽지 않고 7일·30일 값을 구할 수 있고, 대신 정밀도에 따른 오차를 감안해야 합니다.

# 관련 용어
[스케치와 근사 집계 함수](/dataengineering/databricks-sketch-approximate-functions/), [replaceWhere](/dataengineering/term-replacewhere/), [멱등성](/dataengineering/term-idempotency/), [Liquid clustering](/dataengineering/term-liquid-clustering/)

## 🔗 참고
- [hll_sketch_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_sketch_agg)
- [hll_union_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_union_agg)
- [hll_sketch_estimate](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_sketch_estimate)
- [hll_union](https://docs.databricks.com/aws/en/sql/language-manual/functions/hll_union)
- [approx_count_distinct](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_count_distinct)
- [theta_sketch_agg](https://docs.databricks.com/aws/en/sql/language-manual/functions/theta_sketch_agg)
- [INSERT](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-dml-insert-into)
- [Apache DataSketches HLL Sketch](https://github.com/apache/datasketches-website/blob/master/docs/HLL/HllSketches.md)
