---
title:  "[DE/레퍼런스] Auto Loader 스키마 진화 모드 (cloudFiles.schemaEvolutionMode)"
excerpt: "새 컬럼이 들어왔을 때 Auto Loader가 어떻게 반응할지 정하는 다섯 가지 모드"

categories:
  - Databricks
tags:
  - [Reference, Auto Loader, Schema Evolution, schemaEvolutionMode]

toc: true
toc_sticky: true
published: true
permalink: /dataengineering/term-auto-loader-schema-evolution-mode/

date: 2026-11-20
last_modified_at: 2026-12-29
---

레퍼런스 글입니다.    
공식 문서를 참고하여 정리하였습니다. (확인일: 2026-11-20)    
[Schema inference and evolution](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema)    
[Auto Loader options](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/options)
{: .notice--warning}

# 0. 이 글을 읽기 전에

일반적인 Delta [스키마 진화](/dataengineering/term-schema-evolution/)(`mergeSchema`)와 달리, **Auto Loader는 읽기 쪽 스키마**(`schemaLocation`에 저장된 추론 결과)를 **스트림이 어떻게 진화시킬지** 별도의 옵션으로 정합니다. 그 옵션이 `cloudFiles.schemaEvolutionMode`입니다.

# 1. 한 줄 정의

**`cloudFiles.schemaEvolutionMode`** 는 Auto Loader가 **새 컬럼을 발견했을 때 스키마를 어떻게 다룰지**(자동 추가, 실패, 무시, 구제)를 정하는 옵션입니다.

# 2. 다섯 가지 모드 (공식 문서)

| 모드 | 새 컬럼을 만났을 때 |
|---|---|
| **`addNewColumns`** (스키마를 주지 않으면 **기본값**) | 새 컬럼을 스키마에 **추가한 뒤 스트림이 `UnknownFieldException`으로 실패**. **재시작하면 갱신된 스키마로 이어서 처리**. **기존 컬럼의 타입은 진화하지 않음**. Lakeflow Jobs로 **자동 재시작** 구성 권장 |
| `addNewColumnsWithTypeWidening` | (**Public Preview**, DBR 16.4 이상) `addNewColumns`와 같고 **지원되는 타입 확장(int → long)** 도 수행. **지원하지 않는 변경(int → string)은 `_rescued_data`로** |
| **`rescue`** | **스키마를 절대 진화시키지 않음.** 스키마 변경으로 **스트림이 실패하지 않음.** 새 컬럼은 **모두 `_rescued_data`에 기록** |
| `failOnNewColumns` | 스트림이 **실패하고**, 제공한 스키마를 **갱신하거나 문제의 파일을 제거하기 전에는 재시작되지 않음.** 스키마 자동 갱신 안 됨 |
| `none` | 스키마를 진화시키지 않고 **새 컬럼은 무시**. **`rescuedDataColumn`을 설정하지 않으면 데이터를 구제하지도 않음.** 스트림은 실패하지 않음 |

- **스키마를 직접 제공하면 기본값은 `none`**입니다. `addNewColumns`는 **스키마를 직접 제공한 스트림에서는 허용되지 않고**, 스키마를 **스키마 힌트로** 제공할 때는 사용할 수 있습니다.
- **`addSchema`는 유효한 값이 아닙니다.** 새 컬럼을 스키마에 추가하는 모드는 `addNewColumns`입니다.

# 3. 모드를 고르는 기준

| 상황 | 모드 | 이유 | 비용 |
|---|---|---|---|
| 새 필드를 **자동으로 받아들이고 싶다** | `addNewColumns` | 스키마에 편입 | 스키마 변경 시 **1회 실패 → 재시작** 필요 (Jobs 자동 재시작) |
| 스키마 변경으로 **스트림이 멈추면 안 된다** | `rescue` | 실패 없이 계속, 새 컬럼은 `_rescued_data` | **수동 후속 처리** 필요, 스키마는 고정 |
| 스키마 변경을 **반드시 사람이 승인**해야 한다 | `failOnNewColumns` | 변경 시 멈춤 | 가용성 하락 |
| 새 컬럼은 **필요 없다** | `none` | 무시 | 데이터가 **유실**될 수 있음 (rescue 컬럼 미설정 시) |

# 4. 파티션 컬럼은 대상이 아니다

Auto Loader는 **파티션 컬럼을 스키마 진화에서 고려하지 않습니다.** 예를 들어 처음에 `event=click/date=2021-04-01/` 구조였다가 `hour=01/` 하위 디렉터리가 생겨도 `hour` 컬럼은 무시됩니다. 새 파티션 컬럼을 잡으려면 `cloudFiles.partitionColumns`에 `event,date,hour`처럼 지정합니다.

# 5. 새 컬럼을 정식으로 추가하려면 (`rescue` 모드에서)

- `rescue` 모드는 스키마를 진화시키지 않으므로, 새 컬럼을 정식 컬럼으로 만들려면 **`cloudFiles.schemaHints`** 로 시작 시점에 없던 컬럼을 **추론 스키마에 추가**할 수 있다고 문서가 안내합니다.

```python
.option("cloudFiles.schemaHints", "new_field STRING")
```

- Delta 테이블에 `ALTER TABLE ... ADD COLUMNS`만 하면 읽기 스키마까지 바뀌는지는 **문서로 확인하지 못했으며**, 직접 테스트가 필요합니다.

# 6. 일반 스키마 진화(`mergeSchema`)와의 차이

| | Auto Loader `schemaEvolutionMode` | Delta `mergeSchema` |
|---|---|---|
| 대상 | **읽기 스키마**(`schemaLocation`에 저장) | **쓰기 대상 Delta 테이블** 스키마 |
| 위치 | `readStream` 옵션 | 쓰기 옵션 |
| 목적 | 새 컬럼을 **읽을지/구제할지/실패할지** | 쓸 때 **테이블에 컬럼을 추가**할지 |

# 7. 자주 하는 오해

| 오해 | 실제 |
|---|---|
| "`addNewColumns`는 계속 실패한다" | **스키마 변경 시 1회 실패 후 재시작하면 진행** |
| "`addSchema`" | **없는 값** (`addNewColumns`) |
| "`rescue`는 스키마가 알아서 바뀐다" | **절대 진화하지 않음** |
| "`none`은 안전하다" | 새 컬럼이 **무시되고 데이터가 유실**될 수 있음 |
| "스키마를 직접 주면 `addNewColumns`" | 직접 주면 **기본값이 `none`**, `addNewColumns`는 허용되지 않음 |

# 8. 한 줄 정리

- 모드는 **`addNewColumns`(기본), `addNewColumnsWithTypeWidening`, `rescue`, `failOnNewColumns`, `none`** 다섯 가지.
- **자동 편입은 `addNewColumns`(1회 실패 후 재시작)**, **멈추지 않고 격리는 `rescue`(`_rescued_data`)**.

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 다섯 가지 모드와 기본값 | 공식 문서 | Schema inference and evolution, Auto Loader options (직접 테스트 아님) |
| type widening 모드는 Public Preview, DBR 16.4 이상 | 공식 문서 | Schema inference and evolution, Auto Loader options (직접 테스트 아님) |
| `ADD COLUMNS`만으로 읽기 스키마가 바뀌는지 | 확인하지 못함 | 문서에 서술 없음 (확인 필요) |

# 관련 용어
[_rescued_data](/dataengineering/term-rescued-data-column/), [스키마 진화(Schema evolution)](/dataengineering/term-schema-evolution/), [Auto Loader](/dataengineering/term-auto-loader/)

## 🔗 참고
- [Schema inference and evolution](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema)
- [Auto Loader options](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/options)
