---
title: "EponaX: 실세계 World-Action Model 학습과 배포 Recipe — 한국어 기술 번역"
source_url: "https://arxiv.org/html/2611.35081v1"
hf_url: "https://huggingface.co/papers/2611.35081"
arxiv_id: "2611.35081"
arxiv_url: "https://arxiv.org/abs/2611.35081"
pdf_url: "https://arxiv.org/pdf/2611.35081"
week: "2026-W49"
ingested_at_kst: "2026-12-02"
selected_reason: "이번 주 후보 중 E2E 자율주행·world-action model·실차 배포에 직접 해당하며 HF 113 votes; id/title 중복 분석 없음"
license: "CC BY 4.0"
translation_scope: "Abstract와 본문 기술 절의 상세 번역·수식 1–14·원문 표·선별 그림/부록 해설. 문장별 완역은 아니며 저자기여·전체 bibliography 전문은 생략."
---

# EponaX: 실세계 World-Action Model 학습과 배포 Recipe

원저자: Mingxiao Li, Zhijian Shu, Wei Yin, Jiawei Xu, Mingkai Jia, Alan Liang, Zhizhou Zhong, Shiyao Li, Dongyue Lu, Liang Yue, Zeyuan Xu, Kaicheng Zhang, Xiao-Xiao Long, Lingdong Kong, Qian Zhang. Horizon Robotics World Model Team. 원문 v1: 2026-11-25.

**이 문서는 CC BY 4.0 원문의 한국어 기술 번역·재구성입니다.** 원저자에게 귀속되며 번역·설명·표시 정리는 원저자의 보증이나 승인을 의미하지 않습니다. 원문: https://arxiv.org/abs/2611.35081 ; 라이선스: https://creativecommons.org/licenses/by/4.0/ . 절의 기술 내용을 상세히 옮기되 문장 단위 전면 대체본으로 주장하지 않습니다. 모든 실험 결과는 **저자 보고**이며, 여기서 학습·실차 실험을 재현하지 않았습니다. 원문 HTML의 일부 표/그림 상호 참조 번호가 일치하지 않아 실제 caption 기준으로 설명합니다.

## Abstract

World-action model은 예측적 장면 표현을 운전 의사결정으로 직접 연결할 가능성을 제공한다. 실제 차량에 배포하려면 제한된 onboard 계산량 안에서 multi-camera 문맥과 장기 dynamics를 처리해야 한다. 동시에 planner는 현재의 trajectory 가설이 변할 때 그에 맞는 증거를 검색해야 한다.

EponaX는 운전 증거를 표현하고 action으로 전환하는 방식을 재설계한다. 정면의 세밀한 시각 정보는 보존하고 보정된 주변 관측은 compact multi-view representation으로 압축한다. 이를 의미적으로 정렬된 structured navigation과 공동 모델링한다. 학습 중 미래 appearance·geometry·semantics 예측으로 shared backbone이 장기 dynamics를 담도록 유도하지만 배포 때는 trajectory 경로만 유지한다. Compact trajectory latent를 backbone 전체 계층과 연결하고, TrajLoop가 trajectory 가설의 변화에 따라 block-local condition을 갱신한다.

약 35K시간의 실도로 데이터로 학습했다. NAVSIM v1 PDMS는 GRPO 전 91.9, 후 92.5다. NAVSIM v2에서는 post-training 후 navtest 91.8 EPDMS, navhard 결합 점수 48.3 EPDMS를 보고한다. Shanghai 네 경로 약 240 km에서 onboard planning 10 Hz를 유지했다. Abstract의 safety-related intervention 100 km당 3–5회는 전체 intervention 64회와 다른 범주다. 본문에서는 safety-related 12회/약 240 km, pooled 약 5회/100 km이며 R1의 개별 수치는 더 높다고 명시한다.

## 1. Introduction

자율주행은 현재 관측 해석뿐 아니라 가능한 ego motion에 따라 장면이 어떻게 변할지 예상해야 한다. World-action model은 이러한 미래 표현을 trajectory planning에 연결한다. 그러나 offline benchmark에서 실차로 옮기려면 여러 camera, route constraint, 미래 dynamics 증거를 실시간 예산 안에서 통합해야 한다.

Image reconstruction용 latent나 dense foundation-model feature를 camera와 시간 전체에 늘리면 token 수가 빠르게 증가한다. Compact action 및 diffusion planner는 action generation 비용을 줄이지만, 필요한 장면 증거를 압축하면서 trajectory 변화에 맞춰 다시 읽을 수 있어야 한다.

EponaX의 asymmetric tokenizer는 정면 detail을 보존하고 주변 다섯 camera를 공간적으로 16배 압축한다. Navigation encoder는 경로 geometry·maneuver·lane guidance·speed limit를 aligned token으로 바꾼다. Shared temporal backbone에는 이 두 입력이 들어가고, 최대 20초 미래 appearance·depth·semantics를 보조 학습한다. 실제 추론은 이 shared representation에서 trajectory만 생성한다.

각 backbone layer의 최신 frame hidden sequence는 대응하는 trajectory block에 연결된다. Frozen WALT autoencoder의 compact trajectory latent를 생성하면서 TrajLoop가 flow step마다 condition을 수정한다. 핵심 기여는 multi-view/route representation, hierarchy-wide recurrent planning interface, 실제 차량을 포함한 평가다. Benchmark 점수만으로 배포 적합성을 판단하지 않는다는 점이 중요하다.

## 2. Related Work

### 자율주행 world model

장기 video generation, 3D/4D geometry, safety-critical scene synthesis, action-conditioned prediction은 서로 관련되지만 동일한 목표는 아니다. Vista는 motion-aware objective, DriVerse는 trajectory prompting과 motion alignment, ReSim은 simulator의 non-expert behavior를 활용한다. DrivingGPT·Epona는 action을 포함한 autoregressive rollout을 다룬다. EponaX는 reconstructable feature를 쓰되 camera별 token 예산을 비대칭 배분한다.

### End-to-end AD와 VLA

UniAD는 perception→prediction→planning을 연결하고 PARA-Drive는 병렬화를 다룬다. Dense BEV 대신 vectorized/sparse representation을 쓰는 계열도 있다. DiffusionDrive는 trajectory diffusion을 줄이고 WoTE는 BEV 미래 상태로 후보를 평가한다. VLA 계열에서는 언어가 action prediction·scene understanding·planner guidance에 쓰인다. EponaX는 자유형 언어 action 출력을 생성하는 모델과 달리 numeric latent trajectory를 생성한다.

### Joint world modeling and planning

Textual/visual CoT로 중간 reasoning을 만들거나, action-conditioned 미래를 평가하거나, prediction과 planning을 공동 학습할 수 있다. EponaX는 EponaV2를 바탕으로 appearance·depth·semantic supervision을 공유하고, 배포에서는 미래 영상을 생성하지 않고 backbone 표현을 직접 읽는다. **World model을 학습에 사용한다는 사실과 매 planning tick에 미래 video rollout을 실행한다는 사실은 다르다.**

## 3. Architecture

![EponaX architecture](figures/eponax-framework.png)

**그림 2 번역:** 아래의 frozen camera/navigation encoder가 causal backbone의 입력을 만든다. 위의 RGB·depth·semantic head는 학습 중 최대 20초 미래를 예측한다. 오른쪽 TrajLoop는 layer별 feature를 읽고 매 flow step에서 block-local condition을 갱신한다. Frozen TrajAE decoder는 최종 latent를 ego-frame trajectory로 변환한다.

### 3.1 Planning Setup

시각 \(t\)에 \(t_1<\cdots<t_T=t\)의 관측을 받는다. 각 관측은 front image \(I^f_{t_i}\), 주변 \(V\)개 camera image \(I^v_{t_i}\), 정렬된 navigation \(n_{t_i}\)를 포함한다. Camera calibration은 \(\mathcal P_{cam}\)이다.

\[
\mathcal H_t=F_\theta(\{I^f_{t_i},\{I^v_{t_i}\}_{v=1}^{V},n_{t_i}\}_{i=1}^{T},\mathcal P_{cam}),\quad
\widehat Y_t=G_\phi(\mathcal H_t)\in\mathbb R^{P\times3}.\tag{1}
\]

각 pose는 ego-frame planar position와 heading을 담는다. 실차 설정은 \(T=3,V=5\), 즉 정면을 포함해 6 camera다. 기록된 미래 trajectory가 학습 target이며, future head에는 sampled horizon 동안 기록된 ego displacement도 condition으로 제공한다. 이는 backbone에 현재 ego action을 직접 입력하는 것과 구분된다.

### 3.2 Multi-View Tokenization

정면은 frozen DINO-Tok의 deep semantic·shallow detail feature를 사용한다. 주변 camera의 semantic과 detail branch는 따로 처리한다.

\[
U_s^v=\operatorname{StridedConv}(S^v),\qquad U_d^v=\operatorname{PixelUnshuffle}(D^v).\tag{2}
\]

Strided convolution은 semantic context를 모으고, pixel unshuffle은 local spatial offset을 channel로 옮겨 detail을 보존한다. View·calibration·ray embedding을 단계별 resolution에 추가한다. Ray는 camera-frame direction, calibration은 intrinsic 및 ego-relative extrinsic을 표현한다. Cross-view attention에는 camera/spatial index의 rotary encoding을 쓴다.

\[
Z^{mv}_{t_i}=[\mathcal A_s(U_s,\mathcal P_{cam})\Vert\mathcal A_d(U_d,\mathcal P_{cam})]
\in\mathbb R^{N_{mv}\times C_{mv}}.\tag{3}
\]

다섯 camera의 10,240 spatial token이 640개로 줄어든다. Pretraining은 deterministic frame-wise autoencoder이며 이후 encoder를 frozen 상태로 historical input과 future target에 동일하게 사용한다.

![MVTok](figures/mvtok_details.png)

**그림 3 번역:** 두 branch가 synchronized surround feature를 압축한다. Semantic decoder의 detached feature가 detail reconstruction을 돕는다. Frozen DINO-Tok decoder로 재구성 RGB preview를 camera 순서대로 렌더링할 수 있다.

### 3.3 Structured Navigation Encoding

Navigation은 ego-frame waypoint, 순서가 있는 road link와 maneuver/lane attribute, speed limit를 포함한다. Validity mask는 실제 존재하는 waypoint·link·lane만 사용하도록 한다.

- **Waypoint branch:** 2D point projection, order embedding, self-attention 후 learned query로 유효 feature를 한 token에 pooling한다.
- **Link/lane branch:** 시작 위치·상대 displacement·거리·방향·주/보조 maneuver·road type를 embedding한다. 첫 link는 ego 기준, 다음 link는 이전 link 기준이다. Lane 순서를 유지한 채 lane action/recommendation을 모으고 link와 합친다.
- **Speed/fusion:** discretized speed-limit token과 각 branch separator를 더하고 global attention과 residual projector로 backbone width에 맞춘다.

\[
Z^{nav}_{t_i}=[w,q_{wp},\ell_1,\ldots,\ell_J,q_{link},u,q_{spd}],\quad
\overline Z^{nav}_{t_i}=\mathcal P_{nav}(\mathcal A_{nav}(Z^{nav}_{t_i})).\tag{4}
\]

본문 수식의 sequence length는 \(J+5\)다. \(J=4\)이면 9 token이다. 그림 4 caption의 일반화 표기와 달리 실제 waypoint pooling 뒤에는 waypoint token이 하나라는 점에 유의한다. Encoder/projector는 frozen language model을 통해 navigation text를 예측하고 원 field를 복원하는 objective로 사전 정렬한 뒤 고정한다.

![Navigation](figures/structure.svg)

**그림 4 번역:** waypoint·link/lane·speed 세 branch의 출력이 global attention과 residual projection으로 결합된다. Navigation alignment에서만 학습하고 joint pretraining/배포에서는 고정한다.

### 3.4 Shared Temporal World Representation

정면 2×2 token shuffle은 2,048개를 512개로 줄인다. Front/surround feature를 공통 width \(C\)로 projection하고 navigation, boundary token 두 개, front, surround 순서로 배치한다.

\[
X_{t_i}=[\overline Z^{nav}_{t_i},s^{nav},s^{img},\overline Z^f_{t_i},\overline Z^{mv}_{t_i}],\quad
N=N_{nav}+N_f'+N_{mv}+2=1163.\tag{5}
\]

Qwen3-VL 2B의 language transformer는 시간 순서로 연결한 sequence에 causal attention과 native positional encoding을 적용한다. 28개 layer마다 최신 frame의 row만 취해 hierarchy를 만든다.

\[
\mathcal H_t=(H_t^{(\ell)})_{\ell=1}^{L},\qquad
H_t^{(\ell)}=H^{(\ell)}_{(T-1)N+1:TN,:},\quad L=28.\tag{6}
\]

최신 frame feature가 과거 frame을 causal attention으로 참조했으므로 최신 frame row를 읽는 것이 history를 버린다는 뜻은 아니다.

### 3.5 Trajectory Planning with Recurrent Conditions

Frozen WALT TrajAE는 demonstration을 reconstruction/semantic channel을 갖는 latent로 압축한다. TrajDiT의 28개 block은 backbone의 28개 layer와 대응한다. Backbone은 관측에 대해 한 번만 실행한다. Shared projection으로 \(c_i^{(0)}=\mathcal P_c(H_t^{(i)})\)를 초기화한다.

고정 baseline은 모든 flow step에서 같은 condition을 사용한다. TrajLoop에서는 block의 joint attention이 trajectory token과 local condition을 함께 갱신한다. Trajectory token은 같은 step의 다음 block으로 전달되고, condition 전체 출력은 **같은 block의 다음 flow step**에 남는다.

\[
(u_{i+1}^{(r)},c_i^{(r+1)})=\mathcal B_i(u_i^{(r)},c_i^{(r)},\tau_r),
\]
\[
(v^{(r)},\mathcal C^{(r+1)})=\operatorname{TrajDiT}_\phi(x^{(r)},\mathcal C^{(r)},\tau_r),\quad
x^{(r+1)}=x^{(r)}+(\tau_{r+1}-\tau_r)v^{(r)}.\tag{7}
\]

Gaussian noise에서 5회 Euler step을 수행한다. 학습에서도 같은 5 step을 unroll하고 trajectory와 condition 양쪽으로 gradient를 흘린다. 실차는 10 latent token을 60 pose, 즉 6초 trajectory로 decode한다. NAVSIM의 4 latent/8 point/4초 설정과 혼동하지 않는다.

### 3.6 Future Scene Predictions

미래 target은 기록된 \(t+\Delta t\) 관측이다. Recorded ego displacement \(a=(\Delta x,\Delta y,\Delta\theta)\)로 시점 변화를 condition한다.

\[
c_{j,t,\Delta t}=(\mathcal R_j(\mathcal H_t),e_j(\Delta t),a_{t,\Delta t}),\quad
j\in\{vis,depth,sem\}.\tag{8}
\]

\(\Delta t\)는 1–20초에서 sampling한다. Future visual head는 최종 layer의 최신 frame 전체 sequence를 읽고, depth/semantic head는 front 위치를 읽는다. Current depth/semantics는 task-specific intermediate layer를 활용한다.

- **Visual:** frozen front/MVTok target에 대한 latent flow matching. Semantic/high-frequency channel과 camera group의 균형을 맞춘다.
- **Depth:** frozen Depth Anything 3 pseudo-label. Current/future log-depth와 spatial gradient를 supervise한다.
- **Semantics:** frozen SAM3 prompt/soft target. Positive/negative region balancing과 contrastive supervision을 사용한다.

배포에서는 이 세 prediction head를 끄고 encoder·backbone·TrajLoop·TrajAE decoder만 실행한다.

## 4. Training Recipe

### 4.1 Multi-View Tokenizer Pretraining

Semantic decoder 출력의 gradient를 끊은 projection이 detail reconstruction을 안내한다. 원 feature-space MSE, gradient matching, pooled detached semantic target, channel moment regularization을 조합한다.

\[
\mathcal L_{MVTok}=\mathcal L^{rec}_{sem}+4\mathcal L^{rec}_{hf}+0.5\mathcal L_{grad}+0.1\mathcal L_{distill}+0.001\mathcal L_{reg}.\tag{9}
\]

DINO-Tok은 고정하고 encoder·decoder·geometry embedding·auxiliary semantic head를 학습한다. Undistortion-aware stage는 이전 checkpoint에서 fresh optimizer로 재개한다. View별 32×64 grid를 8×16으로 압축한다. Encoder 67.7M, decoder/auxiliary를 포함한 training model 104.4M이다. 선택 checkpoint는 해당 stage 40,000 step이다. 3 timestep×5 view reconstruction check에서 semantic MSE \(4.86\times10^{-3}\), detail MSE \(2.21\times10^{-2}\)를 보고한다. 작은 check가 전체 distribution 보장은 아니다.

### 4.2 Navigation Alignment

최대 64 waypoint, 4 link slot, link당 8 lane slot을 사용한다. 384-dimensional navigation representation을 2048-dimensional backbone space로 projection한다. Offline Qwen3.6 35B teacher가 거리·방향·road type·maneuver·lane·speed 정보를 보존하면서 route description을 다시 쓰고 frame별로 cache한다.

Frozen Qwen3-VL 2B에 system prefix·navigation token·target text를 주어 teacher forcing한다. Text 위치의 next-token cross entropy와 7종 field reconstruction의 평균을 더한다.

\[
\mathcal L_{nav}=\mathcal L_{text}+\frac17\sum_{j=1}^{7}\ell_j.\tag{10}
\]

LM parameter가 frozen이어도 token 입력에 대한 gradient는 encoder/projector로 전달된다. Link coordinate/speed는 normalized MSE, maneuver/road type/lane은 cross entropy로 복원한다. Encoder+projector 17.0M, field decoder 포함 20.7M이다. Base alignment는 6 node×8 GPU, effective batch 48, lr \(10^{-4}\), weight decay \(10^{-2}\), warm-up 500 step이다. Joint/deployment에는 lane-guidance 678,000-step checkpoint를 사용한다.

![Alignment](figures/pretrain_ppt_slide2.png)

**그림 5 번역:** cached teacher rewrite와 field reconstruction이 navigation token을 supervise한다. Frozen alignment model을 통과한 text gradient가 encoder에 전달된다. 예시는 14.6 m 뒤 직진·20 km/h·lane 2–4 안내를 포함한다. 12 valid frame check에서 coordinate normalized MSE \(6.28\times10^{-3}\), speed \(1.29\times10^{-2}\)이며 normalization scale은 각각 300과 140이다.

### 4.3 World-Action Pretraining

약 35K시간 driving video와 1,024 H20 GPU로 backbone·TrajLoop·prediction head를 공동 학습한다. Visual/navigation encoder, WALT autoencoder, teacher는 frozen이다. 속도는 주로 60 km/h 아래이며 90 km/h 이상의 tail도 있다.

\[
\mathcal L_{train}=\lambda_{traj}\mathcal L_{traj}+\lambda_{vis}\mathcal L_{vis}+\lambda_{depth}\mathcal L_{depth}+\lambda_{sem}\mathcal L_{sem}.\tag{11}
\]

원문에서 위 lambda의 실제 값을 모두 제시하지는 않으므로 임의로 보충하지 않는다. TrajLoop는 한 noise \(\epsilon\)에서 5 step을 unroll하고 demonstration latent \(z\)에 대해 terminal latent와 각 velocity를 supervise한다.

\[
\mathcal L_{traj}=d(x^{(R)},z)+\frac1R\sum_{r=0}^{R-1}d(v^{(r)},z-\epsilon).\tag{12}
\]

\(d\)는 reconstruction/semantic channel의 weighted MSE 합이다. 모든 step이 같은 straight-flow target을 공유하되 recurrent condition을 학습하는 gradient가 유지된다.

Visual head 562.0M은 semantic/detail 채널을 나누어 latent flow를 학습한다. Depth head 109.4M은 teacher depth를 canonical focal length로 rescale한 뒤 log-depth reconstruction·gradient matching을 사용한다. Confidence가 불확실 target을 낮추되 negative log-confidence penalty로 모든 confidence가 낮아지는 것을 방지한다. Semantic head 58.0M은 soft-target CE·reverse KL·contrastive term으로 region을 학습한다.

### 4.4 NAVSIM Adaptation

NAVSIM navtrain의 4-frame clip과 native navigation으로 supervised fine-tuning한 다음 TrajDiT만 Flow-GRPO post-training한다. Scene마다 independent noise에서 8 candidate를 만들고 각 candidate는 고유한 recurrent condition을 5 stochastic transition 동안 유지한다. Gaussian transition의 mean은 drift-corrected flow update이고 nominal std는 \(a\sqrt{(1-\tau_r)\Delta\tau_r/\tau_r}\)이다. 초기 분모는 최초 양의 flow time으로 처리한다.

Frozen decoder는 NAVSIM 설정에서 4 latent token을 4초의 8 point로 바꾼다. 각 token은 reconstruction 8 channel과 semantic 24 channel을 갖는다. Reward는 demonstrated displacement 방향의 normalized progress \(p\), comfort \(c\), demonstration L1 deviation \(d_{demo}\)를 사용한다.

\[
q=\frac{5p+2c}{7}\exp(-d_{demo}).\tag{13}
\]

Scene 안 candidate reward를 center하고 std+\(10^{-4}\)로 나눠 advantage를 만든다. Transition log density에 advantage와 discount \(\gamma^{R-1-r}\)를 곱해 policy loss를 구성한다. Sampled next state와 advantage는 differentiation에서 고정한다. Imitation loss는 detached current latent에서 demonstration으로 향하는 velocity를 remaining time으로 나눈 target과 비교한다.

\[
\mathcal L_{GRPO}=\mathcal L_{RL}+0.8\mathcal L_{IL}.\tag{14}
\]

설정: \(a=0.01,\gamma=0.6\), sampling/scoring std floor 0.04/0.1, noise clip [-5,5], log-density clip [-5,2], flow denominator floor \(10^{-5}\), AdamW lr \(5\times10^{-5}\), weight decay 0.01, beta=(0.9,0.999), eps=\(10^{-8}\), gradient norm clip 1.0, effective batch 32 scene, 4 node×8 GPU. Test-time 8 후보 중 최적을 고르는 실험이 아니라 **scene당 하나의 committed trajectory**를 평가한다.

## 5. Experiments

### 5.1 Data, Protocols, Implementation

총 parameter는 3.1B, evaluation/실차에 남는 것은 2.4B다. NAVSIM은 512×1024 image, 2 Hz의 4-frame history, 단일 RTX 4090을 사용한다. 실차는 3-frame history와 두 RTX 5090의 parallel inference replica를 사용한다. 이 둘의 latency/hardware를 혼합해 single GPU 10 Hz라고 주장하면 안 된다.

NAVSIM v1은 PDMS와 NC·DAC·EP·TTC·comfort를 평가한다. v2에는 driving-direction·traffic-light·lane·history/extended comfort가 포함된다. v2 navtest는 human penalty를 포함한 single-stage EPDMS, navhard는 reactive traffic을 포함한 두 pseudo-closed-loop stage의 결합 평가다. 이러한 protocol은 full continuous real-world closed-loop와 동일하지 않다.

### 5.2 NAVSIM Results

| 설정 | v1 navtest PDMS | v2 navtest EPDMS | v2 navhard combined EPDMS |
|---|---:|---:|---:|
| EponaX supervised | 91.9 | 91.1 | 본 비교에서 별도 값으로 추정하지 않음 |
| EponaX after GRPO | 92.5 | 91.8 | 48.3 |

V1 supervised는 표의 최고 non-RL baseline PhysWAM보다 0.5 point 높고, post-training은 0.6 point를 더한다. V2 navtest는 6.7B EponaV2보다 2.9 point 높으면서 model은 3.1B다. Navhard 결합 점수는 PhysWAM보다 10.2, EponaV2보다 12.2 point 높다. 그러나 split/입력 camera/RL 여부가 다른 행을 같은 조건의 causal ablation으로 해석하지 않는다.

Qualitative example은 intersection·left turn·pedestrian·stop sign에서 recorded trajectory와의 관계를 보인다. 선정된 장면과 attention overlay가 전체 환경의 실패율을 대신하지는 않는다.

### 5.3 Cross-Domain Generalization

NAVSIM-trained model을 target-domain fine-tuning 없이 nuScenes validation 150 scene과 Bench2Drive validation에 적용한다. 1/2/3초 L2 displacement error와 collision rate를 보고한다.

| 데이터 | 평균 L2 (m) | 평균 collision rate (%) | 해석 |
|---|---:|---:|---|
| nuScenes | 0.85 | 0.05 | Recorded-target motion planning transfer |
| Bench2Drive/CARLA | 1.18 | 1.33 | Real-to-simulation transfer, 본 표는 horizon별 L2/collision |

nuScenes 평균 L2는 DriveVA 0.84보다 조금 높고 collision은 더 낮다. Bench2Drive 평균 L2/collision은 DriveVA 1.33/1.79보다 낮다. Bench2Drive가 closed-loop benchmark라는 사실만으로 이 표를 route completion/Driving Score 결과로 바꿔 말하지 않는다.

### 5.4 Real-World Deployment Evaluation

![Camera layout](figures/camera-layout.png)

**그림 7 번역:** 채운 square는 여섯 model input, circle은 fisheye, 빈 square는 narrow-front camera를 나타낸다. Front-wide는 고해상도 detail, 나머지 다섯 view는 joint compression한다.

Shanghai의 R1 19.47 km, R2 19.35 km, R3 19.63 km, R4 20.33 km loop를 각 세 번 돌아 약 240 km를 평가했다. Day/night, rain, highway segment, 강한 빛을 포함한다. Driver가 intervention과 촉발 event를 기록한다.

![Interventions](figures/Table_5.png)

**그림 8 번역:** R1–R4 각 세 lap의 intervention. 빨강은 traffic-light compliance, 파랑은 navigation compliance 관련이다.

각 route의 총 intervention은 18·16·18·12회, 총 64회다. 약 80%가 rule-related이며 신호 반응과 navigation에 맞지 않는 lane 선택 등이 중심이다. 신호 570 encounter 중 24회 intervention(4.2%), navigation compliance는 약 98.0%다. Wide turn 등 safety-related 분류는 총 12회로, pooled 약 5회/100 km다. Safety-related rate는 R2/R3 3.4, R4 3.3, R1 10.3회/100 km다. 따라서 **모든 경로가 3–5회이며 전체 intervention도 12회였다는 식으로 축약하면 틀리다.**

### 5.5 Benchmark and Real-Vehicle Ablation Studies

실차 ablation은 R1 한 lap씩이며 traffic은 lap마다 다르다. Start-up은 움직일 기회에서 prompt·appropriate하게 intervention 없이 출발한 비율, brake/avoid는 감속·정지·회피 encounter에서 timely·collision/intervention 없이 대응한 비율이다. Denominator가 일반 driving-frame accuracy와 다르다.

| 비교 | NAVSIM 변화 | R1 실차 저자 보고 |
|---|---|---|
| Current ego-action 입력 제거 | PDMS 90.7→90.2, navhard 39.1→40.8 | 출발 13.3→91.5%, 제동/회피 3.4→48.0%, intervention 63→8 |
| 마지막 layer만→28 layer | PDMS 90.2→90.3, EPDMS 39.8→40.3 | 출발 20.4→89.9%, 제동/회피 0→76.3%, intervention 76→9 |
| Future에 current-frame supervision 추가 | PDMS 91.0→91.3, EPDMS 44.0→44.5 | intervention 13→8 |
| Future horizon 1초 고정→1–10초→1–20초 | 해당 실차 비교 | navigation 86→94→96%, 신호 76.2→85.7→95.2%, intervention 23→9→5 |
| TrajDiT→+TrajLoop→+TrajAE | PDMS 91.1→91.4→91.9 | 이 표는 NAVSIM 비교 |

Ego-action-conditioned variant는 traffic이 바뀌어도 현재 action을 계속하는 경향을 보였다. 최종 모델은 current ego action을 직접 넣지 않고 연속 camera 관측에서 ego motion 변화를 추론한다. Layer-wise feature의 이득은 aggregate benchmark보다 실차 출발/제동에서 크게 드러났다. 그렇다고 다른 traffic·한 lap의 결과를 모든 도시의 확정된 causal effect로 확대해서는 안 된다.

![TrajAE alignment](figures/eponax-trajae-cosine-2x2.png)

**그림 9 번역:** RGB와 trajectory semantic token–visual feature cosine overlay. Daytime panel a/b는 view별 scaling, nighttime c/d는 원 scale이다. 서로 다른 normalization을 같은 calibrated score처럼 비교하지 않는다.

![Attention](figures/eponax-attention-2x2.png)

**그림 10 번역:** 차량·rider·cone 주변 attention을 보여 준다. 다섯 flow step과 28 layer의 평균이며 supplementary에는 여섯 camera의 추가 예시가 있다. Attention은 개입 기반 causal grounding 검증이 아니다.

## 6. Conclusion

EponaX는 compact multi-view input, structured navigation, long-horizon prediction을 shared temporal backbone에 통합한다. TrajLoop는 전체 backbone layer에서 trajectory를 refine하고 prediction head는 학습 때만 사용한다. 약 35K시간 데이터로 NAVSIM 성능과 약 240 km 실차 10 Hz planning을 보고했다. 비슷한 NAVSIM 점수여도 all-layer 대 last-layer 실차 intervention이 9 대 76회로 달라, benchmark와 실차를 함께 평가해야 함을 보여 준다.

## 7. Author Contributions — 범위 안내

개별 저자 contribution statement는 번역 범위에서 생략했다. Attribution은 문서 상단과 원문 링크로 보존한다. 소속·참여 범위는 원문 7절을 확인한다.

## Supplementary Material — 선별 안내

S1/S2는 Shanghai 네 loop 지도다. Gaode basemap과 OpenStreetMap/ODbL road geometry라는 별도 attribution이 있어 이 문서에는 지도 원본을 재배포하지 않았다. S3/S4는 TrajLoop·TrajAE trajectory overlay, S5는 Epona series 비교, S6는 multi-view cosine, S7은 attention의 추가 예시다. 전체 supplementary caption의 일대일 번역과 모든 figure download는 생략했다. 다운로드한 main technical figure 8개는 `metadata.json`에 원본 URL·SHA-256·파일 검증을 기록했다.

## 번역자 검토: 한계와 오해 방지

원문에는 독립된 Limitations 절이 없다. 다음은 원문 평가 범위에서 도출한 **번역자 분석**이다.

- 35K시간·1,024 H20 pretraining은 소규모 재현 비용과 다르다. 데이터 구성·완전한 hyperparameter 공개가 없으면 exact reproduction은 제한된다.
- 240 km/한 도시/12 lap는 rare-event safety·무인운행 인증·다른 국가/도로의 안전성 증명이 아니다.
- Safety-related subset과 traffic/navigation을 포함한 전체 intervention의 분모를 함께 읽어야 한다.
- Dual RTX 5090 replica의 10 Hz는 단일 accelerator latency나 NPU 수치가 아니다. Sensor age·worst-case/p99 latency도 별도다.
- Training-only future prediction에 recorded ego displacement가 쓰이며 deployment의 미래 정보 접근을 의미하지 않는다.
- Route semantic alignment가 자유형 언어 명령의 일반적 준수나 formal traffic-rule verification을 입증하지 않는다.

## 원문 Tables 1–12 보존

아래는 HTML에서 추출한 원문 cell 순서다. 수치·method명은 원문대로 유지한다. Tables 10–12는 원문 HTML의 한 outer table block 안에 중첩되어 있어 독립 block 수(10)와 numbered-table 수(12)가 다르다. Multi-row/colspan은 literal row 순서로 보존하며 앞의 한국어 표와 원문 caption으로 해석한다.

### Table 1 : MVTok pretraining setup. Eq. ( 9 ) defines the feature reconstruction objective.

```text
Inputs and Checkpoint
Input 5 calibrated surround views per frame
Grid per view 32\times 64 to 8\times 16
Spatial tokens 10,240 to 640 across all views
Checkpoint Step 40,000 of the undistortion-aware stage
Model Parameters
Encoder 67.7M with geometry embeddings
Training model 104.4M with decoder and auxiliary semantic head
Excluded DINO-Tok parameters
```

### Table 2 : Navigation alignment recipe. The hardware and optimizer settings describe the base stage that trains the navigation encoder and projector through the frozen language model.

```text
Data and Supervision
Inputs Time-aligned SD navigation and cached teacher rewrites
Sampling 8 frames per sample, up to 2 descriptions per frame
Tokens 1 waypoint, 4 link, 1 speed, 3 separators
Objectives Target-text cross-entropy and mean field reconstruction loss
Model and Optimization
Parameters 17.0M for encoder and projector, 20.7M with field decoder
Excluded Frozen alignment language model parameters
Hardware 6 nodes with 8 GPUs each
Effective batch 48
Optimizer Learning rate 10^{-4} , weight decay 10^{-2} , 500 warm-up steps
```

### Table 3 : Scene supervision during joint pretraining. Depth and semantics use front-view targets at t and t+\Delta t . The visual head uses synchronized front and surround views at t+\Delta t .

```text
Prediction Heads and Targets | Training Objectives
Visual (562.0M) Frozen front and surround tokenizers | \mathcal{L}_{\mathrm{vis}} Latent flow matching Semantic and appearance channels
Depth (109.4M) Depth Anything 3 [ 57 ] | \mathcal{L}_{\mathrm{depth}} Confidence-weighted log-depth Reconstruction and spatial gradient matching
Semantics (58.0M) SAM3 [ 8 ] | \mathcal{L}_{\mathrm{sem}} Prompt-conditioned prediction Balanced positive and negative regions
```

### Table 4 : NAVSIM Flow-GRPO post-training configuration. Noise scales are defined in standardized latent coordinates. The effective batch counts input scenes before candidate sampling.

```text
Trajectory Representation
Trajectory 8 points over 4 s in 4 latent tokens
Channels 8 reconstruction and 24 semantic
Scaling floor 10^{-6} for standardization
Rollout and Scoring
Sampling G=8 candidates, R=5 steps
Noise scale a=0.01
Std. dev. floors 0.04 for sampling, 0.1 for scoring
Clipping Noise [-5.0,5.0] and elementwise log density [-5.0,2.0]
Post-Training Objective
Loss weights 1.0 for RL and 0.8 for imitation
Discount \gamma=0.6
Adv. offset 10^{-4} in the denominator
Flow target floor 10^{-5} in the denominator
Optimization
Trainable TrajDiT
AdamW Learning rate 5\times 10^{-5} , weight decay 10^{-2}
Coefficients (\beta_{1},\beta_{2})=(0.9,0.999) and \epsilon=10^{-8}
Gradient clip Norm 1.0
Effective batch 32 scenes on 4 nodes of 8 GPUs
```

### Table 5 : NAVSIM v1 on navtest [ 14 ] . PDMS and its components score the single trajectory selected by each planner, with higher values indicating better performance across all five criteria.

```text
Model | Input | RL | NC | DAC | EP | TTC | C. | PDMS
Human | - | - | 100.0 | 100.0 | 87.5 | 100.0 | 99.9 | 94.8
TransFuser [ 13 ] | 3 C+L | ✗ | 97.7 | 92.8 | 79.2 | 92.8 | \mathbf{100.0} | 84.0
Epona [ 115 ] | 1 C | ✗ | 97.9 | 95.1 | 80.4 | 93.8 | 99.9 | 86.2
DiffusionDrive [ 55 ] | 3 C+L | ✗ | 98.2 | 96.2 | 82.2 | 94.7 | \mathbf{100.0} | 88.1
VGGDrive [ 83 ] | 3 C | ✗ | 98.6 | 96.3 | 82.9 | 95.6 | \mathbf{100.0} | 88.8
AutoVLA [ 127 ] | 3 C | ✗ | 96.9 | 92.4 | 75.8 | 88.1 | 99.9 | 80.5
DriveLaW [ 93 ] | 1 C | ✗ | 99.0 | 97.1 | 81.3 | 96.7 | \mathbf{100.0} | 89.1
EponaV2 [ 97 ] | 1 C | ✗ | 98.6 | 97.3 | 83.6 | 95.3 | 99.9 | 89.4
DriveVLA-W0 [ 47 ] | 1 C | ✗ | 98.7 | \mathbf{99.1} | 83.3 | 95.3 | 99.3 | 90.2
HyWorldVLA [ 111 ] | 1 C | ✗ | 98.6 | 98.9 | 84.6 | 95.1 | 99.9 | 90.6
DriveVA [ 60 ] | 1 C | ✗ | 99.2 | 97.5 | 83.5 | \mathbf{98.7} | \mathbf{100.0} | 90.9
Auto-JEPA [ 104 ] | 1 C | ✗ | 98.4 | 98.3 | 87.1 | 95.0 | \mathbf{100.0} | 91.3
PhysWAM [ 67 ] | 3 C | ✗ | 99.0 | 97.5 | \mathbf{88.7} | 98.5 | 99.8 | 91.4
(Ours) | 6 C | ✗ | \mathbf{99.3} | 98.5 | 85.0 | 97.4 | \mathbf{100.0} | \mathbf{91.9}
AutoVLA [ 127 ] | 3 C | ✓ | 98.4 | 95.6 | 81.9 | 98.0 | 99.9 | 89.1
AutoDrive-P 3 [ 108 ] | 3 C | ✓ | 99.1 | 97.4 | 84.8 | 96.5 | \mathbf{100.0} | 90.6
ReCogDrive [ 110 ] | 1 C | ✓ | 97.9 | 97.3 | \mathbf{87.3} | 94.9 | \mathbf{100.0} | 90.8
ExploreVLA [ 75 ] | 1 C | ✓ | 98.8 | 98.4 | 83.5 | 96.5 | 99.9 | 90.4
EponaV2 [ 97 ] | 1 C | ✓ | 98.6 | 97.9 | 84.8 | 95.7 | \mathbf{100.0} | 90.4
Qwen-Drive-RL [ 124 ] | 3 C | ✓ | 98.6 | 98.2 | 84.8 | 95.9 | \mathbf{100.0} | 90.7
(Ours) | 6 C | ✓ | \mathbf{99.3} | \mathbf{98.9} | 85.7 | \mathbf{97.6} | \mathbf{100.0} | \mathbf{92.5}
```

### Table 6 : NAVSIM v2 navtest [ 7 ] . Single-stage EPDMS includes the human penalty. The table groups methods by whether they use RL post-training for trajectory planning.

```text
Model | RL | NC | DAC | DDC | TLC | EP | TTC | LK | HC | EC | EPDMS
Human | - | 100.0 | 100.0 | 99.8 | 100.0 | 97.8 | 100.0 | 100.0 | 98.1 | 90.1 | 97.9
TransFuser [ 13 ] | ✗ | 96.9 | 89.9 | 97.8 | 99.7 | 87.1 | 95.4 | 92.7 | 98.3 | 87.2 | 84.0
Epona [ 115 ] | ✗ | 97.9 | 95.2 | 99.4 | 99.8 | 86.5 | 97.1 | 96.5 | 98.3 | 70.4 | 85.2
DriveVLA-W0 [ 47 ] | ✗ | 98.4 | 95.2 | 99.4 | \mathbf{99.9} | 86.6 | 97.9 | 97.8 | 98.3 | 82.7 | 86.9
WoTE [ 48 ] | ✗ | 98.5 | 96.8 | 98.8 | 99.8 | 86.1 | 97.9 | 95.5 | 98.3 | 82.9 | 87.7
DiffusionDrive [ 55 ] | ✗ | 98.2 | 96.2 | 99.5 | 99.8 | 87.4 | 97.3 | 96.9 | 98.4 | 87.7 | 88.2
PWM [ 118 ] | ✗ | 98.8 | 95.9 | 99.4 | \mathbf{99.9} | 86.4 | 98.4 | 97.6 | 98.3 | 85.3 | 88.2
DriveLaW [ 93 ] | ✗ | 98.7 | 96.9 | 99.6 | 99.8 | 87.5 | 98.3 | 97.6 | 98.4 | 77.4 | 88.6
Auto-JEPA [ 104 ] | ✗ | 98.5 | \mathbf{98.7} | 98.3 | 99.7 | \mathbf{90.5} | 97.9 | 94.7 | 97.8 | 75.2 | 89.1
HyWorldVLA [ 111 ] | ✗ | 98.8 | 98.2 | 99.5 | \mathbf{99.9} | 87.8 | 98.1 | 96.2 | 98.3 | 77.4 | 89.7
PhysWAM [ 67 ] | ✗ | 99.0 | 97.5 | 99.3 | 99.8 | 88.7 | 98.5 | 96.5 | \mathbf{98.6} | \mathbf{90.5} | 90.3
(Ours) | ✗ | \mathbf{99.2} | 98.4 | \mathbf{99.8} | \mathbf{99.9} | 87.4 | \mathbf{98.9} | \mathbf{98.5} | 98.3 | 81.4 | \mathbf{91.1}
ExploreVLA [ 75 ] | ✓ | 98.8 | 96.2 | 99.6 | 99.8 | 87.1 | 98.2 | 97.8 | 98.3 | \mathbf{86.8} | 88.8
EponaV2 [ 97 ] | ✓ | 98.5 | 97.4 | 99.5 | \mathbf{99.9} | 87.9 | 98.1 | 97.7 | 98.2 | 77.4 | 88.9
AutoDrive-P 3 [ 108 ] | ✓ | 99.1 | 97.4 | 99.2 | 99.8 | \mathbf{88.0} | 98.7 | 96.3 | 98.3 | 85.5 | 89.9
(Ours) | ✓ | \mathbf{99.3} | \mathbf{98.6} | \mathbf{99.8} | \mathbf{99.9} | \mathbf{88.0} | \mathbf{99.0} | \mathbf{98.6} | \mathbf{98.4} | 83.1 | \mathbf{91.8}
```

### Table 7 : NAVSIM v2 navhard [ 7 ] . Combined EPDMS aggregates scores from two stages of pseudo-simulation with reactive traffic. The component scores are shown separately for each stage.

```text
Model | Stage | NC | DAC | DDC | TLC | EP | TTC | LK | HC | EC | EPDMS
 | 1 | 96.8 | 83.3 | 99.0 | 99.6 | 84.6 | 95.3 | 96.4 | 97.6 | 78.2 |
DriveVLA-W0 [ 47 ] | 2 | 76.8 | 64.3 | 79.9 | 98.3 | \mathbf{89.2} | 75.0 | 46.8 | 95.8 | 53.1 | 24.4
 | 1 | 96.4 | 78.9 | 98.7 | 99.8 | 82.6 | 95.6 | 94.4 | 97.6 | 74.2 |
ReCogDrive [ 110 ] | 2 | 80.2 | 65.0 | 82.4 | 98.7 | 85.2 | 76.9 | 43.8 | \mathbf{96.6} | 71.8 | 25.7
 | 1 | 96.8 | 86.0 | 98.8 | 99.3 | 84.0 | 95.8 | 96.7 | 97.6 | \mathbf{79.6} |
DiffusionDrive [ 55 ] | 2 | 80.1 | 72.8 | 84.4 | 98.4 | 85.9 | 76.6 | 46.4 | 96.3 | \mathbf{72.8} | 27.5
 | 1 | 97.3 | 89.1 | 99.2 | 99.6 | 84.3 | 97.1 | 96.2 | \mathbf{97.8} | 67.6 |
DriveLaW [ 93 ] | 2 | 82.5 | 67.6 | 83.5 | 98.1 | 84.8 | 78.5 | 45.8 | 96.4 | 57.3 | 30.6
 | 1 | 97.7 | 91.5 | 99.1 | 99.8 | 83.8 | 95.8 | 96.0 | \mathbf{97.8} | 79.0 |
GeoWAM [ 62 ] | 2 | 80.4 | 76.3 | 87.3 | 98.7 | 88.9 | 76.2 | 49.9 | 94.0 | 56.0 | 36.6
 | 1 | 96.9 | 90.9 | 99.0 | 99.6 | 83.8 | 95.6 | 95.8 | \mathbf{97.8} | 67.6 |
PhysWAM [ 67 ] | 2 | 83.9 | \mathbf{80.2} | 87.3 | 98.7 | 88.7 | 81.6 | 48.9 | 95.3 | 54.4 | 38.1
 | 1 | 96.7 | 88.9 | 98.1 | 99.6 | 84.0 | 95.6 | 94.4 | 97.6 | 58.2 |
Epona [ 115 ] | 2 | 80.7 | 74.5 | 86.6 | 98.7 | 87.0 | 77.2 | 49.7 | 96.5 | 50.2 | 31.6
 | 1 | 97.3 | 90.7 | 99.4 | \mathbf{100.0} | 83.3 | 97.3 | 97.3 | 97.6 | 60.9 |
EponaV2 [ 97 ] | 2 | 83.6 | 78.0 | 88.0 | \mathbf{98.9} | 86.0 | 80.3 | 50.1 | 96.1 | 52.0 | 36.1
 | 1 | \mathbf{98.4} | \mathbf{93.6} | \mathbf{99.6} | \mathbf{100.0} | \mathbf{84.8} | \mathbf{98.4} | \mathbf{97.8} | \mathbf{97.8} | 72.9 |
(Ours) | 2 | \mathbf{85.9} | 79.6 | \mathbf{89.2} | 98.7 | 85.7 | \mathbf{81.8} | \mathbf{50.7} | 96.4 | 65.3 | \mathbf{48.3}
```

### Table 8 : Zero-shot cross-domain motion planning. Methods trained on NAVSIM [ 14 ] are evaluated on nuScenes [ 6 ] and Bench2Drive (CARLA) [ 34 ] without target-domain fine-tuning.
L2 error and collision rate are reported at 1, 2, and 3 s and averaged over these horizons.

```text
 | nuScenes | Bench2Drive (CARLA)
 | L2 (m) \downarrow | Collision Rate (%) \downarrow | L2 (m) \downarrow | Collision Rate (%) \downarrow
Method | 1s | 2s | 3s | Avg. | 1s | 2s | 3s | Avg. | 1s | 2s | 3s | Avg. | 1s | 2s | 3s | Avg.
PWM [ 118 ] | 2.06 | 3.91 | 6.00 | 3.99 | 0.12 | 0.15 | 0.86 | 0.36 | 1.70 | 2.74 | 3.97 | 2.80 | 4.01 | 3.73 | 3.53 | 3.76
DriveVLA-W0 [ 47 ] | 0.43 | 1.26 | 2.60 | 1.43 | 0.22 | 0.66 | 1.42 | 0.77 | 1.01 | 2.77 | 5.22 | 3.00 | 1.49 | 2.53 | 3.53 | 2.52
DriveVA [ 60 ] | \mathbf{0.33} | \mathbf{0.76} | 1.43 | \mathbf{0.84} | \mathbf{0.00} | 0.07 | 0.12 | 0.06 | 0.69 | 1.29 | 2.03 | 1.33 | 1.38 | 1.97 | 2.65 | 1.79
(Ours) | 0.47 | 0.81 | \mathbf{1.26} | 0.85 | 0.02 | \mathbf{0.02} | \mathbf{0.10} | \mathbf{0.05} | \mathbf{0.57} | \mathbf{1.13} | \mathbf{1.83} | \mathbf{1.18} | \mathbf{1.09} | \mathbf{1.19} | \mathbf{1.69} | \mathbf{1.33}
```

### Table 9 : Real-vehicle evaluation routes in Shanghai. The lengths are estimates for a single lap.
We drove three laps per route, and Fig. S1 shows the detailed maps of the four loops.

```text
Test Loops | Selected Streets
R1 19.47 km  Zhangjiang Innovation Park | Longdong Ave., Jinke Rd., Gaoke Middle Rd.
R2 19.35 km  Zhangjiang East and Sunqiao | Zhangjiang Rd., Zhangdong Rd., Sunjian Rd.
R3 19.63 km  Chuansha | Huaxia East Rd., Chuansha Rd., Chuanzhou Hwy.
R4 20.33 km  Caotanghe | Huadong Rd., Dongchuan Hwy., Longdong Ave.
```

### Table 10 : Input and supervision ablations. PDMS and EPDMS use NAVSIM v1 navtest and v2 navhard, respectively. Each vehicle test covers one lap of R1. Dashes indicate unreported start-up and braking results.

```text
 | Simulation | Real Vehicle
Setting | PDMS | EPDMS | Start-Up (%) | Brake/ Avoid (%) | Driver Interventions
(a) Ego-Action Inputs
Without | 90.2 | \mathbf{40.8} | \mathbf{91.5} | \mathbf{48.0} | \mathbf{8}
With | \mathbf{90.7} | 39.1 | 13.3 | 3.4 | 63
(b) Block-Wise Injection
All 28 Layers | \mathbf{90.3} | \mathbf{40.3} | \mathbf{89.9} | \mathbf{76.3} | \mathbf{9}
Last Layer Only | 90.2 | 39.8 | 20.4 | 0.0 | 76
(c) Current-Frame Supervision
Without | 91.0 | 44.0 | – | – | 13
With | \mathbf{91.3} | \mathbf{44.5} | – | – | \mathbf{8}
```

### Table 11 : TrajLoop and TrajAE. On NAVSIM v1 navtest [ 14 ] , we add recurrent conditioning and then trajectory latents to the TrajDiT baseline.

```text
Module | NC | DAC | EP | TTC | C. | PDMS \uparrow
TrajDiT (Base) | 99.1 | 98.0 | 84.4 | 97.2 | 100.0 | 91.1
+TrajLoop | 99.2 | 98.2 | 84.8 | 97.3 | 100.0 | 91.4
+TrajAE | \mathbf{99.3} | \mathbf{98.5} | \mathbf{85.0} | \mathbf{97.4} | \mathbf{100.0} | \mathbf{91.9}
Horizon | Navigation (%) \uparrow | Traffic Lights (%) \uparrow | Driver Interventions \downarrow
Fixed 1 s | 86.0 | 76.2 | 23
Sampled 1–10 s | 94.0 | 85.7 | 9
Sampled 1–20 s | \mathbf{96.0} | \mathbf{95.2} | \mathbf{5}
```

### Table 12 : Long-horizon prediction. We evaluate a fixed 1 s horizon and two sampled windows, measuring compliance and driver interventions on the vehicle.

```text
Module | NC | DAC | EP | TTC | C. | PDMS \uparrow
TrajDiT (Base) | 99.1 | 98.0 | 84.4 | 97.2 | 100.0 | 91.1
+TrajLoop | 99.2 | 98.2 | 84.8 | 97.3 | 100.0 | 91.4
+TrajAE | \mathbf{99.3} | \mathbf{98.5} | \mathbf{85.0} | \mathbf{97.4} | \mathbf{100.0} | \mathbf{91.9}
Horizon | Navigation (%) \uparrow | Traffic Lights (%) \uparrow | Driver Interventions \downarrow
Fixed 1 s | 86.0 | 76.2 | 23
Sampled 1–10 s | 94.0 | 85.7 | 9
Sampled 1–20 s | \mathbf{96.0} | \mathbf{95.2} | \mathbf{5}
```
