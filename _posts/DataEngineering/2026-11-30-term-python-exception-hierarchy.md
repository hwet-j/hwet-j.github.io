---
title:  "[DE/레퍼런스] Python 예외 계층 (BaseException / Exception)"
excerpt: "raise가 던질 수 있는 대상과 예외 클래스를 만들 때 상속할 클래스"

categories:
  - Python
tags:
  - [Reference, Exception, Troubleshooting]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-python-exception-hierarchy/

date: 2026-11-30
last_modified_at: 2026-12-29
---

레퍼런스 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-30)    
[Python: The raise statement](https://docs.python.org/3/reference/simple_stmts.html)    
[Python: Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
{: .notice--warning}

# 1. 한 줄 정의

Python에서 **`raise`로 던질 수 있는 것은 `BaseException`의 하위 클래스 또는 그 인스턴스**뿐입니다. 문자열은 던질 수 없습니다. (Python 공식 문서)

```python
raise ValueError("메시지")      # 인스턴스 (O)
raise ValueError                # 클래스 (O, 인자 없이 ValueError()로 인스턴스화)
raise "메시지"                  # 문자열 (X) → TypeError: exceptions must derive from BaseException
raise ("메시지")                # 괄호는 그룹일 뿐 타입은 그대로 str (X)
```

# 2. 핵심 규칙

| 항목 | 내용 |
|---|---|
| 던질 수 있는 것 | `BaseException`의 **하위 클래스 또는 인스턴스** |
| 클래스를 던지면 | 필요할 때 **인자 없이 인스턴스화** |
| 괄호 | **그룹은 안쪽 표현식과 같은 값**으로 평가되므로 타입이 바뀌지 않음 |
| 사용자 정의 예외 | **`Exception`을 상속**. `BaseException`은 사용자 클래스가 직접 상속하라고 만든 것이 아님 |
| 문자열 예외 | Python 2.5에서 `DeprecationWarning`, **2.6에서 제거되어 `TypeError`** |

```python
class UnsupportedHostError(Exception):
    pass
raise UnsupportedHostError(f"host_type={host_type!r}")
```

# 3. 자주 헷갈리는 점

| 오해 | 실제 |
|---|---|
| "괄호로 감싸면 예외 객체가 된다" | 괄호 그룹은 **같은 값**. 타입은 `str` 그대로 |
| "문법 오류다" | **실행 시점의 `TypeError`** (그 줄에 도달해야 발생) |
| "`assert`로 입력 검증하면 된다" | `-O` 옵션에서는 **assert 코드가 생성되지 않음** |

# 4. 한 줄 정리
- **예외 객체(또는 예외 클래스)만 `raise`할 수 있고, 직접 만들 때는 `Exception`을 상속한다.**

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| `raise`의 규칙, `BaseException`과 `Exception`의 관계 | 공식 문서 | The raise statement, Built-in Exceptions (직접 테스트 아님) |

# 관련 용어
[raise_error](/dataengineering/term-raise-error/)

## 🔗 참고
- [Python: The raise statement](https://docs.python.org/3/reference/simple_stmts.html)
- [Python: Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
