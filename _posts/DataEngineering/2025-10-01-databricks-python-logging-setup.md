---
title:  "[DE/Databricks 로깅] 노트북에서 Python logging 쓰는 법과 로그를 Volume에 직접 쓰지 않는 이유"
excerpt: "Logger, Handler, Formatter 기본 구성, JSON 로그, 로컬에 쓴 뒤 Volume으로 옮기는 방법, Volume에 직접 쓰면 안 되는 이유와 print·드라이버 로그·로그 전달 대안"

categories:
  - Databricks
tags:
  - [Logging, Python, Unity Catalog Volume, Driver Logs]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/databricks-python-logging-setup/

date: 2025-10-01
last_modified_at: 2026-12-29
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-11)    
[Python logging 문서](https://docs.python.org/3/library/logging.html)    
[Python Logging HOWTO](https://docs.python.org/3/howto/logging.html)    
[Databricks: Volume 파일 작업과 제한](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files)    
[Databricks: 파일 작업 위치(드라이버 임시 스토리지)](https://learn.microsoft.com/en-us/azure/databricks/files/)    
[Databricks: dbutils.fs](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils)    
[Databricks: 컴퓨트 로그 전달](https://learn.microsoft.com/en-us/azure/databricks/compute/configure)
{: .notice--warning}

# 0. 이 글을 읽기 전에

- Volume 개념은 [UC Volume](/dataengineering/term-uc-volume/) 글을 참고하세요.
- 이 글은 Python logging 공식 문서와 Databricks 문서로 확인한 내용을 정리한 것입니다.

# 1. 상황

Databricks 노트북·Job에서 처리 과정을 남기려고 `print`를 쓰다 보면 시각, 수준, 위치 구분이 없고 나중에 검색하기도 어렵습니다. Python 표준 `logging` 모듈을 쓰면 수준(INFO, ERROR)과 출력 형식, 출력 대상을 분리해 관리할 수 있습니다.

# 2. 기본 사용법

## 2-1. 로거, 포맷, 핸들러 구성

```python
import logging

logger = logging.getLogger("databricks_logger")
logger.setLevel(logging.INFO)

formatter = logging.Formatter("%(asctime)s - %(name)s - %(levelname)s - %(message)s")

# 노트북 콘솔 출력
stream_handler = logging.StreamHandler()
stream_handler.setLevel(logging.INFO)
stream_handler.setFormatter(formatter)
logger.addHandler(stream_handler)

# 드라이버 로컬 파일
file_handler = logging.FileHandler("/tmp/databricks_log.log", mode="w", encoding="utf-8")
file_handler.setLevel(logging.INFO)
file_handler.setFormatter(formatter)
logger.addHandler(file_handler)
```

| 구성요소 | 역할 |
|---|---|
| Logger | 로그를 남기는 진입점, 이름과 최소 수준 지정 |
| Handler | 로그를 보낼 목적지(콘솔, 파일 등) |
| Formatter | 한 줄의 출력 형식 |

- `getLogger(name)`을 같은 이름으로 여러 번 부르면 **같은 Logger 객체**가 반환됩니다(Python 공식 문서).
- 로거 수준과 핸들러 수준이 **둘 다** 통과해야 출력됩니다. 로거를 INFO로 두면 `debug()` 메시지는 핸들러가 DEBUG여도 나오지 않습니다.

## 2-2. 기록

```python
logger.debug("Debug message: Useful for troubleshooting.")
logger.info("Info message: General information.")
logger.warning("Warning message: Indicates potential issues.")
logger.error("Error message: An error occurred.")
logger.critical("Critical message: Severe issues requiring immediate attention.")
```

로거를 INFO로 설정했으므로 위 코드에서 `debug`는 출력되지 않습니다.

## 2-3. 종료 시 정리

```python
for handler in logger.handlers:
    handler.flush()
    handler.close()
logger.handlers.clear()
```

핸들러를 닫아 파일에 모두 쓰고 파일을 연 상태를 해제한 뒤, 다음 단계(복사)로 넘어갑니다.

# 3. 문제와 보완

## 3-1. 노트북 셀을 다시 실행하면 로그가 중복된다

- 같은 이름의 로거는 같은 객체이므로, 셀을 다시 실행하면 **핸들러가 계속 쌓여** 같은 메시지가 여러 번 출력됩니다. (Python 문서의 getLogger 동작에서 도출한 추정이며 Databricks에서 재현한 결과는 아님)

변경 전:

```python
logger = logging.getLogger("databricks_logger")
logger.addHandler(stream_handler)   # 셀을 다시 실행할 때마다 추가됨
```

변경 후:

```python
logger = logging.getLogger("databricks_logger")
if not logger.handlers:             # 이미 있으면 다시 붙이지 않음
    logger.setLevel(logging.INFO)
    logger.addHandler(stream_handler)
    logger.addHandler(file_handler)
logger.propagate = False            # root 로거로 중복 전달 방지
```

`propagate`가 참이면 로그가 상위 로거의 핸들러로도 전달됩니다(Python 공식 문서). root에 핸들러가 이미 있는 환경에서는 중복 출력될 수 있으므로 끕니다.

## 3-2. 로그 파일을 Volume에 바로 쓰기 (지양)

변경 전:

```python
file_handler = logging.FileHandler("/Volumes/main/default/ops_logs/job.log")
```

- 공식 문서: Volume은 **direct-append와 non-sequential(random) write를 지원하지 않습니다.** 로그 파일은 줄 단위로 계속 이어 쓰는(append) 방식이라 맞지 않습니다. 문서는 이런 작업을 **로컬 디스크에서 먼저 하고 결과를 Volume으로 복사**하라고 안내합니다.
- 내가 알기로는 클라우드에 직접 쓰면 매우 오래 걸리고 권한 문제가 생길 수 있습니다. (속도와 DBFS 권한 문제는 공식 문서로 확인하지 못함, 확인 필요)

변경 후(로컬에 쓰고 마지막에 옮기기):

```python
import shutil

LOCAL_LOG  = "/tmp/databricks_log.log"
VOLUME_LOG = "/Volumes/main/default/ops_logs/databricks_log.log"

# ... 로그 기록 ...

for h in logger.handlers:
    h.flush(); h.close()
logger.handlers.clear()

shutil.copyfile(LOCAL_LOG, VOLUME_LOG)   # 마지막에 한 번만 복사
```

- 공식 문서의 예시도 로컬 디스크(`/local_disk0/tmp/...`)에 만든 뒤 `copyfile`로 Volume에 복사합니다.
- 드라이버 로컬(ephemeral) 스토리지의 데이터는 **클러스터가 종료·재시작되면 사라집니다.** 옮기기 전에 클러스터가 종료되면 로그를 잃습니다.

## 3-3. `dbutils.fs.mv`의 세 번째 인자

`dbutils.fs.mv('file:/tmp/...', '/Volumes/...', True)`에서 `True`를 "overwrite 허용"으로 읽기 쉬운데, 공식 시그니처는 다음과 같습니다.

```
mv(from: String, to: String, recurse: boolean = false)
```

- 세 번째 인자는 **`recurse`**(디렉터리 재귀)이며 overwrite가 아닙니다. 이동은 복사 후 삭제로 처리됩니다(공식 문서).
- 대상 파일이 이미 있을 때의 동작은 문서에서 확인하지 못했습니다. (확인 필요) 덮어써야 한다면 `shutil.copyfile`을 쓰거나 먼저 삭제하는 방식을 씁니다.

# 4. JSON 형식 로그

```python
import json, logging

class JSONFormatter(logging.Formatter):
    def format(self, record):
        payload = {
            "timestamp": self.formatTime(record, self.datefmt),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        if record.exc_info:
            payload["exception"] = self.formatException(record.exc_info)
        return json.dumps(payload, ensure_ascii=False)

handler = logging.FileHandler("/tmp/job_log.jsonl", encoding="utf-8")
handler.setFormatter(JSONFormatter(datefmt="%Y-%m-%d %H:%M:%S"))
```

- 기본 코드에 **예외 정보(`exc_info`)** 와 로거 이름을 추가했습니다. `logger.exception()`이나 `exc_info=True`로 남긴 트레이스백이 JSON에서 빠지지 않도록 하기 위함입니다. (Python 문서: `exc_info`가 참이면 예외 정보가 로그에 추가됨)
- 한 줄에 JSON 하나(JSON Lines)로 쓰면 이후 Spark로 읽어 필터링·집계하기 쉽습니다. (일반 지식, 확인 필요)
- 이점: 프로그램으로 검색·필터·분석이 쉽고, 구조가 일관됩니다.

# 5. 의미 있는 로그 메시지

| 포함할 것 | 예 |
|---|---|
| 무슨 일이 일어났는지 | `Loaded 120000 rows into SALES.ORDERS` |
| 관련 값(입력·출력) | 대상 테이블, 건수, 기간 |
| 어디서 | 함수나 모듈 이름(선택) |

비밀번호, 토큰, 개인정보는 로그에 남기지 않습니다. (일반 원칙)

# 6. 상황별 선택

| 상황 | 선택 |
|---|---|
| 확인용 간단한 출력 | `print`나 `logger`로 stdout에 출력. 공식 문서: 노트북·Job·라이브러리의 print와 로그 문장은 **Spark 드라이버 로그**(표준 출력, 표준 에러, Log4j)로 들어가 컴퓨트의 Driver logs 탭에서 볼 수 있음 |
| 클러스터 종료 후에도 보관 | 컴퓨트 **로그 전달**(log delivery)로 지정 위치에 보관. 공식 문서: 5분마다 전달, 시간 단위로 보관, 컴퓨트가 종료될 때까지 전달 |
| 서버리스 Job의 애플리케이션 로그 | 서버리스 로그를 Volume으로 전달하는 기능이 있다고 컴퓨트 문서에 언급됨 (상세는 확인 필요) |
| 작업 결과를 파일로 남겨야 함 | 로컬에 쓰고 작업 마지막에 Volume으로 복사 |
| 분석할 로그 | JSON Lines로 기록 후 복사 |

# 7. 주의점

- 작업이 실패해도 로그를 남기려면 `try/finally`로 핸들러를 닫고 복사하는 코드를 `finally`에 둡니다. (일반 패턴, 확인 필요)
- 로컬 파일은 드라이버 노드에만 있습니다. 워커 노드에서 실행되는 코드의 로거는 이 파일에 기록되지 않습니다. (일반적인 분산 실행 특성, 확인 필요)
- Volume 경로는 Unity Catalog 대상 컴퓨트에서만 사용할 수 있습니다.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| getLogger 동일 객체, propagate, exc_info | 공식 문서 | Python logging 문서 (직접 테스트 아님) |
| Volume은 direct-append, random write 미지원, 로컬 후 복사 권장 | 공식 문서 | Volume 파일 문서 (직접 테스트 아님) |
| 드라이버 로컬 스토리지는 클러스터 종료 시 사라짐 | 공식 문서 | 파일 작업 문서 (직접 테스트 아님) |
| `dbutils.fs.mv`의 세 번째 인자는 recurse | 공식 문서 | dbutils 문서 |
| print·로그가 드라이버 로그로 들어감, 로그 전달 5분 주기 | 공식 문서 | 컴퓨트 설정 문서 |
| 기본 logger 구성 코드, JSON formatter 원형 | 내가 쓰던 코드 | 코드 실행 결과 기록 없음, 환경(DBR 버전) 기록 없음 |
| Volume 직접 쓰기가 느리고 권한 문제가 난다 | 내가 아는 내용 | 공식 문서로는 확인하지 못했고 직접 테스트가 필요함 (확인 필요) |
| 같은 로거에 핸들러를 두 번 붙이면 메시지가 두 번 기록됨 | 직접 테스트 | 로컬 Python에서 확인 |
| 워커 로그 미기록 | 추정 | 재현 테스트 없음 (확인 필요) |

# 한 줄 정리

로그는 Logger, Handler, Formatter로 구성해 드라이버 로컬 파일에 쓰고 작업 끝에 Volume으로 복사하며, Volume은 append 쓰기를 지원하지 않으므로 FileHandler를 Volume 경로에 직접 연결하지 않습니다.

# 🔗 참고
- [Python logging](https://docs.python.org/3/library/logging.html)
- [Python Logging HOWTO](https://docs.python.org/3/howto/logging.html)
- [Volume 파일 작업](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files)
- [파일 작업 위치](https://learn.microsoft.com/en-us/azure/databricks/files/)
- [dbutils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils)
- [컴퓨트 구성(로그 전달)](https://learn.microsoft.com/en-us/azure/databricks/compute/configure)
