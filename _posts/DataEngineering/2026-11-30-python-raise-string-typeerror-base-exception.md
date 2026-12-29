---
title:  "[DE/Python] TypeError: exceptions must derive from BaseException (Databricks 노트북에서 raise에 문자열을 쓸 때)"
excerpt: "else 분기에서 raise에 문자열을 그대로 던져 생기는 TypeError의 원인, ValueError로 고치는 방법, else로 빠진 값을 진단하는 방법, raise·assert·raise_error 구분을 공식 문서 기준으로 정리"

categories:
  - Python
tags:
  - [PySpark, Databricks, Troubleshooting, Exception]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/python-raise-string-typeerror-base-exception/

date: 2026-11-30
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Python: simple statements(raise, assert)](https://docs.python.org/3/reference/simple_stmts.html) ·
[Python: Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html) ·
[Python: Built-in Exceptions](https://docs.python.org/3/library/exceptions.html) ·
[Databricks: raise_error (SQL)](https://docs.databricks.com/aws/en/sql/language-manual/functions/raise_error) ·
[Databricks: raise_error (PySpark)](https://docs.databricks.com/aws/en/pyspark/reference/functions/raise_error)
{: .notice--warning}

> 에러 발생 자체는 **제가 실제로 겪은 것**을 출발점으로 했고, 원인 설명은 **공식 문서와 대조**했습니다. 이 글에서 **직접 재현 실행한 결과는 없습니다.** (Databricks Runtime/Python 버전: 기록해 두지 않았습니다) (9장 근거 표)

# 1. 상황

Databricks 노트북에서 입력값(`host_type`)에 따라 분기하는 코드를 돌리다가 다음 에러가 났습니다.

```
TypeError: exceptions must derive from BaseException
```

# 2. 증상과 문제 코드

```python
if host_type == "oracle":
    ...
elif host_type == "mysql":
    ...
else:
    raise ("🚨 None hosted..")        # ← 여기서 TypeError
```

- 눈으로 보면 "지원하지 않는 값이면 에러를 내라"는 의도로 자연스럽게 읽힙니다.
- 하지만 실제로 이 줄이 실행되면 **의도한 메시지가 아니라 `TypeError`** 가 나옵니다.

# 3. 원인

| 사실 | 설명 | 근거 |
|---|---|---|
| `raise`가 던질 수 있는 것 | **`BaseException`의 하위 클래스 또는 인스턴스**여야 함 | Python 공식 문서(`raise` 문): "It must be either a subclass or an instance of BaseException." |
| 클래스를 주면 | 인자 없이 **인스턴스를 만들어** 던짐 (`raise ValueError` → `ValueError()`) | 같은 문서, 튜토리얼 |
| 괄호로 감싸면? | **타입이 바뀌지 않음.** 괄호 그룹은 안쪽 표현식과 **같은 값**으로 평가됨 | Python 공식 문서(Expressions, "Parenthesized groups") |
| 그래서 | `raise ("문자열")`은 `raise "문자열"`과 같고, `str`은 `BaseException`이 아니므로 `TypeError` | 위 두 규칙의 조합 |

- **Databricks 문제가 아닙니다.** 노트북·Spark와 무관한 순수 Python 규칙입니다.
- 정확히는 **문법 오류(SyntaxError)가 아니라 실행 시점의 타입 오류(TypeError)** 입니다. 코드는 파싱에 문제가 없으므로 **`else`에 실제로 도달하기 전까지는 아무 문제 없이 돌아갑니다.** 그래서 평소에는 발견되지 않고, 예외적인 값이 들어온 날 터집니다.
- 괄호 안에 **쉼표가 붙으면**(`("msg",)`) 튜플이 되는데, 이것도 `BaseException`이 아니라서 같은 `TypeError`로 실패합니다. (로컬 Python에서 확인)

# 4. 수정

```python
else:
    raise ValueError("🚨 None hosted..")     # 문자열을 '예외 객체에 담아' 던짐
```

- `ValueError`는 "인자의 타입은 맞는데 값이 부적절할 때" 쓰는 기본 예외입니다. 분기 값이 지원 목록에 없는 상황에 잘 맞습니다. (분류는 일반적 선택이며, 상황에 따라 `KeyError`나 직접 정의한 예외도 가능)
- 직접 예외 클래스를 만들 때는 **`BaseException`이 아니라 `Exception`을 상속**합니다. 문서: `BaseException`은 "사용자 정의 클래스가 직접 상속하라고 만든 것이 아니며, 그럴 때는 `Exception`을 쓰라"고 안내합니다.

```python
class UnsupportedHostError(Exception):
    pass

raise UnsupportedHostError(f"지원하지 않는 host_type: {host_type!r}")
```

# 5. else로 빠진 이유 확인하기

`else`에 들어왔다는 것은 **위의 `if`/`elif` 조건에 하나도 걸리지 않았다**는 뜻입니다. 수정 후에는 `ValueError`가 나므로, **어떤 값이 들어왔는지 같이 출력**해서 원인을 찾습니다.

```python
else:
    raise ValueError(f"🚨 None hosted.. host_type={host_type!r}")
```

- f-string의 **`!r`** 은 값을 `repr()` 형태로 보여 주는 변환입니다 (`!s`, `!r`, `!a`가 있음, Python 문서). 그래서 **따옴표와 공백이 그대로 드러납니다.**

| 출력 예 | 의심 원인 | 대응 |
|---|---|---|
| `None` | 파라미터가 전달되지 않았거나 변수에 값이 할당되지 않음 | 파라미터 이름·전달 경로 확인 |
| `''` | widget / Job 파라미터가 빈 값 | 기본값 지정, 빈 값 검증 |
| `'oracle '` | **앞뒤 공백** | `.strip()` (인자를 생략하면 **공백 제거**, Python 문서) |
| `'ORACLE'` | **대소문자 불일치** | `.lower()` 후 비교 |

- 위 표의 "의심 원인"은 **원인 후보를 좁히는 체크리스트**이고, 실제 원인은 출력값으로 확인해야 합니다. (추정)

## 5-1. 비교 전에 한 번만 정규화하기

```python
host_type = (host_type or "").strip().lower()

if host_type == "oracle":
    ...
elif host_type == "mysql":
    ...
else:
    raise ValueError(f"지원하지 않는 host_type: {host_type!r}")
```

- `None`이 들어와도 `(host_type or "")`로 빈 문자열이 되어 `.strip()`이 실패하지 않습니다. 단, 이 경우 `None`과 `''`가 **구분되지 않으니** 진단 목적이면 정규화 전의 원래 값을 메시지에 남기는 편이 좋습니다. (설계 선택)
- 대소문자를 더 엄격하게 무시하려면 `str.casefold()`가 있습니다. 문서: `lower()`보다 **더 공격적으로 대소문자 구분을 제거**해 "대소문자 무시 비교"에 쓸 수 있다고 안내합니다. 영문 소문자 비교 정도면 `lower()`로 충분합니다. (선택)

# 6. 문자열을 그대로 던지던 시절 (Python 2)

| 버전 | 동작 | 근거 |
|---|---|---|
| Python 2.5 이전 | `raise "에러"` **가능** (문자열 예외) | Python 2.5 문서: "과거 버전에서는 문자열 예외가 지원되었다" |
| **Python 2.5** | 문자열 예외는 **`DeprecationWarning`** | 같은 문서: "Python 2.5 이상에서 DeprecationWarning을 낸다. 이후 버전에서 지원이 제거될 것" |
| **Python 2.6 이후** | 문자열 예외 **제거**, 사용하면 **`TypeError`** | "What's New in Python 2.6": "String exceptions have been removed. Attempting to use them raises a TypeError." |

- 그래서 **오래된 코드나 예제**에서 `raise "에러"`를 본 적이 있을 수 있습니다. 지금은 쓸 수 없습니다.
- 에러 문구는 이 글의 `exceptions must derive from BaseException`가 **실행 환경이 출력한 메시지**이며, **이 문구 자체는 공식 문서에서 찾지 못했습니다.** (제가 겪은 실제 메시지 기준)

# 7. 비슷해서 헷갈리는 문법

| 문법 | 의미 | 근거 |
|---|---|---|
| `raise Exception("메시지")` | 문자열을 **예외 객체에 담아** 던짐 | Python 문서 |
| `raise ValueError` | **메시지 없이 예외 클래스만** 던짐 (`ValueError()`로 인스턴스화됨, `raise ValueError()`의 축약) | Python 튜토리얼 |
| `assert cond, "메시지"` | 조건이 거짓이면 **`AssertionError("메시지")`**. `if not cond: raise AssertionError(메시지)`와 동등 | Python 문서(assert) |
| `SELECT raise_error('메시지');` | **Databricks SQL.** 문자열이 **에러 메시지**. 오류 조건 `USER_RAISED_EXCEPTION`, SQLSTATE `P0001` (Databricks Runtime 14.2 이상 표기) | Databricks 문서 |
| `sf.raise_error("메시지")` | **PySpark 함수.** 인자는 **문자열 또는 컬럼**, 결과는 **Column**. `from pyspark.sql import functions as sf` | Databricks PySpark 문서 |

## 7-1. `raise`와 `raise_error`는 다른 층입니다

- `raise`는 **Python 인터프리터**가 그 줄에서 예외를 던집니다.
- `raise_error`는 **Spark/SQL 식(expression)** 입니다. 문서의 PySpark 예시는 `spark.range(1).select(sf.raise_error("My error message")).show()`로, **쿼리를 실행(`show()`)할 때** `java.lang.RuntimeException: My error message`가 납니다. Spark 4.0.1에서 실행해 보니 `SparkRuntimeException: [USER_RAISED_EXCEPTION] My error message`로 표시됐습니다.
- 그래서 **Python 분기 안에서 던질 에러는 `raise ValueError(...)`**, **SQL 쿼리 안에서 데이터 조건에 따라 던질 에러는 `raise_error`** 를 씁니다.
- SQL 문서는 관련 함수로 **`assert_true`** 도 안내합니다.

## 7-2. `assert`는 입력 검증에 쓰지 마세요

- Python 문서: `assert`는 **최적화 옵션(`-O`)을 켜면 코드가 생성되지 않습니다**(`__debug__`가 False). 즉 `assert`로 만든 검증은 **실행 옵션에 따라 사라질 수 있으므로**, 외부 입력 검증에는 **명시적인 `raise`** 를 쓰는 것이 안전합니다. (후자는 문서 서술에서 도출한 권고)

# 8. 상황별 선택

| 상황 | 선택 |
|---|---|
| 분기에서 지원하지 않는 값 | `raise ValueError(f"...{value!r}")` |
| 팀 공통 의미가 있는 오류 | `Exception` 상속 사용자 정의 예외 |
| SQL 쿼리 안에서 조건부 오류 | `SELECT raise_error('...')` 또는 `sf.raise_error(...)` |
| 개발 중 가정 확인 | `assert cond, "..."` (운영 검증용으로는 비권장) |
| 값이 `None`/공백/대소문자 문제 | 비교 전에 `strip()`/`lower()` 정규화 + 원래 값을 메시지에 출력 |

# 9. 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 에러가 발생했다는 사실, 문제 코드(`raise ("...")`), 수정 방향 | **직접 확인(실제 발생)** | 실제로 겪은 에러입니다. 이 글에서 재현하지는 않았고, 런타임·Python 버전은 기록해 두지 않았습니다 |
| `raise`는 `BaseException`의 하위 클래스/인스턴스만, 클래스는 인수 없이 인스턴스화 | **공식 문서** | Python reference: raise statement |
| 괄호 그룹은 같은 값으로 평가 | **공식 문서** | Python reference: Parenthesized groups |
| `BaseException`은 직접 상속하지 말고 `Exception`을 상속 | **공식 문서** | Python library: Built-in Exceptions |
| `raise ValueError`는 `ValueError()`의 축약 | **공식 문서** | Python tutorial: Errors and Exceptions |
| `assert`의 동치 형태, `-O`에서 코드 미생성 | **공식 문서** | Python reference: assert statement |
| 문자열 예외: 2.5 DeprecationWarning, 2.6 제거(TypeError) | **공식 문서** | Python 2.5 exceptions 문서, What's New in Python 2.6 |
| f-string `!r`, `str.strip`, `lower`, `casefold` | **공식 문서** | Python reference/library |
| `raise_error` SQL/PySpark 시그니처, `USER_RAISED_EXCEPTION`/`P0001`, 예시 | **공식 문서** | Databricks 문서 (2026-09 갱신본) |
| 에러 메시지 문구 `exceptions must derive from BaseException` | **실제 겪은 에러 문구** | 직접 겪으며 확인한 문구이고, 공식 문서에서는 이 문구 자체를 찾지 못함 |
| 쉼표 튜플도 같은 `TypeError`, `raise_error`는 쿼리를 실행할 때 오류 | **직접 테스트** | 로컬 Python, 오픈소스 Spark 4.0.1 |
| 원인 후보 표 | **추정/해석** | 문서 규칙에서 도출한 해석 |

- 이 글은 **직접 재현 테스트가 없는 문법 정리**여서 포트폴리오 자료는 만들지 않았습니다.

# 10. 한 줄 정리

- **`raise`에는 문자열이 아니라 예외 객체(클래스 또는 인스턴스)** 를 준다. 괄호로 감싸도 타입은 그대로 `str`이다.
- **`raise ValueError(f"...{값!r}")`** 로 고치고, **`!r`로 출력한 값**으로 `None`/빈 값/공백/대소문자 문제를 가려낸다.
- **Python 분기에는 `raise`, SQL 쿼리 안에는 `raise_error`**, `assert`는 운영 입력 검증에 쓰지 않는다.

# 관련 용어
[Python 예외 계층(BaseException/Exception)](/dataengineering/term-python-exception-hierarchy/), [raise_error](/dataengineering/term-raise-error/)

## 🔗 참고
- [Python: The raise statement](https://docs.python.org/3/reference/simple_stmts.html)
- [Python: Expressions (Parenthesized groups)](https://docs.python.org/3/reference/expressions.html)
- [Python: Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
- [Python: Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
- [Python: Built-in Types (str methods)](https://docs.python.org/3/library/stdtypes.html)
- [What's New In Python 2.6 (String exceptions removed)](https://docs.python.org/2.6/whatsnew/2.6.html)
- [Python 2.5: Built-in Exceptions](https://docs.python.org/release/2.5.2/lib/module-exceptions.html)
- [Databricks: raise_error function](https://docs.databricks.com/aws/en/sql/language-manual/functions/raise_error)
- [Databricks: PySpark raise_error](https://docs.databricks.com/aws/en/pyspark/reference/functions/raise_error)
