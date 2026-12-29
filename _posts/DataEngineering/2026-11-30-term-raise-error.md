---
title:  "[DE/레퍼런스] raise_error (Databricks SQL / PySpark)"
excerpt: "쿼리 실행 중 지정한 메시지로 에러를 내는 Databricks SQL·PySpark 함수"

categories:
  - Python
tags:
  - [Reference, Databricks, PySpark, Spark SQL, Exception]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-raise-error/

date: 2026-11-30
last_modified_at: 2026-12-29
---

레퍼런스 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Databricks: raise_error (SQL)](https://docs.databricks.com/aws/en/sql/language-manual/functions/raise_error)    
[Databricks: raise_error (PySpark)](https://docs.databricks.com/aws/en/pyspark/reference/functions/raise_error)
{: .notice--warning}

# 1. 한 줄 정의

**`raise_error`** 는 **쿼리를 실행할 때 지정한 메시지로 에러를 내는 함수**입니다. Python의 `raise` 문과는 **다른 층(Spark/SQL 식)** 입니다.

```sql
SELECT raise_error('custom error message');
```

```python
from pyspark.sql import functions as sf
spark.range(1).select(sf.raise_error("My error message")).show()
# java.lang.RuntimeException: My error message  (문서 예시 출력)
```

# 2. 핵심 규칙 (Databricks 문서)

| 구분 | 내용 |
|---|---|
| SQL | `raise_error(expr)`, `expr`은 **STRING 식**, 반환 타입은 **NULL 타입** |
| 오류 조건 | `USER_RAISED_EXCEPTION`, SQLSTATE **`P0001`** (Databricks Runtime 14.2 이상 표기) |
| PySpark | `sf.raise_error(errMsg)`, 인자는 **문자열 리터럴 또는 컬럼**, 반환은 **Column** |
| 관련 함수 | `assert_true` |

# 3. `raise`와의 구분

| | `raise` | `raise_error` |
|---|---|---|
| 층 | Python 인터프리터 | Spark/SQL **식(expression)** |
| 던지는 시점 | 그 줄이 실행될 때 | **쿼리가 실행될 때**(`show()` 같은 action에서 발생) |
| 던지는 것 | 예외 **객체** (`ValueError("...")`) | **메시지 문자열**만 지정 |

# 4. 한 줄 정리
- **Python 분기에서는 `raise ValueError(...)`, SQL 쿼리 안의 조건부 오류에는 `raise_error`.**

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 함수 문법과 반환 타입 | 공식 문서 | raise_error (SQL), raise_error (PySpark) (직접 테스트 아님) |
| 쿼리를 실행할 때 `USER_RAISED_EXCEPTION` 오류 | 직접 테스트 | 오픈소스 Spark 4.0.1 (로컬) |

# 관련 용어
[Python 예외 계층(BaseException/Exception)](/dataengineering/term-python-exception-hierarchy/)

## 🔗 참고
- [Databricks: raise_error (SQL)](https://docs.databricks.com/aws/en/sql/language-manual/functions/raise_error)
- [Databricks: raise_error (PySpark)](https://docs.databricks.com/aws/en/pyspark/reference/functions/raise_error)
