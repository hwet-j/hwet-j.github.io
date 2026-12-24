---
title: "[DE/Spark] Spark는 언어가 아니라 엔진 — Scala, Python, Java와 JVM, heap, GC 정리"
categories:
  - Spark
permalink: /dataengineering/spark-engine-language-jvm-heap-gc/
tags:
  - JVM
  - Garbage Collection
  - PySpark
toc: true
toc_sticky: true
last_modified_at: 2026-12-24
---

확인일: 2026-12-24    
[Spark Overview](https://spark.apache.org/docs/latest/index.html) · [Spark Connect](https://spark.apache.org/docs/latest/spark-connect-overview.html) · [PySpark 설치](https://spark.apache.org/docs/latest/api/python/getting_started/install.html) · [JVM 명세 2장](https://docs.oracle.com/javase/specs/jvms/se17/html/jvms-2.html) · [Java GC 튜닝 가이드](https://docs.oracle.com/en/java/javase/17/gctuning/introduction-garbage-collection-tuning.html) · [Photon](https://docs.databricks.com/aws/en/compute/photon)
{: .notice--warning}

# 0. 먼저 결론

- **언어**는 사람이 시킬 일을 적는 방법입니다. (Python, Scala, Java, SQL)
- **엔진**은 그 일을 실제로 해내는 프로그램입니다. (Spark)
- Spark는 대부분 **Scala로 만든 프로그램**이고, **JVM** 위에서 돕니다.
- Python으로 쓴 코드는 Spark에게 보내는 **주문서**에 가깝습니다. 계산은 대부분 JVM(또는 Photon)이 합니다.

비유하면 Spark는 **주방**, Python·Scala·SQL은 **주문서를 쓰는 언어**입니다. 어느 언어로 주문해도 같은 주방에서 요리합니다.

# 1. 헷갈리는 이름 정리

| 이름 | 정체 | 한 줄 설명 |
|---|---|---|
| Java | 언어이자 플랫폼 | `.java` 코드를 바이트코드로 컴파일해 JVM에서 실행 |
| Scala | 언어 | Java처럼 JVM에서 실행되는 언어. Spark 본체를 만든 언어 |
| Python | 언어 | 문법이 쉬움. 보통 CPython이라는 별도 실행기로 실행 |
| SQL | 질의 언어 | 원하는 결과를 선언 |
| JVM | 실행기 | Java 바이트코드를 실행하는 가상 컴퓨터 |
| Spark | 분산 처리 엔진 | 여러 대에 일을 나눠 처리하는 프로그램 |
| PySpark | 라이브러리 | Python에서 Spark를 조작하는 통로 |
| Databricks | 플랫폼 | Spark를 포함해 클러스터, 테이블, 권한, 작업 관리를 제공하는 서비스 |

# 2. 엔진인데 어떻게 가능한가

Spark는 **라이브러리이자 실행 중인 프로그램**입니다. 클러스터를 켜면 여러 서버에 JVM 프로세스가 뜹니다.

- **Driver** JVM: 주문서를 받아 계획을 세움
- **Executor** JVM: 계획대로 계산

내 코드는 이 프로세스들에게 "이 표를 읽어 이렇게 묶어라"를 전달합니다.

## 2-1. Scala로 쓸 때

Spark와 같은 언어이고 컴파일하면 JVM 바이트코드가 되므로 그대로 JVM에서 실행됩니다. 그래서 Scala API를 쓰면 **Spark를 빌드한 Scala 버전**과 맞춰야 합니다. Spark 4.0부터는 2.13입니다.

## 2-2. Python으로 쓸 때

Python은 JVM 언어가 아닙니다. 그래서 중간에 연결 장치가 필요합니다.

```
[기본(classic) 방식]
Python 드라이버 코드  ──Py4J──▶  JVM의 Spark 드라이버  ──▶  Executor JVM

[Spark Connect 방식]
Python 클라이언트  ──gRPC (실행 계획)──▶  Spark 서버  ──▶  Executor
                   ◀──Arrow 형식 결과──
```

- **Py4J**: Python에서 JVM 객체의 메서드를 호출하게 해 주는 라이브러리입니다.
- **Spark Connect**: 클라이언트가 DataFrame 연산을 **실행 계획 메시지**로 바꿔 서버에 보냅니다.

다음 코드를 보겠습니다.

```python
df = spark.table("SALES.ORDERS")
df.filter("amount > 100").groupBy("order_dt").count().show()
```

Python이 행을 하나씩 읽어 거르는 것이 **아닙니다.** "amount가 100보다 큰 것만, 날짜별 건수"라는 **계획**을 만들어 넘기고, 읽기와 계산은 Spark 엔진이 합니다. 그래서 DataFrame API만 쓰면 Python과 Scala의 성능 차이가 작습니다. (일반적으로 알려진 설명)

## 2-3. 예외: Python UDF

내가 만든 Python 함수는 JVM이 실행할 수 없습니다. Executor 옆에 **Python 프로세스**를 띄워 데이터를 넘기고 결과를 받아야 합니다. 이 왕복 때문에 느려집니다.

```
Executor JVM ──데이터──▶ Python worker (내 함수 실행) ──결과──▶ Executor JVM
```

## 2-4. Photon

Databricks의 **Photon**은 C++로 만든 네이티브 벡터 실행 엔진입니다. 계획은 Spark의 Catalyst 옵티마이저가 세우고, 지원하는 연산의 실행은 Photon이 맡습니다. 지원하지 않는 부분은 Spark 실행으로 넘어갑니다. 즉 "Spark = 무조건 JVM에서만 계산"은 Databricks에서는 정확하지 않습니다.

## 2-5. SQL을 쓰면

SQL, DataFrame, Scala 코드는 모두 **같은 논리 계획 → 최적화 → 물리 계획** 과정을 거칩니다. 어느 것을 쓸지는 주로 팀과 작업의 편의 문제입니다.

# 3. JVM

**Java Virtual Machine**, 바이트코드를 실행하는 가상의 컴퓨터입니다.

```
소스(.java / .scala) ──컴파일──▶ 바이트코드(.class, jar) ──▶ JVM ──▶ 운영체제, CPU
```

- 같은 jar를 Linux, Windows 등의 JVM에서 실행할 수 있습니다.
- 메모리 정리를 자동으로 해 줍니다(GC).
- 자주 실행되는 코드는 실행 중에 기계어로 바꿔 빨라집니다(JIT).

Spark에서 "JVM이 죽었다", "driver JVM"이라는 말은 **Spark를 돌리고 있는 그 프로세스**를 뜻합니다.

# 4. 메모리: heap과 stack

| 영역 | 담는 것 | 비유 |
|---|---|---|
| **Heap** | 객체와 배열. 모든 스레드가 공유 | 공용 창고 |
| **Stack** | 스레드마다 따로. 메서드 호출과 지역 변수 | 각자의 작업대 |

heap의 크기 상한(Java 옵션 `-Xmx`)을 넘겨야 하는 상황이 되고 GC로도 공간이 안 나면 `OutOfMemoryError`가 납니다.

## 4-1. 서버 메모리 ≠ heap

64GB 서버라고 Spark가 64GB를 다 쓰는 것이 아닙니다.

```
서버 메모리
├─ 운영체제, 플랫폼 에이전트
├─ JVM heap                  ← Spark 객체, 실행·캐시 메모리
├─ heap 밖(off-heap) 메모리   ← 네트워크 버퍼, Photon 등
├─ Python 프로세스            ← pandas, UDF, 드라이버의 Python 객체
└─ 파일 캐시
```

그래서 **heap은 남아 있는데 서버 메모리가 가득 차서** 프로세스가 죽는 일이 가능합니다. 메모리 문제를 볼 때는 heap 지표와 서버 전체 메모리 지표를 **따로** 봅니다.

## 4-2. Spark가 heap을 나누는 방식

heap에서 300MB를 뺀 부분의 `spark.memory.fraction`(기본 0.6)을 **실행(조인, 정렬, 집계)** 과 **저장(캐시)** 이 함께 씁니다. 모자라면 디스크로 내려 씁니다(spill).

# 5. GC (Garbage Collection)

더 이상 아무도 참조하지 않는 객체를 찾아 **메모리를 자동으로 회수**하는 일입니다. C처럼 직접 해제하지 않아도 됩니다.

## 5-1. 세대별 관리

대부분의 객체는 **금방 버려진다**는 관찰을 이용합니다.

```
Young generation : Eden + Survivor 2개   ← 새 객체. 자주, 빠르게 청소
Old generation   : 오래 살아남은 객체      ← 가끔, 비용이 큰 청소
```

Java 17에서 일반적인 서버의 기본 수집기는 **G1**이며, 큰 heap에서 멈춤 시간과 처리량의 균형을 목표로 합니다.

## 5-2. 왜 성능 문제가 되나

GC가 도는 동안 애플리케이션 스레드가 **잠시 멈추는 구간**이 있습니다. 객체가 너무 많거나 heap이 빠듯하면 GC가 계속 돌아 정작 일을 못 합니다.

| 보이는 현상 | 가능한 원인 |
|---|---|
| Spark UI의 태스크 GC Time 비중이 큼 | heap 부족, 객체 과다 |
| `GC overhead limit exceeded` | 청소해도 거의 회수되지 않음 |
| 익스큐터 heartbeat 끊김 | 긴 멈춤 (다른 원인도 가능) |

대응은 보통 **태스크당 데이터 줄이기(파티션 늘리기), 불필요한 캐시 해제, 메모리가 큰 노드**입니다. GC 옵션 조정은 마지막 수단입니다.

# 6. 자주 하는 오해

| 오해 | 정확한 설명 |
|---|---|
| PySpark는 Python이 데이터를 처리한다 | DataFrame 연산은 주로 JVM이나 Photon이 처리 |
| Scala가 항상 훨씬 빠르다 | DataFrame·SQL은 차이가 작음. UDF·RDD는 차이가 큼 |
| 서버 메모리가 곧 heap이다 | heap은 일부 |
| GC는 오류다 | 정상 동작. 지나치게 잦거나 길 때가 문제 |
| Databricks = Spark | Spark를 포함한 플랫폼 |

# 7. 용어 한 줄

| 용어 | 뜻 |
|---|---|
| 컴파일 | 소스를 실행 가능한 형태로 미리 변환 |
| 바이트코드 | JVM이 실행하는 중간 코드 |
| 프로세스 | 실행 중인 프로그램. 자기 메모리를 가짐 |
| 스레드 | 프로세스 안의 실행 흐름 |
| 직렬화 | 객체를 전송·저장할 수 있는 바이트로 바꿈 |

# 8. 용어 지도

```
코드 작성 ── PySpark / Spark Connect ──▶ 계획 최적화(Catalyst) ──▶ 실행(JVM, Photon)

실행 구조 : Driver ─▶ Executor,  Job ─▶ Stage ─▶ Task
데이터 이동: Shuffle ─ 직렬화 ─ Skew
메모리    : heap ─ GC ─ Spill ─ OOM
```

| 묶음 | 용어 |
|---|---|
| 언어와 엔진 | [JVM](/dataengineering/term-jvm/), [PySpark와 Spark Connect](/dataengineering/term-pyspark-py4j-spark-connect/), [Catalyst와 Photon](/dataengineering/term-catalyst-photon/) |
| 실행 구조 | [Driver와 Executor](/dataengineering/term-driver-executor/), [Job·Stage·Task](/dataengineering/term-job-stage-task/) |
| 데이터 이동 | [Shuffle](/dataengineering/term-shuffle/), [직렬화](/dataengineering/term-serialization/), [Data Skew](/dataengineering/term-data-skew/) |
| 메모리 | [JVM 메모리](/dataengineering/term-jvm-memory/), [GC](/dataengineering/term-garbage-collection/), [Spill](/dataengineering/term-spill/), [OOM](/dataengineering/term-oom/) |

# 이 글의 근거

직접 테스트한 내용이 아닙니다.

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 지원 언어 버전, Scala 2.13 | 공식 문서 | Spark Overview |
| Py4J, Spark Connect 구조 | 공식 문서 | PySpark 설치, Spark Connect |
| heap·stack 정의 | 공식 문서 | JVM 명세 |
| GC와 세대 구조, G1 | 공식 문서 | Java GC 튜닝 가이드 |
| Photon | 공식 문서 | Databricks Photon |
| 비유, 언어별 성능 차이, 메모리 배치 그림 | 일반적인 설명 | 단순화한 그림 |
