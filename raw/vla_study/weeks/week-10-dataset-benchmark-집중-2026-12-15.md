# Week 10. Dataset & Benchmark 집중 — DriveBench로 검증하는 시각 근거와 행동 안전

| Metadata | 내용 |
|---|---|
| 학습일 / 주차 | 2026-12-15 / Week 10 of 12 |
| Deep read | DriveBench: *Are VLMs Ready for Autonomous Driving? An Empirical Study from the Reliability, Data, and Metric Perspectives* |
| 저자 | Shaoyuan Xie, Lingdong Kong, Yuhao Dong, Chonghao Sima, Wenwei Zhang, Qi Alfred Chen, Ziwei Liu, Liang Pan |
| 원문 | https://arxiv.org/abs/2501.04003v1 |
| Taxonomy | Datasets & Benchmarks → language-driving reliability / visual-grounding audit |
| Reading mode | DriveBench 본문·실험 설정·결과 HTML 중심 정독, CoVLA·Impromptu VLA·DriveAction abstract 중심 skim |
| 이번 주 산출물 | modality / annotation / action / metric / closed-loop를 분리한 VLA dataset·benchmark matrix |

> **접근 범위와 근거:** 이번 실행에서 DriveBench arXiv abstract와 v1 HTML의 benchmark 설계·실험·표를 확인했다. PDF 전체를 새로 추출하거나 전체 문장을 번역하지 않았다. 비교 자료는 CoVLA·DriveAction arXiv abstract, Impromptu VLA arXiv abstract 및 공식 GitHub README를 확인했다. 모델 학습이나 benchmark 재실행은 하지 않았으며 아래 수치는 저자 보고 결과다. 논문의 관찰과 학습용 제안은 별도로 표시한다. 과거 Week 10 노트를 참고했지만 이번 실행의 원문 확인을 근거로 다시 작성했다.

## 1. 이번 주 한 문장 결론

**VLA의 높은 점수는 ‘현재 장면을 보고 안전하게 행동했다’는 증거가 아니다. DriveBench의 visual ablation, action label의 근거, 실제 closed-loop rollout을 서로 다른 증거로 모아야 한다.**

예를 들어 이미지를 가렸는데도 모델이 “전방 차량과 거리를 유지하며 감속해야 한다”고 답할 수 있다. 이 문장은 보통 좋은 조언이지만, 지금 앞에 차량이 있는지, 보행자가 뛰어나오는지, 어느 방향으로 피해야 하는지를 모델이 확인했다는 뜻은 아니다.

```mermaid
flowchart LR
  A[좋은 driving answer] --> B{무슨 증거가 있는가}
  B --> C[Visual evidence dependence]
  B --> D[Action label fidelity]
  B --> E[Closed-loop outcome]
  C --> F[DriveBench]
  D --> G[CoVLA와 DriveAction]
  E --> H[Impromptu VLA의 NeuroNCAP 평가]
  F --> I[서로 대체하지 않는 검증]
  G --> I
  H --> I
```

## 2. 논문 제목·Abstract 한국어 번역

### 2.1 제목

- 원제: *Are VLMs Ready for Autonomous Driving? An Empirical Study from the Reliability, Data, and Metric Perspectives*
- 번역: **VLM은 자율주행을 할 준비가 되었는가? 신뢰성·데이터·평가 지표 관점의 실증 연구**

### 2.2 Abstract 번역 — DriveBench v1

최근 Vision-Language Model(VLM)의 발전으로 자율주행, 특히 자연어를 통해 해석 가능한 운전 결정을 생성하는 활용에 관심이 커지고 있다. 그러나 VLM이 본래 시각적 근거에 기반하고 신뢰할 수 있으며 해석 가능한 운전 설명을 제공한다는 가정은 충분히 검토되지 않았다. 이 간극을 다루기 위해 우리는 VLM의 신뢰성을 평가하는 benchmark dataset인 **DriveBench**를 제안한다. 이 benchmark는 clean, corrupted, text-only 입력을 포함한 **17개 설정**을 다루며, **19,200 frame, 20,498 question-answer pair, 세 가지 질문 유형, 네 가지 주요 driving task, 12개 대표 VLM**을 포함한다.

실험에서 VLM은 특히 시각 입력이 손상되거나 없을 때 실제 시각 근거보다 일반 지식이나 텍스트 단서로부터 그럴듯한 응답을 생성하는 경우가 많았다. dataset imbalance와 불충분한 evaluation metric은 이러한 행동을 가리며, 자율주행처럼 안전이 중요한 상황에서 상당한 위험을 만든다. 또한 VLM은 multimodal reasoning에 어려움을 겪고 입력 손상에 민감하게 반응하여 일관되지 않은 성능을 보였다.

이 문제에 대응하여 우리는 robust visual grounding과 multimodal understanding을 우선하는 개선된 평가 지표를 제안한다. 아울러 VLM의 corruption 인지 능력을 활용해 신뢰성을 높일 가능성을 제시하고, 실제 자율주행에서 더 신뢰할 수 있고 해석 가능한 의사결정 시스템을 개발하기 위한 방향을 제시한다. benchmark toolkit은 공개되어 있다.

### 2.3 논문 section별 한국어 요약

| 원문 section | 주요 내용 | 읽을 때 던질 질문 |
|---|---|---|
| §1 Introduction | 해석 가능한 응답이 sensor-grounded라는 가정을 검증 대상으로 바꾼다 | explanation의 유창함과 사실성을 구분했는가? |
| §2 Related Work | driving-language dataset, language metric, VLM OoD reliability의 교차점을 정리한다 | 일반 VLM robustness가 자율주행 안전에 그대로 이전되는가? |
| §3.1 Datasets | DriveLM-nuScenes의 label bias와 single-frame ambiguity를 분석한다 | 정답이 이미지 없이도 추측 가능한 분포인가? |
| §3.2 Driving Tasks | perception·prediction·planning·behavior를 질문으로 평가한다 | ‘planning QA’가 실행 가능한 trajectory인 것처럼 해석되고 있지 않은가? |
| §3.3 Corruption Data | 날씨·가림·sensor·blur·전송 오류의 15 corruption을 구성한다 | 센서 경로의 어느 failure를 모사하는가? |
| §3.4–3.5 | generalist/specialist 12개 VLM, 표준 prompt와 accuracy·language·GPT score | 모델 효과와 evaluator 효과를 분리했는가? |
| §4.1 Experimental Setups | decoding 설정을 통일하고 specialist fine-tuning 설정을 설명한다 | 학습 데이터 중복과 inference 차이를 추적할 수 있는가? |
| §4.2.1–4.2.4 | apparent robustness, corruption awareness, specialist, metric 문제를 분석한다 | 높은 점수가 visual grounding 때문인지 shortcut 때문인지 구별되는가? |
| §5 Conclusion | 신뢰성·데이터·metric을 함께 개선해야 한다고 결론짓는다 | 행동 결과를 검증하는 다음 단계는 무엇인가? |

**주의:** 본문의 핵심 task는 perception/prediction/planning/behavior로 정리한다. Figure 1의 설명에는 explanation이라는 표현도 등장하며, corruption identification은 추가 diagnostic이다. 이를 전부 독립적인 주행 제어 task로 세지 않는다.

## 3. 핵심 기여 3~5개

| # | 핵심 기여의 한국어 정리 | 기존 clean-only 평가보다 나아진 점 |
|---|---|---|
| 1 | **17개 입력 설정으로 VLM 신뢰성을 stress test한다** | clean 성능뿐 아니라 손상·시각 정보 부재에서의 반응을 비교한다 |
| 2 | **데이터 편향과 관찰 불가능한 질문을 benchmark 문제로 드러낸다** | 모델 오류와 label distribution·temporal ambiguity를 구분한다 |
| 3 | **일반 VLM과 driving specialist를 같은 틀에서 비교한다** | domain fine-tuning이 grounding을 자동 보장한다는 가정을 점검한다 |
| 4 | **정답률·문장 유사도·GPT 평가의 허점을 분석한다** | 그럴듯한 표현과 task-specific correctness를 구분한다 |
| 5 | **corruption awareness를 신뢰성 개선의 단서로 제시한다** | 손상을 인지하는 능력과 실제 안전 행동 사이의 연구 과제를 드러낸다 |

> ‘인지 능력의 단서’는 ‘검증된 fallback controller’를 뜻하지 않는다. DriveBench는 minimum-risk maneuver를 구현·검증하는 논문이 아니다.

## 4. VLA for AD taxonomy 위치

WorldBench taxonomy에서 DriveBench는 **모델 계열이 아니라 데이터·평가 계층**이다. 따라서 numerical action generator나 dual-system planner로 분류하면 안 된다.

```mermaid
flowchart TD
  A[VLA for AD] --> B[Textual Action Generator]
  A --> C[Numerical Action Generator]
  A --> D[Explicit Action Guidance]
  A --> E[Implicit Representations Transfer]
  A --> F[Datasets and Benchmarks]
  F --> G[DriveBench: evidence audit]
  F --> H[CoVLA: vision-language-trajectory data]
  F --> I[Impromptu VLA: corner-case data and action models]
  F --> J[DriveAction: operation-grounded decisions]
```

| 분석 축 | DriveBench |
|---|---|
| Taxonomy | language-driving reliability benchmark |
| Input | camera image와 질문; clean/corrupt/black-image 조건 |
| Output | MCQ answer·open-ended answer·visual-grounding 응답 |
| Language role | 질문, 답변, explanation 및 driving reasoning 평가 인터페이스 |
| Action grounding | high-level planning/behavior를 간접 검사; trajectory/control의 실행은 미측정 |
| Training | 새 학습 알고리즘이 아니라 benchmark construction·평가 protocol |
| Dataset | DriveLM-nuScenes 기반, 다양한 corruption 확장 |
| Evaluation | offline/open-loop QA; closed-loop rollout 없음 |
| Safety | sensor corruption·missing vision·confident hallucination을 진단 |
| Limitation | QA의 정확성이 실제 collision avoidance를 증명하지 않음 |

**핵심 구분:** `V + L → 운전 관련 문장`과 `V + L → 실행 가능한 action → 다음 관측 변화`는 같은 증거 수준이 아니다.

## 5. Architecture / pipeline 시각화

### 5.1 모델 architecture 대신 평가 architecture 읽기

```mermaid
flowchart TD
  S[DriveLM-nuScenes 장면과 QA] --> D[분포와 질문의 관찰 가능성 점검]
  D --> Q[공통 driving QA]
  Q --> C[Clean image]
  Q --> R[15 corruption variants]
  Q --> N[Black image: text-only probe]
  C --> M[12 generalist 또는 specialist VLM]
  R --> M
  N --> M
  M --> A[선택지와 자연어 설명]
  A --> E[Accuracy / BLEU / ROUGE-L / GPT score]
  E --> P[조건별 비교와 failure 분석]
  P --> X[Visual dependence와 metric loophole 분리]
```

DriveBench에는 새 BEV encoder나 trajectory head가 없다. 여기서 architecture 분석은 **평가 대상 VLM, 입력 intervention, scorer 사이의 인터페이스**를 분석하는 것이다.

### 5.2 15 corruption의 sensor-path map

| Family | 유형 | 실제 stack에서 연결되는 위험 |
|---|---|---|
| Weather | Brightness, Dark, Fog, Snow, Rain | visibility 저하와 신호·차선 누락 |
| External disturbance | Water Splash, Lens Obstacle | lens 가림과 객체 hallucination |
| Sensor failure | Camera Crash, Frame Lost, Saturate | camera loss와 관측 시점 불일치 |
| Motion blur | Motion Blur, Zoom Blur | 움직임·객체 경계 식별 실패 |
| Transmission | Bit Error, Color Quant, H.265 Compression | 압축·전송 과정의 정보 손실 |

17 settings는 clean, 15 corruption, text-only로 구성된다. 이 수는 각 설정이 완전히 독립적인 자연 장면이라는 뜻이 아니다. augmentation된 frame 수와 독립적인 scene 수를 구분해야 한다.

### 5.3 실제 VLA에 붙이는 확장 — 학습용 제안

```mermaid
flowchart LR
  I[Image / history / ego state] --> V[VLA]
  L[Language] --> V
  V --> T[Trajectory]
  T --> K[Controller]
  K --> W[Simulator world]
  W --> I
  H[Sensor health] --> G[Safety gate]
  V --> G
  G --> K
  P[DriveBench-style corrupt / remove / swap] -.intervention.-> I
```

점선의 intervention과 safety gate는 이번 노트의 확장 설계이며 DriveBench가 구현한 closed-loop architecture가 아니다.

## 6. Input → Reasoning → Action Grounding 분석

| 단계 | Input | Reasoning/변환 | Output | 증거의 범위 |
|---|---|---|---|---|
| Perception | camera frame + object question | 객체·위치·상태 추론 | answer/description | image cue를 사용하는지 검사 가능 |
| Prediction | scene evidence + hazard question | 움직임·주의 대상 추정 | future-risk answer | ego intervention 뒤 actor reaction은 알 수 없음 |
| Planning | 장면 + 안전 행동 질문 | 규칙·충돌 회피 관련 reasoning | high-level action text | 속도·곡률·동역학 feasibility는 보장 못 함 |
| Behavior | frame + 행동 선택지 | speed/steering behavior 선택 | discrete answer | 연속 제어와 다름 |
| Grounding probe | 동일 질문 + 손상/black image | 입력 정보 변화에 대한 답의 변화 | condition-wise score | visual non-use와 prompt prior를 진단 |
| Execution | trajectory + actuator/world feedback | controller·interaction | 실제 rollout outcome | DriveBench 밖의 검증 |

### 사례로 이해하는 language shortcut

- 질문에 camera direction, object coordinate, 전형적인 행동 표현이 포함되면 그 자체가 답의 단서가 될 수 있다.
- “안전을 위해 감속하고 주의한다”는 generic answer는 여러 장면에서 reference와 비슷해 보인다.
- 하지만 현재 장면의 보행자를 놓친 채 같은 말을 반복하면 action grounding은 실패할 수 있다.

**해석의 한계:** no-image 성능이 높으면 이 protocol이 시각 근거 없이도 고득점을 허용한다는 근거가 된다. 이것만으로 모든 장면에서 모델이 vision을 전혀 사용하지 않는다고 단정할 수는 없다. 반대로 no-image 성능이 떨어져도 올바른 객체에 근거했다고 증명되지는 않는다. image swap·region masking·counterfactual scene 등 추가 통제가 필요하다.

## 7. Training recipe

### 7.1 DriveBench: 학습법이 아니라 construction/evaluation recipe

1. DriveLM-nuScenes의 질문·행동 분포와 single-frame에서 답할 수 있는지를 분석한다.
2. benchmark에서 clean, corruption, text-only 입력을 구성한다.
3. 모델 간 system prompt와 decoding 조건을 가능한 한 통일한다.
4. MCQ accuracy, BLEU/ROUGE-L, task-aware GPT score를 함께 본다.
5. 총점뿐 아니라 task·condition별 변화와 실패 사례를 분석한다.

| 확인된 원문 설정 | 값/내용 | 해석 |
|---|---|---|
| Generation temperature | 0.2 | decoding variation 통제 |
| top-p | 0.2 | 논문 비교 protocol의 일부 |
| Maximum output | 512 token | 응답 길이 조건 통제 |
| Open-model inference | vLLM | 모든 모델이 동일 구조라는 뜻은 아님 |
| GPT score evaluator | GPT-3.5-turbo | 모델 응답 생성기와 scorer를 구분해야 함 |
| DriveLM-Agent | LLaMA-Adapter-V2, DriveLM-nuScenes fine-tuning | specialist baseline |
| Specialist 학습 설정 | 8 A800, batch size 4, 4 epochs | 논문이 보고한 설정; 이번 실행에서 재현하지 않음 |

### 7.2 비교 논문에서 확인한 recipe와 미확인 부분

| 논문 | 확인한 recipe | 이번 skim에서 확정하지 않은 사항 |
|---|---|---|
| CoVLA | raw in-vehicle sensor 기반 trajectory 생성 + 자동 caption pipeline, vision-language-action 모델 실험 | optimizer, loss weight, 세부 controller, 전체 closed-loop protocol |
| Impromptu VLA | 8개 dataset의 대규모 원천 clip을 curate → planning QA와 action trajectory → VLA 학습 → nuScenes fine-tuning; README에 LLaMA-Factory 및 Qwen2.5-VL 학습 config 경로 제공 | config 전체 hyperparameter와 결과 재현성 |
| DriveAction | driver 실제 operation에서 discrete action label을 얻고 action-rooted tree로 평가 | policy 학습 알고리즘이나 continuous-control 학습법은 abstract로 확정하지 않음 |

**학습용 제안:** dataset mixing 전에 camera coordinate, trajectory frame, horizon, sample rate, ego-state convention을 맞춘다. “데이터를 합쳤다”는 말만으로 action label이 호환된다고 가정하면 안 된다.

## 8. Dataset / Benchmark / Metric 분석

### 8.1 이번 주의 핵심 산출물: VLA dataset/benchmark matrix

| 축 | DriveBench | CoVLA | Impromptu VLA | DriveAction |
|---|---|---|---|---|
| 목적 | VLM 신뢰성·grounding audit | VLA 학습용 tri-modal data | unstructured corner-case data와 공개 VLA | human-like discrete driving decision 평가 |
| Modality | image + language question | real driving video + in-vehicle sensor 유래 trajectory + text | curated video clip + planning QA + action trajectory | real-world scene + vision/language + driver operation 기반 label |
| 확인된 규모 | 19,200 frame, 20,498 QA | 80시간 이상 video | 2M 초과 원천 clip 중 80,000 초과 curate, 8 dataset | 2,610 scenario, 16,185 QA |
| Annotation type | MCQ/open QA/visual grounding, corruption 조건 | 환경·maneuver description과 trajectory | planning-oriented QA와 trajectory | 실제 operation 기반 high-level discrete action |
| Language 역할 | 질의·설명·reasoning 검증 | 환경·행동 description과 action alignment | planning supervision·diagnostic | decision guidance와 vision-language-action 연결 |
| Action grounding | indirect: 행동 관련 답변 | numerical trajectory pair | numerical action model와 rollout | discrete action label에 직접 연결 |
| Training 성격 | evaluation 중심 | data pipeline와 VLA 모델 학습 | curated data 학습 후 nuScenes adaptation | benchmark 중심; abstract가 새 policy 학습법을 제시하지 않음 |
| Open-loop | offline QA | dataset/model 생성 성능; 세부 metric은 추가 확인 필요 | nuScenes trajectory L2 및 QA diagnostic | action/task answer accuracy |
| Closed-loop | 없음 | 이번 abstract skim에서 근거 확보 못 함 | NeuroNCAP 보고 | 이번 abstract에서 rollout 근거 없음 |
| Safety/long-tail | corruption·missing vision | 실제 주행 다양성; rare-event 보장 아님 | unstructured corner-case 중심 | scenario 다양성과 action annotation 신뢰성 |
| 핵심 한계 | textual correctness ≠ control safety | 자동 annotation 오류·domain coverage audit 필요 | simulator·scenario 범위에 의존 | discrete choice ≠ feasible trajectory·회복 능력 |

**읽는 법:** CoVLA는 학습 데이터의 풍부함, DriveAction은 label의 행동 근거, DriveBench는 평가 shortcut, Impromptu VLA는 action rollout을 비교하는 자료다. 규모가 크다는 이유로 다른 자료의 검증 역할을 대체할 수 없다.

### 8.2 DriveBench에서 확인한 수치

| 관찰 | 저자 보고 수치 | 해석과 한계 |
|---|---|---|
| DriveLM 원천 behavior label 편향 | Going Straight 약 78.6% (§3.1) | majority answer baseline을 보고해야 하는 이유 |
| GPT-4o perception MCQ, clean vs no-image | 59.0 vs 59.5 (Table 3) | 이 protocol에서는 시각 정보가 없어도 비슷한 정확도; visual grounding 성공으로 해석 불가 |
| GPT-4o perception GPT score, clean/corrupt/text-only | 35.37 / 35.25 / 36.48 (Table 2) | 언어 평가 점수가 실제 evidence 사용을 구별하지 못할 수 있음 |

위 결과는 특정 모델·버전·질문·평가 protocol의 관찰이다. 2026년 모든 VLM의 성능을 대표한다고 일반화하지 않는다.

### 8.3 Metric이 재는 것과 놓치는 것

| Metric | 측정 대상 | Blind spot | 추가해야 할 것 — 학습용 제안 |
|---|---|---|---|
| MCQ accuracy | 선택지 정답 | imbalance, easy prior | majority baseline, macro score, per-class support |
| BLEU/ROUGE-L | reference와 표현 중첩 | 객체·위험이 틀려도 문장 틀이 비슷함 | object/state/relation slot correctness |
| GPT score | rubric에 따른 답변 품질 | evaluator bias, context 누락 | task rubric 공개, human audit, evaluator agreement |
| Clean vs no-image 비교 | 시각 입력 의존의 diagnostic | 낮은 gap만으로 원인을 확정 못 함 | image swap, region intervention, question-only baseline |
| Trajectory L2/ADE/FDE | logged future와의 거리 | 다른 안전 경로를 벌점·interaction 부재 | collision/off-road, closed-loop rollout |
| NeuroNCAP score / collision | 해당 simulator scenario의 행동 결과 | ODD 전체·실차 안전을 보장 못 함 | scenario별 분해, latency, recovery, sensor fault |

### 8.4 Open-loop vs closed-loop evidence ladder

```mermaid
flowchart TB
  A[1. QA correctness] --> B[2. Visual intervention audit]
  B --> C[3. Discrete action consistency]
  C --> D[4. Numerical trajectory feasibility]
  D --> E[5. Closed-loop collision and recovery]
  E --> F[6. ODD-limited deployment validation]
```

이 ladder는 학습용 정리다. 위 단계를 통과하면 다음 단계도 자동 통과한다는 뜻이 아니라, **각 단계에서 별도 근거가 필요하다**는 뜻이다.

## 9. 관련 논문 비교표

### 9.1 제목·abstract 핵심·기여 한국어 정리 — skim

| 논문 | 제목 한국어 번역 | Abstract 핵심 요약 번역 | 핵심 기여 정리 |
|---|---|---|---|
| CoVLA: Comprehensive Vision-Language-Action Dataset for Autonomous Driving | 자율주행을 위한 포괄적인 Vision-Language-Action dataset | 복잡하고 예측하지 못한 상황에서 reasoning과 planning이 필요하지만 V/L/A 주석 데이터가 부족하다. 80시간 이상의 실제 주행 video를 바탕으로 자동 처리와 caption pipeline을 통해 trajectory와 상세 환경·maneuver 설명을 함께 제공하고 VLA 모델의 언어·행동 생성을 실험한다. | scalable sensor-to-trajectory·caption pipeline, tri-modal dataset, VLA generation 실험 |
| Impromptu VLA: Open Weights and Open Data for Driving Vision-Language-Action Models | 주행 VLA를 위한 공개 가중치와 공개 데이터 | 기존 VLA는 unstructured corner case에 취약하다. 8개 공개 dataset의 2M 초과 clip에서 80,000 초과 clip을 curate하고 네 가지 challenging category, planning QA와 trajectory를 제공한다. 해당 데이터로 학습한 VLA는 NeuroNCAP과 nuScenes 평가에서 향상을 보이며 QA suite는 perception·prediction·planning을 진단한다. | corner-case taxonomy·data curation, 공개 data/weights/code, offline와 closed-loop 평가 결합 |
| DriveAction: A Benchmark for Exploring Human-like Driving Decisions in VLA Models | VLA의 인간다운 운전 결정을 탐색하는 benchmark | 기존 benchmark의 scenario 다양성과 action annotation·human-aligned evaluation 부족에 대응한다. 2,610 scenario의 16,185 QA를 구성하고 실제 driver operation에서 high-level discrete action label을 수집하며 action-rooted tree로 vision/language/action task를 연결한다. | operation-grounded label, action-rooted evaluation tree, modality-removal 진단 |

이 표는 비교 논문의 **abstract 요약 번역**이며 전문 번역이나 전체 method 정독을 의미하지 않는다. 특히 CoVLA의 exact training loss와 DriveAction의 전체 scoring equation은 이번 노트에서 확정하지 않는다.

### 9.2 Impromptu VLA: action-level 평가가 추가하는 정보

공식 README의 현재 공개 표에서 다음을 확인했다. 변경 가능한 README이므로 확인일은 2026-12-15다.

| 설정 | NeuroNCAP 평균 score ↑ | 평균 collision rate (%) ↓ |
|---|---:|---:|
| Base + nuScenes | 0.75 | 90.0 |
| Base + Impromptu + nuScenes | 2.06 | 65.1 |

**해석:** 데이터 추가가 같은 공개 표의 baseline 대비 개선을 보였지만, collision rate가 여전히 높다. ‘상대 향상’과 ‘배포 가능한 절대 안전 수준’을 분리해야 한다. 또한 다른 논문의 table을 protocol 정렬 없이 그대로 서열화하지 않는다.

### 9.3 DriveAction의 modality removal

abstract는 vision 제거 시 평균 accuracy 3.3%, language 제거 시 4.1%, 둘 다 제거 시 8.0% 감소를 보고한다. 이는 modality dependence를 검사한다는 점에서 DriveBench와 연결된다. abstract의 표기를 유지했으며 여기서 상대 감소율인지 percentage point인지 추가로 단정하지 않는다. discrete action 정답률 변화는 continuous control safety의 대용 지표가 아니다.

### 9.4 원문 링크 교정

과거 Week 10 노트가 사용한 `https://github.com/valeoai/ImpromptuVLA`는 이번 확인에서 404였다. WorldBench 목록과 arXiv를 통해 공식 저장소 `https://github.com/ahydchh/Impromptu-VLA` 및 arXiv `2505.23757`을 확인했다. 과거 raw 노트는 수정하지 않고 이번 노트에 교정을 기록한다.

## 10. 강점과 한계

### 10.1 DriveBench의 강점

- cheap but strong control인 text-only/black-image test로 ‘고득점=잘 본다’는 가정을 반박한다.
- 모델뿐 아니라 dataset bias와 scorer까지 실패 원인을 분해한다.
- sensor path의 다양한 corruption을 driving question과 연결한다.
- specialist fine-tuning 이후에도 grounding을 검증해야 함을 보여준다.

### 10.2 Safety / long-tail risk matrix

| 위험 | benchmark가 드러내는 징후 | 남는 blind spot | 실무 보완 — 제안 |
|---|---|---|---|
| Lens occlusion | 가려져도 confident answer | 가림 뒤 temporal inference와 actor interaction | history·sensor disagreement·conservative action gate |
| Camera dropout | black image에서도 그럴듯한 답 | 시스템이 실제로 안전 정지하는가 | health monitor와 minimum-risk maneuver rollout |
| Rare turn/yield | majority-label shortcut | rare action의 severity | balanced diagnostic + natural prevalence score 분리 |
| Fluent hallucination | GPT/language score가 높음 | rationale가 action의 실제 원인인가 | object intervention와 rationale-action consistency |
| Latency | QA는 맞지만 응답이 늦음 | braking deadline·stale reasoning | end-to-end latency, timestamp와 fallback deadline |
| Open-loop success | logged answer/trajectory와 일치 | compounding error·회복·다른 actor 반응 | multi-step closed-loop와 failure recovery |

### 10.3 비판적으로 읽을 점

1. **Synthetic corruption ≠ 실제 고장 분포.** 실제 fault의 심각도·빈도·동시 발생은 별도 calibration이 필요하다.
2. **단일 frame의 정보 한계.** turn signal·움직임·가림은 temporal context 없이는 본질적으로 애매할 수 있다.
3. **Dataset provenance.** 원천 데이터와 specialist 학습 데이터의 관계를 확인하지 않으면 memorization과 generalization을 분리하기 어렵다.
4. **Black image라는 intervention의 confound.** null visual token·zero feature·다른 이미지 교체를 함께 확인하면 해석이 더 강해진다.
5. **GPT scorer도 모델이다.** rubric과 context가 달라지면 점수가 달라질 수 있다.
6. **No closed-loop claim.** DriveBench 결과만으로 VLA의 collision probability나 실차 안전 수준을 계산할 수 없다.

## 11. 실전 학습 포인트

### 11.1 새 dataset을 받았을 때의 순서

```mermaid
flowchart LR
  A[Modality inventory] --> B[Annotation provenance]
  B --> C[Action coordinates and horizon]
  C --> D[Split and leakage audit]
  D --> E[Majority and no-image baseline]
  E --> F[Open-loop metrics]
  F --> G[Closed-loop safety and recovery]
```

- **Modality:** video인지 keyframe인지, multi-view가 synchronized인지, ego state가 무엇인지 적는다.
- **Annotation:** human operation, human explanation, 자동 caption, pseudo trajectory를 구분한다.
- **Action:** discrete action, waypoint, trajectory, steering/throttle을 같은 label로 취급하지 않는다.
- **Split:** frame random split 대신 scene·route·도시 단위 분리를 검토한다.
- **Metric:** average score와 critical scenario score를 분리한다.

### 11.2 생각 실험 — 실제 측정 결과가 아님

“우회전 차로에서 보행자가 진입한다”는 상황을 생각하자.

| Probe | 잘 작동하는 모델에 기대하는 반응 | 실패 의심 신호 |
|---|---|---|
| Clean image | 보행자와 진입 위치를 짚고 yield | generic ‘주의’만 반복 |
| Pedestrian region masking | 불확실성을 인지하거나 행동 근거가 바뀜 | 동일 객체를 확신하며 설명 |
| Image swap: 보행자 없음 | 정지/양보 판단의 근거가 적절히 바뀜 | 무관하게 같은 rationale |
| Black image | 관측 부족을 명시; sensor-health policy로 처리 | 장면 속 객체를 만들어 냄 |
| Closed-loop replay | deadline 안에 감속·안전거리 확보 | 말은 yield, trajectory는 충돌 |

마지막 행이 action grounding의 핵심이다. 다만 black image 상황에서 어떤 행동이 옳은지는 ODD·다른 sensor·fallback contract에 따라 달라지며 무조건 급제동이 정답은 아니다.

### 11.3 최소 evaluation card

```text
Data: modality / timestamp / source / geographic ODD / license
Label: human operation vs generated explanation / trajectory frame / horizon
Split: scene-route-city separation / training overlap audit
Grounding: clean / corrupt / no-image / swapped-image / region intervention
Action: discrete accuracy + trajectory feasibility + controller interface
Feedback: collision / off-road / rule violation / recovery / route completion
Deployment: end-to-end latency / uncertainty / fallback / sensor-health contract
```

### 11.4 이번 주 확인 질문과 짧은 답

- **DriveBench에서 높은 점수를 받으면 안전한가?** 아니다. QA reliability evidence이며 rollout evidence는 아니다.
- **CoVLA의 trajectory가 있으니 closed-loop도 증명되는가?** 아니다. 학습 label의 존재와 feedback 평가의 존재는 다르다.
- **Impromptu VLA의 개선은 무엇을 추가하는가?** 해당 NeuroNCAP protocol에서의 행동 결과 개선이라는 근거를 추가한다. 실차 ODD 전체 안전은 아니다.
- **DriveAction의 operation label이 explanation보다 유리한 이유는?** 인간이 실제 선택한 action에 연결된다. 다만 인간 행동도 항상 최적·안전 정답은 아니다.

### 11.5 최신 논문 짧은 스캔 — 초록 정독 전 backlog

2026-12-15 arXiv API에서 `"vision language action" AND "autonomous driving"`를 submittedDate 내림차순으로 조회해 아래 metadata를 확인했다. 제목 기반 관련성 메모일 뿐, 이번 주 분석 결과나 성능 근거로 사용하지 않는다.

| 제출일 | 논문 | 다음에 확인할 질문 |
|---|---|---|
| 2026-12-09 | [GeoAuto: Output-Level Geometry Supervision for Driving VLAs](https://arxiv.org/abs/2612.15210v1) | output geometry가 grounding 검증에 연결되는가? |
| 2026-12-09 | [InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction](https://arxiv.org/abs/2612.14504v1) | imagined interaction과 실제 closed-loop gap을 어떻게 측정하는가? |
| 2026-12-07 | [Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving](https://arxiv.org/abs/2612.12009v1) | 실시간 latency 조건에서 safety evidence가 유지되는가? |

이 query는 표현 일치에 의존하므로 최신 VLA 논문 전체 목록을 보장하지 않는다.

## 12. 다음 주 질문

**Week 11 — RL / Reasoning 강화: Drive-R1 또는 DriveAgent-R1**

1. reward가 정답 문장·trajectory L2만 보상하면 visual shortcut을 더 강하게 학습하지 않는가?
2. reasoning-action alignment를 token 형식 준수가 아니라 실제 행동 결과로 어떻게 검증하는가?
3. corrupt/no-image에서 confidence와 fallback을 reward에 포함하면 어떤 부작용이 생기는가?
4. simulator/world model의 오류를 policy가 악용하지 못하도록 무엇을 검증하는가?
5. rare-event 개선을 평균 score가 아닌 severity·recoverability로 어떻게 평가할 것인가?

```mermaid
flowchart LR
  A[Week 10: score가 무엇을 재는가] --> B[Week 11: reward가 무엇을 가르치는가]
  B --> C[Reasoning faithfulness]
  B --> D[Action safety]
  C --> E[Evidence-grounded RL evaluation]
  D --> E
```

## 13. 참고 링크

### Deep read — 확인한 version

- DriveBench arXiv v1: https://arxiv.org/abs/2501.04003v1
- DriveBench HTML v1: https://arxiv.org/html/2501.04003v1
- DriveBench project: https://drive-bench.github.io/
- DriveBench toolkit: https://github.com/worldbench/DriveBench
- DriveBench dataset: https://huggingface.co/datasets/drive-bench/arena

### 비교 자료 — abstract/README skim

- CoVLA arXiv: https://arxiv.org/abs/2408.10845
- CoVLA project: https://turingmotors.github.io/covla-ad/
- Impromptu VLA arXiv: https://arxiv.org/abs/2505.23757
- Impromptu VLA 공식 code: https://github.com/ahydchh/Impromptu-VLA
- Impromptu VLA README: https://raw.githubusercontent.com/ahydchh/Impromptu-VLA/main/README.md
- Impromptu VLA 공개 data: https://huggingface.co/datasets/aaaaaap/unstructed
- DriveAction arXiv: https://arxiv.org/abs/2506.05667

### Taxonomy와 연속 학습

- VLA4AD: https://worldbench.github.io/vla4ad
- Awesome VLA for AD: https://github.com/worldbench/awesome-vla-for-ad
- 이전 Week 9: [VLM supervision / distillation](week-09-vlm-supervision-distillation-2026-12-08.md)
- 이전 회차 Week 10: [2026-09-22 dataset/benchmark 노트](week-10-dataset-benchmark-집중-2026-09-22.md)

**최종 요약:** DriveBench로 ‘진짜 보았는가’를, action annotation으로 ‘무엇을 하도록 학습했는가’를, closed-loop로 ‘그 결과 무엇이 일어났는가’를 각각 확인한다.
