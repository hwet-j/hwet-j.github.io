---
title: "[DE/Databricks] 클러스터 노드 타입 읽는 법 — m5d.4xlarge, Azure D16ds_v5와 선택 기준"
categories:
  - Databricks
permalink: /dataengineering/cluster-node-type-guide/
tags:
  - Cluster
  - EC2
  - Azure
  - Performance
toc: true
toc_sticky: true
last_modified_at: 2026-12-28
---

확인일: 2026-12-24    
[EC2 이름 규칙](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html) · [EC2 범용](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html) · [EC2 메모리 최적화](https://docs.aws.amazon.com/ec2/latest/instancetypes/mo.html) · [Azure VM 이름 규칙](https://learn.microsoft.com/en-us/azure/virtual-machines/vm-naming-conventions) · [Databricks 컴퓨트 모범 사례](https://docs.databricks.com/aws/en/compute/cluster-config-best-practices)
{: .notice--warning}

# 0. 먼저 결론

- 노드 이름은 **용도, 세대, 추가 기능, 크기**를 적은 것입니다.
- AWS와 Azure는 **이름 규칙도, 실제 하드웨어도 다릅니다.** vCPU와 메모리가 같아도 CPU, 디스크, 네트워크, 가격은 같지 않습니다.
- 처음에는 **범용으로 시작해 지표를 보고** 바꿉니다.

# 1. AWS 이름 읽기: `m5d.4xlarge`

```
m      5      d            .  4xlarge
계열    세대    추가 기능         크기
범용    5세대   로컬 디스크        16 vCPU
```

## 1-1. 계열 (첫 글자)

| 글자 | 뜻 | vCPU당 메모리(대표) |
|---|---|---|
| m | General purpose 범용 | 4GiB |
| c | Compute optimized CPU | 2GiB |
| r | Memory optimized 메모리 | 8GiB |
| i | Storage optimized 로컬 I/O | 크고 빠른 NVMe |
| d | Dense storage 대용량 디스크 | |
| t | Burstable 평소엔 낮게, 잠깐 높게 | |
| g, p | GPU | |

## 1-2. 추가 기능 (세대 뒤 글자)

| 글자 | 뜻 |
|---|---|
| d | **instance store 볼륨**(서버에 물리적으로 붙은 로컬 디스크) |
| g | AWS Graviton(ARM) 프로세서 |
| i | Intel 프로세서 |
| a | AMD 프로세서 |
| n | 네트워크·EBS 강화 |
| z | 높은 CPU 클럭 |
| e | 저장공간 또는 메모리 추가 |

`d`를 "SSD"라고만 기억하면 부족합니다. **인스턴스를 중지·종료하면 사라지는 임시 로컬 디스크**라는 점이 중요합니다. Spark의 셔플, spill, 디스크 캐시에 유리합니다.

## 1-3. 크기

| 크기 | vCPU | m 계열 메모리 |
|---|---|---|
| large | 2 | 8GiB |
| xlarge | 4 | 16GiB |
| 2xlarge | 8 | 32GiB |
| 4xlarge | 16 | 64GiB |
| 8xlarge | 32 | 128GiB |

vCPU는 물리 코어가 아닙니다. `m5d.4xlarge`는 **물리 코어 8개 × 스레드 2 = 16 vCPU**입니다. Graviton(`m6g`)은 vCPU 1개가 코어 1개입니다.

## 1-4. 예시 (4xlarge)

| 타입 | vCPU | 메모리 | CPU | 특징 |
|---|---|---|---|---|
| m5d.4xlarge | 16 | 64GiB | Intel Xeon 8175 | 범용 + NVMe 300GB × 2 |
| m6g.4xlarge | 16 | 64GiB | Graviton2 | ARM, 로컬 디스크 없음 |
| c6i.4xlarge | 16 | 32GiB | Intel Ice Lake | CPU 위주 |
| r6i.4xlarge | 16 | 128GiB | Intel Ice Lake | 메모리 위주 |
| i3.4xlarge | 16 | 122GiB | Intel Broadwell | 로컬 NVMe 위주 |

# 2. Azure 이름 읽기: `Standard_D16ds_v5`

```
Standard_  D     16        d              s                 _v5
           계열   vCPU 수    로컬 임시 디스크   Premium SSD 사용 가능   버전
```

| 글자 | 뜻 |
|---|---|
| D | 범용 |
| E | 메모리 최적화 |
| F | 컴퓨팅 최적화 |
| L | 스토리지 최적화 |
| N | GPU |
| a | AMD |
| p | ARM |
| d | 로컬 임시 디스크 있음 |
| s | Premium SSD 사용 가능 |
| l | 메모리 적음 |
| m | 메모리 많음 |

AWS와 다른 점이 두 가지입니다.

- **숫자가 바로 vCPU 수**입니다. (AWS는 `4xlarge` 같은 크기 이름)
- 세대가 **뒤의 `_v5`** 입니다. (AWS는 계열 바로 뒤)

`D`는 Azure에서는 **계열 이름(대문자)** 이고, 소문자 `d`는 **로컬 디스크**입니다. AWS의 `d` 계열(Dense storage)과도 다릅니다.

# 3. AWS와 Azure 비교 (16 vCPU)

| 용도 | AWS | 메모리 | Azure | 메모리 |
|---|---|---|---|---|
| 범용 + 로컬 디스크 | m5d.4xlarge | 64GiB | Standard_D16ds_v5 | 64GiB |
| 메모리 | r6id.4xlarge | 128GiB | Standard_E16ds_v5 | 128GiB |
| CPU | c6i.4xlarge | 32GiB | Standard_F16s_v2 | 32GiB |
| 로컬 I/O | i4i.4xlarge | 128GiB | Standard_L16s_v3 | 128GiB |

**대략의 대응일 뿐 같은 장비가 아닙니다.** 예를 들어 `m5d.4xlarge`는 NVMe 2 × 300GB이고 `D16ds_v5`의 임시 저장공간은 600GiB로 비슷해 보이지만 CPU 세대와 I/O 성능이 다릅니다. Azure는 같은 크기 이름이라도 여러 CPU 중 하나에서 돌 수 있습니다. 옮길 때는 **같은 작업을 돌려 시간과 비용을 재는 것**이 정확합니다. Databricks의 DBU 소모량도 타입마다 다릅니다.

# 4. 클러스터 크기의 뜻

| 항목 | 의미 |
|---|---|
| 전체 코어 수 | 동시에 도는 태스크 수의 상한 |
| 전체 메모리 | spill 전에 담을 수 있는 양 |
| 로컬 디스크 | 셔플, spill, 캐시 공간 |
| 노드 수 | 셔플이 네트워크를 타는 정도 |

`16코어 128GB × 2대`와 `4코어 32GB × 8대`는 총량이 같지만, 앞쪽은 셔플 중 네트워크 이동이 적고 뒤쪽은 한 대가 죽었을 때 영향이 작습니다.

```
동시 태스크 ≈ 워커 수 × 워커당 코어
태스크당 메모리 ≈ 익스큐터 실행 메모리 ÷ 그 익스큐터에서 동시에 도는 태스크 수
```

# 5. 상황별 선택

| 상황 | 출발점 | 이유 |
|---|---|---|
| 작업 특성을 아직 모름 | 범용(m, D) | 지표를 보고 조정 |
| 단순 적재·변환(조인 적음) | 작은 범용 또는 CPU형 | 메모리 요구가 낮음 |
| 큰 조인·집계 | 큰 노드를 **적게**, 메모리형(r, E) | 셔플 이동 감소, OOM 완화 |
| spill이 많음 | 메모리형, 로컬 디스크 있는 타입 | 메모리 확보와 빠른 spill |
| 같은 데이터를 반복 조회 | 로컬 NVMe(i, L, `d` 타입) | 디스크 캐시 |
| 혼자 탐색, 작은 데이터 | 싱글 노드 | 셔플 네트워크 없음 |
| 대용량 쓰기·병렬 처리 | 멀티 노드 | 워커로 분산 |
| 비용 절감, 중단 허용 | 워커에 spot | 회수 가능 |

**serverless**를 쓸 수 있는 작업이면 노드 선택 자체가 필요 없습니다. Databricks 문서는 새 작업 대부분에 serverless를 권합니다.

# 6. 지표로 바꾸기

| 관찰 | 해석 | 조치 |
|---|---|---|
| CPU 높고 메모리 여유 | CPU 부족 | CPU형, 워커 추가 |
| 메모리 높고 spill·OOM | 메모리 부족 | 메모리형, 파티션 늘리기 |
| CPU 낮고 시간이 긺 | I/O 대기, skew, 병렬 부족 | 타입보다 코드·데이터 확인 |
| 드라이버만 가득 | `collect` 등 드라이버 작업 | 코드 수정, 드라이버 타입 상향 |
| 태스크 하나만 오래 | skew | 노드를 키워도 효과 작음 |

# 7. 싱글 노드에서 드라이버가 종료된 사례

`m5d.4xlarge` 싱글 노드(DBR 16.4)에서 큰 테이블을 저장하다 드라이버가 종료된 적이 있습니다. `repartition`을 빼고 워커 2대의 멀티 노드로 바꿔 처리했습니다. 두 가지를 함께 바꿔서 어느 쪽이 결정적이었는지는 분리하지 못했습니다.

싱글 노드는 한 대의 16 vCPU·64GiB를 **드라이버와 작업이 함께** 씁니다. 큰 작업에서 여유가 적은 이유입니다.

# 8. 관련 용어

| 묶음 | 용어 |
|---|---|
| 노드의 자원 | [vCPU와 코어](/dataengineering/term-vcpu-core/), [Instance store와 EBS](/dataengineering/term-instance-store-ebs/) |
| 구매와 비용 | [Spot](/dataengineering/term-spot-instance/), [DBU](/dataengineering/term-dbu/), [Autoscaling](/dataengineering/term-autoscaling/) |
| 자원이 모자랄 때 | [Spill](/dataengineering/term-spill/), [OOM](/dataengineering/term-oom/), [Data Skew](/dataengineering/term-data-skew/) |

# 이 글의 근거

| 주장 | 근거 유형 | 내용 |
|---|---|---|
| 이름 규칙, 4xlarge 사양 | 공식 문서 | AWS Instance Types, Azure 이름 규칙과 크기 문서 |
| 작업별 크기 선택 | 공식 문서 + 일반 권고 | Databricks 모범 사례. 상황별 표의 일부는 일반 권고 |
| 싱글 노드 사례 | 직접 확인 | 당시 작업 경험. 원인을 분리한 실험은 아님 |

요금은 리전과 계약에 따라 달라 적지 않았습니다.
