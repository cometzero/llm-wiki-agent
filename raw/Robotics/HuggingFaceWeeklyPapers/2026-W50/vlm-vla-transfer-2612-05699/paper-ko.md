---
title: "What Transfers to Action: VLM 능력과 VLA 성능의 연결 — 한국어 기술 번역"
source_url: https://arxiv.org/html/2612.05699v1
hf_url: https://huggingface.co/papers/2612.05699
arxiv_id: "2612.05699"
arxiv_url: https://arxiv.org/abs/2612.05699
pdf_url: https://arxiv.org/pdf/2612.05699
week: 2026-W50
ingested_at_kst: "2026-12-09 09:40 KST"
selected_reason: "VLM의 manipulation 관련 능력이 numerical-action VLA에 전이되는지 benchmark·closed-loop·activation intervention을 연결해 조사한 신규 논문"
license: CC BY 4.0
translation_scope: "Abstract 및 본문 1–5절 기술 번역, 핵심 부록 6–9절 번역·정리, 원문 표 1–14 데이터 보존. 문장별 전면 대체 번역은 아님."
---

# 행동으로 무엇이 전이되는가: VLM 능력과 VLA 성능 연결하기

원저자: Pengyu Yan, Yichen Zhu, Kaixuan Wang, Zecong Tang, Shaojia Xing, Yechi Liu, Haoran Li, Lingyi Meng, Songkai Cheng, Tianjian Gao, Bolin Zhang, Ping Luo, Yu Zhang. 원문 arXiv:2612.05699v1, 2026-12-03 제출.

**출처·변경 고지:** 원문은 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)이다. 본 문서는 원문 기술 내용을 한국어로 옮기고 절별로 편집한 파생 자료이며 원저자의 검수를 받지 않았다. 본문 논지를 상세히 보존하되 전체 문장의 일대일 번역은 아니다. 부록은 실험 설정·통계·질문 생성 방법 중심으로 선별했다. 전체 bibliography의 문장 번역과 모든 benchmark 예시 패널의 설명은 생략하고 references.md와 원문으로 연결한다. 아래 저자 보고와 편집자 주석을 구분한다. 논문의 실험을 재실행한 결과가 아니다.

## Abstract — 초록

로봇 조작에는 다양한 task, object, scene에 걸친 일반화가 필요하다. 이런 조건에서 일반화하는 policy를 개발하기 위해 연구자들은 vision-language model(VLM)이 사전학습으로 획득한 world prior를 활용해 왔으며, 이로부터 vision-language-action(VLA) 패러다임이 형성되었다. 여기에는 두 질문이 따른다. 더 강한 VLM 성능은 더 나은 VLA 성능과 상관관계가 있는가? VLM의 능력은 adaptation 이후에도 남아 action prediction에 영향을 주는가?

저자들은 이를 조사하기 위해 VLM 능력과 downstream VLA 성능을 연결하는 체계적인 연구 framework인 **VLM-VLA**를 제안한다. 구성 요소는 manipulation 관련 VLM 능력을 측정하는 VLM-VLA-Bench와, correlation analysis 및 intervention analysis를 결합하는 VLM-VLA-Analysis다. Benchmark로 VLM 능력을 평가하고 동일 모델을 backbone으로 VLA policy를 학습한다. 높은 VLM 점수가 높은 closed-loop success와 대응할 수 있어 benchmark가 downstream 성능을 예측하는 데 도움이 됨을 관찰한다.

기제를 조사하기 위해 activation patching을 사용한다. Counterfactual backbone feature를 주입하면 VLA action prediction이 해당 counterfactual action 쪽으로 이동한다. 또한 선택한 능력과 관련된 VLM channel의 위치에서 action-sensitive VLA channel의 위치를 단순한 linear map으로 부분적으로 예측할 수 있다. 이 결과는 VLM 능력과 downstream VLA 성능을 연결하며, 해당 능력이 adaptation을 거쳐 action prediction에 관여할 수 있음을 시사한다.

## 1. Introduction — 서론

로봇은 task·object·scene 변화뿐 아니라 disturbance와 execution failure 아래서도 신뢰성 있게 동작해야 한다. 그러나 demonstration만으로 open world의 모든 상황을 포괄할 수는 없다. VLA는 대규모 이미지·언어 사전학습으로 얻은 지식을 robot control에 활용하기 위해 VLM backbone을 사용한다. 문제는 넓은 VLM 능력이 일반적이고 신뢰성 있는 제어로 **자동 전환되지 않는다**는 데 있다. Adaptation은 사전학습 능력을 보존할 수도, 약화할 수도, 재구성할 수도 있다.

기존 연구에는 manipulation VQA, VLM reasoner/agent 평가, 서로 다른 backbone을 VLA로 바꾼 뒤 성능을 비교하는 연구가 있다. 하지만 VQA 능력의 세부 항목과 action prediction 내부 표현의 관계를 하나의 체계로 조사하는 접근은 부족했다. 설명을 잘하는 모델과 로봇을 잘 제어하는 모델이 같은지를 직접 확인해야 한다.

본 연구는 실제·시뮬레이션 robot data에서 **11,376개 객관식 질문**을 만든다. 공간 이해, 의미 이해, planning, progress/failure의 네 범주를 평가하고, single-view·multi-view·sequential·multi-view sequential 입력을 구분한다. 총 12개 VLM을 평가하고 그중 다섯 backbone을 동일한 PI-v3 adaptation framework로 VLA화한다. 각 backbone은 두 visual input 설정으로 학습하며 RoboTwin 전체 평가 suite의 closed-loop success와 VQA accuracy를 비교한다.

주요 기여는 (1) 능력 평가와 closed-loop 및 내부 표현 개입을 통합하는 framework, (2) multi-view와 temporal evidence를 갖춘 manipulation benchmark, (3) 점수의 상관관계와 activation intervention을 연결한 실증 분석이다. 더 큰·새로운 모델에서 대체로 높은 VQA/제어 성능을 관찰하지만, history 사용과 action-head의 capacity 때문에 순위가 항상 단조롭지는 않다.

![그림 1: VLM 능력 평가와 VLA adaptation 및 closed-loop 비교](figures/figure-01-1.png)

그림 1. 12개 VLM을 benchmark로 평가하고, 다섯 matched backbone을 StarVLA PI-v3로 adaptation해 offline accuracy와 RoboTwin closed-loop success를 연결한다.

## 2. Related Works — 관련 연구

### VLA 모델

VLA는 시각 관측과 language instruction을 robot action으로 매핑한다. 초기 모델은 대규모 vision-language 사전학습과 multitask demonstration의 일반화 가능성을 보였다. 이후 데이터·backbone·embodiment의 범위가 확장됐고, semantic subgoal, visual context, hierarchical decision making을 통해 open-world·long-horizon 문제를 다루게 되었다. 그럼에도 distribution shift와 perturbation 아래 성능 하락이 남는다.

### Embodied perception과 reasoning

공간 지각 평가에서 출발한 benchmark는 robot demonstration, multi-view 관측, execution trace의 이해로 확대됐다. 하지만 manipulation 질문의 정답이 closed-loop 제어 성공과 동치인 것은 아니다. 예를 들어 VLM이 후보 action을 고르는 실험은, VLM backbone을 실제 VLA로 학습하는 실험과 다른 interface를 평가한다.

### VLM 능력의 제어 전이

Backbone과 action architecture 비교, pretrained representation의 잔존 정보, action-sensitive feature, capability-preserving training 등이 연구됐다. 그러나 특정 VLM 능력이 action에 관여하는지에 대한 직접 증거는 제한적이다. 본 연구는 능력 점수와 policy 성능을 연결하고, feature intervention으로 그 연결을 더 세밀하게 조사한다. 원문 표 1의 비교 항목은 skill evaluation, input breakdown, 실제/시뮬레이션 자료, closed-loop, 다중 backbone, input별 VLA training, correlation, transfer mechanism이며 전체 수치는 문서 뒤의 원문 표 데이터에 보존한다.

## 3. VLM-VLA — 연구 framework

### 3.1. VLM-VLA-Bench

#### 3.1.1. 능력 및 입력 정의

실제 manipulation에서 필요한 질문은 공간 관계를 아는가, 명령의 target을 찾는가, 다음 행동을 정하는가, 진행도와 실패를 평가하는가다. 무엇을 판단하는지와 별도로 **어떤 visual evidence가 주어지는지**를 분리한다.

| 범주 | Task | 의미 |
|---|---|---|
| Spatial | CVM: Cross-View Matching | 서로 다른 camera의 동일 object 대응 |
| Spatial | RDP: Relative Distance Perception | camera 또는 reference에 더 가까운 object 선택 |
| Spatial | RPL: Relative Position Localization | target/reference의 방향 관계 |
| Spatial | VT: Viewpoint Translation | 지정 camera의 동시 view 선택 |
| Semantic | TCP: Task-Centric Perception | instruction이 직접 조작하라고 지시하는 object 찾기 |
| Planning | NSP: Next-Step Planning | 다음 operation 선택 |
| Planning | LHP: Long-Horizon Planning | 남은 단계의 순서 선택 |
| Planning | TD: Trajectory Decision | end-effector motion 후보 선택 |
| Progress/failure | PR: Progress Recognition | 현재 step 안에서 진행 정도 판별 |
| Progress/failure | LER: Low-Level Error Recognition | 관찰되는 실패의 저수준 원인 분류 |

Single-view(SV)는 한 view, multi-view(MV)는 동기화된 여러 view, sequential(SQ)은 시간 순서의 관측, multi-view sequential(MVS)은 공간과 시간을 함께 제공한다. 각 task가 모든 입력 조합을 갖는 것은 아니다.

![그림 2: 네 능력 범주와 task별 예시](figures/figure-02-1.png)

그림 2. 공간·의미·planning·progress/failure의 대표 예시. 그림은 정답을 보여 주기 위해 distractor를 생략한 단순화 버전이며 실제 객관식 평가와 구분한다.

#### 3.1.2. Benchmark 생성

AgiBotWorld, DROID, RoboTwin 2.0, ViFailback의 observation과 execution record를 이용한다. Individual frame, synchronized view, temporal sequence, multi-view sequence를 실행 기록과 대응시켜 추출한다. Object 정보·camera geometry·시간 annotation을 기반으로 question을 만들고, VLM과 grounding/segmentation model이 후보 구성과 위치 지정에 도움을 준다.

정답이 모호하지 않으면서도 쉽게 제거되지 않도록 scene object, 다른 episode, 다른 view/motion, 변형된 step sequence로 distractor를 만든다. 선명도·노출·대비와 DINOv2 similarity로 저품질 및 near-duplicate를 제거하고 VLM-assisted screening 후 human review로 질문·정답·관측의 일치 여부를 검토한다.

최종 표본 수는 SV 2,639, MV 3,335, SQ 1,658, MVS 3,744로 총 11,376이다. 그림 3의 sector 크기는 가독성을 위해 조정됐으므로 시각적 면적에서 표본 비중을 역산해서는 안 된다.

![그림 3: task와 input 분포](figures/figure-03-1.svg)

### 3.2. VLM-VLA-Analysis

#### 3.2.1. Correlation analysis

동일 세대에서 model size가 다른 경우와 비슷한 크기에서 generation이 다른 경우를 비교하도록 다섯 backbone을 선정한다. Backbone마다 MV policy와 MVS policy를 학습하고, 그 입력에 대응하는 VQA subset 및 전체 점수와 closed-loop success를 비교한다. Single-view VQA는 reference다.

Pearson r은 선형 관계, Spearman rho는 순위 일치를 측정한다. Spearman의 양측 exact p-value는 backbone 사이에서 policy success를 permutation해 구한다. **다섯 backbone**이 correlation의 관측 단위이며, 수천 rollout을 다섯보다 많은 독립 backbone 표본으로 취급하지 않는다.

#### 3.2.2. Intervention analysis

Factual/counterfactual pair를 두 종류로 만든다.

- Q1 visual position swap: instruction을 고정하고 두 object의 수평 위치를 교환한다.
- Q2 instruction role swap: 이미지를 고정하고 instruction의 manipulated object와 reference object 역할을 교환한다.

**Single-projector patching.** Recipient r의 입력과 inference noise를 그대로 두고, 한 projector j의 전체 출력 tensor만 donor d에서 얻은 counterfactual activation으로 바꾼다. 나머지 projector는 recipient 값을 유지한다.

$$\widetilde C_k^{(j)}=\begin{cases}C_k^d & k=j\\ C_k^r & k\ne j.\end{cases}\tag{1}$$

개입은 j = 0, 2, …, 30에서 양방향으로 수행한다. Normalized action chunk에서 원래 recipient/donor 예측을 a_r, a_d, patched 예측을 tilde a라 하면 다음 방향 투영값을 측정한다.

$$q_j=\frac{\langle\widetilde a_r^{(j)}-a_r,\ a_d-a_r\rangle}{\|a_d-a_r\|_2^2}.\tag{2}$$

q가 양수이면 donor 방향 이동을 뜻한다. 양방향 평균 q와, pair 양쪽에서 모두 q > 0인 비율을 보고한다. q는 success rate가 아니다.

**Channel localization.** VLM에서는 donor-answer logit − recipient-answer logit, VLA에서는 donor action 방향 projection을 readout f로 사용한다. Layer l, token t, channel j의 activation h에 대해 counterfactual replacement의 1차 근사 sensitivity를 계산한다.

$$s_{\ell j}^{r\leftarrow d}=\frac1{|T|}\sum_{t\in T}(h^d_{\ell tj}-h^r_{\ell tj})\frac{\partial f}{\partial h^r_{\ell tj}}.\tag{3}$$

양방향 score 중 더 약한 값을 사용해 high-score channel을 고르고, VQA-sensitive set S_Q와 action-sensitive set S_A를 얻는다. Layer/channel 위치를 binary vector x_i, y_i로 나타내고 120 training pair로 ridge regression을 학습한다.

$$(\widehat W,\widehat b)=\arg\min_{W,b}\sum_{i=1}^{120}\|y_i-Wx_i-b\|_2^2+\lambda\|W\|_F^2.\tag{4}$$

Held-out pair에서는 yhat의 top-K channel과 관찰된 S_A의 overlap을 계산한다. 비교 대상은 training에서 가장 자주 선택된 VLA channel을 고정 예측하는 baseline이며, VLM channel을 layer-matched random으로 바꾼 실험도 수행한다.

## 4. Experiments — 실험

### 4.1. 설정

12개 VLM은 general model 8개와 embodied model 4개다. Native processor를 유지하고 답변을 JSON으로 제한한다. Single-image interface 모델은 여러 이미지를 labeled image grid로 결합한다. Overall accuracy는 task 평균이 아니라 모든 question에서 맞힌 비율이다.

Matched backbone은 Qwen3.5-2B/4B/9B, Qwen3-VL-4B-Instruct, SmolVLM2-2.2B다. StarVLA PI-v3는 pi0의 변형이며 backbone별 입력 처리와 representation interface를 맞춘다. RoboTwin 공식 protocol에 따라 50개 task의 success를 평가하고 task-unweighted mean을 보고한다.

Intervention에는 Q1/Q2 각각 projector patching 16 pair, channel prediction 128 pair를 사용한다. **VLM이 factual/counterfactual 질문 둘 다 맞히고 VLA가 양쪽 intended target을 선호한 pair만 유지한다.** 따라서 이후 결과는 이런 선별 조건 아래의 feature 효과다.

### 4.2. Benchmark 결과

원문 표 2의 overall accuracy는 Qwen3.5-9B 44.64%, 4B 43.58%, 2B 36.35%, Qwen3-VL-4B 31.21%, InternVL3-2B 30.47%, Qwen2.5-VL-3B 28.43%, PaliGemma-3B 25.28%, SmolVLM2-2.2B 24.71%다. Embodied model은 HY-Embodied-0.5 32.06%, RoboBrain2.0-7B 29.76%, Embodied-R1-3B 27.59%, Cosmos-Reason1-7B 28.73%다.

같은 4B에서 Qwen3.5는 Qwen3-VL보다 12.37 percentage points 높다. Qwen3.5 내부에서는 2B→4B 이득이 4B→9B보다 크다. Embodied model이 overall에서 일관되게 우위인 것은 아니지만, 네 모델 중 세 모델은 MVS subset에서 overall보다 상대 순위가 높다. General benchmark만으로 이런 spatiotemporal specialization을 파악하기 어렵다는 해석이다.

### 4.3. 능력 점수와 closed-loop success의 관계

| Backbone | MV success % | MVS success % |
|---|---:|---:|
| SmolVLM2-2.2B | 76.08 | 82.44 |
| Qwen3-VL-4B | 72.72 | 77.74 |
| Qwen3.5-2B | 81.14 | 82.66 |
| Qwen3.5-4B | 79.40 | 88.38 |
| Qwen3.5-9B | 81.94 | 88.98 |

위 값은 원문 표 13·14의 50-task mean이다. 같은 크기의 Qwen3.5-4B는 Qwen3-VL보다 VQA와 policy 성능이 높다. 다만 MV에서 Qwen3.5-4B는 2B보다 낮다. Action head width를 1,024→1,536으로 늘리면 4B success가 79.40→82.32%가 되어 default 2B의 81.14%를 넘는다. 동일 recipe라고 해서 모델별 최적 조건까지 같아지는 것은 아니다.

| Policy input | VQA subset | Pearson r | Spearman rho | exact p |
|---|---|---:|---:|---:|
| MV | SV | 0.693 | 0.800 | 0.133 |
| MV | MV | 0.845 | 0.800 | 0.133 |
| MV | All | 0.720 | 0.800 | 0.133 |
| MVS | SV | 0.793 | 0.900 | 0.083 |
| MVS | MVS | 0.694 | 0.900 | 0.083 |
| MVS | All | 0.785 | 0.900 | 0.083 |

MV policy에서는 matched MV 능력이 SV 능력보다 강한 Pearson correlation을 보인다. 모든 backbone에서 history가 success를 개선하지만, matched MVS의 r은 MV보다 낮다. 저자들은 현재 VLA가 temporal reasoning 능력을 충분히 action으로 바꾸지 못할 가능성을 제시한다.

**편집자 주석:** p = 0.083/0.133이므로 통상적인 0.05 기준의 유의성을 주장하지 않는다. 작은 n, backbone family, action capacity와 optimization confound를 고려하면 일반적 예측 법칙이 아니라 관찰된 cohort의 관계다. 낮은 MVS r만으로 temporal capability 미활용이 유일한 원인이라고 단정할 수도 없다.

![그림 4: 두 input 설정의 closed-loop success](figures/figure-04-1.svg)

### 4.4. 개입 분석

Layer 18까지 single-projector patching의 평균 q는 0.031 미만이며, layer 28에서 Q1 0.2369, Q2 0.2383으로 최대다. Layer 28에서는 각 설정의 16 pair 모두 양방향에서 donor 방향 이동을 보인다. 즉 깊은 layer의 feature가 counterfactual action 방향으로 예측을 움직일 수 있다. 전체 donor action의 완전한 재현이나 rollout 성공을 뜻하지 않는다.

Channel 위치의 linear map을 setting별 120 pair로 학습하고 8 held-out pair에서 평가한다. Q1 평균 overlap은 localized channel 21.16%, layer-matched random 18.04%다. Q2는 15.05% 대 14.92%로 차이가 작다. Random은 다섯 independent fit의 평균이다. Training-frequency baseline보다 좋은 pair는 Q1 7/8, Q2 5/8이다. VLM capability와 VLA action-sensitive 위치 사이에 부분적인 대응이 있으나 효과 크기는 counterfactual 종류에 따라 다르다.

![그림 5: held-out channel overlap](figures/figure-05-1.svg)

## 5. Conclusion — 결론

VLM-VLA는 능력 측정, downstream 행동, adaptation 이후 representation을 연결한다. 새로운·큰 Qwen model이 대체로 높은 능력 점수를 보이고 embodied model은 MVS에서 더 좋은 상대 순위를 보인다. Matched input의 VQA 점수는 다섯 backbone의 RoboTwin success와 양의 관련이 있다. 깊은 projector feature를 바꾸면 action이 counterfactual 방향으로 움직이며, VQA-sensitive channel로 action-sensitive channel을 부분적으로 예측할 수 있다.

이는 backbone의 지식과 능력이 adaptation 후 action prediction에 관여한다는 실증 근거다. 하지만 VLM 성능 향상이 모든 policy·환경·안전 지표를 보장한다는 결론은 아니다.

## 6. 부록: 평가 상세와 VLA training

### 6.1–6.2. 집계 및 평가 단위

표 5는 task/input별 accuracy, 표 6은 SV 대비 percentage-point 차이다. Input별 subset은 동일 question 집합이 아닐 수 있어 view/frame 추가의 인과 효과로 읽지 않는다. 표 13·14는 450k update checkpoint에서 task당 100 episode, 50 task의 개별 success를 제공한다. 최종 mean은 task-unweighted다. Native processor 및 image-grid 차이가 남아 있으므로 순수한 model parameter만의 비교가 아니다.

### 6.3. Data·capacity·optimization

2B MV policy의 training demonstration을 task당 550→275로 줄이면 success는 81.14→77.44%로 하락한다. 4B action-head width를 늘리면 82.32%가 된다. 2B와 4B default policy 간 success 차이는 150k/300k/450k update에서 각각 8.38/3.34/1.74 pp로 줄어든다. Backbone scale의 이득은 data, action module, training budget에 의존한다.

![그림 6: data, action head, update budget에 관한 보조 실험](figures/figure-06-1.svg)

### 6.4. 학습 recipe와 action interface

- RoboTwin 50-task mixture, 450,000 update, training seed 42.
- Backbone, layerwise projector, action model 전체 fine-tuning. Frozen module 없음.
- MV: current time의 세 camera. MVS: −1, −0.5, 0초의 세 camera씩 총 아홉 이미지. 시간순, 시간 안에서는 고정 camera 순서.
- **Proprioception을 policy input에 넣지 않는다.** Dataloader image size 224×224. Backbone native 처리 유지; SmolVLM2는 longest edge 384, image splitting disabled.
- Action은 normalized absolute joint-position chunk. Horizon 50, dimension 14. Vehicle waypoint나 natural-language action이 아니다.
- Layerwise feature를 width 1,024 action space로 projection. Action-DiT depth는 language backbone depth와 일치하며 VLM cross-attention과 action-token self-attention을 사용한다.
- Action model은 head 16개 × dimension 64, AdaNorm, dropout 0.2와 final dropout.
- AdamW beta=(0.9,0.95), epsilon=1e−8, weight decay=1e−8. VLM interface LR 1e−5, projector/action LR 1e−4.
- Cosine decay, warm-up 5,000 update, minimum LR 5e−7, gradient norm clip 1.0, effective global batch 64.
- Flow-time parameter alpha=1.5, beta=1.0, s=0.999, 1,000 buckets. Target chunk를 training에서 여덟 번 반복해 noise/time을 샘플링하고 inference integration은 네 step.

## 7. 부록: 추가 correlation과 representation

History가 없는 MV policy의 SQ/MVS VQA와의 Pearson r은 0.373/0.577이고, MVS policy에서는 0.502/0.694다. 이는 temporal input을 제공할 때 temporal 능력과 action 성능의 관계가 더 드러난다는 관찰이다. 반면 main matched-input MV 대 MVS 비교와 서로 다른 질문이므로 혼동하지 않는다.

외부 VLM4VLA의 CALVIN ABC-D 평균 completed tasks를 재사용한 비교도 있다. 9개 backbone에서 전체 benchmark와의 r=0.8991은 기존 general score의 0.839보다 높다. RoboBench와 공통인 8개에서는 ours All r=0.9113, rho=0.7381; RoboBench object r=0.8845, rho=0.4762다. Ours MVS r=0.9409, rho=0.7306이다. 외부 결과를 재학습한 것이 아니며 cohort와 metric이 main RoboTwin과 다르다.

Task separability는 10 task × 32 sample, 총 320 question에서 측정한다. Decoder 상대 depth 25/50/75/100%에서 image token mean과 나머지 prompt token mean을 분리한다. Answer token은 넣지 않는다. Sample-centered, unit-normalized feature에 leave-one-out task centroid를 만들고 최대 cosine similarity task로 분류한다.

$$\widehat y_{i,d}=\arg\max_c\langle\widetilde x_{i,d},\widehat\mu_{c,d}^{(-i)}\rangle,\quad S(d)=\frac1n\sum_i\mathbb I[\widehat y_{i,d}=y_i].\tag{5}$$

Depth aggregate는 [S(.25)+2S(.50)+2S(.75)+S(1)]/6다. Pretrained feature의 aggregate separability는 MV success와 양의 rank correlation을 보이나, adaptation 후 language separability는 다섯 모델 모두 감소하고 visual은 네 모델에서 감소한다. 따라서 이 지표의 감소를 능력 소실의 직접 증명으로 해석하지 않는다. Task identity와 capability의 의미가 같지 않으며 representation 재구성이 있을 수 있다.

## 8. 부록: 개별 rollout 사례

Color ranking에서는 2B가 block을 움직이지만 순서를 맞추지 못하고 4B/9B는 성공한다. Size ranking에서는 9B가 반복해서 block을 재배치하면서 완료하지 못하지만 2B/4B는 성공한다. 저자들은 task 이해와 precise execution 병목이 다를 수 있음을 제시한다. 개별 사례는 모든 task에서 size 순위가 같다는 주장을 반박하는 예시이지 population-level causality를 확정하는 통계가 아니다.

## 9. 부록: 질문 생성과 quality review

- RDP: box center·intrinsics·inverse relative disparity로 pseudo-3D point를 만들어 거리 순서를 비교한다. Separation이 작아 모호한 pair는 제거한다. Metric 3D ground truth와 동일시하지 않는다.
- RPL: image plane과 relative depth로 방향 관계를 만든다. Direction boundary 인근은 제외한다.
- CVM: 동기 view의 같은 object를 지정하고 다른 object를 distractor로 삼는다. Camera 제거만으로 풀리지 않도록 색과 option 순서를 조절한다.
- VT: 지정 target camera의 동시 관측을 고른다. 다른 camera/충분히 떨어진 시점이 distractor다. MVS의 추가 관측이 target view 정답을 직접 노출하지 않게 한다.
- TCP: 직접 manipulated object와 destination/reference를 구분하고 visibility, box size, overlap을 점검한다. Target을 다른 box로 바꾸지 않고 정답 후보를 accept/reject한다.
- TD: 실제 robot motion을 calibration으로 이미지에 투영하고 색·화살표로 후보를 구별한다. Endpoint/shape가 지나치게 비슷한 motion은 제거한다.
- NSP: step 앞 1/4은 현재 step, 뒤 1/4은 다음 step을 label로 쓰고 중간은 제외한다. SQ/MVS의 마지막 frame이 현재 상태다.
- LHP: 최소 세 step이 남아야 하며 정답은 annotation 순서를 유지한다. 재배열·생략·삽입으로 오답을 만든다.
- PR: label은 annotation된 step 안의 normalized temporal position을 정수 %로 표현한다. 오답은 최소 15 pp 차이다. 다른 episode의 0/50/100% reference도 제공한다. Physical progress의 균일한 측정값이라고 전제하지 않는다.
- LER: gripper 6D pose, task planning, gripper state, human intervention, no observable failure 중 관측으로 지지되는 원인을 고른다. 단순히 미완료인 sequence를 failure로 취급하지 않는다.

MVS는 세 시점에 동기 관측을 구성하고 camera 순서를 유지한다. TCP는 초기 scene에 유효한 history가 없으므로 MVS question이 없다. Quality control은 observation screening, task-specific validation, manual review 및 release consistency check로 이뤄진다. Overall rejection과 manual-stage rejection은 분모가 다르다. 일부 task의 높은 rejection은 annotation/visual ambiguity를 해결하는 사람 검토 비용을 보여 준다.

![그림 7: task별 question construction](figures/figure-07-1.png)

### LLM 사용 고지

저자들은 문장·코드·분석·실험 결과 정리에 OpenAI Codex를, data screening과 annotation에 Qwen3.5-35B-A3B 및 Codex를 사용했다고 명시한다. 아이디어·가설·실험 설계·주장·결론은 저자가 수립했고 AI-assisted 자료를 검토하고 책임진다고 밝힌다. 이 자료의 한국어 편집 역시 AI-assisted이며 원저자 검수를 받지 않았다.

## 편집 범위와 검증 경계

- Main technical sections의 구조와 핵심 수식을 보존했다. 본문 표 데이터 및 부록 표 데이터는 아래 literal row export로 전체 보존한다. Multirow header는 원문 병합 구조가 사라지므로 caption·원문과 함께 읽는다.
- 원문 figure 1–15를 local PNG/SVG로 보존하고 SHA-256, PNG decoding/SVG XML 및 script 부재를 확인했다. Metadata의 caption/URL이 source of truth다.
- 모델 학습, robot rollout, 실제 차량 실험, NPU benchmark는 수행하지 않았다. 교육 자료의 toy 계산은 별도 검증이며 논문 재현을 뜻하지 않는다.
- 본 연구는 robot manipulation이다. 자율주행 representation transfer에 연구 질문을 이식할 수 있으나 driving closed-loop success나 safety claim은 없다.

## 원문 표 1–14: 전체 수치 데이터 보존

원문 merged header는 아래에서 cell 단위 literal row로 보존한다. 행마다 cell 수가 다를 수 있으며, 빈칸은 원문의 rowspan/colspan 자리일 수 있다. Native HTML의 수식 accessible text가 중복되는 셀은 원문 값을 임의로 고치지 않았다. 표 5의 복수 패널은 원문 header와 함께 읽는다. 값의 단위·분모는 각 caption을 따른다. 이 절의 영문 caption은 원문 CC BY 4.0에 따른 재수록이다.

### 표 1. 기존 benchmark·VLM–VLA 연구 비교

Table 1 : Comparison of embodied VLM benchmarks and VLM–VLA studies.
SR denotes downstream success rate. Correlation analysis relates VLM scores to VLA SR. VLA training by input type distinguishes between training VLA policies with current frames alone and training them with additional historical frames.

```text
 | VLM assessment | Action and control | Capability–control link
Work | Skill evaluation | Input-type breakdown | Simulated and real-world data | Closed-loop VLA evaluation | Multiple backbones | VLA training by input type | Correlation analysis | Mechanisms of capability transfer
Embodied VLM benchmarks
PhysBench [ 12 ] | ✓ \checkmark | × \times | ✓ \checkmark | × \times | × \times | × \times | × \times | × \times
EmbodiedBench [ 50 ] | ✓ \checkmark | × \times | × \times | × \times | × \times | × \times | × \times | × \times
Robo2VLM [ 9 ] | ✓ \checkmark | × \times | × \times | × \times | × \times | × \times | × \times | × \times
MV-RoboBench [ 16 ] | ✓ \checkmark | × \times | × \times | × \times | × \times | × \times | × \times | × \times
RoboBench [ 30 ] | ✓ \checkmark | × \times | × \times | ✓ \checkmark | × \times | × \times | ✓ \checkmark | × \times
RoboProcessBench [ 49 ] | ✓ \checkmark | × \times | × \times | × \times | × \times | × \times | × \times | × \times
ManipBench [ 55 ] | ✓ \checkmark | × \times | ✓ \checkmark | × \times | × \times | × \times | × \times | × \times
VLM–VLA studies
RoboVLMs [ 26 ] | × \times | × \times | × \times | ✓ \checkmark | ✓ \checkmark | × \times | × \times | × \times
VLM4VLA [ 53 ] | × \times | × \times | × \times | ✓ \checkmark | ✓ \checkmark | × \times | ✓ \checkmark | × \times
VLANeXt [ 48 ] | × \times | × \times | × \times | ✓ \checkmark | ✓ \checkmark | × \times | × \times | × \times
VLA-Adapter [ 47 ] | × \times | × \times | × \times | ✓ \checkmark | ✓ \checkmark | × \times | × \times | × \times
ERIQ / GenieReasoner [ 29 ] | ✓ \checkmark | × \times | × \times | ✓ \checkmark | × \times | × \times | ✓ \checkmark | × \times
CometVLA [ 46 ] | ✓ \checkmark | × \times | ✓ \checkmark | ✓ \checkmark | × \times | × \times | ✓ \checkmark | × \times
Activation steering [ 21 ] | × \times | × \times | × \times | ✓ \checkmark | ✓ \checkmark | × \times | × \times | × \times
VLA-Trace [ 40 ] | × \times | × \times | × \times | ✓ \checkmark | ✓ \checkmark | × \times | × \times | × \times
Act2Answer [ 22 ] | ✓ \checkmark | × \times | × \times | ✓ \checkmark | ✓ \checkmark | × \times | × \times | ✓ \checkmark
VLM-VLA (ours) | ✓ \checkmark | ✓ \checkmark | ✓ \checkmark | ✓ \checkmark | ✓ \checkmark | ✓ \checkmark | ✓ \checkmark | ✓ \checkmark
```

### 표 2. 12개 VLM의 task별 accuracy

Table 2 : Accuracy (%) of 12 VLMs on VLM-VLA-Bench. Each task pools its available input settings by sample count. Overall accuracy pools all 11,376 examples. Bold and underlining mark the highest and second-highest accuracies in each column, respectively.

```text
 | Spatial understanding | Semantic understanding | Planning | Progress and failure |
Model | RDP | RPL | CVM | VT | TCP | TD | NSP | LHP | PR | LER | Overall
General VLMs
Qwen3.5-9B | 71.03 | 33.29 | 80.79 | 20.43 | 89.83 | 45.90 | 38.15 | 78.47 | 30.97 | 39.09 | 44.64
Qwen3.5-4B | 64.25 | 32.59 | 73.58 | 22.03 | 87.85 | 45.56 | 40.59 | 74.64 | 31.91 | 36.88 | 43.58
Qwen3.5-2B | 39.29 | 22.35 | 74.67 | 23.73 | 80.05 | 38.84 | 33.28 | 42.58 | 31.32 | 33.95 | 36.35
Qwen3-VL-4B | 24.35 | 18.66 | 35.59 | 25.97 | 50.86 | 28.59 | 35.38 | 65.07 | 25.81 | 40.19 | 31.21
InternVL3-2B | 24.19 | 22.08 | 87.99 | 26.51 | 31.57 | 30.30 | 26.81 | 44.50 | 27.16 | 33.95 | 30.47
Qwen2.5-VL-3B | 25.19 | 16.78 | 37.77 | 25.39 | 47.69 | 34.97 | 28.07 | 50.24 | 22.93 | 30.42 | 28.43
PaliGemma-3B | 26.12 | 16.09 | 37.55 | 24.69 | 40.95 | 29.50 | 23.78 | 27.75 | 26.22 | 18.81 | 25.28
SmolVLM2-2.2B | 24.42 | 10.65 | 31.22 | 25.07 | 26.16 | 23.58 | 26.55 | 28.23 | 29.56 | 28.29 | 24.71
Embodied VLMs
HY-Embodied-0.5 | 35.44 | 21.45 | 38.43 | 23.31 | 71.99 | 32.35 | 32.86 | 40.91 | 30.73 | 25.79 | 32.06
RoboBrain2.0-7B | 29.12 | 14.90 | 42.36 | 25.23 | 43.86 | 31.89 | 28.99 | 64.35 | 25.75 | 33.95 | 29.76
Embodied-R1-3B | 26.96 | 16.99 | 48.47 | 24.16 | 37.78 | 31.78 | 27.23 | 58.13 | 20.35 | 28.73 | 27.59
Cosmos-Reason1-7B | 26.96 | 12.81 | 35.37 | 25.81 | 28.40 | 31.78 | 32.27 | 54.07 | 30.62 | 33.95 | 28.73
```

### 표 3. VQA와 closed-loop success의 correlation

Table 3 : Correlations between VQA accuracy and closed-loop success across five backbones. (SV = = single-view, MV = = multi-view, MVS = = multi-view sequential, All = = full benchmark)

```text
VLA | MV | MVS
VQA | SV | MV | All | SV | MVS | All
r r | 0.693 | 0.845 | 0.720 | 0.793 | 0.694 | 0.785
ρ \rho | 0.800 | 0.800 | 0.800 | 0.900 | 0.900 | 0.900
p p | 0.133 | 0.133 | 0.133 | 0.083 | 0.083 | 0.083
```

### 표 4. Decoder layer별 single-projector patching

Table 4 : Single-projector patching by decoder layer. Mean q q is the fraction of the action difference recovered along the donor direction. Pairs gives the number of scene pairs (out of 16) with q > 0 q>0 in both directions. Bold and underlining mark the layers with the highest and second-highest mean q q , respectively, in both settings.

```text
 | Layer | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14
Q1 | Mean q q | -0.0001 | 0.0000 | 0.0002 | 0.0010 | 0.0026 | 0.0014 | 0.0018 | 0.0062
 | Pairs | 5 | 8 | 9 | 11 | 13 | 15 | 15 | 15
Q2 | Mean q q | 0.0004 | -0.0002 | 0.0006 | 0.0010 | 0.0056 | 0.0026 | 0.0023 | 0.0222
 | Pairs | 8 | 3 | 10 | 7 | 13 | 10 | 13 | 9
 | Layer | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30
Q1 | Mean q q | 0.0092 | 0.0274 | 0.0611 | 0.1209 | 0.2035 | 0.1308 | 0.2369 | 0.1539
 | Pairs | 15 | 15 | 16 | 16 | 16 | 16 | 16 | 16
Q2 | Mean q q | 0.0139 | 0.0305 | 0.0922 | 0.1449 | 0.1495 | 0.1362 | 0.2383 | 0.1196
 | Pairs | 12 | 11 | 16 | 16 | 16 | 15 | 16 | 15
```

### 표 5. Task·visual input별 VQA accuracy

Table 5 : VLM accuracy (%) by task and visual input type. SV, MV, SQ, and MVS denote single-view, multi-view, sequential, and multi-view sequential inputs. Each column pools examples by sample count. All covers all 11,376 examples. Bold and underlining denote the highest and second-highest distinct accuracies in each column.

```text
Model | RDP | RPL | CVM | VT | TCP
 | SV | MV | MVS | SV | MV | MVS | MV | MVS | MV | MVS | SV | MV
Qwen3.5-9B | 78.08 | 72.12 | 59.63 | 33.33 | 36.56 | 28.23 | 83.45 | 76.67 | 18.99 | 22.09 | 89.67 | 89.97
Qwen3.5-4B | 75.80 | 66.17 | 45.34 | 35.35 | 33.74 | 27.15 | 76.98 | 68.33 | 22.37 | 21.63 | 87.77 | 87.92
Qwen3.5-2B | 40.64 | 40.71 | 35.09 | 23.84 | 21.97 | 20.97 | 83.81 | 60.56 | 23.16 | 24.40 | 75.82 | 84.06
Qwen3-VL-4B | 23.06 | 23.79 | 27.02 | 19.80 | 16.52 | 20.43 | 23.74 | 53.89 | 25.94 | 26.01 | 53.80 | 48.07
InternVL3-2B | 22.60 | 23.98 | 26.71 | 21.21 | 21.79 | 23.66 | 95.68 | 76.11 | 27.53 | 25.32 | 31.79 | 31.36
Qwen2.5-VL-3B | 22.15 | 28.25 | 24.22 | 14.55 | 16.17 | 20.70 | 48.20 | 21.67 | 23.66 | 27.39 | 45.65 | 49.61
PaliGemma-3B | 27.63 | 24.54 | 26.71 | 16.77 | 16.52 | 14.52 | 47.84 | 21.67 | 25.65 | 23.59 | 52.45 | 30.08
SmolVLM2-2.2B | 24.66 | 23.79 | 25.16 | 9.90 | 11.07 | 11.02 | 26.62 | 38.33 | 26.34 | 23.59 | 23.37 | 28.79
HY-Embodied-0.5 | 36.76 | 34.76 | 34.78 | 24.04 | 21.79 | 17.47 | 42.81 | 31.67 | 22.86 | 23.82 | 73.37 | 70.69
RoboBrain2.0-7B | 27.85 | 25.28 | 37.27 | 13.33 | 13.71 | 18.82 | 35.61 | 52.78 | 25.35 | 25.09 | 40.76 | 46.79
Embodied-R1-3B | 22.83 | 27.51 | 31.68 | 15.56 | 15.99 | 20.43 | 62.95 | 26.11 | 23.26 | 25.20 | 32.07 | 43.19
Cosmos-Reason1-7B | 25.80 | 26.39 | 29.50 | 10.71 | 12.13 | 16.67 | 30.58 | 42.78 | 23.26 | 28.77 | 26.63 | 30.08
Model | TD | NSP | LHP | PR | LER | Overall
 | SV | MV | MVS | SV | SQ | MVS | SV | SQ | MVS | SV | MV | SQ | MVS | SQ | MVS | MVS | All
Qwen3.5-9B | 50.12 | 43.55 | 39.59 | 36.60 | 40.47 | 37.64 | 78.97 | 81.25 | 74.16 | 33.33 | 34.53 | 24.10 | 33.62 | 42.00 | 36.18 | 36.83 | 44.64
Qwen3.5-4B | 50.12 | 43.95 | 37.56 | 38.56 | 42.04 | 41.67 | 75.11 | 72.92 | 75.28 | 26.76 | 32.90 | 30.12 | 34.35 | 35.54 | 38.24 | 35.79 | 43.58
Qwen3.5-2B | 40.18 | 37.90 | 37.06 | 31.37 | 32.11 | 37.07 | 44.64 | 37.50 | 42.70 | 35.68 | 33.88 | 28.71 | 30.71 | 33.92 | 33.97 | 31.89 | 36.35
Qwen3-VL-4B | 27.48 | 28.23 | 31.47 | 31.81 | 33.42 | 42.24 | 62.23 | 65.62 | 71.91 | 35.68 | 31.92 | 22.49 | 22.42 | 40.09 | 40.29 | 31.70 | 31.21
InternVL3-2B | 35.57 | 28.23 | 21.32 | 27.45 | 26.89 | 25.86 | 45.92 | 43.75 | 41.57 | 36.62 | 31.92 | 22.89 | 25.18 | 33.92 | 33.97 | 29.49 | 30.47
Qwen2.5-VL-3B | 41.34 | 29.44 | 27.92 | 28.10 | 25.85 | 30.46 | 47.64 | 52.08 | 55.06 | 30.05 | 28.01 | 18.88 | 21.40 | 27.17 | 33.68 | 27.19 | 28.43
PaliGemma-3B | 33.49 | 26.61 | 24.37 | 22.44 | 25.33 | 23.85 | 29.18 | 27.08 | 24.72 | 32.39 | 28.01 | 23.90 | 25.18 | 18.80 | 18.82 | 22.38 | 25.28
SmolVLM2-2.2B | 22.86 | 25.40 | 22.84 | 27.02 | 26.37 | 26.15 | 26.18 | 33.33 | 28.09 | 30.05 | 26.38 | 25.90 | 33.48 | 23.20 | 33.38 | 27.08 | 24.71
HY-Embodied-0.5 | 37.18 | 27.42 | 27.92 | 30.28 | 32.38 | 36.78 | 42.92 | 35.42 | 41.57 | 24.41 | 26.06 | 28.11 | 36.68 | 24.08 | 27.50 | 29.38 | 32.06
RoboBrain2.0-7B | 34.18 | 28.23 | 31.47 | 29.85 | 24.80 | 32.47 | 67.81 | 56.25 | 64.04 | 19.72 | 19.54 | 20.88 | 33.92 | 33.92 | 33.97 | 32.02 | 29.76
Embodied-R1-3B | 30.48 | 34.27 | 31.47 | 25.71 | 26.63 | 29.89 | 58.37 | 58.33 | 57.30 | 23.00 | 18.24 | 19.28 | 21.25 | 25.26 | 32.21 | 27.40 | 27.59
Cosmos-Reason1-7B | 32.79 | 29.84 | 31.98 | 30.94 | 31.33 | 35.06 | 51.07 | 53.12 | 62.92 | 32.39 | 31.92 | 28.11 | 31.30 | 33.92 | 33.97 | 31.28 | 28.73
```

### 표 6. SV 대비 input subset별 accuracy 차이

Table 6 : Accuracy differences (percentage points) relative to single-view (SV) inputs within each task. MV, SQ, and MVS denote multi-view, sequential, and multi-view sequential inputs. Mean averages the eight MV/SQ comparisons; the final row averages each column across models. Differences are computed from exact correct-answer counts before rounding.

```text
 | MV/SQ relative to SV | MVS relative to SV
Model | LHP | NSP | PR | PR | RDP | RPL | TCP | TD | Mean | RDP | RPL | TD | NSP | LHP | PR
 | SQ | SQ | MV | SQ | MV | MV | MV | MV |  | MVS | MVS | MVS | MVS | MVS | MVS
General VLMs
Qwen3.5-9B | +2.28 | +3.87 | +1.19 | -9.24 | -5.96 | +3.22 | +0.30 | -6.57 | -1.36 | -18.45 | -5.11 | -10.52 | +1.04 | -4.81 | +0.29
Qwen3.5-4B | -2.19 | +3.47 | +6.14 | +3.36 | -9.63 | -1.61 | +0.15 | -6.16 | -0.81 | -30.46 | -8.20 | -12.55 | +3.10 | +0.17 | +7.59
Qwen3.5-2B | -7.14 | +0.74 | -1.80 | -6.97 | +0.07 | -1.87 | +8.25 | -2.28 | -1.38 | -5.55 | -2.87 | -3.13 | +5.70 | -1.94 | -4.97
Qwen3-VL-4B | +3.39 | +1.61 | -3.76 | -13.19 | +0.73 | -3.28 | -5.73 | +0.74 | -2.43 | +3.96 | +0.63 | +3.99 | +10.43 | +9.68 | -13.26
InternVL3-2B | -2.17 | -0.56 | -4.70 | -13.73 | +1.37 | +0.58 | -0.43 | -7.34 | -3.37 | +4.11 | +2.44 | -14.25 | -1.59 | -4.35 | -11.44
Qwen2.5-VL-3B | +4.44 | -2.26 | -2.03 | -11.17 | +6.11 | +1.62 | +3.96 | -11.90 | -1.40 | +2.08 | +6.15 | -13.42 | +2.36 | +7.42 | -8.65
PaliGemma-3B | -2.10 | +2.89 | -4.38 | -8.50 | -3.09 | -0.25 | -22.37 | -6.87 | -5.58 | -0.92 | -2.25 | -9.12 | +1.41 | -4.47 | -7.21
SmolVLM2-2.2B | +7.15 | -0.64 | -3.66 | -4.14 | -0.87 | +1.17 | +5.42 | +2.54 | +0.87 | +0.50 | +1.12 | -0.02 | -0.87 | +1.91 | +3.43
Embodied VLMs
HY-Embodied-0.5 | -7.50 | +2.09 | +1.65 | +3.70 | -2.00 | -2.25 | -2.68 | -9.76 | -2.09 | -1.98 | -6.57 | -9.26 | +6.50 | -1.35 | +12.27
RoboBrain2.0-7B | -11.56 | -5.04 | -0.17 | +1.17 | -2.58 | +0.37 | +6.03 | -5.95 | -2.22 | +9.41 | +5.48 | -2.71 | +2.62 | -3.77 | +14.20
Embodied-R1-3B | -0.04 | +0.92 | -4.76 | -3.73 | +4.68 | +0.44 | +11.12 | +3.79 | +1.55 | +8.85 | +4.87 | +0.99 | +4.18 | -1.07 | -1.75
Cosmos-Reason1-7B | +2.05 | +0.39 | -0.47 | -4.28 | +0.59 | +1.42 | +3.45 | -2.96 | +0.02 | +3.70 | +5.96 | -0.81 | +4.12 | +11.85 | -1.10
Mean across models | -1.11 | +0.62 | -1.40 | -5.56 | -0.88 | -0.04 | +0.62 | -4.39 | -1.52 | -2.06 | +0.14 | -5.90 | +3.25 | +0.77 | -0.88
```

### 표 7. Language backbone의 depth와 width

Table 7 : Language-backbone depth and width of the five VLMs.
Depth denotes the number of decoder blocks;
width denotes the hidden-state dimension.
Vision encoders, multimodal projectors, and action heads
are excluded.

```text
Model | Depth | Hidden size
Qwen3.5-2B | 24 | 2048
Qwen3.5-4B | 32 | 2560
Qwen3.5-9B | 32 | 4096
Qwen3-VL-4B | 36 | 2560
SmolVLM2-2.2B | 24 | 2048
```

### 표 8. 공통 VLA training 설정

Table 8 : Shared training settings and visual-input configurations for the ten VLA policies.

```text
Setting | MV | MVS
Training mixture | RoboTwin, 50 tasks
Images per observation | 3 views at the current time | 3 views at each of 3 time points
Temporal offsets (seconds) | [ 0 ] [0] | [ − 1 , − 0.5 , 0 ] [-1,-0.5,0]
Training updates / seed | 450,000 / 42
Fine-tuning scope | Backbone, projectors, and action model; no frozen modules
Optimizer | AdamW; β = ( 0.9 , 0.95 ) \beta=(0.9,0.95) , ϵ = 10 − 8 \epsilon=10^{-8} , weight decay 10 − 8 10^{-8}
Learning rates | VLM interface: 10 − 5 10^{-5} ; projectors and action model: 10 − 4 10^{-4}
Schedule | Cosine decay; 5,000 warm-up updates; minimum LR 5 × 10 − 7 5\times 10^{-7}
Gradient norm clipping | 1.0
Effective global batch size | 64
Action representation | Absolute joint positions; horizon 50; dimension 14
Action-model width | 1,024; 16 attention heads of dimension 64
Action-model depth | Matches the backbone language-model depth
Normalization / dropout | AdaNorm / 0.2; final dropout enabled
Flow-time parameters | ( α , β , s ) = ( 1.5 , 1.0 , 0.999 ) (\alpha,\beta,s)=(1.5,1.0,0.999) ; 1,000 timestep buckets
Training repetitions / inference steps | 8 / 4
```

### 표 9. Adaptation 전후 task separability

Table 9 : VQA task separability before and after VLA adaptation (%). Scores summarize leave-one-out nearest-centroid accuracy over relative depths d ∈ { 0.25 , 0.50 , 0.75 , 1.00 } d\in\{0.25,0.50,0.75,1.00\} as [ S ⁡ ( 0.25 ) + 2 ​ S ​ ( 0.50 ) + 2 ​ S ​ ( 0.75 ) + S ⁡ ( 1.00 ) ] / 6 [S(0.25)+2S(0.50)+2S(0.75)+S(1.00)]/6 , the normalized trapezoidal area. Changes are in percentage points.

```text
 | Visual representations | Language representations
Backbone | Before | After | Change | Before | After | Change
SmolVLM2-2.2B | 67.76 | 58.91 | − 8.85 -8.85 | 95.42 | 90.83 | − 4.58 -4.58
Qwen3-VL-4B | 54.32 | 59.22 | + 4.90 +4.90 | 86.88 | 72.14 | − 14.74 -14.74
Qwen3.5-2B | 68.65 | 55.78 | − 12.86 -12.86 | 98.07 | 94.58 | − 3.49 -3.49
Qwen3.5-4B | 66.30 | 54.01 | − 12.29 -12.29 | 98.07 | 92.50 | − 5.57 -5.57
Qwen3.5-9B | 69.64 | 52.19 | − 17.45 -17.45 | 98.49 | 85.47 | − 13.02 -13.02
```

### 표 10. 외부 VLA 결과와의 correlation

Table 10 : Correlation between VLM capability scores and external downstream VLA performance. Columns distinguish the eight shared backbones and all nine VLM4VLA backbones. Bold and underline mark the highest and second-highest values in each column; – indicates unavailable results.

```text
 | 8 backbones | 9 backbones
Evaluation | r r | ρ \rho | r r
VLM4VLA (general) [ 53 ] | – | – | 0.839
RoboBench (object) [ 30 ] | 0.8845 | 0.4762 | –
Ours (All) | 0.9113 | 0.7381 | 0.8991
Ours (MVS) | 0.9409 | 0.7306 | –
```

### 표 11. 전체 sample rejection rate

Table 11 : Overall sample rejection rates (%). A dash indicates a task–input combination absent from the benchmark.

```text
Input | RDP | RPL | CVM | VT | TCP | TD | NSP | LHP | PR | LER
SV | 81.89 | 79.54 | – | – | 89.73 | 82.49 | 73.88 | 86.74 | 87.88 | –
MV | 62.03 | 59.84 | 53.67 | 18.87 | 68.32 | 83.04 | – | – | 75.02 | –
SQ | – | – | – | – | – | – | 77.46 | 94.35 | 70.69 | 89.53
MVS | 63.20 | 57.49 | 67.86 | 17.08 | – | 86.53 | 72.88 | 75.88 | 62.02 | 4.63
```

### 표 12. Manual-stage rejection rate

Table 12 : Manual rejection rates (%). A dash indicates a task–input combination absent from the benchmark.

```text
Input | RDP | RPL | CVM | VT | TCP | TD | NSP | LHP | PR | LER
SV | 58.44 | 53.04 | – | – | 70.72 | 82.49 | 69.82 | 72.26 | 78.99 | –
MV | 38.51 | 34.97 | 50.36 | 4.01 | 64.25 | 83.04 | – | – | 66.52 | –
SQ | – | – | – | – | – | – | 70.15 | 73.98 | 44.17 | 4.49
MVS | 63.20 | 57.49 | 67.86 | 17.08 | – | 86.53 | 72.88 | 75.88 | 62.02 | 4.63
```

### 표 13. MV policy의 50-task success

Table 13 : Task-level closed-loop success rates (%) of multi-view VLA policies at 450k training steps on RoboTwin. Each task is evaluated on 100 episodes. Mean is the unweighted average over all 50 tasks.

```text
Task | SmolVLM2-2.2B | Qwen3-VL-4B | Qwen3.5-2B | Qwen3.5-4B | Qwen3.5-9B
adjust_bottle | 99.00 | 100.00 | 99.00 | 100.00 | 100.00
beat_block_hammer | 76.00 | 77.00 | 79.00 | 84.00 | 88.00
blocks_ranking_rgb | 71.00 | 84.00 | 97.00 | 93.00 | 91.00
blocks_ranking_size | 58.00 | 63.00 | 72.00 | 58.00 | 66.00
click_alarmclock | 13.00 | 12.00 | 4.00 | 5.00 | 6.00
click_bell | 25.00 | 39.00 | 4.00 | 18.00 | 39.00
dump_bin_bigbin | 95.00 | 95.00 | 97.00 | 94.00 | 89.00
grab_roller | 99.00 | 100.00 | 100.00 | 100.00 | 100.00
handover_block | 71.00 | 59.00 | 61.00 | 70.00 | 64.00
handover_mic | 83.00 | 85.00 | 97.00 | 91.00 | 92.00
hanging_mug | 35.00 | 15.00 | 30.00 | 52.00 | 35.00
lift_pot | 92.00 | 89.00 | 99.00 | 98.00 | 99.00
move_can_pot | 66.00 | 57.00 | 61.00 | 61.00 | 73.00
move_pillbottle_pad | 81.00 | 71.00 | 89.00 | 89.00 | 88.00
move_playingcard_away | 95.00 | 94.00 | 95.00 | 99.00 | 98.00
move_stapler_pad | 70.00 | 73.00 | 73.00 | 76.00 | 80.00
open_laptop | 100.00 | 100.00 | 100.00 | 100.00 | 100.00
open_microwave | 39.00 | 2.00 | 98.00 | 68.00 | 18.00
pick_diverse_bottles | 67.00 | 37.00 | 71.00 | 62.00 | 74.00
pick_dual_bottles | 83.00 | 47.00 | 79.00 | 69.00 | 88.00
place_a2b_left | 70.00 | 85.00 | 83.00 | 86.00 | 86.00
place_a2b_right | 71.00 | 82.00 | 79.00 | 82.00 | 85.00
place_bread_basket | 74.00 | 78.00 | 78.00 | 80.00 | 82.00
place_bread_skillet | 72.00 | 79.00 | 80.00 | 83.00 | 87.00
place_burger_fries | 95.00 | 86.00 | 96.00 | 90.00 | 97.00
place_can_basket | 57.00 | 48.00 | 56.00 | 57.00 | 66.00
place_cans_plasticbox | 87.00 | 63.00 | 91.00 | 79.00 | 88.00
place_container_plate | 98.00 | 96.00 | 98.00 | 97.00 | 98.00
place_dual_shoes | 79.00 | 75.00 | 82.00 | 84.00 | 83.00
place_empty_cup | 100.00 | 100.00 | 100.00 | 100.00 | 100.00
place_fan | 85.00 | 86.00 | 94.00 | 91.00 | 92.00
place_mouse_pad | 68.00 | 77.00 | 71.00 | 72.00 | 72.00
place_object_basket | 86.00 | 79.00 | 80.00 | 78.00 | 86.00
place_object_scale | 79.00 | 81.00 | 84.00 | 88.00 | 87.00
place_object_stand | 92.00 | 85.00 | 88.00 | 89.00 | 88.00
place_phone_stand | 93.00 | 90.00 | 94.00 | 94.00 | 95.00
place_shoe | 96.00 | 96.00 | 99.00 | 96.00 | 98.00
press_stapler | 99.00 | 98.00 | 100.00 | 100.00 | 99.00
put_bottles_dustbin | 41.00 | 18.00 | 76.00 | 55.00 | 73.00
put_object_cabinet | 83.00 | 65.00 | 80.00 | 80.00 | 88.00
rotate_qrcode | 87.00 | 84.00 | 96.00 | 91.00 | 94.00
scan_object | 89.00 | 90.00 | 87.00 | 89.00 | 97.00
shake_bottle | 98.00 | 98.00 | 99.00 | 100.00 | 99.00
shake_bottle_horizontally | 99.00 | 97.00 | 99.00 | 99.00 | 100.00
stack_blocks_three | 45.00 | 44.00 | 63.00 | 40.00 | 52.00
stack_blocks_two | 83.00 | 85.00 | 95.00 | 83.00 | 85.00
stack_bowls_three | 55.00 | 43.00 | 69.00 | 65.00 | 76.00
stack_bowls_two | 80.00 | 85.00 | 98.00 | 89.00 | 97.00
stamp_seal | 51.00 | 67.00 | 66.00 | 70.00 | 78.00
turn_switch | 74.00 | 77.00 | 71.00 | 76.00 | 81.00
Mean | 76.08 | 72.72 | 81.14 | 79.40 | 81.94
```

### 표 14. MVS policy의 50-task success

Table 14 : Task-level closed-loop success rates (%) of multi-view sequential VLA policies at 450k training steps on RoboTwin. Each task is evaluated on 100 episodes. Mean is the unweighted average over all 50 tasks.

```text
Task | SmolVLM2-2.2B | Qwen3-VL-4B | Qwen3.5-2B | Qwen3.5-4B | Qwen3.5-9B
adjust_bottle | 100.00 | 98.00 | 100.00 | 100.00 | 100.00
beat_block_hammer | 89.00 | 83.00 | 89.00 | 90.00 | 92.00
blocks_ranking_rgb | 89.00 | 87.00 | 85.00 | 92.00 | 96.00
blocks_ranking_size | 70.00 | 63.00 | 54.00 | 71.00 | 68.00
click_alarmclock | 100.00 | 100.00 | 100.00 | 100.00 | 100.00
click_bell | 100.00 | 100.00 | 100.00 | 100.00 | 100.00
dump_bin_bigbin | 95.00 | 97.00 | 98.00 | 96.00 | 94.00
grab_roller | 100.00 | 100.00 | 100.00 | 100.00 | 100.00
handover_block | 76.00 | 56.00 | 78.00 | 87.00 | 83.00
handover_mic | 91.00 | 80.00 | 92.00 | 94.00 | 95.00
hanging_mug | 40.00 | 48.00 | 42.00 | 43.00 | 66.00
lift_pot | 90.00 | 78.00 | 75.00 | 96.00 | 95.00
move_can_pot | 74.00 | 54.00 | 68.00 | 75.00 | 83.00
move_pillbottle_pad | 85.00 | 83.00 | 85.00 | 91.00 | 96.00
move_playingcard_away | 100.00 | 100.00 | 98.00 | 99.00 | 99.00
move_stapler_pad | 71.00 | 76.00 | 72.00 | 83.00 | 87.00
open_laptop | 99.00 | 99.00 | 99.00 | 100.00 | 100.00
open_microwave | 48.00 | 2.00 | 49.00 | 31.00 | 39.00
pick_diverse_bottles | 58.00 | 42.00 | 60.00 | 77.00 | 80.00
pick_dual_bottles | 75.00 | 51.00 | 62.00 | 86.00 | 91.00
place_a2b_left | 65.00 | 85.00 | 80.00 | 89.00 | 89.00
place_a2b_right | 73.00 | 76.00 | 83.00 | 91.00 | 86.00
place_bread_basket | 77.00 | 75.00 | 80.00 | 88.00 | 81.00
place_bread_skillet | 77.00 | 78.00 | 79.00 | 85.00 | 87.00
place_burger_fries | 91.00 | 92.00 | 91.00 | 94.00 | 95.00
place_can_basket | 67.00 | 66.00 | 53.00 | 76.00 | 70.00
place_cans_plasticbox | 92.00 | 78.00 | 90.00 | 95.00 | 98.00
place_container_plate | 99.00 | 97.00 | 96.00 | 99.00 | 98.00
place_dual_shoes | 83.00 | 83.00 | 86.00 | 88.00 | 88.00
place_empty_cup | 98.00 | 100.00 | 99.00 | 100.00 | 100.00
place_fan | 89.00 | 81.00 | 90.00 | 91.00 | 93.00
place_mouse_pad | 81.00 | 76.00 | 76.00 | 82.00 | 85.00
place_object_basket | 79.00 | 77.00 | 76.00 | 92.00 | 78.00
place_object_scale | 78.00 | 84.00 | 82.00 | 94.00 | 87.00
place_object_stand | 90.00 | 94.00 | 89.00 | 93.00 | 90.00
place_phone_stand | 95.00 | 97.00 | 95.00 | 97.00 | 99.00
place_shoe | 96.00 | 98.00 | 99.00 | 99.00 | 99.00
press_stapler | 99.00 | 100.00 | 99.00 | 98.00 | 100.00
put_bottles_dustbin | 42.00 | 11.00 | 60.00 | 82.00 | 74.00
put_object_cabinet | 74.00 | 68.00 | 79.00 | 94.00 | 86.00
rotate_qrcode | 94.00 | 92.00 | 97.00 | 90.00 | 94.00
scan_object | 85.00 | 81.00 | 93.00 | 92.00 | 97.00
shake_bottle | 100.00 | 99.00 | 100.00 | 100.00 | 100.00
shake_bottle_horizontally | 99.00 | 100.00 | 99.00 | 100.00 | 100.00
stack_blocks_three | 58.00 | 44.00 | 71.00 | 77.00 | 85.00
stack_blocks_two | 96.00 | 84.00 | 92.00 | 97.00 | 98.00
stack_bowls_three | 68.00 | 41.00 | 70.00 | 73.00 | 78.00
stack_bowls_two | 89.00 | 82.00 | 91.00 | 96.00 | 98.00
stamp_seal | 70.00 | 69.00 | 61.00 | 80.00 | 83.00
turn_switch | 68.00 | 82.00 | 71.00 | 76.00 | 69.00
Mean | 82.44 | 77.74 | 82.66 | 88.38 | 88.98
```

## 부록 그림 8–15와 caption

![그림 8](figures/figure-08-1.png)

그림 8. MV policy의 task별 Pearson·Spearman·exact p heatmap. Zero variance는 undefined다.

![그림 9](figures/figure-09-1.png)

그림 9. MVS policy의 task별 correlation. 그림 8과 같은 task/scale을 사용한다.

![그림 10](figures/figure-10-1.png)

그림 10. Adaptation 전후 visual representation PCA. 각 point cloud는 표시를 위해 RMS radius를 맞췄다.

![그림 11](figures/figure-11-1.svg)

그림 11. Task separability와 downstream success의 관계. Final layer가 항상 가장 좋은 지표는 아니다.

![그림 12](figures/figure-12-1.png)

그림 12. Color ranking: 2B 실패, 4B/9B 성공인 개별 rollout 사례.

![그림 13](figures/figure-13-1.png)

그림 13. Size ranking: 2B/4B 성공, 9B 실패인 개별 rollout 사례.

![그림 14](figures/figure-14-1.png)

그림 14. 실제 benchmark review interface. 표시된 local directory path는 원문에서 가렸다.

![그림 15](figures/figure-15-1.png)

그림 15. 기록상 reject된 trajectory/progress sample. 설명은 사후 시각 검토이며 원래 rejection log의 직접 사유가 아니다.
