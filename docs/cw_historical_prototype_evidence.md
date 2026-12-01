# Historical Prototype Evidence

[README](../README.md) › Engineering Case Study

**Source status:** Historical Prototype · Final Company Source Not Retained · Runtime Not Revalidated.

재직 당시 실제로 수행한 회사 프로젝트와, 이 저장소에 보존된 2022년 1월 초기 기술 검증 코드의 범위를 구분합니다.

![Project Scope & Code Evidence: 왼쪽은 2021–2022 실제 회사 프로젝트(HRNet, Active Learning, Katib Grid Search, Kubeflow Workflow, PV/PVC Integration, Auto-Labeling, Team Integration Test, Internal Demonstration, 최종 소스 미보유), 오른쪽은 2022-01 보존 프로토타입(KFP v1 DSL / ContainerOp, PVC Mount / VolumeOp, Compile / Upload / Run, Docker, Caltech101 / ResNet50, MNIST, 단일 task Workflow 9개, Component Specification 1개, 실행 미재검증). 공통 기술 연결점은 KFP, PV/PVC, ML Container Engineering](../assets/cw_project_scope_and_evidence.svg)

실제 수행한 회사 프로젝트와 현재 GitHub에 보존된 초기 기술 검증 코드의 범위 비교. 두 범위는 병렬로 비교한 것이며 인과 관계나 재현 관계를 나타내지 않습니다. [원본 크기로 보기](../assets/cw_project_scope_and_evidence.svg?raw=true)

## 1. 범위 구분

| 구분 | 실제 회사 프로젝트 | 보존된 초기 PoC |
|---|---|---|
| 시기 | 2021.11–2022.09 | 2022-01 |
| 성격 | 팀 사내 Pilot 프로젝트, 본인 역할은 ML Engineering | 초기 기술 검증 코드 |
| 범위 | HRNet 기반 Human Pose Estimation, Active Learning, Katib Grid Search, Kubeflow Workflow, PV/PVC 연동, Auto-Labeling, 팀 통합 테스트, 내부 시연 | KFP v1 DSL·ContainerOp, PVC 마운트·VolumeOp, 컴파일·업로드·실행, Docker, Caltech101·ResNet50, MNIST |
| 소스 | 최종 회사 소스 미보유 | 이 저장소에 보존 |
| 검증 | 당시 사내 Pilot 통합 테스트·내부 시연 완료 | 현재 환경에서 실행 미재검증 |

공통 기술 연결점은 KFP, PV/PVC, ML 컨테이너 엔지니어링입니다. 보존 코드가 최종 회사 시스템으로 어떻게 이어졌는지, 즉 두 범위 사이의 구체적인 코드 계보는 확인되지 않았습니다. 최종 회사 소스를 보유하지 않은 것은 해당 기능을 구현하지 않았다는 뜻이 아니며, 보존 코드는 회사 시스템의 전체 구현을 대표하지 않습니다.

## 2. 보존 코드

### KFP 파이프라인 — [`kubeflow/`](../kubeflow/)

| 파일 | 내용 |
|---|---|
| [`kfp_pipeline.py`](../kubeflow/kfp_pipeline.py) | ContainerOp 1개로 된 파이프라인 정의와 컴파일, `kfp.Client`로 업로드·Experiment 생성·Run 실행. 접속 주소와 profile namespace는 2026년에 자리표시자로 대체 |
| [`func_to_pipeline.py`](../kubeflow/func_to_pipeline.py) | `func_to_container_op`, `create_component_from_func` 등 컴포넌트 생성 방식 연습과 Python 클로저·callable 학습 메모 |
| [`component_from_text.py`](../kubeflow/component_from_text.py) | `load_component_from_text`로 텍스트 스펙에서 컴포넌트 생성 |
| [`onprem.py`](../kubeflow/onprem.py), [`mnt_train.py`](../kubeflow/mnt_train.py) | `onprem.mount_pvc()`로 기존 PVC 마운트 |
| [`volum_op.py`](../kubeflow/volum_op.py) | `dsl.VolumeOp`로 파이프라인 안에서 PVC 생성 |
| [`pvc_kube.py`](../kubeflow/pvc_kube.py) | 명령행 인자 처리 테스트 (PVC 관련 코드 없음) |

### PV/PVC 실험

`onprem.mount_pvc()`와 `VolumeOp` 실험, 마운트 경로 `/data` → `/app` → `/app/data` 변경 기록, `/app` 마운트 시 exit code 2 주석은 [Persistent Storage Troubleshooting 5절](cw_persistent_storage_troubleshooting.md#5-보존된-초기-poc-기록-2022-01)에 파일 위치와 함께 정리했습니다.

### Workflow YAML — [`yaml_prototype/`](../yaml_prototype/), [`yaml_working/`](../yaml_working/)

- Argo Workflow 9개: `yaml_prototype/`의 `pipeline`, `wo_volOp_onprem`, `just_reupload`, `mnt_app`, `mnt_app_data`와 `yaml_working/`의 `mnt_down_open`, `mnt_extract`, `mnt_verbose`, `mnt_train`. 각 Workflow는 컨테이너 task 1개로 된 개별 기술 검증용이며 Active Learning 통합 DAG가 아닙니다.
- KFP 컴포넌트 스펙 1개: [`yaml_prototype/trial.yaml`](../yaml_prototype/trial.yaml)
- KFP SDK 표기는 1.8.10, 컴파일 시각은 2022-01-10 ~ 2022-01-13입니다. 최종 회사 시스템의 SDK 버전과 같다고 단정하지 않습니다.

### Docker 이미지 소스

| 디렉터리 | 내용 |
|---|---|
| [`image_caltech101/`](../image_caltech101/) | Caltech101 다운로드·압축 해제와 ImageNet 사전학습 ResNet50 전이학습 (TensorFlow 2.4.1) |
| [`image_mnist/`](../image_mnist/) | MNIST 분류 학습. 외부 튜토리얼 코드 기반이며 출처는 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)에 있음 |
| [`image_logging/`](../image_logging/) | PVC 마운트 상태에서 외부 요청 결과를 기록하려던 테스트 (미완성) |

각 이미지는 Python 베이스 이미지에 소스를 복사하고 실행 스크립트를 기본 명령으로 실행하는 구조입니다. Workflow YAML이 참조하는 Docker 이미지의 현재 가용성과 내용은 확인하지 않았습니다.

## 3. Git 커밋 기록

| 시각 (KST) | 커밋 | 내용 |
|---|---|---|
| 2022-01-14 15:00 | `017b2e7` | "moved whole repo": `kubeflow/`, `yaml_prototype/`, `yaml_working/`, `image_logging/`, 학습 메모·연습 코드 등 28개 파일 추가 |
| 2022-01-14 15:30 | [`46b4d38`](https://github.com/estela-park/work_cwAI/commit/46b4d3846ba1df94d0884345f5e8eb3d4634349b) | "cleaning up the dir": `image_mnist/`, `kubeflow/component_from_text.py`, `kubeflow/volum_op.py` 추가, `kubeflow/onprem.py` 수정 |
| 2022-01-14 15:32 | [`af833be`](https://github.com/estela-park/work_cwAI/commit/af833be062ef72c9f4c19bd1f948aa9daa6d1ff4) | "still doing it": `image_caltech101/` 추가 |
| 2022-01-14 18:03 | [`fa33697`](https://github.com/estela-park/work_cwAI/commit/fa33697ce14880e730b1de99ee603cc2b68f22a9) | README 생성 |
| 2025-12-24 | — | README 수정 |

첫 커밋 메시지처럼 코드는 2022-01-14에 다른 위치에서 옮겨 올린 것입니다. 파일을 작성한 시점은 Workflow YAML의 컴파일 시각(2022-01-10 ~ 2022-01-13)을 참고할 수 있습니다. 외부 코드 출처 고지, 내부 접속 주소의 자리표시자 대체, README와 시각자료 정리는 2026년에 추가했습니다.

## 4. 한계

- 최종 회사 소스(HRNet, Katib, Active Learning, 서비스 연동)는 보유하지 않아 이 저장소에 포함하지 않았습니다.
- 보존 코드는 현재 환경에서 빌드·실행을 재검증하지 않았으며 원래 클러스터, 이미지, PV/PVC 정의 등의 전제가 필요합니다.
- 초기 PoC와 최종 회사 시스템 사이의 구체적인 코드 계보는 확인되지 않았습니다.

## 관련 문서

- [Persistent Storage Troubleshooting](cw_persistent_storage_troubleshooting.md)
- [Model Training & Hyperparameter Optimization](cw_model_training_and_hpo.md)
