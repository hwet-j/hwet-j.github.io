---
title:  "[DE/면접] Q9. UDF가 느린 이유"
layout: single
permalink: /dataengineering/interview-udf/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 9
excerpt_text: "직렬화, 행 단위 실행, 대안(내장 함수, SQL UDF, pandas UDF)"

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
[User-defined functions](https://docs.databricks.com/aws/en/udf/) · [pandas UDF](https://docs.databricks.com/aws/en/udf/pandas) · [Arrow in PySpark](https://spark.apache.org/docs/latest/api/python/tutorial/sql/arrow_pandas.html)
{: .notice--warning}

# 한 줄로

Python UDF는 **데이터를 JVM과 Python 사이로 옮기고, 한 행씩 실행하고, 옵티마이저가 속을 못 보기 때문에** 느립니다.

# 1. UDF란

내장 함수로 표현하기 어려운 로직을 직접 만든 함수입니다.

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType

@udf(StringType())
def grade(amount):
    if amount is None:
        return None
    return "VIP" if amount >= 1000000 else "NORMAL"

df.withColumn("grade", grade("amount"))
```

# 2. 느린 이유

## 2-1. 직렬화

Spark 엔진은 JVM에서 돕니다. Python 함수를 실행하려면 데이터를 **직렬화해 Python 프로세스로 보내고, 결과를 다시 받아** 옵니다.

## 2-2. 행 단위

행마다 Python 함수를 호출합니다. 내장 함수는 엔진 안에서 묶음으로 최적화해 처리합니다.

## 2-3. 블랙박스

옵티마이저는 UDF가 무엇을 하는지 모릅니다. 필터를 앞당기거나 연산을 합치는 최적화에 제약이 생깁니다. (일반적인 설명)

# 3. 대안 순서

## ① 내장 함수

```python
from pyspark.sql.functions import when, col
df.withColumn("grade",
    when(col("amount") >= 1000000, "VIP").otherwise("NORMAL"))
```

(amount가 NULL이면 위 UDF는 NULL, 이 코드는 `NORMAL`입니다. 아래 SQL UDF와 pandas UDF 예시도 마찬가지입니다. NULL을 유지하려면 조건을 따로 넣습니다.)

## ② SQL UDF

```sql
CREATE FUNCTION main.sales.grade(amount BIGINT)
RETURNS STRING
RETURN CASE WHEN amount >= 1000000 THEN 'VIP' ELSE 'NORMAL' END;
```

Unity Catalog에 등록해 권한 관리와 재사용이 됩니다.

## ③ pandas UDF (벡터화)

```python
import pandas as pd
from pyspark.sql.functions import pandas_udf

@pandas_udf("string")
def grade_v(amount: pd.Series) -> pd.Series:
    return (amount >= 1000000).map({True: "VIP", False: "NORMAL"})
```

Apache Arrow로 데이터를 **묶음 단위**로 옮기고 pandas 연산을 합니다. Databricks 문서는 행 단위 Python UDF보다 **최대 100배** 빠를 수 있다고 설명합니다(최댓값이며 항상은 아님).

## Arrow 최적화 Python UDF

```python
@udf("string", useArrow=True)
def f(x): ...
```

또는 `spark.sql.execution.pythonUDF.arrow.enabled=true`. 실행은 행 단위지만 데이터 전송이 Arrow라 직렬화가 효율적입니다. 오픈소스 Spark 4.2부터는 이 설정이 **기본으로 켜져** 있습니다.

# 4. 비교

| 방식 | 속도 | 유연성 | 메모리 주의 |
|---|---|---|---|
| 내장 함수 | 가장 유리 | 제한 | 낮음 |
| SQL UDF | 내장 수준에 가까움 | SQL 범위 | 낮음 |
| pandas UDF | 중간~빠름 | 높음 | 배치·그룹이 크면 OOM 가능 |
| 행 단위 Python UDF | 느림 | 높음 | 낮음~중간 |

`groupBy().applyInPandas()`는 그룹 전체가 메모리에 올라가므로 큰 그룹에서 OOM이 날 수 있습니다.

# 5. 답변 예시

> Python UDF는 JVM과 Python 프로세스 사이의 직렬화 비용이 있고 행 단위로 호출되며, 옵티마이저가 내부를 최적화하지 못해 느립니다. 먼저 내장 함수로 바꿀 수 있는지 보고, 안 되면 SQL UDF, 그래도 필요하면 Arrow 기반 pandas UDF를 씁니다. 바꾼 뒤에는 NULL 처리까지 결과가 같은지 확인합니다.

# 6. 꼬리 질문

**Q. Scala UDF는?** JVM 안에서 돌아 Python 전송 비용은 없지만 옵티마이저가 내부를 모르는 점은 같습니다. (일반적인 설명)

**Q. UDF 성능을 어떻게 확인?** `explain()`에서 `BatchEvalPython`(행 단위)이나 `ArrowEvalPython`(Arrow) 노드를 보고, 실행 시간을 비교합니다. Spark 4.2부터는 일반 Python UDF도 `ArrowEvalPython`으로 보이므로 이 노드만으로 pandas UDF인지 구분할 수 없습니다.

# 7. 스스로 점검

- 느린 이유 세 가지를 말할 수 있나
- 대안 순서를 말할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q8. ACID를 설명해 주세요](/dataengineering/interview-acid/)    
다음: [Q10. S3와 EC2를 설명해 주세요](/dataengineering/interview-s3-ec2/)
