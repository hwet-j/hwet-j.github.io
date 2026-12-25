---
title:  "[DE/면접] Q29. RAG를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-rag/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 29
excerpt_text: "검색·보강·생성, 문서 파이프라인, 파인튜닝과 비교, 틀린 답의 원인 나누기"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-25
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-25)    
[RAG on Databricks](https://docs.databricks.com/aws/en/agents/retrieval-augmented-generation) · [Unstructured data pipeline for RAG](https://docs.databricks.com/aws/en/agents/tutorials/ai-cookbook/quality-data-pipeline-rag) · [ai_parse_document](https://docs.databricks.com/aws/en/sql/language-manual/functions/ai_parse_document)
{: .notice--warning}

# 한 줄로

RAG는 LLM이 답하기 전에 **우리 자료에서 관련 내용을 찾아 함께 넣어 주는** 방식입니다. 데이터 엔지니어에게는 모델보다 **찾을 수 있는 상태로 문서를 준비하고 최신으로 유지하는 일**을 묻습니다.

# 1. 왜 필요한가

LLM은 회사 내부 문서를 모르고, 학습 이후의 일도 모릅니다. 시험으로 치면 RAG는 외워서 푸는 대신 **필요한 쪽을 펴 놓고 푸는 오픈북**입니다.

| 단계 | 하는 일 |
|---|---|
| Retrieval 검색 | 질문과 관련된 문서 조각을 찾음 |
| Augmentation 보강 | 질문과 조각을 합쳐 프롬프트를 만듦 |
| Generation 생성 | LLM이 그 내용을 근거로 답함 |

장점은 내부 지식 사용, 최신 정보 반영, **출처 표시**, 사용자 권한에 맞춘 검색입니다.

# 2. 전체 구조

```
[미리 준비]  문서 → 파싱 → 정리·중복 제거 → 조각내기 → 임베딩 → 검색 인덱스
[질문 시]    질문 → 임베딩 → 검색(권한 필터) → 재정렬 → LLM → 답 + 출처
```

위쪽이 데이터 엔지니어의 영역입니다. 파이프라인으로 보면 익숙한 문제입니다.

| 익숙한 문제 | RAG에서는 |
|---|---|
| 증분 처리 | 바뀐 문서만 다시 조각내고 임베딩 |
| 삭제 반영 | 폐기된 규정이 계속 검색되지 않게 제거 |
| 중복 | 같은 문서의 여러 버전이 섞여 상충하는 답 |
| 품질 검사 | 빈 조각, 깨진 표, 글자 인식 오류 |
| 권한 | 볼 수 없는 문서가 답에 섞이지 않게 |

# 3. Databricks에서의 예

```sql
-- 1) 파일을 구조화된 내용으로
CREATE TABLE main.docs.parsed AS
SELECT path, modificationTime, ai_parse_document(content) AS doc
FROM read_files('/Volumes/main/docs/raw', format => 'binaryFile');
```

그다음 조각 테이블을 만들고 **AI Search**(이전 이름 Vector Search) 인덱스를 연결합니다. 인덱스는 원본 테이블의 변경을 따라 동기화할 수 있습니다.

조각 테이블에는 본문 외에 다음을 함께 둡니다.

| 컬럼 | 쓰임 |
|---|---|
| `chunk_id`, `doc_id` | 갱신·삭제할 대상 찾기 |
| `title`, `section`, `url` | 출처 표시, 검색 품질 |
| `updated_at`, `version` | 최신 문서만 쓰기 |
| `allowed_group` | 권한 필터 |
| `embedding_model` | 모델을 바꿀 때 구분 |

# 4. RAG, 파인튜닝, 긴 프롬프트

| 방법 | 알맞은 때 |
|---|---|
| 프롬프트에 전부 넣기 | 문서가 적고 자주 안 바뀜 |
| RAG | 문서가 많거나 자주 바뀜, 출처와 권한이 필요 |
| 파인튜닝 | 지식보다 **말투·형식·특정 작업 방식**을 익히게 할 때 |
| SQL 조회 | "지난달 매출"처럼 정확한 집계가 필요할 때 |

숫자 집계를 문서 검색으로 풀면 틀리기 쉽습니다. 이 구분을 말하면 좋은 답이 됩니다.

# 5. 답이 틀렸을 때 나눠 보기

| 확인 | 원인 | 고칠 곳 |
|---|---|---|
| 정답 문서가 자료에 있나 | 없음 | 수집 |
| 그 내용이 조각에 제대로 있나 | 표가 깨짐, 중간에 잘림 | 파싱, 조각내기 |
| 검색 결과에 나왔나 | 안 나옴 | 임베딩, 하이브리드 검색, 필터 |
| 나왔는데 답이 틀렸나 | 무시하거나 지어냄 | 프롬프트, 모델 |

# 6. 답변 예시

> RAG는 질문과 관련된 내부 문서를 찾아 LLM에 함께 넣는 방식입니다. 저는 준비 과정이 품질을 좌우한다고 봅니다. 문서를 파싱해 제목과 섹션을 살려 조각내고, 문서 ID와 수정 시각, 접근 그룹을 함께 저장합니다. 바뀐 문서만 다시 처리하고 삭제도 반영합니다. 답이 틀리면 바로 모델을 바꾸지 않고, 정답 조각이 검색됐는지부터 확인합니다.

# 7. 꼬리 질문

**Q. RAG를 쓰면 지어내는 답이 없어지나?** 줄지만 없어지지 않습니다. 검색된 내용이 틀렸거나 부족할 수 있고, 모델이 무시할 수도 있습니다. 근거가 없으면 모른다고 답하게 하고 따로 [평가](/dataengineering/interview-llm-evaluation/)합니다.

**Q. 문서가 바뀌면 언제 반영되나?** 요구되는 최신성에 따라 정합니다. 수집부터 인덱스 반영까지의 지연을 지표로 봅니다.

**Q. 임베딩 모델을 바꾸면?** 서로 다른 모델의 벡터는 비교할 수 없어 전체를 다시 만들어야 합니다. 새 인덱스를 옆에 만들고 평가한 뒤 바꿉니다.

# 8. 스스로 점검

- 답이 틀렸을 때 검색 문제인지 생성 문제인지 구분할 수 있나
- 폐기된 문서가 인덱스에서 사라지는 과정을 설명할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q28. 경험 질문은 어떻게 준비합니까 (3~7년차)](/dataengineering/interview-experience-questions/)    
다음: [Q30. 임베딩과 벡터 검색](/dataengineering/interview-embedding-vector-search/)
