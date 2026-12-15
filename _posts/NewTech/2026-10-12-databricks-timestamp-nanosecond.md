---
title:  "[기술동향/Databricks] TIMESTAMP(9): 나노초 정밀도 타임스탬프 (Beta)"
excerpt: "TIMESTAMP(p)에 7~9 정밀도를 지정해 나노초까지 저장. Delta 테이블 feature 활성화, 지원 범위와 미지원 조합"

categories:
  - NewTech
tags:
  - [Tech Trends, Databricks, Delta Lake, TIMESTAMP, Nanosecond, Table Feature]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: Beta
permalink: /newtech/databricks-timestamp-nanosecond/

date: 2026-10-12
last_modified_at: 2026-12-10
---

Databricks 공식 문서를 확인해 정리했습니다. (확인일: 2026-12-10, 문서 최종 수정 2026-10-30) 직접 테스트한 내용은 없습니다.    
[TIMESTAMP type](https://docs.databricks.com/aws/en/sql/language-manual/data-types/timestamp-type)
{: .notice--warning}
관련 용어: [Delta 프로토콜과 Table feature](/dataengineering/term-delta-protocol/)


# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | `TIMESTAMP(9)`로 나노초 정밀도까지 저장. 기본은 마이크로초(`TIMESTAMP(6)`) |
| 상태 | 정밀도 7~9는 **Beta** (공식 문서) |
| 런타임 | `TIMESTAMP(p)` 정밀도 7~9는 Databricks Runtime 19 이상 (공식 문서) |
| 필수 설정 | Delta 테이블에서 `delta.feature.timestampPrecision = 'supported'` (Workspace Previews 활성화 여부는 확인 필요) |
| 요금 | 문서에 별도 요금 언급 없음 |
| 확인일 | 2026-12-10 |

# 2. 왜 나왔나 (해결하려는 문제)

- 기존 `TIMESTAMP`는 마이크로초(소수 6자리)까지다. 센서·거래·로그처럼 나노초 단위 타임스탬프를 가진 원천을 마이크로초로 잘라 저장하면 같은 시각의 이벤트를 구분·정렬하기 어렵다.
- 이 기능은 정밀도 `p`를 6~9로 지정해 필요한 만큼만 쓰게 한다.

# 3. 핵심 개념·구성요소

- 문법: `TIMESTAMP [ (p) ]` 또는 `TIMESTAMP_LTZ [ (p) ]`. `p`는 6~9, 기본 6, 나노초는 9.
- 리터럴은 소수 9자리를 정확히 쓰면 `TIMESTAMP(9)`가 된다. (`typeof(TIMESTAMP '2026-08-18 14:30:45.123456789')` → `TIMESTAMP(9)`)
- 시간대: 로컬 시간대 타임스탬프는 내부적으로 UTC로 정규화해 저장하고, 값을 꺼낼 때 세션 시간대를 적용한다.

# 4. 동작 방식

Delta 테이블에서 `TIMESTAMP(9)`를 쓰려면 테이블 feature를 켜야 한다.

```sql
ALTER TABLE sales.orders
SET TBLPROPERTIES ('delta.feature.timestampPrecision' = 'supported');
```

- 이 설정은 **테이블 프로토콜을 업그레이드**한다. 이 feature를 지원하지 않는 클라이언트는 그 테이블을 읽거나 쓸 수 없다. (공식 문서)
- 컬럼 선언은 `event_ts TIMESTAMP(9)`처럼 한다.

# 5. 기존 기술과 비교

| 항목 | TIMESTAMP (기본) | TIMESTAMP(9) |
|---|---|---|
| 정밀도 | 마이크로초 (6자리) | 나노초 (9자리) |
| 상태 | 정밀도 6은 Beta 표기 없음 | 정밀도 7~9는 Beta |
| 필요 설정 | 없음 | Delta feature 활성화 (프로토콜 업그레이드) |
| 허용 연도 범위(Delta·Parquet 기록 시) | 일반 범위 | 정밀도 7 이상이면 1677~2262년으로 제한 |

# 6. 장점과 한계·주의점

**미지원 (공식 문서의 "TIMESTAMP(9) table limitations")**

- Iceberg 테이블
- Delta 테이블의 generated column
- Delta 테이블의 Liquid Clustering 컬럼

**주의**

- 정밀도 6을 넘는 값을 Delta·Parquet에 쓸 때는 연도가 1677~2262년으로 제한된다.
- 프로토콜 업그레이드는 되돌리기 어렵다. 다른 엔진·도구가 같은 테이블을 읽는다면 feature 지원 여부를 먼저 확인한다.

# 7. 도입 판단

- **적합한 경우**: 나노초 정밀도가 실제로 필요한 새 테이블(관측·거래 데이터), 읽는 쪽이 Databricks뿐인 경우.
- **부적합한 경우**: 운영 핵심 테이블, Iceberg 호환이 필요한 테이블, Liquid Clustering 컬럼이나 generated column이 필요한 설계.
- **도입 전 확인할 것**: 런타임이 19 이상인지, 테이블을 읽는 모든 클라이언트가 feature를 지원하는지, 연도 범위 제한이 데이터에 걸리지 않는지.
- **의견(추정)**: Beta이므로 운영 테이블이 아니라 별도 테스트 테이블에서 먼저 검증한다.

# 8. 시작하기 (공식 예제, 직접 실행 아님)

```sql
SELECT CAST('2026-08-18 14:30:45.123456789' AS TIMESTAMP(9));
-- 2026-08-18 14:30:45.123456789
```

# 9. 성숙도·로드맵 메모

- 10월 12일 시점에는 "Workspace Previews에서 활성화해야 하고 Beta라 운영 사용은 권장하지 않는다"고 파악했다. 현재 TIMESTAMP 문서 페이지는 Beta와 DBR 19+, 테이블 feature는 명시하지만 **Workspace Previews 활성화 요건은 이 페이지에서 확인하지 못했다.** (확인 필요)
- 미지원 조합(Iceberg, generated column, Liquid Clustering 컬럼)은 공식 문서와 일치한다.

# 10. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 정밀도 6~9, 기본 6, 7~9는 DBR 19+ Beta | 공식 문서 | TIMESTAMP type 페이지, 직접 테스트 아님 |
| 2 | feature 설정과 프로토콜 업그레이드 | 공식 문서 | 같은 페이지의 Notes |
| 3 | Iceberg·generated column·Liquid Clustering 미지원, 1677~2262년 제한 | 공식 문서 | 같은 페이지 |
| 4 | Workspace Previews 활성화 필요 | 내가 알던 내용 | 내가 알기로는 필요한 설정인데 해당 문서 페이지에서는 확인하지 못함 (확인 필요) |

# 11. 한 줄 정리

나노초가 필요하면 `TIMESTAMP(9)`와 테이블 feature로 가능하지만, Beta이고 프로토콜이 올라가며 Iceberg·generated column·LC 컬럼에는 쓸 수 없다.
