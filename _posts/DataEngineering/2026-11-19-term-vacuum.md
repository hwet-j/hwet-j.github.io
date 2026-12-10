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
last_modified_at: 2026-12-10
---

용어 정리 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-10) 직접 테스트한 내용은 없습니다.    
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

# 5. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | 정의, 기본값, 주의사항 | 공식 문서 | Remove unused data files with vacuum(최종 수정 2026-11-24), 직접 테스트 아님 |

# 6. 한 줄 정리

VACUUM은 참조되지 않는 오래된 파일을 지우는 명령이며, 기본 7일 보존이고 실행 뒤에는 그 이전 버전으로 돌아갈 수 없다.

# 관련 용어
[OPTIMIZE](/dataengineering/term-optimize/), [Deletion vectors](/dataengineering/term-deletion-vectors/), [Disk cache](/dataengineering/term-disk-cache/), [Delta 트랜잭션(ACID)](/dataengineering/term-delta-transaction-acid/)
