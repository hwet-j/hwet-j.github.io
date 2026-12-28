---
title:  "[DE/데이터 품질] DQX로 권한 정책 위반 자동 점검하기: 규칙 저장 방식과 놓치기 쉬운 경우"
excerpt: "YAML·AI 규칙을 테이블에 저장해 재사용하는 구성, 배치·스트리밍 적재 중 검증, NULL과 표기 차이로 위반을 놓치는 문제와 개선"

categories:
  - Databricks
tags:
  - [DQX, Data Quality, Unity Catalog, Structured Streaming]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/dqx-permission-policy-check/

date: 2026-12-26
last_modified_at: 2026-12-28
---

공식 문서를 참고하여 정리하였습니다. (확인일: 2026-12-28)    
[DQX: Applying Quality Checks](https://databrickslabs.github.io/dqx/docs/guide/quality_checks_apply/)    
[DQX: Quality Checks reference](https://databrickslabs.github.io/dqx/docs/reference/quality_checks/)    
[Unity Catalog privileges](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/privileges-reference)
{: .notice--warning}

# 0. 이 글을 읽기 전에

DQX는 Databricks Labs에서 만든 Python 데이터 품질 라이브러리입니다. 규칙을 정해 두면 DataFrame을 **통과한 행(valid)** 과 **걸린 행(quarantine, 격리)** 으로 나눠 줍니다.

적재를 다시 실행해도 안전하게 만드는 방법은 [멱등성](/dataengineering/term-idempotency/) 글에 있습니다.

# 1. 상황

카탈로그 권한은 시간이 지나면 정책에서 벗어납니다. 급해서 준 권한이 남고, 뷰어 그룹에 쓰기 권한이 들어가기도 합니다. 사람이 목록을 눈으로 보는 대신, 권한 목록을 테이블로 두고 **데이터 품질 규칙으로 점검**하는 구성을 만들었습니다.

점검 대상은 컬럼 3개짜리 테이블입니다.

| grantee | catalog_name | privilege_type |
|---|---|---|
| stg-editors | sales_prd | MODIFY |
| prd-viewers | sales_prd | SELECT |

정책은 네 가지입니다.

| 규칙 | 위반 조건 |
|---|---|
| `stg_editor_write_on_prd` | 스테이징 편집자가 운영 카탈로그에 `MANAGE`, `ALL PRIVILEGES`, `MODIFY`를 가짐 |
| `viewer_write` | 뷰어가 쓰기·관리·생성 권한을 가짐 |
| `editor_manage` | 편집자가 `MANAGE`를 가짐 |
| `account_users_grant` | 전체 사용자(`account users`)에게 권한을 줌 |

# 2. 규칙 만들기

```yaml
- name: viewer_write
  criticality: error
  check:
    function: sql_expression
    arguments:
      expression: "NOT (grantee LIKE '%viewer%' AND (privilege_type IN ('MANAGE','ALL_PRIVILEGES','MODIFY','APPLY TAG') OR privilege_type LIKE 'CREATE%' OR privilege_type LIKE 'WRITE%'))"
      msg: viewer has write privilege
```

- `sql_expression`에는 **통과해야 하는 조건**을 씁니다. 위반 조건을 먼저 쓰고 `NOT (...)`으로 감싸면 읽기 쉽습니다.
- `AND`와 `OR`가 섞이면 괄호가 필요합니다. 빠지면 뷰어가 아닌 그룹의 `CREATE` 권한까지 걸립니다.

# 3. 규칙을 어디에 둘까

YAML로 직접 쓸 수도 있고, 자연어 요구사항을 LLM에 주어 규칙을 만들 수도 있습니다. 어느 쪽이든 **만드는 작업과 검증하는 작업을 나누는 것**이 핵심입니다.

```
[규칙이 바뀔 때만]  YAML 또는 AI → 사람이 검토 → 규칙 테이블에 저장
[매번]              규칙 테이블 읽기 → 검증 → valid / quarantine
```

| | 규칙 테이블에 저장 | 실행할 때마다 생성 |
|---|---|---|
| LLM 비용 | 규칙이 바뀔 때만 | 매번 |
| 결과 | 같은 규칙이라 일정함 | AI 규칙은 달라질 수 있음 |
| 검토 | 저장 전에 가능 | 만든 즉시 적용됨 |
| 알맞은 곳 | 운영 | 실험, 프롬프트 다듬기 |

저는 **핵심 정책은 YAML로 고정하고, AI는 빈 값·중복 검사 같은 보조 규칙에만** 쓰는 쪽을 택했습니다. AI 결과가 달라져도 보안 정책은 흔들리지 않습니다.

이후 코드에서 공통으로 쓰는 준비 부분입니다.

```python
import yaml
from databricks.sdk import WorkspaceClient
from databricks.labs.dqx.config import InputConfig, OutputConfig, TableChecksStorageConfig
from databricks.labs.dqx.engine import DQEngine

engine = DQEngine(workspace_client=WorkspaceClient(), spark=spark)
target = "main.dq_lab.permission_source"
ckpt = "/Volumes/main/dq_lab/checkpoints/permission"

with open("./config/permission_rules.yaml") as f:
    checks = yaml.safe_load(f)
print(DQEngine.validate_checks(checks))
```

규칙 저장:

```python
engine.save_checks(
    checks,
    config=TableChecksStorageConfig(
        location="main.dq_lab.permission_rules",
        run_config_name=target,
        mode="overwrite",
    ),
)
```

# 4. 검증 시점: 적재 후와 적재 중

| 시점 | 흐름 | 알맞은 때 |
|---|---|---|
| 적재 후 | 원천 → 테이블 → 검증 | 이미 있는 테이블 점검 |
| 적재 중 | 원천 → 검증 → 통과한 행만 테이블로 | 잘못된 행이 들어가면 안 될 때 |

스트리밍에서는 valid와 quarantine이 **각각 별도의 쿼리**이므로 checkpoint 위치도 따로 둡니다.

```python
engine.apply_checks_by_metadata_and_save_in_table(
    checks=checks,
    input_config=InputConfig(location="main.dq_lab.permission_landing", is_streaming=True),
    output_config=OutputConfig(
        location="main.dq_lab.permission_valid", mode="append",
        trigger={"availableNow": True},
        options={"checkpointLocation": f"{ckpt}/valid"},
    ),
    quarantine_config=OutputConfig(
        location="main.dq_lab.permission_quarantine", mode="append",
        trigger={"availableNow": True},
        options={"checkpointLocation": f"{ckpt}/quarantine"},
    ),
)
```

# 5. 결과

위반과 정상을 섞은 33행으로 실행한 결과입니다. 환경은 로컬 PySpark 4.0.1, Delta 4.0.0, DQX 0.16.0이고, Databricks처럼 테이블 기본 형식을 Delta로 맞췄습니다.

| 실행 | valid | quarantine |
|---|---|---|
| 정책 규칙 4개 | 20 | 13 |
| 정책 + 빈 값(`error`) + 중복(`warn`) | 19 | 16 |
| 스트리밍 1차 (12행) | 8 | 4 |
| 새 데이터 없이 재실행 | 8 | 4 |
| 스트리밍 2차 (21행 추가, 누적) | 20 | 13 |

두 번째 줄은 19 + 16 = 35로 33보다 큽니다. **`warn`에만 걸린 행은 valid에도 남고 quarantine에도 기록**되기 때문입니다. 두 건수를 더해 원천과 비교하는 검사를 만들면 여기서 틀립니다.

# 6. 기존 규칙의 문제: 위반인데 통과하는 행

기대한 건수가 나왔다고 끝이 아니었습니다. 일부러 까다로운 값 7개를 넣자 기존 규칙은 **위반이거나 판단할 수 없는 6행을 모두 통과**시켰고, 엉뚱한 1행만 잡았습니다.

| 넣은 값 | 기존 규칙 | 이유 |
|---|---|---|
| grantee가 NULL, `MANAGE` | 통과 | 조건 결과가 NULL이면 위반으로 보지 않음 |
| catalog_name이 NULL | 통과 | 위와 같음 |
| privilege_type이 NULL | 통과 | 위와 같음 |
| `STG-Editors` | 통과 | 대소문자를 구분함 |
| `ALL PRIVILEGES` | 통과 | 규칙에는 `ALL_PRIVILEGES`만 있음 |
| `APPLY_TAG` | 통과 | 규칙에는 `APPLY TAG`만 있음 |
| `salesXprd` | 걸림 | `LIKE '%_prd'`의 `_`는 **아무 글자 하나**를 뜻함 |

특히 표기가 중요합니다. SQL 권한 문서는 `ALL PRIVILEGES`, `APPLY TAG`처럼 **띄어쓰기**로 적고, Databricks SDK는 `ALL_PRIVILEGES`, `APPLY_TAG`처럼 **밑줄**로 정의합니다. 권한 목록을 어디서 가져왔는지에 따라 달라지므로 규칙을 쓰기 전에 실제 값을 봐야 합니다. (`information_schema`가 어떤 표기로 돌려주는지는 확인 필요)

```sql
SELECT DISTINCT privilege_type FROM main.dq_lab.permission_source ORDER BY 1;
```

# 7. 개선

세 가지를 바꿉니다.

- 공백, 대소문자, 밑줄을 **한 가지 모양으로 맞춘 뒤** 비교합니다.
- NULL과 빈 값은 별도 규칙으로 막습니다.
- 테이블을 바꿀 수 있는 `INSERT`, `UPDATE`, `DELETE` 권한(확인일 기준 Beta)도 목록에 넣습니다. `MODIFY`만 보면 놓칩니다.

변경 전:

```yaml
expression: "NOT (grantee LIKE 'stg%' AND grantee LIKE '%editor%' AND catalog_name LIKE '%_prd' AND privilege_type IN ('MANAGE','ALL_PRIVILEGES','MODIFY'))"
```

변경 후:

```yaml
- name: stg_editor_write_on_prd
  criticality: error
  check:
    function: sql_expression
    arguments:
      expression: "NOT (lower(trim(grantee)) LIKE 'stg%' AND lower(trim(grantee)) LIKE '%editor%' AND endswith(lower(trim(catalog_name)), '_prd') AND upper(replace(trim(privilege_type), '_', ' ')) IN ('MANAGE','ALL PRIVILEGES','MODIFY','INSERT','UPDATE','DELETE'))"
      msg: stg editor has write privilege on prd catalog

- name: viewer_write
  criticality: error
  check:
    function: sql_expression
    arguments:
      expression: "NOT (lower(trim(grantee)) LIKE '%viewer%' AND (upper(replace(trim(privilege_type), '_', ' ')) IN ('MANAGE','ALL PRIVILEGES','MODIFY','INSERT','UPDATE','DELETE','APPLY TAG') OR upper(replace(trim(privilege_type), '_', ' ')) LIKE 'CREATE%' OR upper(replace(trim(privilege_type), '_', ' ')) LIKE 'WRITE%'))"
      msg: viewer has write privilege

- name: editor_manage
  criticality: error
  check:
    function: sql_expression
    arguments:
      expression: "NOT (lower(trim(grantee)) LIKE '%editor%' AND upper(trim(privilege_type)) = 'MANAGE')"
      msg: editor has MANAGE

- name: account_users_grant
  criticality: error
  check:
    function: sql_expression
    arguments:
      expression: "NOT (lower(trim(grantee)) = 'account users')"
      msg: granted to all account users

- name: grantee_not_empty
  criticality: error
  check:
    function: is_not_null_and_not_empty
    arguments:
      column: grantee
      trim_strings: true
```

`catalog_name`과 `privilege_type`에도 같은 빈 값 규칙을 둡니다.

| 데이터 | 기존 규칙 (valid / quarantine) | 개선 규칙 (valid / quarantine) |
|---|---|---|
| 원래 33행 | 20 / 13 | 20 / 13 (정책 규칙만) |
| 까다로운 7행 | 6 / 1 | 1 / 6 (빈 값 규칙 포함) |
| 추가 6행 | 6 / 0 | 0 / 6 (빈 값 규칙 포함) |

추가 6행은 `SALES_PRD`, 앞에 공백이 있는 그룹과 권한, 뷰어의 `INSERT`, 뒤에 공백이 있는 `account users`, 공백뿐인 그룹 이름입니다.

원래 결과는 그대로이고, 놓치던 행을 모두 잡았습니다. 7행 중 통과한 1행은 정책 대상이 아닌 `salesXprd`입니다.

그래도 **적어 둔 권한만 잡는 방식**이라는 한계는 남습니다. `REFRESH`나 `EXTERNAL USE SCHEMA`처럼 목록에 없는 권한은 통과합니다. 스테이징 편집자의 `CREATE TABLE`, `WRITE VOLUME`도 지금 정책에서는 위반이 아닙니다. 뷰어처럼 허용할 권한이 적으면 `USE CATALOG`, `USE SCHEMA`, `SELECT`만 허용하고 나머지를 모두 위반으로 보는 편이 새 권한이 생겨도 안전합니다.

# 8. 스트리밍에서 중복 검사

`is_unique` 같은 규칙은 한 행이 아니라 **데이터 전체**를 봐야 합니다. 스트리밍에 그대로 쓰면 어떻게 되는지 시험했습니다.

| 방법 | 결과 |
|---|---|
| 스트리밍 입력에 `is_unique` 적용 | **오류** `NON_TIME_WINDOW_NOT_SUPPORTED_IN_STREAMING` |
| `foreachBatch` 안에서 적용, 같은 배치에 중복 | 2행 모두 잡음 |
| `foreachBatch` 안에서 적용, 서로 다른 배치에 중복 | **놓침** |

DQX 소스의 설명에도 스트리밍의 중복 검사는 **마이크로배치 안에서만** 이루어진다고 되어 있습니다.

`foreachBatch` 안에서는 실제 `WorkspaceClient`를 쓸 수 없습니다. DQX 문서는 모의 클라이언트로 엔진을 만들라고 안내합니다. 아래는 그 방식입니다. (Databricks에서는 실행해 보지 않음)

```python
from unittest.mock import MagicMock

def write_batch(batch_df, batch_id):
    batch_engine = DQEngine(workspace_client=MagicMock(spec=WorkspaceClient), spark=batch_df.sparkSession)
    valid_df, invalid_df = batch_engine.apply_checks_by_metadata_and_split(batch_df, checks)
    valid_df.write.mode("append").saveAsTable("main.dq_lab.permission_valid")
    invalid_df.write.mode("append").saveAsTable("main.dq_lab.permission_quarantine")
```

| 필요한 것 | 선택 |
|---|---|
| NULL, 형식, 정책처럼 행 하나로 판단 | 스트리밍 적재 중 검증 |
| 전체 기준 중복 확인 | 적재 후 배치로 전체 테이블 검증 |
| 중복이 아예 들어가지 않아야 함 | `foreachBatch`에서 대상 테이블과 키로 `MERGE` |

# 9. 주의점

**AI 규칙은 개수와 이름까지 확인합니다.** DQX 0.16.0은 LLM이 만든 규칙 중 형식이 틀린 것을 **경고 로그만 남기고 버립니다.** 4개를 요청해 3개만 돌아와도 `validate_checks`는 통과합니다. 필요한 검사 하나가 조용히 빠지는 셈입니다. 그래서 요구사항에 규칙 이름을 정해 주고, 돌아온 이름과 비교합니다.

```python
from databricks.labs.dqx.profiler.generator import DQGenerator

user_input = """
Create exactly 4 checks with these names:
- grantee_not_empty: grantee must not be null or empty. criticality error
- catalog_name_not_empty: catalog_name must not be null or empty. criticality error
- privilege_type_not_empty: privilege_type must not be null or empty. criticality error
- grant_unique: (grantee, catalog_name, privilege_type) must be unique. criticality warn
"""
generator = DQGenerator(workspace_client=WorkspaceClient(), spark=spark)
ai_checks = generator.generate_dq_rules_ai_assisted(user_input=user_input, input_config=InputConfig(location=target))

expected = {"grantee_not_empty", "catalog_name_not_empty", "privilege_type_not_empty", "grant_unique"}
actual = {c.get("name", "(이름 없음)") for c in ai_checks}
assert actual == expected, f"빠짐 {expected - actual}, 추가 {actual - expected}"
```

그다음 **정답을 아는 작은 데이터**에 적용해 건수가 맞는지 보고 저장합니다.

**버전을 고정합니다.** `%pip install 'databricks-labs-dqx==0.16.0'`처럼 적고, AI로 규칙을 만드는 노트북에서는 `'databricks-labs-dqx[llm]==0.16.0'`을 설치합니다. 버전이 바뀌면 같은 노트북의 동작이 달라질 수 있습니다.

**규칙 테이블은 Delta 형식이어야 합니다.** DQX는 `run_config_name`이 같은 규칙만 바꾸도록 `replaceWhere`를 지정합니다. 그런데 저장할 때 형식을 따로 지정하지 않아 Spark의 기본 형식을 따릅니다. 로컬 Spark의 기본값은 Parquet이고, Parquet은 이 옵션을 무시하고 테이블 전체를 덮어씁니다.

| 규칙 테이블 형식 | 대상 A 규칙 4개 저장 → 대상 B 규칙 3개 저장 뒤 |
|---|---|
| Parquet (로컬 Spark 기본값) | A 0개, B 3개. **A의 규칙이 지워짐** |
| Delta | A 4개, B 3개 |

로컬이나 CI에서 시험할 때는 `spark.sql.sources.default`를 `delta`로 둡니다. Databricks에서는 테이블 기본 형식이 Delta라 이 문제가 없을 것으로 보지만 직접 확인하지는 않았습니다. (추정)

**배치에서 valid와 quarantine은 따로 저장됩니다.** 첫 저장 뒤 실패하면 한쪽만 반영됩니다. `append`로 운영한다면 재실행할 때 중복되지 않게 실행 날짜 단위로 교체합니다.

**이 점검이 보지 못하는 것도 있습니다.** 카탈로그 권한만 보므로 스키마나 테이블에 직접 준 권한은 나오지 않습니다. 그룹 안에 누가 있는지도 알 수 없습니다. 그룹 이름 규칙이 지켜진다는 전제도 필요합니다.

# 10. 상황별 선택

| 상황 | 선택 |
|---|---|
| 정책이 분명하고 자주 안 바뀜 | YAML + 규칙 테이블 |
| 보조 검사를 빨리 늘리고 싶음 | YAML + AI, 검토 후 저장 |
| 프롬프트를 다듬는 중 | 저장하지 않고 메모리에서 바로 적용 |
| 기존 테이블을 주기적으로 점검 | 적재 후 배치 |
| 잘못된 행을 막아야 함 | 적재 중 검증 |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 5~8장의 건수와 오류 | 직접 테스트 | 로컬 PySpark 4.0.1, Delta 4.0.0, DQX 0.16.0. 워크스페이스 클라이언트는 모의 객체 사용. Databricks 환경의 결과는 따로 기록해 두지 않음 |
| 규칙 테이블 형식에 따라 다른 대상의 규칙이 지워짐 | 직접 테스트 + 공식 소스 | 로컬에서 Parquet과 Delta를 비교. DQX 0.16.0 저장 코드 확인 |
| AI가 만든 잘못된 규칙은 버려짐, 중복 검사는 마이크로배치 단위 | 공식 소스 | DQX 0.16.0 패키지의 설명과 코드. AI 규칙 생성은 로컬에서 실행하지 않음 |
| `foreachBatch` 적용과 모의 클라이언트, AvailableNow와 checkpoint | 공식 문서 | DQX 문서는 원문을 직접 열지 못해 공식 사이트 검색 결과로 확인 |
| 권한 이름의 표기, `INSERT`·`UPDATE`·`DELETE` 권한 | 공식 문서 + 공식 소스 | Unity Catalog privileges reference, Databricks SDK의 `Privilege` 정의 |
| 규칙 저장 방식과 상황별 선택 | 의견 | 구성하면서 정한 기준 |

# 한 줄 정리

규칙은 한 번 검토해 저장하고 재사용합니다. 그리고 정상 데이터의 건수만 맞춰 보지 말고, **NULL·공백·대소문자·표기가 다른 값**을 넣어 규칙이 위반을 놓치지 않는지 확인합니다.

## 🔗 참고
- [DQX: Applying Quality Checks](https://databrickslabs.github.io/dqx/docs/guide/quality_checks_apply/)
- [DQX: Quality Checks reference](https://databrickslabs.github.io/dqx/docs/reference/quality_checks/)
- [DQX: Profiling and Quality Checks Generation](https://databrickslabs.github.io/dqx/docs/guide/data_profiling/)
- [databricks-labs-dqx (PyPI)](https://pypi.org/project/databricks-labs-dqx/)
- [Unity Catalog privileges](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/privileges-reference)
