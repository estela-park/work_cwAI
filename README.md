# cwAI — Active Learning MLOps Engineering

## Overview

2021.11–2022.09 써티웨어 재직 중 수행한 Active Learning 기반 MLOps 사내 Pilot 프로젝트의 ML Engineering 경험과 2022년 1월에 보존된 기술 검증 코드를 정리합니다. 보유 데이터 활용과 라벨링 비용 절감을 목표로 데이터 선별, 학습, 평가 및 자동 라벨링을 연결했습니다.

**Source status:** Historical Prototype · Final Company Source Not Retained · Runtime Not Revalidated.
아래 업무 설명은 실제 수행 업무에 대한 사후 정리이며, 현재 저장소의 코드는 최종 회사 시스템 전체가 아닙니다.

<p align="center">
  <a href="assets/cw_hero_active_learning_lifecycle_v2.mp4"><img src="assets/cw_hero_active_learning_lifecycle_v2.gif" width="800" alt="Active Learning 흐름을 보여주는 개념 애니메이션. 왼쪽 흐름도에서 점이 이동한다. Unlabeled data pool에서 Random sampling과 Oracle annotation을 거쳐 Labeled data가 만들어지고, Preprocess·Train과 Evaluate 뒤 평가 목표 미달이면 Uncertainty query와 Oracle annotation으로 다음 회차를 돌고, 목표 도달이면 Deploy, Auto-label inference, Oracle confirmation을 거쳐 Labeled data로 돌아간다. 가운데 Trained model은 회차마다 파일이 갱신·Reload되어 Uncertainty query와 Auto-label inference에 쓰이는 것으로 점선으로 연결되어 있고, Auto-label inference는 미라벨 데이터를 입력으로 받는다. 오른쪽 패널은 Sample & annotate, Train & evaluate, Query the next round, Auto-label 네 단계 중 현재 단계를 강조한다."></a>
</p>

*재직 당시 구현한 Active Learning 워크플로우를 2026년에 재구성한 설명용 애니메이션입니다. 실제 실행 화면이나 측정 결과가 아니며, 반복 횟수와 진행 속도는 설명을 위한 예시입니다.*

[MP4로 보기](assets/cw_hero_active_learning_lifecycle_v2.mp4) · [Active Learning 상세 흐름도](#active-learning-workflow)

## Featured Engineering Work

| 기술 과제 | 개인 기여 및 기술적 판단 |
|---|---|
| Active Learning | Streaming-based / Pool-based 비교, 기확보 데이터 특성을 고려한 Pool-based 선정 주도. Representativeness, Uncertainty, Expected Model Change 비교 후 Uncertainty-based Sampling 채택 및 회차별 Sampling Budget 결정·선별 로직 구현 |
| Human Pose Estimation | Occlusion 등 장애 요소에 대한 Keypoint Estimation의 강건성을 고려한 HRNet 선정, 사전학습 모델 Fine-tuning, Objective Function 후보별 실험 |
| Hyperparameter Optimization | Katib Grid Search로 최초 학습 전 설정 탐색, 반복 학습 중 확정 설정 유지 |
| ML Workflow | 전처리·학습·평가·추론 연계, Human-in-the-loop 반복 학습 및 평가 목표에 따른 Auto-Labeling 전환, 모델 파일 갱신·Reload |
| ML Infrastructure | 기존 Kubernetes 클러스터에 Kubeflow 설치, Docker 실행 환경 및 ML YAML 구성, 버전 호환성 검토, PV/PVC 연동 |
| Integration | 모델 입출력 형식 정의 및 ML 요청 실행·결과 반환, BE·FE·DB 담당자와 연동 및 통합 테스트, 기술 교육·인수인계 |

큰 프로젝트 방향은 회사가 설정했고 세부 ML 기술 선정은 팀 회의를 통해 확정했습니다. 클러스터 전체 구축과 BE 오케스트레이션은 개인 기여에 포함하지 않습니다.

## System Architecture

![Kubernetes 기반 Active Learning MLOps 시스템 아키텍처](assets/cw_ALOps_career_architecture_v2.svg)

데이터 선별, 모델 학습·평가·배포 및 자동 라벨링을 연계한 Active Learning 기반 MLOps 시스템. 파란색은 본인 담당 ML Engineering 영역입니다.

아키텍처는 재직 당시 구현 결과에 대한 사후 재구성입니다. 최종 회사 소스와 상세 API는 현재 보유하지 않습니다.

## Active Learning Workflow

![Active Learning Lifecycle: Unlabeled Data Pool에서 Random Sampling과 Oracle Annotation을 거쳐 Labeled Data가 만들어지고, Data Preprocessing, Training, Model Evaluation 후 평가 목표 미달 시 Uncertainty-based Query와 Sampling Budget에 따른 Oracle Annotation으로 다음 회차를 진행하며, 목표 도달 시 Model Deployment, 미라벨 데이터 Inference, Oracle Confirmation을 거쳐 Labeled Data로 반영되는 흐름도](assets/cw_active_learning_lifecycle.svg)

평가 목표에 따라 반복 학습과 자동 라벨링으로 분기하는 Human-in-the-loop Active Learning 흐름(사후 재구성). 학습된 모델 파일은 회차마다 갱신·Reload되어 Uncertainty-based Query에 쓰이고, 목표 도달 후에는 미라벨 데이터 Inference에 쓰입니다. 배포는 목표 도달 후에만 진행하며 매 회차 배포하지 않습니다. [원본 크기로 보기](assets/cw_active_learning_lifecycle.svg?raw=true)

1. Trigger → Unlabeled Data → Random Sampling → Oracle Annotation → Labeled Data.
2. Data Preprocessing → Training → Model Evaluation (최초 학습 전 Katib Grid Search).
3. 평가 목표 미달 시 Uncertainty-based Query → Oracle Annotation → 다음 학습 회차, 모델 파일 갱신·Reload.
4. 평가 목표 도달 시 모델 배포/Auto-Labeling 단계로 전환. Auto-Labeling 요청 → Inference → Oracle Confirmation(사람 검수) → Labeled Data.

Active Learning 전략, HRNet 선정, Objective Function 비교와 Katib Grid Search는 [Model Training & Hyperparameter Optimization](docs/cw_model_training_and_hpo.md)에 정리했습니다.

## Preserved Historical Prototypes

| Directory | 보존 범위 |
|---|---|
| [`kubeflow/`](kubeflow/) | KFP v1 Python DSL·ContainerOp, 컴파일·업로드·실행 API, PVC 마운트·VolumeOp 실험, 컴포넌트 생성 방식 연습 |
| [`image_caltech101/`](image_caltech101/) | Caltech101 다운로드·압축 해제 및 ResNet50 전이학습 컨테이너 실험 |
| [`image_mnist/`](image_mnist/) | MNIST 분류 학습 컨테이너 실험 (대응 Workflow 없음) |
| [`image_logging/`](image_logging/) | PVC 마운트 상태에서 외부 데이터 요청 결과를 기록하려던 테스트 컨테이너 (미완성) |
| [`yaml_prototype/`](yaml_prototype/) | 초기 Workflow 컴파일본, 마운트 경로 `/data` → `/app` → `/app/data` 변화 및 KFP 컴포넌트 스펙 |
| [`yaml_working/`](yaml_working/) | 다운로드·추출·경로 확인·학습을 각각 실행하는 개별 Workflow |
| `practice/`, `torch_practice/`, `py_lib/` | 학습 메모·연습 코드 및 유틸리티. 외부 코드 사본이 포함되어 있으며 출처는 [Third-party Code and Attribution](#third-party-code-and-attribution)에 적었습니다 |

Argo Workflow 9개와 KFP 컴포넌트 스펙 1개가 남아 있습니다. 각 Workflow는 컨테이너 task 1개로 된 개별 기술 검증용이며 최종 Active Learning 통합 DAG가 아닙니다. 보존 YAML의 KFP SDK 표기는 1.8.10입니다. 최종 회사 시스템의 SDK 버전과 동일하다고 단정하지 않습니다.

실제 회사 프로젝트와 보존 코드의 범위 비교, 디렉터리별 근거와 커밋 기록은 [Historical Prototype Evidence](docs/cw_historical_prototype_evidence.md)에 정리했습니다.

## Technical Troubleshooting

![Persistent Storage Architecture: Kubernetes 안의 ML 워크로드(Data Preprocessing, Training, Model Evaluation, Inference)가 Volume Mount 관계로 PVC에 연결되고, PVC가 Binding 관계로 Training Data, Labels, Model Files를 보관하는 PV에 연결된 개념도](assets/cw_persistent_storage_architecture.svg)

Active Learning 반복 학습에 필요한 ML 워크로드 간 데이터 공유 및 영속적 저장 환경 개념도. 컨테이너가 종료된 뒤에도 학습 데이터, 라벨, 모델 파일이 남아 다음 회차에서 다시 쓰입니다. 단일 그룹은 논리적 표현이며 실제 PV/PVC 수량, StorageClass, Access Mode, 스토리지 백엔드는 특정하지 않습니다. [원본 크기로 보기](assets/cw_persistent_storage_architecture.svg?raw=true)

PV/PVC 연동 시 컨테이너 실행 오류가 발생해 바인딩 조건, 볼륨 마운트 경로, KFP SDK 연동 방식 및 버전별 기술 사례를 검토했습니다. YAML 설정 변경과 반복 실행으로 회사 ML 실행 환경의 영속 저장소 연동 문제를 해결했습니다.

보존 프로토타입에도 마운트 경로 변경 및 실행 오류 주석이 남아 있지만, 최종 사내 오류의 정확한 원인이나 당시 실행 성공 로그는 확인할 수 없습니다.

검토 영역별 내용과 보존된 초기 PoC 기록은 [Persistent Storage Troubleshooting](docs/cw_persistent_storage_troubleshooting.md)에 정리했습니다.

## Project Outcome

팀과 사내 Pilot 통합 테스트 및 내부 시연을 완료했고 업무 인수인계 문서를 작성했습니다. 비용 절감은 프로젝트 목표이며 정량 성과나 상용 출시를 주장하지 않습니다.

## Third-party Code and Attribution

아래 파일은 외부 공개 코드의 사본·발췌 또는 유사성이 확인된 학습용 파일입니다. 독자 구현으로 제시하지 않으며, 확인된 원본의 라이선스와 저작권 고지를 유지합니다.

| 파일 | 원본 | 라이선스 |
|---|---|---|
| `practice/res50_tf.py` | TensorFlow `tensorflow/python/eager/benchmarks/resnet50/resnet50.py` (v2.4.0 비교본) | Apache-2.0 |
| `torch_practice/giou_torch.py` | facebookresearch/fvcore `fvcore/nn/giou_loss.py` | Apache-2.0 |
| `torch_practice/customdataset_torch.py`, `torch_practice/transform_torch.py` | pytorch/tutorials `beginner_source/data_loading_tutorial.py` | BSD-3-Clause |
| `torch_practice/resnet_torch.py` | aladdinpersson/Machine-Learning-Collection `ML/Pytorch/CNN_architectures/pytorch_resnet.py` (일부 유사) | MIT |
| `image_mnist/run.py` | TensorFlow Docs `site/en/tutorials/keras/classification.ipynb`의 모델·학습·평가 코드 (MNIST 데이터셋을 사용하도록 변경) | Apache-2.0 (노트북 일부 MIT 표기) |

`practice/res50_tf.py`의 기존 학습 메모에 기록된 Learning Loss for Active Learning / Loss prediction module 주석은 학습 메모이며, 이 파일에는 해당 모듈 구현이 포함되어 있지 않습니다.

비교한 원본 버전, 출처, 수정 사항, 저작권 고지 및 라이선스 전문은 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.

## Reproducibility

보존 코드는 2022년 초기 실험의 역사적 기록입니다. 현재 환경에서 빌드·실행을 재검증하지 않았고, 원래 클러스터 및 이미지, PV/PVC 정의 등의 전제가 필요합니다. 기존 환경 식별자에 접근하거나 과거 설정을 그대로 실행하지 마세요. 현재 트리의 내부 접속 주소와 프로필 namespace는 자리표시자로 대체했습니다. 과거 환경의 Docker 이미지 가용성은 확인되지 않았습니다.

실제 회사 프로젝트에서 구현한 HRNet·Katib·Active Learning·서비스 관련 최종 소스는 보유하고 있지 않아 이 저장소에 포함하지 않습니다. 저장소 전체의 재배포 라이선스를 임의로 부여하지 않습니다.
