---
title:  "[DE/면접] Q10. S3와 EC2를 설명해 주세요"
layout: single
permalink: /dataengineering/interview-s3-ec2/

# 목록에 없는 페이지: URL을 알 때만 접근 (카테고리, 태그, 홈, 검색, 사이트맵, 피드 제외)
sitemap: false
search: false
noindex: true
hidden_category: interview
interview_order: 10
excerpt_text: "객체 스토리지와 가상 서버, 일관성, 구매 옵션, Databricks와의 관계"

author_profile: true
sidebar_main: true
toc: true
toc_sticky: true
comments: false
share: false
related: false
last_modified_at: 2026-12-24
---

공식 문서를 참고해 정리했습니다. (확인일: 2026-12-24)    
[Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) · [S3 성능](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html) · [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) · [Instance store](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)
{: .notice--warning}

# 한 줄로

**S3는 파일을 보관하는 창고, EC2는 일을 하는 컴퓨터**입니다.

# 1. S3

| 항목 | 내용 |
|---|---|
| 종류 | 객체 스토리지 |
| 단위 | **버킷** 안의 **객체**. 객체는 키(경로처럼 보이는 이름)로 식별 |
| 폴더 | 실제 폴더가 아니라 키의 접두사(prefix) |
| 일관성 | PUT·DELETE 후 **강한 read-after-write 일관성** |
| 내구성 | S3 Standard는 99.999999999%(11 nine) 내구성 설계, 99.99% 가용성 |
| 요청 성능 | 분할된 prefix당 PUT 계열 초당 3,500건 이상, 확장은 점진적(503 Slow Down 가능) |

내구성(잃지 않을 확률)과 가용성(접근할 수 있는 시간 비율)은 다릅니다.

## 스토리지 클래스

자주 안 쓰는 데이터는 Standard-IA, Glacier 계열로 옮겨 저장 비용을 줄입니다. 대신 꺼내는 비용과 시간이 듭니다. 수명 주기(lifecycle) 규칙으로 자동화합니다. Delta 테이블 파일은 임의로 아카이브하면 읽기가 실패할 수 있어 주의합니다. (일반적인 주의)

## 멀티파트 업로드

큰 객체는 나눠 올립니다. **최대 10,000 파트**, 파트는 5MiB~5GiB입니다. 파일 하나가 지나치게 크면 이 한도에 걸립니다. ([실제 사례](/dataengineering/databricks-s3-write-part-number-limit-maxrecordsperfile/))

# 2. EC2

| 항목 | 내용 |
|---|---|
| 종류 | 가상 서버 |
| 인스턴스 타입 | CPU·메모리·디스크·네트워크 조합. 범용(M), 컴퓨팅(C), 메모리(R) 등 |
| AMI | 서버를 만드는 이미지 |
| 보안 그룹 | 인스턴스의 가상 방화벽 |

## 디스크 두 종류

| 종류 | 특징 |
|---|---|
| EBS | 네트워크로 붙는 블록 스토리지, 인스턴스와 별개로 유지 가능 |
| Instance store | 호스트에 물리적으로 붙은 **임시** 디스크. 중지·종료하면 사라짐 (예: `m5d`의 NVMe) |

Spark의 셔플·spill 같은 임시 데이터에는 로컬 디스크가 유리하고, 보존해야 할 데이터는 S3에 둡니다.

## 구매 옵션

| 옵션 | 내용 |
|---|---|
| On-Demand | 쓴 만큼, 약정 없음 |
| Savings Plans / Reserved | 1~3년 약정 할인 |
| Spot | 여유 용량을 저렴하게, **회수 가능** |

# 3. Databricks에서의 관계

```
control plane (Databricks 계정)  : 화면, 작업 관리, 노트북
classic compute plane (내 AWS 계정): EC2로 만든 드라이버·워커
스토리지 (S3)                    : 테이블 데이터
```

serverless compute는 Databricks 쪽 계정에서 자원이 돕니다. 저장과 계산을 분리해 **데이터는 S3에 두고 필요할 때만 EC2를 띄웁니다.**

# 4. 답변 예시

> S3는 객체 스토리지로, 내구성이 높고 용량 제한 없이 데이터를 보관합니다. EC2는 가상 서버로 계산을 담당합니다. Databricks classic compute는 EC2로 클러스터를 만들고 데이터는 S3에 둡니다. 그래서 계산 자원을 필요할 때만 켜고 저장은 독립적으로 늘릴 수 있습니다.

# 5. 꼬리 질문

**Q. S3와 HDFS 차이는?** HDFS는 계산 노드의 디스크에 블록을 복제해 두고, S3는 계산과 분리된 객체 저장소입니다. 객체는 부분 수정이 안 되고 이름 바꾸기가 진짜 rename이 아닙니다.

**Q. S3 접근 권한은?** IAM 역할과 버킷 정책, Databricks에서는 Unity Catalog의 storage credential과 external location으로 관리합니다.

# 6. 스스로 점검

- instance store와 EBS의 차이를 말할 수 있나
- 내구성과 가용성을 구분할 수 있나

# 근거

| 구분 | 내용 |
|---|---|
| 공식 문서 | 위 링크의 문서 (직접 테스트 아님) |
| 일반적인 설명, 확인 필요로 표시한 부분 | 문서로 확인하지 못한 일반 지식 |
| 답변 예시 | 위 내용을 말하기 형식으로 바꾼 것 |

---

이전: [Q9. UDF가 느린 이유](/dataengineering/interview-udf/)    
다음: [Q11. 브로드캐스트 조인](/dataengineering/interview-broadcast-join/)
