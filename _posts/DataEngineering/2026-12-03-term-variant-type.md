---
title:  "[DE/용어] VARIANT 타입 (반정형 데이터)"
excerpt: "JSON 문자열 대신 반정형 데이터를 저장하는 Databricks 데이터 타입. 경로로 값을 꺼내고 쓰는 방법과 제약"

categories:
  - Databricks
tags:
  - [Glossary, VARIANT, Semi-structured Data, JSON, Delta Lake]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-variant-type/

date: 2026-12-03
last_modified_at: 2027-01-01
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 결과는 아래에 따로 정리했습니다.    
[VARIANT type](https://docs.databricks.com/aws/en/sql/language-manual/data-types/variant-type) · [Query variant data](https://docs.databricks.com/aws/en/semi-structured/variant)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[variant_array_append: VARIANT 배열에 요소 추가 함수](/newtech/databricks-variant-array-append/) 글에서 `VARIANT`가 계속 나옵니다. 이 글은 그 타입 자체를 설명합니다.

# 1. 한 줄 정의

`VARIANT`는 **OBJECT, ARRAY, 스칼라 값을 모두 담을 수 있는 반정형 데이터 타입**입니다. 공식 문서는 반정형 데이터에 JSON 문자열보다 `VARIANT`를 쓰기를 권장합니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

JSON 문자열은 **서랍에 넣어 둔 종이 문서**이고, 매번 꺼내 읽어 가며 찾아야 합니다. `VARIANT`는 **라벨이 붙은 파일 폴더**처럼, 경로(`$.store.fruit[0]`)로 바로 원하는 칸을 열 수 있게 정리해 둔 형태입니다.

# 3. 용어 정리 (공식 문서)

| 항목 | 설명 |
|---|---|
| 생성 | `parse_json(문자열)` 또는 `CAST(값 AS VARIANT)` |
| 값 꺼내기 | `variant_get(식, '$.경로', '타입')`, `:` 연산자(`raw:owner`), 실패 시 NULL인 `try_variant_get` |
| 타입 변환 | `cast`, `::`, 실패 허용 `try_cast` |
| 구조 확인 | `schema_of_variant`(값 하나), `schema_of_variant_agg`(여러 값) |
| 경로를 못 찾으면 | `VARIANT` 타입의 NULL 반환, 배열 인덱스 범위를 벗어나도 NULL (인덱스는 0부터) |
| 특수문자 필드명 | `raw:['zip code']`처럼 대괄호와 작은따옴표로 감싼다 |

# 4. 제약

- `VARIANT` 컬럼은 클러스터링 키, 파티션, Z-order 키로 쓸 수 없다.
- 비교, 그룹화, 정렬, 집합 연산에 쓸 수 없다. (전체 제약은 공식 문서의 Limitations 참고)
- Iceberg v2 테이블은 `VARIANT` 컬럼을 지원하지 않고, Iceberg v3는 지원한다.
- `STRUCT`와 `MAP`을 저장하려면 `to_variant_object`를 쓴다. `MAP` 키는 `STRING`이어야 한다.
- 지원 런타임: 타입 페이지는 Databricks Runtime 15.3 이상, 쿼리 가이드 페이지는 15.4 이상이라고 적는다. Delta 기능 호환표도 15.4 LTS로 적고 있어 15.4 LTS 이상에서 쓰면 된다. (공식 문서)

# 5. 예시 (공식 문서의 예)

```sql
SELECT parse_json('{"key": 123, "data": [4, 5, "str"]}');
SELECT variant_get(raw, '$.owner', 'string') FROM store_data;
SELECT raw:store.fruit[0] FROM store_data;
```

# 로컬에서 직접 테스트한 결과

같은 JSON 문서 2,000,000개를 STRING과 VARIANT로 저장하고, 안쪽 값 두 개를 꺼내 더했습니다.

| 저장 타입 | 크기 | 조회 시간 |
|---|---|---|
| STRING + `get_json_object` | 176.0MB | 4.01초 (3.24~4.56) |
| VARIANT + `variant_get` | 167.0MB | **1.15초** (0.93~1.36) |

![STRING과 VARIANT의 크기와 조회 시간](/assets/images/local-tests/variant.png)

- 이 쿼리에서는 약 3.5배 빨랐습니다. STRING은 값을 꺼낼 때마다 JSON 글자를 다시 해석하지만, VARIANT는 저장할 때 한 번만 해석합니다.
- `from_json`으로 한 번만 해석하도록 바꿔 번갈아 재면 차이가 줄었습니다. `get_json_object` 두 번 4.05초, `from_json` 한 번 2.86초, `variant_get` 두 번 1.29초로, 가장 나은 STRING 방식과 비교하면 약 2.2배입니다.
- 대신 저장할 때 해석하므로 쓰기는 더 걸렸습니다. STRING 2.11초, VARIANT 3.67초로 약 1.7배입니다.
- 크기는 5%쯤 줄어 큰 차이가 없었습니다. 이득은 **용량보다 조회 속도**에 있습니다.

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다. 표의 시간은 Spark를 새로 띄워 시험 전체를 4번 반복한 값의 중앙값이고, 괄호는 최소~최대입니다. `from_json`과 쓰기 비교는 한 번 띄운 Spark에서 잰 중앙값입니다. 이미지는 그중 한 번의 출력입니다.

# 6. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 정의, 생성·조회 함수, 경로 없음 시 NULL | 공식 문서 | VARIANT type, Query variant data, 직접 테스트 아님 |
| 2 | 클러스터링·파티션·비교 등 제약, Iceberg 지원 | 공식 문서 | 같은 페이지 |
| 3 | 지원 런타임 | 공식 문서 | VARIANT 타입 페이지는 15.3, 쿼리 가이드와 Delta 기능 호환표는 15.4 LTS |
| 4 | 저장 타입별 크기와 조회 시간 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 7. 한 줄 정리

`VARIANT`는 JSON 문자열 대신 반정형 데이터를 경로로 꺼내 쓰는 타입이며, 정렬·비교·파티션 키로는 쓸 수 없다.

# 관련 용어
[VARIANT 관련 함수 variant_array_append(기술 동향)](/newtech/databricks-variant-array-append/), [Delta 프로토콜과 Table feature](/dataengineering/term-delta-protocol/), [스키마 진화(Schema evolution)](/dataengineering/term-schema-evolution/)
