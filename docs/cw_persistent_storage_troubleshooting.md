# Persistent Storage Troubleshooting

[README](../README.md) › Engineering Case Study

Kubeflow 기반 Active Learning 워크플로우에서 PV/PVC 연동 중 발생한 ML 컨테이너 실행 오류를 해결한 과정을 정리합니다. 1–4절은 재직 당시 실제 업무의 사후 요약이고, 5절은 GitHub에 별도로 남아 있는 2022년 1월 초기 PoC 기록입니다. 두 기록을 같은 사건으로 단정하지 않습니다.

![PV/PVC Troubleshooting Process: 위쪽은 Container Execution Failure에서 PV/PVC 바인딩 조건, 볼륨 마운트 경로, KFP SDK PVC 연동, 버전 호환성, 기술 사례의 다섯 가지 검토 영역을 병렬로 조사하고, YAML 설정 변경과 반복 실행 검증을 거쳐 Persistent Storage Integration Resolved에 이르는 과정. 아래쪽은 구분선 아래의 2022-01 초기 PoC 기록(KFP v1 SDK 1.8.10 표기, onprem.mount_pvc(), VolumeOp, 마운트 경로 변경 /data → /app → /app/data, /app에서 exit code 2 주석)](../assets/cw_pv_pvc_troubleshooting.svg)

실제 PV/PVC 연동 문제 해결 과정의 사후 요약과, 이와 별도로 남은 초기 PoC 검증 기록. 다섯 가지 검토 영역은 병렬로 검토한 영역이며 고정된 순서가 아닙니다. [원본 크기로 보기](../assets/cw_pv_pvc_troubleshooting.svg?raw=true)

## 1. 배경: 데이터 공유와 영속성

Active Learning은 Annotation, 전처리, 학습, 평가와 다음 회차 데이터 선별을 반복합니다. Kubeflow 워크플로우에서 각 단계는 별도 컨테이너로 실행되고, 작업이 끝나면 컨테이너가 종료됩니다. 그래서 다음 조건을 만족하는 저장소가 필요했습니다.

- 전처리, 학습, 평가, 추론 등 독립된 ML 워크로드가 학습 데이터, 라벨, 모델 파일을 함께 사용
- 컨테이너가 종료된 뒤에도 데이터가 남아 다음 Active Learning 회차에서 재사용
- 회차마다 갱신되는 모델 파일을 다음 단계에서 Reload

이를 위해 컨테이너 수명과 분리된 PV/PVC를 구성했습니다. 구성 개념도는 README의 [Technical Troubleshooting](../README.md#technical-troubleshooting)에 있습니다.

## 2. 문제

PV/PVC 연동 과정에서 ML 컨테이너가 정상적으로 실행되지 않았고, 오류 로그만으로는 원인을 특정하기 어려웠습니다. 당시 오류 메시지, 실제 원인, 수정한 YAML 필드와 실행 로그는 보유하고 있지 않아 이 문서에서 재구성하지 않습니다.

## 3. 검토 영역

원인 범위를 좁히기 위해 아래 영역을 병렬로 검토했습니다. '검토 관점'은 각 영역에서 확인하는 내용에 대한 설명이며, 이 중 어느 항목이 실제 원인이었는지는 기록으로 확인되지 않습니다.

| 검토 영역 | 검토 관점 |
|---|---|
| PV/PVC 바인딩 조건 | PV와 PVC가 생성되어 서로 바인딩되었는지, 워크로드가 참조하는 PVC가 실제 리소스와 일치하는지 |
| 볼륨 마운트 경로 | 컨테이너 안의 마운트 경로가 코드의 데이터 입출력 경로 및 이미지 구조와 맞는지 |
| KFP SDK의 PVC 연동 방식 | 기존 PVC를 마운트하는 방식과 파이프라인에서 볼륨을 생성하는 방식의 차이, 컴파일된 Workflow YAML에 반영된 결과 |
| 버전 호환성 | Kubeflow, KFP SDK, Kubernetes 등 오픈소스 구성 요소의 버전 간 동작 차이 |
| 기술 사례 | 버전별 이슈와 해결 사례 조사 |

이후 YAML 설정을 변경하고 반복 실행으로 검증해 스토리지 연동 문제를 해결했습니다.

## 4. 결과

- 회사 ML 실행 환경의 영속 저장소 연동 문제 해결
- ML 워크로드 간 학습 데이터, 라벨, 모델 파일 공유 및 영속적 저장 환경 구축
- 이 환경에서 Active Learning 반복 학습과 회차별 모델 파일 갱신·Reload 흐름 구성

정량 지표나 처리 성능 수치는 주장하지 않습니다.

## 5. 보존된 초기 PoC 기록 (2022-01)

2022년 1월 초기 기술 검증 코드에 남아 있는 PV/PVC 관련 기록입니다. 회사 시스템에서 발생한 오류와 같은 사건이라고 단정하지 않으며, 현재 환경에서 다시 실행해 검증하지 않았습니다.

| 기록 | 내용 | 파일 |
|---|---|---|
| KFP v1 SDK | 컴파일된 Workflow YAML의 SDK 표기 1.8.10, 컴파일 시각 2022-01-10 ~ 2022-01-13 | [`yaml_prototype/`](../yaml_prototype/), [`yaml_working/`](../yaml_working/) |
| 기존 PVC 마운트 | `onprem.mount_pvc()`로 기존 PVC를 `/app/data`에 마운트. "PV와 PVC가 YAML로 정의·생성·바인딩되어야 동작하고, PVC 이름을 정확히 넘기고 namespace도 맞아야 한다"는 영문 주석이 남아 있음 | [`kubeflow/onprem.py` L12–14](../kubeflow/onprem.py#L12-L14) |
| 파이프라인 내 볼륨 생성 | `dsl.VolumeOp`로 PVC를 생성하고 `/data`에 마운트하는 실험 | [`kubeflow/volum_op.py` L11–25](../kubeflow/volum_op.py#L11-L25) |
| 마운트 경로 변경 | 같은 날 컴파일된 YAML에서 컴파일 시각 순서로 `/data` → `/app` → `/app/data` | [`wo_volOp_onprem.yaml`](../yaml_prototype/wo_volOp_onprem.yaml#L16) · [`mnt_app.yaml`](../yaml_prototype/mnt_app.yaml#L16) · [`mnt_app_data.yaml`](../yaml_prototype/mnt_app_data.yaml#L16) |
| 실행 오류 주석 | `/app`에 마운트했을 때 exit code 2로 종료되었다는 주석. 원인은 기록되어 있지 않음 | [`kubeflow/mnt_train.py` L12–14](../kubeflow/mnt_train.py#L12-L14) |
| 이후 Workflow | `yaml_working/`의 Workflow 4개는 모두 `/app/data`에 마운트 | [`yaml_working/`](../yaml_working/) |

보존 코드 전체의 범위는 [Historical Prototype Evidence](cw_historical_prototype_evidence.md)에 정리했습니다.

## 6. 확인되지 않은 정보

- 회사 시스템의 실제 PV/PVC 수량, StorageClass, Access Mode, 스토리지 백엔드, 동시 쓰기 방식
- 실제 오류 메시지, 근본 원인, 변경한 YAML 필드와 실행 로그
- 초기 PoC 코드와 최종 회사 시스템 사이의 구체적인 코드 계보

## 관련 문서

- [Model Training & Hyperparameter Optimization](cw_model_training_and_hpo.md)
- [Historical Prototype Evidence](cw_historical_prototype_evidence.md)
