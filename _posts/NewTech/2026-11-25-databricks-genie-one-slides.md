---
title:  "[기술동향/Databricks] Genie One Slides: 데이터로 슬라이드 덱 생성 (Beta)"
excerpt: "채팅에서 요청하면 차트·텍스트·발표자 노트가 포함된 슬라이드를 만들고 Databricks 안에서 편집·발표·공유하는 Artifacts 기능"

categories:
  - NewTech
tags:
  - [Tech Trends, Databricks, Genie One, Artifacts, Slides]

toc: true
toc_sticky: true
published: true
tech_vendor: Databricks
tech_status: Beta
permalink: /newtech/databricks-genie-one-slides/

date: 2026-11-25
last_modified_at: 2026-12-28
---

Databricks 공식 문서를 확인해 정리했습니다. (확인일: 2026-12-10, 문서 최종 수정 2026-11-06) 직접 테스트한 내용은 없습니다.    
[Slides in Genie One](https://docs.databricks.com/aws/en/genie-one/slides)
{: .notice--warning}

# 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | Genie One 채팅에 "슬라이드 만들어줘"라고 요청하면 데이터 기반 슬라이드 덱이 만들어지고, 워크스페이스에 artifact로 저장된다 |
| 상태 | **Beta** |
| 활성화 | 워크스페이스 관리자가 Previews 페이지에서 **Artifacts**를 켜야 함 (공식 문서) |
| 확인 위치 | My stuff, Discover에서 **Slides** 타입으로 표시 |
| 요금 | 문서에 별도 요금 언급 없음 |
| 확인일 | 2026-12-10 |

# 2. 왜 나왔나 (해결하려는 문제)

- 분석 결과를 발표 자료로 옮기려면 차트를 캡처해 슬라이드 도구에 붙이는 수작업이 필요하다.
- Genie One은 데이터를 아는 채팅에서 바로 덱을 만들고, 발표 중에도 슬라이드의 데이터에 질문(Ask Genie)할 수 있게 한다.

# 3. 핵심 개념·구성요소

- **Artifact**: Genie One이 만든 결과물(여기서는 슬라이드 덱)을 워크스페이스에 저장한 객체.
- **슬라이드 편집기**: 문구·레이아웃·차트를 직접 수정하는 Edit 모드. 슬라이드 순서 변경, 텍스트 상자·이미지·차트 삽입.
- **발표자 노트**: Presenter view에만 보이고 청중 화면에는 안 보인다.
- **Ask Genie**: 발표 중 슬라이드의 차트·숫자를 선택해 질문하면 그 슬라이드의 데이터로 답한다.

# 4. 동작 방식

1. Genie One 채팅에서 주제, 사용할 데이터, 청중을 적어 덱 생성을 요청한다.
2. 덱이 채팅에 나타나면 열어서 직접 편집하거나 같은 스레드에서 수정을 요청한다.
3. **Present**로 발표한다. Start from beginning과 Presenter view 중 선택한다.
4. **Share**로 사용자·그룹에 Can read/Can edit을 주거나 "워크스페이스 전체 조회"를 선택한다.

# 5. 기존 기술과 비교

| 항목 | 슬라이드 도구(PPT 등) | Genie One Slides |
|---|---|---|
| 데이터 연결 | 수동 복사 | 워크스페이스 데이터에서 생성 |
| 발표 중 질의 | 불가 | Ask Genie로 슬라이드 데이터 질의 |
| 공유 | 파일 전달 | Databricks 안에서 권한으로 공유 |
| 파일 내보내기 | 가능 | **PDF** 다운로드 가능. PPT 내보내기는 문서에서 찾지 못함 |

# 6. 장점과 한계·주의점

- 덱을 볼 수 있는 사람은 **스냅샷 데이터도 볼 수 있다**고 문서가 밝힌다. 공유 범위를 정할 때 데이터 노출 범위를 함께 본다.
- Beta이며 Artifacts를 Previews에서 켜야 한다.
- 덱은 케밥 메뉴의 **Download PDF**로 내려받을 수 있다. 슬라이드가 50장을 넘거나 라이브 데이터를 쓰는 덱은 받을 수 없다. PPT로 내보내는 기능은 문서에서 찾지 못했고, 사용해 본 바로도 없었다.

# 7. 도입 판단

- **적합한 경우**: 사내에서 Databricks 안에서만 리뷰·공유하는 분석 리포트, 데이터가 바뀔 때마다 덱을 다시 만드는 경우.
- **부적합한 경우**: 편집할 수 있는 PPT 파일 제출이 필요한 경우, 데이터 노출 범위를 엄격히 통제해야 하는 경우.
- **도입 전 확인할 것**: 관리자의 Artifacts 활성화, 공유 대상과 데이터 접근 권한, PDF만으로 충분한지.
- **의견(추정)**: Beta라 형식·기능이 바뀔 수 있으므로 중요한 발표 전에는 별도로 백업 자료를 둔다.

# 8. 시작하기 (공식 예제, 직접 실행 아님)

Genie One 채팅에서 다음처럼 요청한다. (공식 문서의 예)

```text
Using the samples.bakehouse sales data, create a slide deck for the leadership team
that reviews sales by country and by product.
```

덱은 Genie One의 Discover에서 Artifacts 또는 Slides 타입으로 찾는다.

# 9. 성숙도·로드맵 메모

- 문서 상단에 Beta 표기와 활성화 안내가 있다. 로드맵 정보는 확인하지 못했다.
- 11월 25일 기준: Workspace Previews(Beta)에서 Artifacts를 켜고, 자연어 요청으로 생성하며, Genie One > Discover > Artifacts 또는 Slides 필터에서 확인한다. 문서 설명과 같다.

# 10. 이 글의 근거

| # | 주장 | 근거 유형 | 근거 내용 |
|---|---|---|---|
| 1 | Beta, Previews에서 Artifacts 활성화 필요 | 공식 문서 | Slides in Genie One, 직접 테스트 아님 |
| 2 | 생성·편집·발표·Ask Genie·공유 방식 | 공식 문서 | 같은 페이지 |
| 3 | 덱 조회자는 스냅샷 데이터를 볼 수 있음 | 공식 문서 | Share a deck 절 |
| 4 | PDF 다운로드와 제한 | 공식 문서 | Artifacts in Genie One, 직접 테스트 아님 |
| 5 | PPT 내보내기 없음 | 사용해 본 경험 | 문서에서도 해당 기능을 찾지 못함 |

# 11. 한 줄 정리

Genie One Slides는 데이터에서 덱을 만들어 Databricks 안에서 편집·발표·공유하는 Beta 기능이며, 켜려면 관리자가 Artifacts를 활성화해야 하고 파일은 PDF로 받을 수 있다.
