---
title:  "[DE/용어] VACUUM (사용하지 않는 데이터 파일 제거)"
excerpt: "테이블이 참조하지 않는 오래된 파일을 지워 저장 비용을 줄이는 명령. 기본 보존 7일, 타임 트래블에 영향"

categories:
  - Databricks
tags:
  - [Glossary, Delta Lake, VACUUM, Time Travel]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-vacuum/

date: 2026-11-19
last_modified_at: 2026-12-31
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 결과는 아래에 따로 정리했습니다.    
[Remove unused data files with vacuum](https://docs.databricks.com/aws/en/delta/vacuum)
{: .notice--warning}

# 0. 이 글을 읽기 전에

[Deletion vectors](/dataengineering/term-deletion-vectors/), [OPTIMIZE](/dataengineering/term-optimize/)와 함께 쓰는 유지보수 명령입니다.

# 1. 한 줄 정의

`VACUUM`은 **테이블이 더 이상 참조하지 않고 보존 기간이 지난 데이터 파일을 삭제**하는 명령입니다. 저장 비용을 줄이고, 수정·삭제된 레코드가 들어 있던 파일을 영구히 지워 규정 준수에도 도움이 됩니다.

# 2. 쉬운 비유 (이해를 돕기 위한 비유)

**휴지통을 비우는 일**입니다. 비우면 공간은 늘지만 휴지통에 있던 예전 버전은 복구할 수 없습니다.

# 3. 핵심 정리 (공식 문서)

| 항목 | 내용 (공식 문서) |
|---|---|
| 기본 보존 기간 | 7일 (타임 트래블 데이터 보존 설정으로 변경) |
| 타임 트래블 | VACUUM 후에는 보존 기간 이전 테이블 버전을 조회할 수 없음 |
| 로그 파일 | 체크포인트 이후 자동·비동기 삭제, 기본 보존 30일. VACUUM이 관리하지 않음 |
| Deletion vectors | 파일을 다시 쓰지 않고 삭제를 표시하므로 `REORG TABLE ... APPLY (PURGE)`로 실제 재작성 |
| 자동화 | 예측 최적화가 UC 관리형 테이블에서 자동 실행 |
| 디렉터리 | `_`나 `.`로 시작하는 디렉터리는 무시. 스트리밍 체크포인트는 `_checkpoints` 같은 이름 사용 |
| 변경 데이터 피드 | `_change_data` 디렉터리 데이터도 VACUUM으로 제거됨 |

# 4. 주의점

- 디스크 캐시가 켜져 있으면 삭제된 Parquet 파일의 데이터가 캐시에 남아 이전 버전이 조회될 수 있다. 클러스터를 재시작하면 캐시가 사라진다.
- 보존 기간을 줄이면 타임 트래블 가능 기간도 같이 줄어든다.

# 로컬에서 직접 테스트한 결과

같은 테이블을 4번 덮어쓴 뒤 `VACUUM`을 실행했습니다.

| 단계 | 테이블 크기 | 디스크 사용량 | 파일 수 | 버전 0 조회 |
|---|---|---|---|---|
| 1번 쓴 뒤 | 40.9MB | 40.9MB | 4개 | - |
| 4번 덮어쓴 뒤 | 40.9MB | 163.6MB | 16개 | 성공 |
| `VACUUM` (기본 7일) | 40.9MB | 163.6MB | 16개 | - |
| `VACUUM RETAIN 0 HOURS` | 40.9MB | 40.9MB | 4개 | **실패** |

![VACUUM 전후 디스크 사용량과 타임 트래블 결과](/assets/images/local-tests/vacuum.png)

- 테이블 크기는 그대로인데 디스크는 4배를 쓰고 있었습니다. `DESCRIBE DETAIL`의 크기만 보면 놓치는 부분입니다.
- 기본값으로 실행하면 방금 생긴 파일은 하나도 지워지지 않습니다. 7일이 지나지 않았기 때문입니다.
- 보존 기간을 0으로 하면 공간은 돌아오지만 예전 버전은 `FileNotFoundException`으로 읽을 수 없습니다. 안전 검사를 끄고 시험용 테이블에서만 해 본 것이며, **운영 테이블에서는 쓰면 안 됩니다.**
- Databricks Runtime 18.0 이상에서는 다르게 동작합니다. 공식 문서에 따르면 `RETAIN n HOURS`는 0시간일 때만 적용되고, 보존 기간은 테이블 속성 `delta.deletedFileRetentionDuration`으로 정합니다. 이 기간보다 오래된 버전은 타임 트래블 조회가 막히며, Unity Catalog 관리형 테이블은 12.2 LTS부터 그렇습니다. ([Databricks Runtime 18.0](https://docs.databricks.com/aws/en/release-notes/runtime/18.0), [VACUUM](https://docs.databricks.com/aws/en/delta/vacuum), [Table history](https://docs.databricks.com/aws/en/tables/history))

환경은 Ubuntu 24.04, 4코어, 메모리 15.7GiB, Java 21, Spark 4.0.1(`local[4]`), Delta 4.0.0입니다. Databricks나 클라우드 스토리지가 아닌 컴퓨터 한 대에서 잰 값이라, 초 단위 시간보다 **방식끼리의 차이**를 보는 용도입니다.

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 정의, 기본값, 주의사항 | 공식 문서 | Remove unused data files with vacuum(최종 수정 2026-11-24), 직접 테스트 아님 |
| 2 | VACUUM 전후 디스크 사용량, 타임 트래블 실패 | 직접 테스트 (로컬) | Spark 4.0.1, Delta 4.0.0. 위 "로컬에서 직접 테스트한 결과". Databricks에서는 시험하지 않음 |

# 6. 한 줄 정리

VACUUM은 참조되지 않는 오래된 파일을 지우는 명령이며, 기본 7일 보존이고 실행 뒤에는 그 이전 버전으로 돌아갈 수 없다.

# 관련 용어
[OPTIMIZE](/dataengineering/term-optimize/), [Deletion vectors](/dataengineering/term-deletion-vectors/), [Disk cache](/dataengineering/term-disk-cache/), [Delta 트랜잭션(ACID)](/dataengineering/term-delta-transaction-acid/)
