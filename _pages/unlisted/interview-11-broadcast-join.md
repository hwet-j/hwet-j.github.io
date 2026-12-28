---
title:  "[DE/면접] Q11. 브로드캐스트 조인"
layout: single
permalink: /dataengineering/interview-broadcast-join/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 11
excerpt_text: "셔플 없는 조인의 원리, 임계값, AQE, 위험"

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
[SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html) · [Join Hints](https://spark.apache.org/docs/latest/sql-ref-syntax-qry-select-hints.html) · [AQE](https://docs.databricks.com/aws/en/optimizations/aqe)
{: .notice--warning}

# 한 줄로

**작은 테이블을 모든 익스큐터에 복사해서, 큰 테이블은 움직이지 않고 조인**합니다.

# 1. 왜 빠른가

일반적인 sort-merge join은 양쪽 테이블을 조인 키 기준으로 **셔플**해 같은 키를 한곳에 모읍니다.

```
sort-merge : 큰 표 셔플 + 작은 표 셔플 → 정렬 → 병합
broadcast  : 작은 표를 복사 → 큰 표는 제자리에서 조회
```

비유하면, 직원 1,000명에게 부서 코드표(작은 표)를 한 장씩 나눠 주는 것입니다. 모두가 자기 자리에서 코드를 찾을 수 있어 서류(큰 표)를 옮길 필요가 없습니다.

# 2. 설정

| 설정 | 기본값 | 뜻 |
|---|---|---|
| `spark.sql.autoBroadcastJoinThreshold` | 10MB | 이보다 작다고 추정되면 자동 broadcast. `-1`이면 끔 |
| `spark.databricks.adaptive.autoBroadcastJoinThreshold` | 30MB | Databricks에서 AQE가 **실행 중에** broadcast로 바꾸는 기준 |
| `spark.sql.broadcastTimeout` | 300초 | broadcast 대기 시간 |

```python
from pyspark.sql.functions import broadcast
orders.join(broadcast(codes), "code")
```

```sql
SELECT /*+ BROADCAST(c) */ *
FROM orders o JOIN codes c ON o.code = c.code;
```

힌트를 주면 임계값과 상관없이 broadcast를 시도합니다. 다만 조인 종류에 따라 지원이 안 될 수 있어 **항상 따른다고 보장되지 않습니다.** 힌트 우선순위는 BROADCAST > MERGE > SHUFFLE_HASH > SHUFFLE_REPLICATE_NL입니다.

# 3. AQE와의 관계

AQE(Adaptive Query Execution, 기본 켜짐)는 실행 중 실제 크기를 보고 sort-merge join을 broadcast join으로 바꿀 수 있습니다. AQE의 다른 기능은 셔플 파티션 합치기, **skew 조인 분할**, 빈 결과 전파입니다.

# 4. 위험

- 작다고 생각한 표가 실제로 크면 **메모리 부족**이 납니다. broadcast는 작은 표를 모아 각 익스큐터에 보내므로 드라이버와 익스큐터 모두 부담입니다. (일반적인 설명)
- 압축된 파일 크기와 메모리에서의 크기는 다릅니다.
- 통계가 오래되면 옵티마이저 추정이 틀립니다.

# 5. 조인이 느릴 때 점검 순서

1. `explain()`으로 조인 방식 확인
2. Spark UI에서 셔플 크기, spill, **태스크 시간 편차(skew)**
3. 조인 전에 필터·컬럼 축소
4. 키 중복으로 행이 폭증하는지 확인
5. 작은 쪽이면 broadcast, skew면 AQE skew join 또는 키 분산

# 6. 답변 예시

> broadcast join은 작은 테이블을 각 익스큐터에 복사해 큰 테이블의 셔플을 없애는 방식입니다. 기본 임계값은 10MB이고 힌트로 지정할 수도 있습니다. 셔플과 skew를 피할 수 있지만 작은 표가 실제로 크면 메모리 문제가 생기므로 크기를 확인합니다. AQE가 실행 중에 자동 전환하기도 합니다.

# 7. 꼬리 질문

**Q. 두 테이블이 다 크면?** broadcast 대상이 아니라 sort-merge join을 쓰고, 조인 전에 줄이거나 skew를 처리합니다.

**Q. skew란?** 특정 키에 데이터가 몰려 태스크 하나만 오래 걸리는 현상입니다.

# 8. 스스로 점검

- 기본 임계값을 말할 수 있나
- 왜 셔플이 없어지는지 그림으로 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q10. S3와 EC2를 설명해 주세요](/dataengineering/interview-s3-ec2/)    
다음: [Q12. Lakehouse를 설명해 주세요](/dataengineering/interview-lakehouse/)
