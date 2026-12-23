---
title: "Native-RUA: Action Policy를 넘어 Robot 사용을 학습하기 — 한국어 기술 번역"
source_url: https://arxiv.org/html/2612.28879v1
hf_url: https://huggingface.co/papers/2612.28879
arxiv_id: "2612.28879"
arxiv_url: https://arxiv.org/abs/2612.28879v1
pdf_url: https://arxiv.org/pdf/2612.28879v1
week: 2026-W52
ingested_at_kst: 2026-12-23
selected_reason: "당주 후보 중 VLM의 calibrated 3D action grounding·event-bounded closed-loop·상태 memory를 함께 학습하는 높은 관련성의 신규 논문"
license: CC BY 4.0
translation_scope: "본문 1–6절의 기술 내용 중심 번역·압축, 핵심 수식 1–4 및 부록 C–F 해설; 모든 문장의 일대일 번역은 아님"
---

# Native-RUA: Action Policy를 넘어 Robot 사용을 학습하기

원저자: Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian 외. 원문 arXiv:2612.28879v1, CC BY 4.0. 원문 기여·결과는 저자 보고이며 아래 한국어 문장과 학습 해설은 편집·번역한 것입니다. 본문 구조와 기술적 조건은 유지하되 반복되는 선행 연구 열거는 압축했습니다. 부록 A–B의 상세 실험 문장은 생략하고, 표의 수치는 마지막 원문 표 보존 절에서 확인할 수 있습니다. 부록 C–F는 핵심 설계를 선별해 해설합니다. 모델 학습·robot rollout은 이 문서 작성 과정에서 재현하지 않았습니다.

## Abstract — 초록 번역

Robot manipulation에는 정밀한 motion과, 장면이 바뀌거나 motion이 실패했을 때 계획을 수정하는 능력이 필요합니다. Vision-language-action(VLA) 및 world-action model(WAM)은 짧은 horizon의 action을 학습합니다. Robot-use agent는 pretrained vision-language model(VLM)을 multi-turn control로 확장하지만, perception과 grasping을 외부 module에 맡기거나 calibrated 3D geometry에 대한 접근이 제한된 step-level action을 출력하는 경우가 많습니다.

본 연구는 RGB view와 robot state로부터 실행 가능한 Python subgoal을 작성하도록 post-training한 open-weight VLM, Native-RUA를 제안합니다. VLM이 target을 2D에서 localize하면 calibrated camera geometry가 그 지점을 object-relative motion에 사용할 3D anchor로 변환합니다. Guarded execution은 subgoal 완료 또는 motion anomaly 시 새로운 관측과 structured receipt를 반환합니다. State-versioned memory는 재사용 가능한 anchor를 전달하고, 장면 변화 뒤 오래된 관측을 refresh 대상으로 표시합니다.

저자들은 robot trajectory를 수집하고 continual pre-training, supervised fine-tuning(SFT), consolidation SFT를 결합한 반복적 online reinforcement learning으로 일반 robot primitive 사용을 학습합니다. Native-RUA-9B의 success rate는 RoboDojo 51.3%, clean-only 학습 후 randomized RoboTwin 2.0 55.6%, LIBERO·LIBERO-PRO·LIBERO-Plus의 benchmark 평균 84.4%입니다. 실제 dual-arm demonstration으로 calibrated hardware에서 runtime의 작동을 보입니다.

## 1. Introduction — 서론

하나의 foundation model 안에서 추상적 reasoning과 physical control을 결합하는 것은 embodied intelligence의 핵심 목표입니다. Action policy는 연속적인 motor control에 능하지만 명시적인 조합적 reasoning이 약하고, VLM은 풍부한 semantic reasoning을 하지만 native physical grounding이 부족합니다. VLA는 visual observation과 instruction을 짧은 action chunk로 변환하고, WAM은 미래 video를 함께 예측해 dynamics prior를 활용합니다. 저자들은 두 계열 모두 생소한 multi-step task의 조합, 배치 변화에 대한 일반화, 실행 실패 후 전략 수정에서 어려움을 겪는다고 설명합니다. 이는 모든 VLA에 대한 보편적 불가능성 정리가 아니라 본 논문의 문제 설정입니다.

다른 접근은 카메라 관측과 physical feedback을 이해하는 VLM을 multi-turn loop 안에 넣는 것입니다. 하지만 외부 segmentation·grasp module이나 수작업 skill을 제거하면 성능이 크게 낮아질 수 있습니다. Modular framework는 perception과 policy tool의 조합에 의존하며, 직접 action을 내는 VLM은 2D trace·고정 primitive·pose delta 같은 제한된 interface에서 3D 공간 추정과 긴 horizon을 동시에 다뤄야 합니다. Step마다 reasoning하면 motion이 잘리고 context가 커집니다. Reasoning을 없애면 실패 recovery가 어렵습니다.

저자들은 interaction 자체에 맞는 interface가 필요하다고 주장합니다. 공간적으로는 **어디에 있는가**와 **그 물체를 어떻게 조작하는가**를 나눕니다. Target pixel을 인식한 뒤 실제 위치는 calibrated geometry로 계산하고, 물체 중심의 interaction offset을 학습합니다. 시간적으로는 feedback controller가 처리하는 예측 가능한 free-space motion과, grasp·slip·collision처럼 결과가 불확실해지는 event를 나눕니다. VLM은 event-bounded subgoal 단위로 reasoning합니다.

이 설계의 세 축은 다음과 같습니다.

1. **Factorized 3D grounding**: 의미적인 2D keypoint를 VLM이 찾고 multi-view triangulation·support-plane projection·reprojection verification으로 metric 3D를 계산합니다.
2. **Object-relative trajectory**: 고정 workspace 좌표나 손의 누적 delta 대신 측정한 anchor에 offset·orientation을 결합합니다.
3. **Event-bounded execution과 memory**: 한 Python cell에 subgoal을 묶되 contact stall·slip·empty grasp에서 중단하고, persistent variable·state-version archive·32k context projection으로 다음 turn을 구성합니다.

## 2. Evolution of Embodied Intelligence — 접근법의 분류

### 2.1 VLA와 WAM

RT-2·OpenVLA는 discrete action token 예측을, Octo·π0·OpenVLA-OFT·π0.5 등은 continuous diffusion·flow matching·parallel regression을 활용합니다. Cross-embodiment training과 RL post-training도 발전해 왔습니다. WAM은 video world model을 이용해 action과 future visual state를 결합하고 물리적 변화의 prior를 얻습니다. 이 분류에서 중요한 차이는 future prediction의 존재와 action interface입니다. 미래를 예측한다는 사실만으로 실패를 진단하고 계획을 재작성하는 online agent가 되지는 않습니다.

### 2.2 Design-driven agent framework

- **Policy orchestration**: VLM이 pretrained policy를 subtask별로 호출합니다. Low-level policy가 실패하면 상위 planner의 자유도에도 한계가 있습니다.
- **Offline code synthesis**: 배포 전에 simulation으로 task script를 작성합니다. 정적인 script가 배포 중 contact anomaly에 적응하기는 어렵습니다.
- **Online RUA framework**: VLM을 loop 안에 유지하되 segmentation·grasp·skill library 또는 proprietary model에 의존합니다.

저자들은 이런 시스템에서 interface 재설계 비용, module 간 error 누적, model parameter 밖에 머무는 skill을 문제로 듭니다. 그렇다고 calibrated controller나 runtime engineering이 불필요하다는 주장은 아닙니다. Native-RUA 역시 그런 infrastructure를 사용합니다.

### 2.3 Data-driven native agent

Interaction trajectory와 physical feedback으로 VLM을 학습하는 방식입니다. Direct-action model은 외부 perception을 없애더라도 step-level interface에서 depth가 불명확하거나 initial pose에 묶일 수 있습니다. Native-RUA는 interactive code를 유지하면서 perception·planning·recovery를 weight에 학습하고, metric geometry와 guarded primitive는 계산·실행 도구로 둡니다. Code는 loop·condition·persistent variable을 표현하면서도 language model이 직접 학습할 수 있는 text라는 장점이 있습니다.

원문 Table 1은 이 분류를 action space, online reasoning, metric 3D grounding, internal perception, general skill, weight internalization으로 비교합니다. HTML의 일부 체크 표식은 text extraction에서 소실되어 아래 표 보존부의 빈 칸을 부정값으로 해석하면 안 됩니다.

## 3. Native-RUA — 방법

![Figure 2: runtime과 학습 pipeline](figures/fig_framework.png)

**Figure 2 번역:** Head·wrist view에서 대응 pixel을 찾고 3D anchor를 triangulate한 다음 grasp·lift waypoint를 anchor-relative하게 설정합니다. Grasp를 확인한 뒤 lift하며, guarded execution이 fresh RGB와 receipt를 다음 turn에 제공합니다. Data curation에서 얻은 trajectory는 CPT·SFT·online RL과 self-generated consolidation으로 이어집니다.

### 3.1 Overview and formulation

Model은 정해진 turn·time·physics-step budget에서 Python cell 또는 termination call을 출력합니다. Cell은 simulator의 private state나 evaluator에 접근하지 않는 persistent sandbox에서 실행합니다. Session adapter는 single-arm·bimanual simulation과 실제 hardware를 연결합니다.

Task-agnostic primitive의 세 범주는 (1) RGB와 arm·gripper·base state readout, (2) camera parameter와 2D↔3D geometry, (3) reachability·contact·slip guard를 포함한 motion 및 gripper control입니다. Depth map, 외부 segmenter, task-specific skill library는 제공하지 않습니다.

Turn k에서 context h_k는 instruction, primitive 설명, 최근 RGB, robot state, 과거 code·receipt를 담습니다. Model은 짧은 reasoning z_k와 cell c_k를 생성합니다.

\[
(z_k,c_k)\sim\pi_\theta(z_k,c_k\mid h_k).
\]

Simulation에서는 reasoning과 read-only query 동안 physics가 진행하지 않습니다. Motion call만 physics step을 전진시키고, target 도달·task 완료·contact stall·slip에서 종료합니다. 이 **pause 조건** 때문에 wall-clock model latency가 곧 동적 실제 환경의 feedback delay 성능을 입증하지는 않습니다.

Adapter는 reached pose, contact/holding status, remaining budget를 담은 receipt R_k와 관측을 돌려줍니다. 과거 reasoning은 prompt에서 제거하되 code·receipt와 anchor는 유지하고 context를 32k로 제한합니다.

### 3.2 Native robot-use agent

#### Factorized 3D spatial grounding

Waypoint에는 semantic pixel recognition, camera geometry, task-specific manipulation이 섞여 있습니다. Native-RUA는 첫째와 셋째를 학습하고 둘째는 분석적으로 계산합니다. Coordinate-grid RGB 또는 local image inspection으로 2D keypoint와 grasp yaw를 찾습니다. Crop의 grid label은 full-image index를 유지해 intrinsic과의 좌표 불일치를 피합니다. Local centroid·contour 계산은 semantic하게 선택한 작은 영역에서 수행하며 scene-wide color threshold와 구분됩니다.

Camera intrinsic K_v, camera-to-base rotation R_v, optical center o_v로 pixel을 unit ray d_v로 변환합니다.

\[
d_v={R_vK_v^{-1}[u_v,v_v,1]^T\over\|R_vK_v^{-1}[u_v,v_v,1]^T\|_2},\quad P_v=I-d_vd_v^T.
\]

원문 식 (1):

\[
\hat p_k=\left(\sum_v P_v\right)^{-1}\sum_vP_vo_v.
\tag{1}
\]

이는 모든 ray까지의 squared perpendicular distance 합을 최소화합니다. 한 view만 보이고 target이 알려진 수평면 z_0에 있다면 ray-plane intersection을 사용합니다.

\[
\hat p_k=o_v+{z_0-o_{v,z}\over d_{v,z}}d_v.
\]

단일 평면 가정은 높이가 다른 물체에 그대로 적용할 수 없습니다. Multi-view anchor는 충분한 parallax, 모든 camera 앞에 있는 positive depth, 각 view 3px 이내 reprojection을 요구합니다. 부록 D는 최소 parallax 1°를 명시합니다. 실패 시 diagnostic을 반환해 재관측을 유도합니다. 위치와 in-plane yaw가 metric anchor가 되지만, 잘못된 semantic correspondence나 calibration error를 기하학만으로 해결하지는 못합니다.

#### Object-relative trajectory modeling

원문 식 (2)는 hover·descend·grasp·lift 등 M_k waypoint를 measured anchor와 local offset으로 나눕니다.

\[
p_{k,m}=\hat p_k+\Delta p_{k,m},\quad m=1,\ldots,M_k.
\tag{2}
\]

Object orientation에 따라 offset도 돌아야 한다면 R_z(ψ_k)Δp를 적용합니다. Anchor는 episode별 배치이고 offset은 학습할 affordance입니다. Object가 이동하면 같은 offset에 새 anchor를 바인딩합니다. Base frame에서 계산하기 때문에 initial hand pose의 delta 누적과 분리됩니다. 이는 **올바른 keypoint·calibration·visibility·reachability라는 조건하의 geometric property**이지 전체 policy success에 대한 무조건적 invariance가 아닙니다.

#### Event-bounded temporal execution

Cell은 hover→descend→gripper close→holding check→lift를 한 turn에 묶을 수 있습니다. 예상하지 않은 contact stall이나 slip은 남은 statement를 abort합니다. Empty grasp면 destination까지 빈손으로 가지 않고 즉시 진단합니다. 의도한 접촉은 contact-expected flag를 설정해 일반 contact abort를 완화하되 safety force limit는 유지합니다.

Model call 수를 motor step 수가 아니라 subgoal transition·physical anomaly 수에 맞춥니다. 저자들의 curated LIBERO episode는 평균 4.6 turn입니다. 다만 event detector·controller와 code contract가 정확해야 하고, 임의 Python을 허용한다는 사실이 안전성을 자동 보장하지는 않습니다.

#### Episodic memory와 시공간 결합

1. **Persistent variable**: static destination 등의 coordinate를 floating-point variable로 유지해 가려져도 재사용합니다.
2. **State-version archive**: 관측·3D estimate에 physical-state version을 달고 scene-changing motion 뒤 이전 perceptual record를 stale로 표시합니다. 실제로 움직인 object는 새 RGB로 재측정해야 합니다.
3. **Bounded projection**: 시작 view를 pin하고 최근 image를 deduplicate하며 오래된 turn은 execution ledger로 줄입니다. Full archive를 삭제하지 않고 query 가능하게 둡니다.

Stale flag가 모든 static landmark의 수치 삭제를 뜻하지 않습니다. Observation evidence의 freshness와 persistent variable의 object별 재사용 가능성을 구분해야 합니다. Space는 무엇을 기억할지, event와 time은 언제 갱신할지를 결정합니다.

### 3.3 Data curation

Official demonstration을 subgoal로 분할하고, online anchor를 추정해 replay-verified code로 바꿉니다. 별도로 여러 teacher의 pure-RGB multi-turn rollout에서 active viewing·recovery를 수집합니다. RoboDojo·RoboTwin은 benchmark training protocol에서 randomization 없이 수집하고, LIBERO teacher exploration만 standard asset의 procedural perturbation을 추가합니다. Official PRO·Plus evaluation asset이나 split을 사용하지 않는다고 명시합니다.

Quality gate는 sampling hint를 제거하고 syntax error를 버리며 anomalous action의 loss를 mask합니다. 실패한 turn을 history에서 지우는 것이 아니라 **실패를 observation evidence로 보존하면서 모방 target에서 제외**하는 것이 핵심입니다. Syntax/name exception이나 새로운 관측 없이 physics도 진행하지 않는 무효 turn은 indexing 전에 제거합니다. 성공한 episode의 정상 진행과 recovery는 supervision합니다.

### 3.4 Model training

**Stage 1, CPT:** Spatial reasoning과 cross-benchmark robot code를 co-train해 grid readout, calibrated projection, primitive syntax를 맞춥니다. Shared initialization에 127k general VQA sample을 함께 사용합니다.

**Stage 2, SFT:** ViT는 freeze하고 visual projector와 language backbone을 업데이트합니다. CE는 syntax·decimal place·literal length를 학습하지만 digit 간 순서 거리를 직접 반영하지 않습니다. Recovery-masked CE에 digit distribution을 0–9로 renormalize한 Wasserstein-1 penalty를 더합니다.

\[
\mathcal L_{SFT}=-\mathbb E_\tau\sum_km_k[\gamma_r\log\pi_\theta(z_k|h_k)+\log\pi_\theta(c_k|h_k,z_k)]
+\lambda_{num}\mathbb E_{\tau,t}\sum_{d=0}^9\tilde p_{\theta,t}(d)|d-v_t^*|.
\tag{3}
\]

이는 **digit-level ordinal error**입니다. 여러 자리 숫자 전체의 metric coordinate error와 동일하지 않으며 CE를 대체하지 않습니다. 예를 들어 0.099와 0.100의 자리올림 문제는 이 항만으로 해결되지 않습니다.

**Stage 3, recursive improvement:** 현재 model의 multi-turn rollout을 group으로 모아 pass/fail이 섞인 group에 online GRPO를 적용하고, 새로 해결한 concise·error-free trajectory를 SFT pool에 추가해 consolidation합니다.

\[
\mathcal J_{RL}=\mathbb E\left[{1\over G}\sum_i{1\over L_i}\sum_k\mathcal L_{clip}(\theta;y_{i,k},\tilde A_{i,k})\right]
-\beta D_{KL}(\pi_\theta\|\pi_{ref}^{(r)})-\lambda_{anc}\mathcal L_{SFT}.
\tag{4}
\]

실패 episode도 초반 perception은 올바를 수 있으므로 early observation turn의 negative penalty를 면제하고 aggregate negative/positive advantage를 제한합니다. KL·SFT anchor로 forgetting을 억제합니다. LIBERO의 perturbed rollout에서는 negative gradient를 생략하는 등 benchmark별 설정은 다릅니다. RL의 탐색과 consolidation의 안정화를 번갈아 사용합니다.

## 4. Experiments — 실험

### 4.1 Setup와 protocol

Backbone은 Qwen3.5-9B입니다. Shared Stage 1 뒤 **Stage 2–3 checkpoint는 benchmark별로 specialize**합니다. 하나의 checkpoint가 모든 benchmark를 동시에 해결한다는 결과가 아닙니다. BF16, frozen ViT, trainable projector·language backbone, 32k input projection을 사용합니다. RoboDojo/RoboTwin은 greedy T=0, LIBERO는 T=1 sampling입니다.

| Benchmark | Train·evaluation 경계 | 평가 규모와 weighting |
|---|---|---|
| RoboDojo | dedicated training layout, domain randomization 없음 | 42 task, 3 seed, 6,300 episode; dimension·task aggregate 정의 구분 |
| RoboTwin 2.0 | clean-only train, evaluation seed ≥100000 | 50 task; clean 5,000 + randomized 5,000 |
| LIBERO | standard 40 task train; teacher/RL은 standard asset perturbation | 2,000 official episode |
| LIBERO-PRO | official evaluation split 미사용 학습 | 7,900 episode, 158 variant, 네 axis equal weighting |
| LIBERO-Plus | official evaluation split 미사용 학습 | 10,030 episode, official episode-weighted aggregate |

SFT episode는 RoboDojo 1,620, RoboTwin 10,203, LIBERO 6,410입니다. Recursive round 수는 각각 2·4·14이며 group size는 8·6·8입니다. Detailed hyperparameter는 원문 Table 7 보존부를 참조합니다. Simulation의 model reasoning 동안 physics pause 조건과 actual hardware의 time evolution을 혼동하면 안 됩니다.

### 4.2 Main results

#### 4.2.1 RoboDojo

Native-RUA의 전체 5-dimension SR 51.3%, partial-progress Score 59.8이며, 세 seed의 unrounded mean±sample std는 SR 51.25±0.32%, Score 59.83±0.12입니다. Open을 제외하면 52.9%/61.7입니다. Precision 66.5%·Open 44.8%가 강점이지만 Memory는 56.6%로 Logic-S0.5의 67.0%보다 낮습니다. Sliding-window memory의 취약성이 남습니다.

Era0의 38.6% 대비 12.7 **percentage point** 높습니다. 이 비교는 원문 Table 2의 post-training protocol 비교입니다. Zero-shot API reference는 252-episode subset을 포함하고 PEAR는 540-episode/54-configuration 평가이므로 표의 숫자만으로 동일 compute·data·protocol의 causal 우열을 주장할 수 없습니다. 저자들은 aggregate만 보고한 더 높은 proprietary result와 rule-deviating leaderboard submission을 별도로 설명합니다. 따라서 이 논문을 전 세계 모든 agent에 대한 무조건적인 최신 최고라고 표현하지 않습니다.

#### 4.2.2 RoboTwin 2.0

Clean 70.8%, randomized 55.6%, 평균 63.2%입니다. π0.5의 70.7/46.0/58.3 대비 randomized에서 9.6 pp 높습니다. 그러나 depth와 외부 module을 사용하는 PyRUA-Lean 68.8%, ORA 69.2%는 randomized 점수가 더 높고 clean은 보고하지 않았습니다. 따라서 **pure RGB·외부 perception 없음·clean-only train**이라는 비교 범위를 보존해야 합니다. Full 10,000-episode result와 Table 12의 작은 ablation subset은 다른 실험입니다.

#### 4.2.3 LIBERO series

Native-RUA의 LIBERO 95.8%, PRO 74.2%, Plus 83.3%, 세 benchmark equal mean 84.4%입니다. 이를 전체 19,930 episode pooled SR이라고 바꾸면 안 됩니다. Standard LIBERO에서는 OpenVLA-OFT 97.1%, Fast-WAM 97.6% 등이 더 높고, Plus에서는 SANA-Robot 94.0%, π0.5 85.7%가 더 높습니다. 핵심은 모든 개별 suite 최고가 아니라 여러 OOD axis 사이의 균형입니다.

PRO Task·Swap은 65.7·65.4%, Plus initial robot state는 91.7%입니다. RGB-D와 frozen VLA를 쓰고 PRO subset으로 train한 AgenticRoboRL의 800-episode 수치와, 본 논문의 standard-LIBERO train·전체 PRO 평가는 분모와 조건이 다릅니다. 논문은 이 차이를 명시합니다.

#### 4.2.4 Inference speed

![Figure 3: latency와 success를 함께 비교](figures/fig_inference_speed.svg)

**Figure 3 번역:** 한 RTX 5090에서 concurrency=1로 측정하고 simulator는 다른 device에 격리합니다. 모든 configuration이 성공한 공통 345 LIBERO episode의 wall-clock breakdown과, 174 request의 decode throughput, 별도 1,200 held-out episode의 SR을 함께 보고합니다. 모든 success 표본을 동일한 denominator로 보면 안 됩니다.

| Serving configuration | Decode tok/s | Model call | 해당 설정의 success·memory |
|---|---:|---:|---|
| Uncached BF16 | 91.8 | 4.96s | single-stream SR 94.6% |
| Prefix cache + lossless speculative decoding | 341.4 | 1.43s | TTFT 0.32s; quantization과 구분 |
| FP8 | 810.0 | 0.88s | SR 93.4%, VRAM 10.9GB |
| Mixed FP4/FP8 | 1,009.7 | 0.75s | SR 92.8%, VRAM 8.3GB |

Quantized 0.75s와 main BF16 benchmark 95.8/84.4%를 동일 configuration처럼 합치지 않습니다. Prefix caching과 rejection-sampled speculative decoding은 distribution-preserving하게 설계했지만 quantization은 그렇지 않습니다. 공통 성공 episode 기준 uncached BF16는 model 19.9s+robot 9.6s, 총 29.5s이며 accelerated tier는 총 12.9–13.4s입니다. 성공 episode만의 timing selection bias가 있습니다. Per-call latency의 역수는 low-level control Hz나 end-to-end safety reaction rate가 아닙니다.

### 4.3 Physical dual-arm demonstrations

![Figure 4: 실제 dual-arm qualitative demonstration](figures/fig_real_demos.png)

**Figure 4 번역:** Tianji Marvin M6 14-DoF, fixed overhead RGB와 양 wrist RGB를 사용하며 RealSense hardware의 depth는 끕니다. 각 task는 chronological keyframe을 보여 줍니다.

- **Cat drawing**: marker grasp 후 contact probe로 종이의 실제 접촉 높이를 확인합니다. 28 stroke를 다섯 checkpoint batch로 나누고 ink deposition을 시각 검증합니다.
- **Cover blocks**: 세 색 block을 cup으로 가린 뒤 persistent state로 color–cup mapping을 유지하고 요청 순서대로 다시 엽니다.
- **Cap pen**: 두 arm으로 barrel과 cap을 집고 multi-view alignment 후 staged insertion합니다. 한 gripper를 열어 실제 retention을 확인합니다.
- **Tic-tac-toe**: human move를 RGB로 확인하고 online correction을 반영해 게임을 이어 갑니다.

이는 **qualitative demonstration**입니다. 대규모 반복 성공률, 사람과의 안전 인증, dynamic driving benchmark를 의미하지 않습니다. Camera·kinematics calibration과 torque guard가 전제됩니다.

### 4.4 Ablation studies

![Figure 5: grounding 분리](figures/fig_ablation_grounding.svg)

**Figure 5 번역:** HSV threshold SFT/RL과 semantic 2D pointing+calibrated 3D를 비교하고 single-view plane에서 grid multi-view로 발전하는 효과를 봅니다. HSV는 ID 99.0%여도 OOD에서 66.7–68.3 pp 하락할 수 있습니다. Single-view plane은 controlled aggregate를 83.9→41.5%로 낮춥니다. Grid는 전체 6.1 pp를 보탭니다. Height가 달라지는 RoboTwin의 support-plane calibration은 별도 ablation에서 randomized 48.3→60.3%입니다.

![Figure 6: object-relative trajectory](figures/fig_ablation_trajectory.svg)

**Figure 6 번역:** Absolute workspace SFT와 object-relative offset을 비교합니다. Absolute pose는 LIBERO-Long 74.0→38.0%, PRO-Swap·Plus-Layout에서도 하락합니다. Base-frame anchor와 object-relative offset은 초기 arm posture와 object layout의 다른 변화 축을 분리합니다.

![Figure 7: event-bounded runtime과 memory](figures/fig_ablation_runtime.svg)

**Figure 7 번역:** Runtime variant의 success·prompt budget·turn을 비교합니다. Re-observation을 막으면 single-stage는 강해도 Long은 27.0 pp 하락해 66.0%가 됩니다. Sandbox variable 삭제는 900 lookup error와 Long 32.0%를 일으킵니다. Context projection 제거는 overflow가 1.1%뿐이어도 Long 93.0→70.0%로 낮아집니다. 문제는 raw token capacity만이 아니라 stale visual evidence의 interference입니다.

**Figure 8 번역 — trajectory curation 표:** No domain randomization SFT는 LIBERO/Long/PRO/Plus/3-bench mean이 92.8/89.0/61.6/71.8/75.4, randomization 추가 시 86.0/74.0/65.0/74.6/75.2입니다. Recovery pair의 unmasked는 81.3/67.0/62.8/70.7/71.6, masked는 83.5/72.0/63.1/72.1/72.9입니다. Clean fit과 OOD gain 사이 trade-off와 실패 모방 억제 효과를 분리합니다.

**Figure 9 번역 — objective 표:** CPT 제외는 87.0/75.0/65.0/73.6/75.2, Wasserstein loss 제외는 85.3/75.0/64.6/68.9/72.9, full Stage 2는 86.0/74.0/65.0/74.6/75.2입니다. CPT가 aggregate를 항상 올린다고 하면 안 됩니다. Numeric loss의 효과 역시 clean SR보다 OOD에서 큽니다.

![Figure 10: recursive improvement](figures/fig_ablation_rl.svg)

**Figure 10 번역:** 여러 RL+consolidation round의 progression과 guardrail ablation입니다. Unguarded episode GRPO는 valid early perception까지 벌해 Long을 74.0→14.0%, mean turn을 10.5로 악화시킵니다. Guarded RL은 controlled 75.2→83.9%, 별도 multi-round track은 74.6→84.4%를 보입니다. Controlled subset의 83.9%, full main benchmark의 84.4%, RTX evaluation track의 초기 74.6%를 같은 실험의 단일 row로 합치지 않습니다.

## 5. Conclusion — 결론

Native-RUA는 calibrated RGB에서 공간 인식·online reasoning·closed-loop control을 하나의 VLM weight로 학습합니다. Semantic 2D localization과 3D geometry를 분리하고 object-relative trajectory를 쓰며 physical event에서 execution을 끊습니다. State-version memory와 bounded context가 이를 연결합니다. Quality-gated data, numeric-aware SFT, guarded multi-turn RL과 consolidation을 통해 short-horizon policy를 넘어서는 native robot-use paradigm을 제시합니다.

## 6. Limitations and future work — 한계

- **High-frequency dynamics·deformable object**: rigid keypoint와 autoregressive reasoning은 catching·cloth 같은 task에 한계가 있습니다. Dense video memory에서도 성능이 떨어집니다.
- **Physical RL scaling**: online RL은 parallel simulator, automated reset, evaluator에 의존합니다. Hardware demonstration은 calibrated 환경의 정성적 검증이며 reset 비용·마모·sparse supervision은 미해결입니다.
- **Unified checkpoint**: Stage 1은 공유하지만 Stage 2–3는 benchmark별 specialization입니다. Cross-embodiment generalist checkpoint는 future work입니다.
- **배포 해석**: vehicle closed-loop·NPU latency·formal safety 보증은 제시하지 않습니다. 자율주행으로의 연결은 calibrated grounding·freshness contract라는 설계 아이디어이며 실증 결과가 아닙니다.

## 선별 부록 C–F: 구현을 이해하기 위한 기술 해설

### C. Persistent sandbox와 receipts

Python variable, stdout, code cell, observation archive를 구분하고 task evaluator·ground-truth pose 접근을 막습니다. Receipt는 pose convergence/reachability, tracking error·step budget, early-stop flag, gripper holding을 포함합니다. Stale object는 새 RGB로 재측정하되 static reference는 persistent variable로 유지할 수 있습니다. Context projector는 complete tool-call boundary에서만 오래된 turn을 compaction합니다.

### D. Triangulation과 stopping

식 (1)의 해는 sum_v ||P_v(p−o_v)||²의 stationary point입니다. 실용 구현은 inverse를 명시적으로 만들기보다 linear solve를 쓰고 ill-conditioned ray를 거부해야 합니다. Arbitrary support plane nᵀp=h에서 single ray는 p=o+((h−nᵀo)/(nᵀd))d입니다. Parallel ray·negative depth·large reprojection을 reject합니다. Motion은 target convergence, timeout, unexpected force/contact, slip 중 먼저 발생하는 event에서 멈춥니다. 의도된 접촉도 force limit를 유지합니다.

### E. Recovery mask와 numeric objective

Anomaly turn은 m_k=0, subsequent recovery는 m_{k+1}=1입니다. Conditioning에서 실패를 삭제하면 recovery의 이유도 사라집니다. Digit-level Wasserstein-1은 discrete CDF의 L1 distance로 쓸 수 있고, unit-spaced digit에서는 expected |digit−target|와 같습니다. 이는 decimal-place error 전체를 대신하지 않으므로 full-vocabulary CE와 결합합니다.

### F. Guarded GRPO와 consolidation

Group advantage는 reward에서 group mean을 뺀 값으로 표준편차로 나누지 않습니다. Pass/fail이 모두 같은 group은 policy gradient 정보가 없어 제외합니다. Negative episode의 initial observation turn을 면제하고 negative update 총량을 positive update에 비례해 cap합니다. PPO ratio, asymmetric clipping, benchmark별 KL, SFT anchor로 안정화합니다. 새 성공 episode를 중복 제거해 SFT pool에 누적하고 다음 round의 reference checkpoint를 갱신합니다. 이는 reward hacking과 physical safety를 자동 해결하는 proof가 아닙니다.

## 그림·표 보존 범위

- Figure 2–7·10의 외부 asset 일곱 개는 PNG decode 또는 SVG XML parsing과 SHA-256으로 검증했습니다. SHA는 파일 동일성 확인일 뿐 연구 결과 검증이 아닙니다.
- Figure 1 `fig_paradigm.png`는 두 번 다운로드해도 PNG `Truncated File Read`여서 저장하지 않았습니다. 원문 Figure 1과 caption을 참조하십시오: https://arxiv.org/html/2612.28879v1#S1.F1 . 대체 그림을 원문 figure라고 표시하지 않았습니다.
- Figure 8·9는 HTML의 작은 표이므로 위에서 수치를 직접 보존했습니다.
- [원문 Table 1–12 caption·cell text](original-tables.txt)를 별도 보존합니다. Multiline header가 중복되고 custom macro가 남을 수 있으며 Table 1의 graphical check symbol은 소실되어 빈 칸입니다. 한국어 기술 해석과 원문 수치 보존을 구분합니다.
