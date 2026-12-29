---
title:  "[DE/레퍼런스] spark.speculation (추측 실행)"
excerpt: "느린 태스크를 다른 실행기에서 다시 실행하는 기능. 외부 sink에서는 중복 쓰기 위험"

categories:
  - Spark
tags:
  - [Reference, Spark Configuration, Idempotency]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-spark-speculation/

date: 2026-11-26
last_modified_at: 2026-12-29
---

레퍼런스 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-26)    
[Spark: Configuration](https://spark.apache.org/docs/latest/configuration.html)
{: .notice--warning}

# 1. 한 줄 정의

**`spark.speculation`** 은 한 스테이지에서 **느리게 도는 태스크를 다시 실행(재시도 복제)** 해서 먼저 끝나는 쪽을 쓰는 기능입니다. **기본값은 `false`** 입니다. (Spark configuration 페이지 원문 확인: "느리게 도는 태스크가 있으면 다시 실행(re-launched)한다")

# 2. 왜 신경 써야 하나

- 같은 태스크가 **두 개 동시에 실행**될 수 있습니다.
- **외부 DB에 쓰는 태스크**가 둘 다 커밋하면 **중복 적재**가 생길 수 있습니다. (추정. Spark 4.0.1의 JDBC 쓰기 소스 주석은 커밋 뒤 stage가 실패하면 행이 두 번 들어갈 수 있다고 설명하지만, 추측 실행을 직접 다룬 문서는 찾지 못했습니다)
- Delta 쓰기는 **커밋 로그 단계에서 정리**되므로 같은 위험이 덜합니다. (추정)

# 3. 관련 설정

| 설정 | 기본값 | 의미 |
|---|---|---|
| `spark.speculation` | `false` | 느린 태스크 재실행 |
| `spark.task.maxFailures` | `4` | 작업을 포기하기 전까지 **한 태스크의 연속 실패 허용 횟수**. 서로 다른 태스크의 실패 합계는 세지 않고, **성공하면 카운트가 초기화**됨. 허용 재시도 = 값 − 1 (Spark 문서 원문) |

# 4. 한 줄 정리
- 외부 DB로 쓰는 작업에서는 **`spark.speculation=false`** 로 두고, 재시도 중복에 대비해 멱등 설계(`batch_id`, `MERGE`)를 한다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 추측 실행의 정의와 설정 기본값 | 공식 문서 | Configuration (직접 테스트 아님) |
| 외부 DB 중복 위험, Delta 쓰기와의 차이 | 추정/해석 | 소스 주석과 커밋 방식에서 도출 |

# 관련 용어
[spark.task.maxFailures](/dataengineering/term-spark-task-max-failures/), [멱등성](/dataengineering/term-idempotency/)

## 🔗 참고
- [Spark: Configuration](https://spark.apache.org/docs/latest/configuration.html)
