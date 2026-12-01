# Model Training & Hyperparameter Optimization

[README](../README.md) › Engineering Case Study

Active Learning 전략, Human Pose Estimation 모델 선정, Objective Function 비교와 Katib 기반 하이퍼파라미터 탐색에서 내린 기술적 판단을 정리합니다. 재직 당시 수행한 업무의 사후 정리이며, 해당 학습 코드와 실험 기록은 이 저장소에 포함되어 있지 않습니다. 프로젝트 방향은 회사가 설정했고, 아래 세부 ML 기술 선정은 팀 회의를 통해 확정했습니다.

실제 탐색 변수, 탐색 범위, Trial 수, 목표 지표, 최적값과 성능 수치는 보존 자료로 확인되지 않아 기재하지 않습니다.

## 1. Active Learning 전략

| 판단 | 비교 대상 | 결정 |
|---|---|---|
| 데이터 처리 방식 | Streaming-based / Pool-based | 기확보 데이터의 처리 특성을 고려한 Pool-based 방식 선정 주도 |
| 샘플링 전략 | Representativeness / Uncertainty / Expected Model Change | Uncertainty-based Sampling 채택 |
| 회차별 선별 수 | 전체 데이터 규모와 통계적 기준 | 회차별 Sampling Budget 결정 및 데이터 선별 로직 구현 |

첫 회차는 Random Sampling으로 Annotation 대상을 고르고, 이후 회차는 학습된 모델을 사용한 Uncertainty-based Query로 선별합니다. 불확실성 점수의 구체적인 산출 방식과 평가 목표 수준은 기재하지 않습니다. 전체 흐름은 README의 [Active Learning Workflow](../README.md#active-learning-workflow)에 있습니다.

## 2. Human Pose Estimation 모델: HRNet

- Occlusion 등 장애 요소에 대한 Keypoint Estimation의 강건성을 고려해 모델을 비교하고 HRNet을 선정했습니다.
- 사전학습 모델을 기반으로 Fine-tuning하고 Active Learning 반복 학습에 적용했습니다.
- 회차마다 모델 파일을 갱신·Reload해 다음 회차의 Query에 사용하고, 목표 도달 후에는 미라벨 데이터 Inference에 사용했습니다.

비교한 모델 목록과 비교 수치는 보존 자료로 확인되지 않습니다.

## 3. Objective Function 후보 비교

Objective Function 후보별로 학습 실험을 진행하고 결과를 비교해 학습 전략을 선정했습니다. 후보 목록, 비교 지표와 결과 수치는 기재하지 않습니다.

## 4. Katib Grid Search

![Katib Hyperparameter Optimization: Katib Grid Search, Candidate Configurations, Training / Evaluation Comparison, Selected Hyperparameter Configuration으로 이어지는 초기 설정 흐름과, 선정된 설정이 AL Round 1, Round 2, … Round N에서 유지되는 관계를 나타낸 개념도](../assets/cw_katib_hpo_workflow.svg)

초기 Katib Grid Search로 학습 설정을 결정하고 이후 반복 학습에서 확정 설정을 유지한 학습 설정 전략(개념도). 그림의 격자와 후보 수는 개념 표현입니다. [원본 크기로 보기](../assets/cw_katib_hpo_workflow.svg?raw=true)

- 최초 학습 전에 Katib Grid Search로 후보 설정을 학습·평가해 비교하고 학습 설정을 확정했습니다.
- 이후 Active Learning 회차에서는 확정한 설정을 유지했으며, 회차마다 HPO를 다시 실행하지 않았습니다.
- 확정 설정을 반복 학습에 전달한 구체적인 방식은 확인되지 않아 자동 전달로 단정하지 않습니다.

## 5. 확인되지 않은 정보

- 하이퍼파라미터 이름, 탐색 범위, Trial 수, 목표 지표와 최적값
- 학습·평가 성능 수치, Active Learning 회차 수, Sampling Budget 수치
- 불확실성 점수 산출 방식과 평가 목표 수준의 구체적인 정의

최종 회사 소스를 보유하지 않은 것은 해당 기능을 구현하지 않았다는 뜻이 아닙니다.

## 관련 문서

- [Persistent Storage Troubleshooting](cw_persistent_storage_troubleshooting.md)
- [Historical Prototype Evidence](cw_historical_prototype_evidence.md)
