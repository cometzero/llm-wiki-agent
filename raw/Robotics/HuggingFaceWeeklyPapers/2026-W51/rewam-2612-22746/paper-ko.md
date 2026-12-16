---
title: "ReWAM: World-Action Modeling의 Representation-Centric 분석을 위한 통합 프레임워크 — 한국어 기술 번역"
source_url: https://arxiv.org/html/2612.22746v1
hf_url: https://huggingface.co/papers/2612.22746
arxiv_id: "2612.22746"
arxiv_url: https://arxiv.org/abs/2612.22746
pdf_url: https://arxiv.org/pdf/2612.22746
week: "2026-W51"
ingested_at_kst: "2026-12-16"
selected_reason: "이번 주 신규 후보 중 자율주행 world representation·action grounding·planning latency를 직접 비교하는 논문"
license: "CC BY 4.0"
translation_scope: "본문 1–6절 기술 번역, Abstract, 핵심 부록 A–C 상세 번역·해설, 수식 1–8, 원문 표 1–28 및 그림 캡션 보존; 부록 D 확장 문헌 서술은 생략"
---

# ReWAM: World-Action Modeling의 Representation-Centric 분석을 위한 통합 프레임워크

- 원저자: Dongxu Wei, Minqing Huang, Tingguang Zhou, Hangning Zhou, Feiyang Tan, Mu Yang, Peidong Liu.
- 원문: [arXiv v1 HTML](https://arxiv.org/html/2612.22746v1), [PDF](https://arxiv.org/pdf/2612.22746), [프로젝트](https://wswdx.github.io/ReWAM), [코드](https://github.com/AFARI-Research/ReWAM).
- 원문 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), arXiv abs에서 확인. 아래는 원문에 기초한 한국어 번역·편집이며 원저자가 검토한 공식 번역이 아닙니다. 본문 문장과 인용은 가독성을 위해 통합했고, **원문 주장과 별도 해설을 구분**합니다. 전체 부록의 완전한 문장별 번역은 아닙니다.
- 수치는 모두 저자 보고값입니다. 이 작업에서는 policy training·NAVSIM/HUGSIM rollout을 재현하지 않았습니다.

## Abstract — 초록 번역

World-action model(WAM)은 자율주행을 위해 미래 장면의 dynamics와 action을 함께 학습한다. 그러나 어떤 world representation이 planning에 어떻게 영향을 미치는지는 명확하지 않다. 우리는 이를 연구하는 통합 프레임워크 ReWAM을 제안한다. 공통 architecture 아래 VAE latent, visual foundation feature, 주행 특화 BEV feature에 걸친 아홉 representation으로 inverse dynamics model(IDM), world model(WM), world-action model을 구성한다. 암묵적인 foundation latent의 예측도 영상으로 관찰할 수 있게 한다.

Action recovery, appearance-agnostic world-action consistency, planning의 순서로 평가하면 representation의 성능 경향이 일치하며 visual foundation representation이 유리하다. 같은 프레임워크에서 world-action interaction도 비교하고, 학습 중 world-prediction supervision이 action generation에 전달되면서 추론은 action-only로 수행하는 방법을 제안한다. ReWAM은 navtest PDMS 91.6과 navhard EPDMS 39.3을 달성한다. 효율형은 navtest PDMS 91.6을 유지하며 59ms에 실행되어 미래 world를 생성하는 추론보다 약 3.6배 빠르다.

> 중요: 39.3은 IWE, 59ms는 ETI-cache 설정입니다. ETI-cache의 navhard EPDMS는 **37.8**입니다. 두 설정의 좋은 값만 합쳐 단일 모델 결과로 제시하면 안 됩니다.

## 1. Introduction — 서론

WAM은 미래 장면의 변화와 action을 함께 배워 자율주행 성능을 개선한다. 이에 따라 두 질문이 중요해진다. 어떤 representation이 planning에 적합한가? World modeling을 어떤 방식으로 action generation에 연결해야 효율과 성능을 함께 얻을 수 있는가?

첫째, 기존 representation 선택은 개별 WAM 설계에 묶여 있다. Video generation 계열은 semantic structure보다 reconstruction에 최적화된 VAE latent를 사용하는 경우가 많다. Implicit feature prediction은 visual/BEV state를 사용하지만 예측을 직접 살펴보기 어렵다. Semantics나 geometry를 보강한 방법도 서로 다른 architecture를 비교하면 representation 자체의 효과가 분리되지 않는다.

둘째, world model 평가와 planning 평가가 떨어져 있다. Planning score만 보거나 decoded video의 FID/FVD를 측정하는 경우가 많다. 그러나 좋은 영상 분포와 시간적 일관성이 주어진 action에 맞는 미래를 보장하지는 않는다. Representation마다 decoder 품질도 다르므로, 영상 지표만으로 action-consistent dynamics를 판단하기 어렵다.

셋째, world-action interaction은 성능과 추론 비용 사이의 긴장을 만든다. 미래 world를 먼저 또는 action과 함께 생성하면 반복적인 world prediction이 필요하다. Fast-WAM·UNIVERSE처럼 학습 때만 world supervision을 남기고 추론은 action-only로 하는 접근이 있지만, 두 supervision을 완전히 분리하면 어려운 장면에서 planning 이득이 감소할 수 있다.

ReWAM의 기여는 다음과 같다.
1. 저차원 reconstruction latent, 고차원 foundation feature, BEV를 IDM/WM/WAM의 공통 architecture에서 비교하고 implicit prediction도 영상으로 관찰한다.
2. 아홉 representation의 action recovery, appearance-agnostic consistency, planning을 평가해 서로 맞물린 경험적 경향을 보여 준다. Image/video self-supervision이 강하고 foundation feature가 reconstruction·BEV 대안보다 우수하다.
3. Execute-then-imagine(ETI)으로 world dynamics supervision이 action expert를 학습시키되 추론에는 미래 world generation을 요구하지 않는다. ETI는 NAVSIM v1 91.6, v2 91.7, navhard 37.8을 보고한다.

저자들은 implicit latent space에서 1분 주행 rollout을 유지하는 첫 world modeling 방법이라고 주장한다. 이는 저자의 우선성 주장으로, 이 문서에서 독립적으로 전 문헌을 검증한 결론은 아니다.

## 2. ReWAM: Representation-Centric World-Action Modeling

### 공통 표현과 backbone

Representation r의 encoder는 frame을 world token f_t로, 얕은 MLP는 ego waypoint를 action token a_t로 변환한다. t≤0은 관측 history, t>0은 미래다. 비교하는 아홉 representation은 다음과 같다.

| 계열 | Representation | 중심 목적 |
|---|---|---|
| Image/video self-supervision | DINOv3, V-JEPA 2.1 | 풍부한 시각·시간 feature |
| Language alignment | CLIP, SigLIP 2 | 이미지와 언어 정렬 |
| Geometry | DA3, MoGe-2 | 깊이·3D 구조 |
| Reconstruction | SD-VAE, DCAE | 영상 복원·압축 |
| Driving-specific | BEVFormer | 다중 카메라 BEV perception |

각 task/representation 모델은 **같은 구조를 사용하지만 따로 학습**된다. 하나의 checkpoint가 세 task를 모두 처리한다는 뜻이 아니다. MoT(Mixture-of-Transformers)의 world/action expert가 masked joint attention으로 교환한다. Condition token은 clean하게 유지하고 target token은 서로 다른 denoising time τ_w, τ_a에서 flow matching으로 생성한다. 고차원 latent를 다루기 위해 RAE/DDT에서 가져온 깊고 보통 폭의 encoder와 얕고 넓은 decoder를 결합한다. Optional RAE ViT decoder는 foundation latent를 RGB로 바꾸지만 planning의 필수 경로가 아니다.

### 2.1 Inverse Dynamics Model

영상 sequence를 보고 그 sequence의 움직임에 해당하는 action trajectory를 복원한다.

$$\hat a_{1:T}=\mathcal M_r^{IDM}(f_{0:T};\epsilon_a).\tag{1}$$

ε_a는 action 생성의 Gaussian noise다. World stream은 τ_w=0으로 clean하며 target action을 볼 수 없다. Action expert는 전체 world sequence를 보며 future action을 denoise한다. 따라서 representation이 world dynamics를 action space와 얼마나 충실히 연결하는지 평가할 수 있다.

각 IDM은 NAVSIM navtrain에서 학습하고 navtest에서 ADE, FDE, 두 값의 평균 Overall을 meter 단위로 측정한다. 원문 표 1에서 DINOv3 Overall은 0.752, V-JEPA 2.1은 0.770, SD-VAE는 1.076, DCAE는 1.124, BEV는 1.151이다. Reconstruction/compression을 잘하는 것만으로 action alignment가 확보되지 않는다. 이 설정에서는 image/video self-supervision이 가장 강하다.

### 2.2 World Model

WM은 history와 future action을 조건으로 future world token을 예측한다.

$$\hat f_{1:T}=\mathcal M_r^{WM}(f_{-H:0},a_{1:T};\epsilon_w).\tag{2}$$

Future world token은 history, clean action, 자신의 noisy future를 볼 수 있다. 반대로 action/history는 future world를 볼 수 없어 정보 누출을 막는다. Action은 τ_a=0이며 world expert만 denoise한다. WM은 nuPlan에서 pretrain하고 NAVSIM에서 fine-tune한다.

**Appearance-agnostic 평가.** FID/FVD는 시각적 충실도와 coherence를 측정하지만 미래가 주어진 action을 따르는지는 직접 검사하지 않는다. 따라서 representation r의 frozen IDM에 생성 latent를 직접 넣어 implied action을 복원한다.

$$\tilde a_{1:T}=\mathcal M_r^{IDM}(f_0,\hat f_{1:T};\epsilon_a).\tag{3}$$

조건 action과 복원 action의 ADE/FDE/Overall을 측정한다. RGB rendering과 재인코딩을 생략하므로 decoder 영향이 줄어든다. 단, 지표는 **WM prediction과 IDM recovery를 함께 반영**하며 순수한 dynamics oracle은 아니다. 표 2의 DINOv3 Overall은 0.761, V-JEPA 2.1은 0.797, SD-VAE는 1.104, DCAE는 1.160, BEV는 1.194다. IDM 경향과 유사하다. 공유 IDM을 통한 보강 검사는 부록 B.6에 있다.

### 2.3 World-Action Model

WAM은 history를 보고 world와 action을 함께 생성한다.

$$(\hat f_{1:T},\hat a_{1:T})=\mathcal M_r^{WAM}(f_{-H:0};\epsilon_w,\epsilon_a).\tag{4}$$

기본 비교는 imagine-while-execute(IWE)다. Future action은 future world를 보지만 world는 future action을 보지 않는 비대칭 mask를 사용한다. 각 sampling step에서 두 expert가 자신의 velocity field를 예측하고 world/action을 함께 clean endpoint로 이동시킨다. WAM은 matching representation의 WM에서 초기화해 NAVSIM navtrain에서 학습한다.

NAVSIM v1/v2 navtest와 v2 navhard를 평가한다. Navhard는 어려운 사례와 perturbed synthetic follow-up 관측을 포함한다. 표 3에서 DINOv3는 91.6/91.7/39.3, V-JEPA 2.1은 91.2/91.5/37.0, DCAE는 88.4/88.9/30.7, BEV는 89.0/88.8/29.1이다. 세 task의 representation 순위가 대체로 일치한다. 이후 기본 representation은 DINOv3다.

그림 5는 **아홉 representation을 표본 단위**로 IDM/WM error와 navhard EPDMS의 Pearson correlation을 표시한다. 낮은 recovery/consistency error와 높은 planning score가 연관된다. 연관성이 encoder 목적만의 완전한 인과 효과라는 뜻은 아니다.

### 2.4 World-Action Interaction 설계

| 설계 | Attention/생성 방식 | 추론 때 future world | 지연 | v1 PDMS | v2 EPDMS | navhard EPDMS |
|---|---|---|---:|---:|---:|---:|
| IWE | action이 진행 중 world를 참조하며 동시 denoise | 필요 | 214ms | 91.6 | 91.7 | 39.3 |
| ITE | 먼저 world 생성, clean-world KV로 action 생성 | 필요 | 286ms | 91.5 | 91.5 | 38.4 |
| EO | action만 학습/생성 | 불필요 | 59ms | 88.4 | 88.7 | 30.6 |
| DIE | world/action future 상호 mask, clean context만 공유 | 불필요 | 59ms | 90.9 | 91.2 | 35.9 |
| ETI-sync | world가 noisy action을 참조 | 불필요 | 60ms | 91.2 | 91.3 | 36.2 |
| ETI-cache | world가 differentiable clean-action cache를 참조 | 불필요 | 59ms | 91.6 | 91.7 | 37.8 |

IWE와 ITE는 world prediction이 action을 지도하지만 추론 비용이 크다. DIE는 낮은 지연을 유지하나 future stream 사이 직접 gradient 경로가 없어서 world supervision의 planning 기여가 약해질 수 있다.

ETI는 dependency를 뒤집는다. **Action을 world rollout 없이 생성하고 future world가 action을 참조**한다. World loss가 action expert에 전달되지만, action 생성은 future world에 의존하지 않아 배포에서는 world branch를 제거할 수 있다. ETI-sync는 noisy action token을 그대로 사용한다. ETI-cache는 clean action을 differentiable rollout한 뒤 τ_a=0에서 expert를 다시 통과시켜 layerwise K/V를 만든다. Sparse하고 noisy한 action보다 clean self-predicted action이 안정적인 supervision 통로를 제공한다는 해석이다.

ETI-cache는 navtest best score를 유지하지만 navhard는 IWE보다 낮다. 따라서 모든 benchmark에서 무손실인 가속이라고 해석하지 않는다.

## 3. State-of-the-Art 방법과 비교

### 3.1 Planning performance

원문 표 5는 NAVSIM v1 navtest에서 traditional end-to-end와 WAM을 비교한다. ReWAM IWE/ETI-cache는 둘 다 91.6 PDMS다. DriveVA 90.9, DriveWorld-VLA 91.3, UNIVERSE 91.0과 비교해 높은 종합값을 보고한다. 입력 sensor, 사전학습, reinforcement fine-tuning의 차이가 있으므로 이 표만으로 backbone의 독립적인 인과 순위를 만들 수는 없다.

표 6은 NAVSIM v2 navhard의 두 stage를 함께 제시한다. S1은 real observation, S2는 synthetic follow-up이며 **EPDMS는 최종 두-stage score**다. 이를 S1만의 score로 읽으면 안 된다. ReWAM IWE는 698M·214ms·39.3, ETI-cache는 698M·59ms·37.8로 보고된다. EponaV2는 공개 구현이 없어 latency를 제시하지 않는다. Parameter 표기는 원문을 그대로 보존했으며, branch 제거 전후 실측 메모리·parameter 변화는 별도 측정하지 않았다.

### 3.2 Qualitative World-Action Consistency

같은 장면에서 planned trajectory를 현재 영상과 BEV에 겹치고 생성 future와 비교한다. 저자들은 ReWAM이 ground-truth path를 가깝게 따르며 생성 영상의 ego motion도 그 경로와 더 잘 일치한다고 보고한다. 정성적 그림은 생성과 action의 관계를 보여 주지만 그 자체로 안전 검증을 대체하지 않는다.

## 4. Discussions — 논의

### 새로운 domain에 얼마나 전이되는가?

NAVSIM 학습 후 target-domain fine-tuning 없이 nuScenes와 Bench2Drive로 전이한다. ReWAM 평균 L2/collision은 nuScenes 0.36m/0.01%, Bench2Drive 1.30m/1.64%다. DriveVA의 대응 평균은 0.84m/0.06%, 1.33m/2.00%다. Baseline 값은 DriveVA에서 가져왔다. **이 표는 recorded/fixed-horizon open-loop zero-shot 평가**이며 Bench2Drive라는 benchmark 이름만 보고 reactive closed-loop CARLA 성능으로 해석하면 안 된다.

ReWAM의 generative model은 driving data로 학습하지만 encoder는 frozen pretrained foundation model이다. 원문의 'trained from scratch only on driving data'를 encoder까지 사전학습이 없다는 뜻으로 확대하지 않는다.

### Implicit representation으로 긴 simulation이 가능한가?

4초 training horizon보다 긴 1분 autoregressive rollout을 비교한다. ReWAM은 DINOv3 future latent를 자신의 다음 context로 재사용하고 decoder로 시각화한다. 저자들은 reconstruction latent 기반 baseline보다 scene structure와 visual stability가 잘 유지된다고 보고한다. 원문 부록은 300 sequence의 정량 결과와 action-following reference도 제시한다.

이 rollout은 아래 부록 A.7의 생성 loop이며, HUGSIM의 물리 simulation feedback이나 실제 차량 운행과 다르다. Ground-truth action을 조건으로 주는 부록 C.3 consistency 평가와 self-generated trajectory의 one-minute visual rollout도 구분해야 한다.

## 5. Related Work — 관련 연구

자율주행 world model은 controllable video generation부터 planning을 위한 visual/structured forecasting까지 발전했다. WAM은 미래 scene과 trajectory를 함께 학습해 dense temporal supervision을 action prediction에 이용한다. 그러나 video WAM은 autoencoder latent, 다른 planner는 implicit/occupancy/BEV를 사용하므로 cross-system 비교에서는 representation과 architecture가 섞인다.

Robotics의 GR-1/GR-2는 future image와 action을 함께 예측하고 UWM은 video/action diffusion을 결합한다. DreamZero·Cosmos Policy는 pretrained video generator를 control로 연결한다. 핵심 차이는 imagined future가 **추론 때 action 경로에 들어가는지**다. ITE는 future를 먼저, IWE는 둘을 함께 생성한다. DIE는 training-only world supervision을 사용한다. ReWAM은 공통 architecture에서 이 interaction을 비교하고 ETI로 직접 gradient 통로와 action-only 배포를 함께 얻는다. 확장 문헌 전체 서술인 부록 D는 생략하고 핵심 9편은 references.md에 정리했다.

## 6. Conclusion — 결론

ReWAM은 reconstruction latent, visual foundation feature, BEV를 IDM/WM/WAM의 공통 architecture에 넣어 action recovery·world-action consistency·planning을 비교한다. 아홉 representation에서 세 task의 경향이 정렬되며 image/video self-supervision이 강하다. Optional decoder는 implicit future를 직접 관찰할 수 있게 한다.

Interaction 분석에서 ETI는 학습 중 world dynamics supervision을 action expert에 전달하고 추론은 action-only로 수행한다. DINOv3 IWE는 NAVSIM v1 91.6, v2 91.7, navhard 39.3을 기록하고 ETI-cache는 59ms에서 91.6/91.7/37.8을 기록한다. 효율적 world-action modeling의 기반을 제공한다는 것이 저자의 결론이다.

### 원문 AI·윤리·재현성 선언

저자들은 AI assistant를 주로 영문 다듬기, 저자 outline 기반 일부 초안, 문헌 조사·실험 분석 feedback·소수 보조 script 작성에 사용했다고 밝힌다. 저자가 검토·수정하고 실험을 실행했으며 최종 책임을 진다. 기록 데이터와 simulation의 planning 향상이 실제 도로 안전을 보장하지 않으며 실사용 전 추가 안전 평가가 필요하다. Architecture·protocol·부록 설정과 공개 GitHub를 재현성 근거로 제시한다.

## 부록 A — 구현 핵심 상세 번역

### A.1–A.3 평가·data protocol·encoder

Latency는 **single A100, batch=1, bfloat16, visual encoder를 포함한 complete planning path**에서 측정한다. Planning에서 쓰지 않는 RAE RGB decoder는 제외한다. Baseline도 같은 hardware·batch·precision의 공식 코드를 실행했다고 밝힌다. 차량 sensor I/O, controller, actuator를 포함한 end-to-end 안전 deadline을 측정한 결과는 아니다.

Training/evaluation log는 분리한다. 모든 task는 2Hz를 사용하며 image representation은 front camera, BEV는 8 camera를 사용한다. Action은 마지막 관측 ego pose를 기준으로 한 (x,y,ψ)이며 **직전 waypoint에 대한 increment가 아니다**. IDM은 history 1 frame/future 8 frame, WM/WAM은 history 4/future 8 frame이다. WM/WAM의 clean context는 past action, ego (v_x,v_y,a_x,a_y), driving command다.

Frozen foundation encoder의 일곱 layer feature를 사용하고 nuPlan encoder statistics로 normalize한다. RAE decoder는 28 block, width 1152, 16 head다. DINOv3 등의 latent는 1024×17×30, DCAE는 32×9×15, BEVFormer는 256×32×40이다. BEV는 image-plane과 정렬되지 않아 여기의 RGB decoder로 복원하지 못한다. DA3는 camera pose를 입력받지 않는다. History와 future를 따로 encode하고 reference token을 future target에서 제외한다.

### A.4 MoT–DDT와 action grounding

World/action encoder는 각각 10×1024/10×512, wide decoder는 2×1536/2×1024다. Attention 교환 폭은 encoder 1024, decoder 1536이다. 각 expert는 별도 embedding·projection·FFN·output head를 가지며 Q/K/V를 공통 폭으로 맞춰 masked joint attention한다. Action은 1D RoPE로 시간 순서를 encode한다.

$$\bar x=2x/(50\,m)-1,\quad \bar y=y/(10\,m),\quad \bar\psi=\psi/(1.2\,rad).$$

예측을 역변환해 physical waypoint로 만든다. Ego state는 training statistics로 standardize하고 [-5,5] clip 후 token으로 투영한다. Driving command는 clean context이며 자유형 설명문이나 추론문을 출력하도록 학습하는 것이 아니다.

### A.5 Flow matching·학습 schedule

World/action의 u를 독립적인 Uniform(0,1)에서 뽑고 τ=5u/(1+4u)로 time shift한다. x_τ=(1−τ)x+τε에서 clean x를 예측한다.

$$\hat v_j={x_{j,\tau_j}-\hat x_j\over\max(\tau_j,0.05)},\quad v_j^*={x_{j,\tau_j}-x_j\over\max(\tau_j,0.05)},\quad L_j=MSE(\hat v_j,v_j^*).\tag{5}$$

분모 floor는 작은 τ에서 불안정을 완화한다. 목적함수는 L_IDM=L_a, L_WM=L_w+L_w^base, L_WAM=L_w+5L_a다. L_w^base는 encoder의 auxiliary prediction에 같은 velocity MSE를 적용한다. Inference는 Gaussian noise에서 3-step Euler sampling을 사용한다. RAE objective는 L1+LPIPS+0.75λ_adv L_GAN이다.

8×A100에서 RAE 120k step, IDM 30k, nuPlan WM pretrain 60k, NAVSIM WM fine-tune 8k, WAM 30k를 사용한다. Batch/GPU는 RAE 32, 나머지 16이며 peak LR은 각각 1e−4, 2e−4, 2e−4, 5e−5, 2e−4다. RAE/판별기는 AdamW, diffusion은 Muon과 나머지 parameter의 AdamW를 사용한다. BF16·gradient norm clip 1.0을 사용한다. 세부 optimizer·warmup 값은 원문 표 11과 부록 A.5를 참조한다.

### A.6 ETI의 두 training path

Clean context를 c, expert를 A/W라고 하자. ETI-sync는

$$\mathbf a^{sync}=A(a_{\tau_a},\tau_a;c),\quad \hat w_0^{sync}=W(w_{\tau_w},\tau_w;c,\mathbf a^{sync}).\tag{6}$$

독립 noisy time 때문에 world는 forward 시점의 noisy action token을 본다. ETI-cache는 다음과 같다.

$$\tilde a_0=S_A(\epsilon_a;c),\quad \mathbf a^{cache}=KV[A(\tilde a_0,0;c)],\quad \hat w_0^{cache}=W(w_{\tau_w},\tau_w;c,\mathbf a^{cache}).\tag{7}$$

S_A는 inference와 같은 K=3 differentiable Euler rollout이다. 그 clean trajectory를 다시 embed하고 layerwise K/V를 고정해 world denoising에 제공한다. **Rollout/cache를 detach하지 않아** world loss가 action expert까지 역전파된다. Action의 standard flow loss도 유지한다. Inference planning에서는 future-world branch와 이 world용 cache construction을 실행하지 않는다.

### A.7 1분 autoregressive rollout

WAM은 observed frame 4개·past action·ego state로 4초 trajectory를 예측한다. WM은 앞 2초 action으로 world latent를 생성한다. 이 latent를 다음 WAM plan에 넣고 retained trajectory로 past action/ego를 갱신한다. 2초씩 30회, 고정 straight command로 진행하며 최초 관측 이후 future ground-truth frame/action/ego를 쓰지 않는다. 이것은 생성 모델 내부의 feedback loop다.

## 부록 B — 중요한 ablation과 평가 해석

- **B.1:** Reconstruction PSNR/LPIPS와 future FID/FVD는 decoder와 appearance에 의존한다. 복원이 잘되는 latent가 action planning에도 좋은 것은 아니다. BEV는 RGB decoder가 없어 영상 비교에서 제외된다.
- **B.2:** Standard MoT 370M+encoder 303M, 208ms, PDMS 89.8/navhard 26.0에서 MoT–DDT 395M+303M, 214ms, 91.6/39.3으로 개선된다. Architecture를 공통화하더라도 설계 선택의 영향은 크다.
- **B.3:** Cache value와 forward를 그대로 두고 gradient만 차단한다.

$$\bar{\mathbf a}^{cache}=detach(\mathbf a^{cache}),\quad \hat w_0^{SG}=W(w_{\tau_w},\tau_w;c,\bar{\mathbf a}^{cache}).\tag{8}$$

  ETI-cache 91.6/91.7/37.8, stop-grad 91.0/91.2/36.3, no-world 89.9/90.2/31.8이다. 같은 forward에서 gradient를 차단했을 때의 저하는 world-to-action training 경로의 기여를 지지한다. 단순 추가 trajectory imitation만으로 설명하기 어렵다.
- **B.4:** Independent τ와 shift s=5가 navhard 39.3, shared s=5가 37.5, independent no-shift가 36.9다. 이를 모든 architecture에 대한 보편적인 최적 schedule로 일반화하지 않는다.
- **B.5:** Bench2Drive zero-shot에서 DINOv3와 V-JEPA 2.1의 평균 L2는 둘 다 1.30m이며 V-JEPA 2.1 collision 1.46%가 DINOv3 1.64%보다 낮다. DINOv3가 모든 metric에서 최고라는 주장은 맞지 않는다.
- **B.6:** Representation별 IDM의 recovery 차이를 통제하려고 생성 latent를 decode→공통 DINOv3 re-encode→공유 frozen IDM으로 평가한다. DINOv3 reconstruction-reference/generated Overall은 0.768/0.774, DCAE는 0.798/1.466이다. Reconstruction reference 차이는 작고 generated future 차이는 커서 개별 IDM 능력만으로 전체 경향이 생겼다고 보기 어렵다. 다만 shared evaluator도 완전한 unbiased oracle은 아니다. BEV는 제외된다.
- **B.7:** Foundation encoder를 약 86M ViT-B·single frame·135 token으로 맞춰 비교한다. BEV는 native 8 camera·1280 token을 유지해 modality까지 완전히 통제된 실험은 아니다. 그래도 DINOv3 navhard 38.7, V-JEPA 37.4, DCAE 30.7, BEV 29.1로 family 경향이 유지된다.

## 부록 C — 추가 평가와 시각화

### C.1–C.2 NAVSIM v2와 실제 feedback이 있는 HUGSIM

Navtest v2 EPDMS는 IWE와 ETI-cache 모두 91.7이다. HUGSIM은 reconstructed real-world scene에서 plan을 실행하고 **변화한 관측을 다시 planner에 입력**하는 closed-loop simulator다. 같은 scenario/controller/traffic seed로 NAVSIM-trained 모델을 target fine-tuning 없이 비교한다. 총 436 scenario는 nuScenes 88, Waymo 108, KITTI-360 113, PandaSet 127로 구성된다.

ReWAM의 PDMS/RC/HD-Score는 55.40/55.07/42.46, DriveVA는 51.25/50.91/38.44다. ReWAM의 Extreme HD-Score도 13.58에 불과하며 comfort 75.46은 DriveVLA-W0의 78.63보다 낮다. 높은 overall을 모든 안전·comfort 측면의 우위로 확대하지 않는다. 이 문서에서 simulator 실험을 재실행하지 않았다.

### C.3 긴 rollout 정량 평가

Training과 분리된 navtest의 nuPlan test log 136개에서 300 sequence를 뽑고 60초 rollout의 일부 8초 window를 평가한다. ReWAM-DINOv3 FID는 0–8초 3.4에서 52–60초 6.0, FVD는 31.0에서 42.5다. External baseline은 각자 원래 절차로 autoregressive generation한다.

별도의 action-following 실험은 **ground-truth action condition을 공유**하고 generated visual context를 누적한다. Shared IDM Overall은 DINOv3 0.733→0.771m, DCAE 1.482→4.206m, real-video reference 0.699→0.747m다. Video rollout과 action-condition 평가의 조건이 다름을 유지한다.

### C.4–C.5 City-disjoint·counterfactual

Las Vegas/Pittsburgh/Singapore로 train하고 Boston을 hold out한다. 다섯 family 대표 모델을 재학습하며 DINOv3의 Boston PDMS/v2/navhard는 89.9/90.2/37.6이다. 같은 history에서도 다른 sampling noise가 다른 plausible future를 만들 수 있다. Ground-truth와 다르다는 사실만으로 잘못된 예측이라고 단정할 수 없고, plausible하다는 이유만으로 실제 미래라고 확정할 수도 없다.

Driving command만 left/right/straight로 바꾸는 counterfactual 시각화는 command-world-action agreement를 살펴본다. 보조 video 4종은 consistent_world_action, counterfactual_imagination, long_horizon, unseen_boston_cases_multi_seed다. 여기서는 정지 figure asset을 보존했으며 video 파일은 다운로드·재생 검증하지 않았다.

## 번역 범위·한계

- 본문 절 구조·핵심 방법·평가·윤리 선언과 중요한 부록 A–C를 상세히 옮겼습니다. 모든 appendix 문장의 완전한 번역은 아니며 부록 D의 확장 관련 연구는 생략했습니다.
- 아래 원문 표 1–28은 literal cell row로 보존하여 복잡한 multirow의 숫자 유실을 방지했습니다. Header/rowspan은 원문을 대조해야 하며 본문 한국어 표는 선택 재구성입니다.
- 저자 실험의 결과와 이 번역·학습 자료의 검증은 별개입니다. Hardware latency는 NPU 수치가 아니고, generated rollout·NAVSIM pseudo-simulation·HUGSIM closed-loop·실차를 혼동하지 않습니다.

## 원문 그림·캡션 — CC BY 4.0

원저자·arXiv v1 attribution은 문서 맨 위와 metadata.json을 참조합니다. PNG는 완전 decode, SVG는 XML parse 및 script 부재를 확인했습니다. 총 13개 numbered figure, 14개 asset입니다.

### 그림 1. 공통 architecture, representation별 진단, world-action interaction을 통합한 개요.

![S0.F1](figures/teaser.png)

원문 캡션: Figure 1: Overview of ReWAM. ReWAM provides a unified framework for analyzing how world representations and world-action interaction shape planning. (a) A shared architecture instantiates inverse dynamics model (IDM), world model (WM), and world-action model (WAM) across diverse representations, with video decoding for even implicit latents and appearance-agnostic WM evaluation. (b) Cross-representation analysis reveals aligned trends in action recovery (IDM), world-action consistency (WM), and planning (WAM). (c) Controlled interaction comparisons motivate a new method to direct world supervision to action generation and retain fast action-only inference.

### 그림 2. Clean condition·prediction target·attention mask로 IDM/WM/WAM을 구성하고 RAE decoder로 implicit latent를 시각화한다.

![S2.F2](figures/framework.png)

원문 캡션: Figure 2: The ReWAM framework. Different clean conditions, prediction targets, and attention masks instantiate (a) IDM, (b) action-conditioned WM, and (c) WAM within a common architecture. Historical actions, ego states, and driving commands supplied to the WM and WAM are omitted for clarity. (d) RAE decoder maps implicit world representations to video frames for visual inspection.

### 그림 3. Representation family별 IDM action recovery와 WM consistency. 낮은 error가 좋다.

![S2.F3](figures/idm_wm_overall.svg)

원문 캡션: Figure 3: IDM and WM across representations. (a) IDM action recovery. (b) appearance-agnostic WM evaluation via world-action consistency. Colors and markers show representation families.

### 그림 4. Future latent를 frozen IDM으로 읽는 appearance-agnostic 평가.

![S2.F4](figures/wm_eval.png)

원문 캡션: Figure 4: Appearance-agnostic WM evaluation via world-action consistency.

### 그림 5. 아홉 representation의 IDM/WM/WAM 관계. 회귀선과 Pearson r이며 인과 증명이 아니다.

![S2.F5](figures/representation_correlations.svg)

원문 캡션: Figure 5: Cross-representation relationships among IDM, WM, and WAM. Colors and markers denote representation families, dashed lines show least-squares fits, and inset values report Pearson correlation r r . Lower is better for IDM/WM errors, while higher is better for WAM EPDMS.

### 그림 6. Future 영상과 planned trajectory의 world-action consistency 비교.

![S4.F6](figures/wa_consistency.png)

원문 캡션: Figure 6: World-action consistency across WAMs. Predicted (solid) and ground-truth (dashed) trajectories are projected onto the current frame and shown in BEV alongside generated future frames.

### 그림 7. 같은 관측 history에서 1초부터 1분까지 autoregressive 영상 생성.

![S4.F7](figures/long_video.png)

원문 캡션: Figure 7: Long-horizon world model generation. Autoregressive video rollouts from 1 s to 1 min given the same observed history. Our ReWAM decodes predicted DINOv3 latents into video frames.

### 그림 8. ETI-sync는 noisy action을, ETI-cache는 self-rolled clean action의 layerwise KV를 world expert에 전달한다.

![A1.F8](figures/eti.svg)

원문 캡션: Figure 8: Training paths of ETI-sync and ETI-cache. (a) ETI-sync passes noisy action tokens directly to the world expert. (b) ETI-cache rolls out clean action tokens, and caches their layerwise K/V for world denoising. Both variants use action-only planning inference.

### 그림 9. Shared IDM을 쓴 여덟 representation의 cross-task 관계.

![A2.F9](figures/representation_correlations_shared.svg)

원문 캡션: Figure 9: Cross-task relationships with a shared WM evaluator. Pairwise comparisons of IDM Overall error, shared-IDM WM Overall error, and WAM navhard EPDMS across eight representations. Dashed lines show least-squares fits, and insets report Pearson correlation r r .

### 그림 10. Held-out Boston에서 sampling seed별 다른 future와 trajectory.

![A3.F10](figures/multi_seed_gen.png)

원문 캡션: Figure 10: Future predictions at held-out Boston locations. Ground-truth futures and ReWAM predictions from the same observed history with different sampling noise seeds. Colored curves show the corresponding action trajectories.

### 그림 11. 추가 world-action consistency 사례. Solid는 prediction, dashed는 ground truth.

![A3.F11](figures/4_case_3.png)

![A3.F11](figures/4_case_2.png)

원문 캡션: Figure 11: More world-action consistency cases. Predicted (solid) and ground-truth (dashed) trajectories are projected onto the current frame and shown in BEV alongside generated future frames.

### 그림 12. 같은 관측에서 driving command를 바꾼 counterfactual world/action rollout.

![A3.F12](figures/counterfactual.png)

원문 캡션: Figure 12: Counterfactual world-action rollouts. Alternative driving commands generate paired action trajectories and future frames from the same visual context.

### 그림 13. Bench2Drive와 nuScenes의 zero-shot future와 trajectory.

![A3.F13](figures/zero_shot.png)

원문 캡션: Figure 13: Zero-shot world-action rollouts. Ground-truth and generated futures with action trajectories on Bench2Drive (top) and nuScenes (bottom).

## 원문 표 1–28 — literal cell rows

아래 숫자·단위·원문 header를 보존합니다. Multirow/colspan은 원문 HTML과 함께 읽으세요. 한 행 내 LaTeX와 MathML 대체 표기가 중복될 수 있습니다. 한국어 핵심 해석은 위 절에 있습니다.

### Table 1: IDM action recovery on NAVSIM navtest .

```text
Metric | DINOv3 | V-JEPA 2.1 | SigLIP2 | CLIP | DA3 | MoGe-2 | SD-VAE | DCAE | BEV
ADE (m) ↓ \downarrow | 0.567 | 0.599 | 0.703 | 0.750 | 0.723 | 0.609 | 0.942 | 0.977 | 0.919
FDE (m) ↓ \downarrow | 0.938 | 0.942 | 1.182 | 1.196 | 0.984 | 1.024 | 1.211 | 1.270 | 1.383
Overall (m) ↓ \downarrow | 0.752 | 0.770 | 0.942 | 0.973 | 0.854 | 0.816 | 1.076 | 1.124 | 1.151
```

### Table 2: Appearance-agnostic WM evaluation on NAVSIM navtest via world-action consistency. Errors are measured between the conditioning and IDM-recovered future action trajectories.

```text
Metric | DINOv3 | V-JEPA 2.1 | SigLIP2 | CLIP | DA3 | MoGe-2 | SD-VAE | DCAE | BEV
ADE (m) ↓ \downarrow | 0.575 | 0.669 | 0.719 | 0.769 | 0.734 | 0.639 | 0.963 | 1.001 | 0.942
FDE (m) ↓ \downarrow | 0.947 | 0.925 | 1.201 | 1.227 | 0.998 | 1.057 | 1.245 | 1.319 | 1.446
Overall (m) ↓ \downarrow | 0.761 | 0.797 | 0.960 | 0.998 | 0.866 | 0.848 | 1.104 | 1.160 | 1.194
```

### Table 3: Planning across world representations. We compare imagine-while-execute WAMs on NAVSIM v1 and v2 navtest . navhard uses the v2 protocol.

```text
Metric | DINOv3 | V-JEPA 2.1 | SigLIP2 | CLIP | DA3 | MoGe-2 | SD-VAE | DCAE | BEV
PDMS (v1) ↑ \uparrow | 91.6 | 91.2 | 90.2 | 89.9 | 90.3 | 90.3 | 88.9 | 88.4 | 89.0
EPDMS (v2) ↑ \uparrow | 91.7 | 91.5 | 90.5 | 90.2 | 90.9 | 90.8 | 89.4 | 88.9 | 88.8
EPDMS (navhard) ↑ \uparrow | 39.3 | 37.0 | 34.5 | 33.6 | 36.1 | 35.4 | 31.4 | 30.7 | 29.1
```

### Table 4: World-action interaction comparison. We report planning performance and inference latency. NAVSIM v1 and v2 use navtest . navhard uses the v2 protocol.

```text
Metric | IWE | ITE | EO | DIE | ETI-sync | ETI-cache
Future world generation at inference | Yes | Yes | No | No | No | No
Latency (ms) ↓ \downarrow | 214ms | 286ms | 59ms | 59ms | 60ms | 59ms
PDMS (v1) ↑ \uparrow | 91.6 | 91.5 | 88.4 | 90.9 | 91.2 | 91.6
EPDMS (v2) ↑ \uparrow | 91.7 | 91.5 | 88.7 | 91.2 | 91.3 | 91.7
EPDMS (navhard) ↑ \uparrow | 39.3 | 38.4 | 30.6 | 35.9 | 36.2 | 37.8
```

### Table 5: Comparison on the NAVSIM v1 navtest split. C and L denote camera and LiDAR inputs. RFT denotes reinforcement fine-tuning.

```text
Method | Sensors | NC | DAC | TTC | C | EP | PDMS
Traditional end-to-end methods
TransFuser ( Chitta et al., 2023 ) | 3C+L | 97.7 | 92.8 | 92.8 | 100.0 | 79.2 | 84.0
DiffusionDrive ( Liao et al., 2025 ) | 3C+L | 98.2 | 96.2 | 94.7 | 100.0 | 82.2 | 88.1
ReCogDrive (RFT) ( Li et al., 2026c ) | 3C | 97.9 | 97.3 | 94.9 | 100.0 | 87.3 | 90.8
SGDrive (RFT) ( Li et al., 2026a ) | Front C | 98.6 | 97.8 | 96.2 | 100.0 | 85.8 | 91.1
World-action model methods
LAW ( Li et al., 2025b ) | Front C | 96.4 | 95.4 | 88.7 | 99.9 | 81.7 | 84.6
Epona ( Zhang et al., 2025a ) | Front C | 97.9 | 95.1 | 93.8 | 99.9 | 80.4 | 86.2
WoTE ( Li et al., 2025c ) | 3C+L | 98.5 | 96.8 | 94.9 | 99.9 | 81.9 | 88.3
DriveVLA-W0 ( Li et al., 2026b ) | Front C | 98.4 | 95.3 | 95.2 | 100.0 | 80.9 | 87.2
PWM ( Zhao et al., 2025 ) | Front C | 98.6 | 95.9 | 95.4 | 100.0 | 81.8 | 88.1
DriveLaW ( Xia et al., 2026 ) | Front C | 99.0 | 97.1 | 96.7 | 100.0 | 81.3 | 89.1
CoWorld-VLA ( Huang et al., 2026 ) | Front C | 99.1 | 97.0 | 96.5 | 100.0 | 84.0 | 90.0
DriveVA ( Liu et al., 2026b ) | Front C | 99.2 | 97.5 | 98.7 | 100.0 | 83.5 | 90.9
DriveWorld-VLA ( Jia et al., 2026 ) | 3C | 99.1 | 98.2 | 96.1 | 100.0 | 85.9 | 91.3
UNIVERSE ( Liu et al., 2026a ) | Front C | 99.1 | 97.6 | 98.5 | 100.0 | 83.6 | 91.0
ReWAM (IWE) | Front C | 99.2 | 98.6 | 97.4 | 100.0 | 84.7 | 91.6
ReWAM (ETI-cache) | Front C | 99.2 | 98.6 | 96.8 | 100.0 | 85.2 | 91.6
```

### Table 6: Comparison on NAVSIM v2 navhard . S1 and S2 denote real-observation and synthetic follow-up stages, respectively. EPDMS is the final two-stage score. Latency is unavailable for EponaV2 due to the absence of open-source code implementation.

```text
Method | Params | Latency | Stage | NC | DAC | DDC | TLC | EP | TTC | LK | HC | EC | EPDMS
DriveVLA-W0 | 9.3B | 1418ms | S1 | 96.8 | 83.3 | 99.0 | 99.6 | 84.6 | 95.3 | 96.4 | 97.6 | 78.2 | 24.4
( Li et al., 2026b ) | S2 | 76.8 | 64.3 | 79.9 | 98.3 | 89.2 | 75.0 | 46.8 | 95.8 | 53.1
Epona | 2.5B | 1055ms | S1 | 94.7 | 79.3 | 96.9 | 99.3 | 83.5 | 93.8 | 93.3 | 97.6 | 57.3 | 25.0
( Zhang et al., 2025a ) | S2 | 80.5 | 69.2 | 82.8 | 98.8 | 85.5 | 77.4 | 46.5 | 96.7 | 47.4
DriveLaW | 8.1B | 1547ms | S1 | 97.3 | 89.1 | 99.2 | 99.6 | 84.3 | 97.1 | 96.2 | 97.8 | 67.6 | 30.6
( Xia et al., 2026 ) | S2 | 82.5 | 67.6 | 83.5 | 98.1 | 84.8 | 78.5 | 45.8 | 96.4 | 57.3
DriveVA | 11.4B | 476ms | S1 | 97.6 | 92.4 | 99.4 | 99.6 | 82.7 | 96.9 | 97.8 | 97.6 | 36.0 | 30.5
( Liu et al., 2026b ) | S2 | 81.6 | 74.7 | 85.5 | 98.1 | 87.8 | 78.4 | 49.4 | 94.8 | 16.3
EponaV2 | 6.7B | – | S1 | 97.3 | 90.7 | 99.4 | 100.0 | 83.3 | 97.3 | 97.3 | 97.6 | 60.9 | 36.1
( Xu et al., 2026 ) | S2 | 83.6 | 78.0 | 88.0 | 98.9 | 86.0 | 80.3 | 50.1 | 96.1 | 52.0
ReWAM (IWE) | 698M | 214ms | S1 | 98.3 | 94.7 | 99.6 | 99.8 | 83.4 | 97.1 | 98.2 | 97.8 | 80.0 | 39.3
S2 | 84.2 | 78.1 | 86.5 | 98.6 | 84.6 | 81.0 | 52.5 | 96.1 | 70.8
ReWAM (ETI-cache) | 698M | 59ms | S1 | 97.2 | 94.9 | 99.9 | 99.6 | 84.0 | 97.3 | 98.7 | 97.8 | 78.7 | 37.8
S2 | 81.9 | 77.8 | 87.0 | 98.0 | 86.4 | 78.3 | 51.5 | 96.3 | 66.8
```

### Table 7: Zero-shot planning on nuScenes and Bench2Drive (CARLA). All methods are world action models trained only on NAVSIM without target-domain fine-tuning while DriveVA ( Liu et al., 2026b ) is initialized from web-scale pretrained Wan 2.2. Baseline values are adopted from DriveVA.

```text
 | nuScenes | Bench2Drive (CARLA)
 | L2 (m) ↓ \downarrow | Collision (%) ↓ \downarrow | L2 (m) ↓ \downarrow | Collision (%) ↓ \downarrow
Method | 1s | 2s | 3s | Avg. | 1s | 2s | 3s | Avg. | 1s | 2s | 3s | Avg. | 1s | 2s | 3s | Avg.
DriveVLA-W0 | 0.43 | 1.26 | 2.60 | 1.43 | 0.22 | 0.66 | 1.42 | 0.77 | 1.01 | 2.77 | 5.22 | 3.00 | 1.49 | 2.53 | 3.53 | 2.52
PWM | 2.06 | 3.91 | 6.00 | 3.99 | 0.12 | 0.15 | 0.86 | 0.36 | 1.70 | 2.74 | 3.97 | 2.80 | 4.01 | 3.73 | 3.53 | 3.76
DriveVA | 0.33 | 0.76 | 1.43 | 0.84 | 0.00 | 0.07 | 0.12 | 0.06 | 0.69 | 1.29 | 2.03 | 1.33 | 1.38 | 1.97 | 2.65 | 2.00
ReWAM | 0.12 | 0.32 | 0.64 | 0.36 | 0.00 | 0.00 | 0.04 | 0.01 | 0.55 | 1.23 | 2.12 | 1.30 | 0.95 | 1.56 | 2.42 | 1.64
```

### Table 8: Data protocols for the three tasks.

```text
Task / stage | Training data | History / Future | Additional clean context
IDM | NAVSIM navtrain | 1 / 8 frames | None
WM pretrain | nuPlan train | 4 / 8 frames | actions, ego state, command
WM fine-tune | NAVSIM navtrain | 4 / 8 frames | actions, ego state, command
WAM | NAVSIM navtrain | 4 / 8 frames | historical actions, ego state, command
```

### Table 9: Processing configurations for different world representations.

```text
Representation | Model | Used layers | Camera/Frame | C × H × W C\times H\times W | Normalization
DINOv3 | ViT-L/16 | 11,13,15,17,19,21,23 | 1C/1F | 1024 × 17 × 30 1024\times 17\times 30 | encoder stats
V-JEPA 2.1 | ViT-L/16 | 11,13,15,17,19,21,23 | 1C/4F | 1024 × 17 × 30 1024\times 17\times 30 | encoder stats
CLIP | ViT-L/14 | 11,13,15,17,19,21,23 | 1C/1F | 1024 × 17 × 30 1024\times 17\times 30 | encoder stats
SigLIP 2 | ViT-L/16 | 11,13,15,17,19,21,23 | 1C/1F | 1024 × 17 × 30 1024\times 17\times 30 | encoder stats
DA3 | ViT-L/14 | 11,13,15,17,19,21,23 | 1C/4F or 1C/9F | 1024 × 17 × 30 1024\times 17\times 30 | encoder stats
MoGe-2 | ViT-L/14 | 11,13,15,17,19,21,23 | 1C/1F | 1024 × 17 × 30 1024\times 17\times 30 | encoder stats
SD-VAE | KL-f8 | final encoder latents | 1C/1F | 16 × 17 × 30 16\times 17\times 30 | fixed scale
DCAE | f32-c32 | final encoder latents | 1C/1F | 32 × 9 × 15 32\times 9\times 15 | fixed scale
BEVFormer | R50-base | final BEV features | 8C/1F | 256 × 32 × 40 256\times 32\times 40 | LN w/o affine
```

### Table 10: Shared MoT–DDT architecture. World input and output projections adapt to each representation’s latent dimension, while the experts exchange information at the listed attention widths.

```text
Stage | World Expert | Action Expert | World-Action Exchange
Input | world latents → 1024 \to 1024 -D | actions → 512 \to 512 -D | separate embeddings
Encoder | 10 × 1024 10\times 1024 | 10 × 512 10\times 512 | joint masked attention at 1024-D
Bridge | world latents → 1536 \to 1536 | actions → 1024 \to 1024 | separate projections
Decoder | 2 × 1536 2\times 1536 | 2 × 1024 2\times 1024 | joint masked attention at 1536-D
Output | representation-latent head | 3-D action head | separate predictions
```

### Table 11: Training schedules across representations. Initializations from WM use the matching representation. Batch sizes are per GPU, and all stages use 8 NVIDIA A100 GPUs.

```text
Stage | Training data | Steps | Batch/GPU | Peak LR | Initialization
RAE decoder | nuPlan train | 120k | 32 | 1 × 10 − 4 1\times 10^{-4} | from scratch
IDM | NAVSIM navtrain | 30k | 16 | 2 × 10 − 4 2\times 10^{-4} | from scratch
WM pretrain | nuPlan train | 60k | 16 | 2 × 10 − 4 2\times 10^{-4} | from scratch
WM fine-tune | NAVSIM navtrain | 8k | 16 | 5 × 10 − 5 5\times 10^{-5} | nuPlan WM
WAM | NAVSIM navtrain | 30k | 16 | 2 × 10 − 4 2\times 10^{-4} | NAVSIM WM
```

### Table 12: Reconstruction and generation quality across world representations on nuPlan val . Higher PSNR is better, while lower LPIPS, FID, and FVD are better. BEV is excluded because it has no RGB decoder.

```text
Evaluation | Metric | DINOv3 | V-JEPA 2.1 | CLIP | SigLIP 2 | DA3 | MoGe-2 | SD-VAE | DCAE
Reconstruction | PSNR (dB) ↑ \uparrow | 28.67 | 24.84 | 26.14 | 26.50 | 29.74 | 32.05 | 30.29 | 28.17
LPIPS ↓ \downarrow | 0.103 | 0.198 | 0.170 | 0.165 | 0.128 | 0.094 | 0.123 | 0.161
Generation | FID ↓ \downarrow | 2.91 | 3.79 | 4.54 | 4.15 | 3.94 | 3.37 | 6.82 | 8.00
FVD ↓ \downarrow | 29.31 | 47.59 | 40.38 | 37.71 | 31.92 | 23.01 | 60.37 | 71.58
```

### Table 13: MoT backbone ablation. All non-architectural settings are matched. PDMS is measured on NAVSIM v1 navtest . EPDMS is measured on navhard under NAVSIM v2.

```text
Backbone | MoT Params (M) | Visual Encoder Params (M) | Latency (ms) | PDMS (v1) ↑ \uparrow | EPDMS (navhard) ↑ \uparrow
Standard MoT | 370M | 303M | 208ms | 89.8 | 26.0
MoT–DDT | 395M | 303M | 214ms | 91.6 | 39.3
```

### Table 14: Effect of world-prediction supervision in ETI-cache. We compare full ETI-cache, its stop-gradient variant, and direct rollout supervision variant.

```text
Variant | Future-world prediction | World-to-Action Gradient | PDMS (v1) ↑ \uparrow | EPDMS (v2) ↑ \uparrow | EPDMS ( navhard ) ↑ \uparrow
ETI-cache | Yes | Yes | 91.6 | 91.7 | 37.8
ETI-cache (stop-grad) | Yes | No | 91.0 | 91.2 | 36.3
ETI-cache (no-world) | No | No | 89.9 | 90.2 | 31.8
```

### Table 15: Effect of timestep sampling and time shift. Independent sampling with s = 5 s=5 is the default IWE configuration.

```text
Time sampling | Shift s s | PDMS on navtest (%) ↑ \uparrow | EPDMS on navhard (%) ↑ \uparrow
Independent | 1 (no shift) | 91.0 | 36.9
Independent | 5 | 91.6 | 39.3
Shared | 5 | 91.6 | 37.5
```

### Table 16: Zero-shot planning across representations on Bench2Drive. Lower is better.

```text
Metric | DINOv3 | V-JEPA 2.1 | SigLIP 2 | CLIP | DA3 | MoGe-2 | SD-VAE | DCAE | BEVFormer
L2 at 1 s (m) | 0.55 | 0.54 | 0.55 | 0.57 | 0.60 | 0.55 | 0.83 | 0.80 | 1.07
L2 at 2 s (m) | 1.23 | 1.22 | 1.29 | 1.33 | 1.30 | 1.27 | 1.49 | 1.58 | 2.69
L2 at 3 s (m) | 2.12 | 2.14 | 2.26 | 2.30 | 2.14 | 2.17 | 2.40 | 2.43 | 2.81
Avg. L2 (m) | 1.30 | 1.30 | 1.37 | 1.40 | 1.35 | 1.33 | 1.58 | 1.60 | 2.19
Collision at 1 s (%) | 0.95 | 0.83 | 0.94 | 0.94 | 0.99 | 0.98 | 1.90 | 2.14 | 2.01
Collision at 2 s (%) | 1.56 | 1.41 | 1.80 | 1.84 | 1.73 | 1.57 | 2.20 | 2.62 | 3.04
Collision at 3 s (%) | 2.42 | 2.15 | 2.94 | 2.88 | 2.66 | 2.49 | 3.08 | 3.75 | 3.82
Avg. collision (%) | 1.64 | 1.46 | 1.89 | 1.89 | 1.79 | 1.68 | 2.39 | 2.84 | 2.96
```

### Table 17: WM evaluation with a shared DINOv3-based IDM. Overall action error (m). Reconstruction references and generated futures use the same current image and evaluator.

```text
Representation | Reconstruction-reference error ↓ \downarrow | Generated-future error ↓ \downarrow
DINOv3 | 0.768 | 0.774
V-JEPA 2.1 | 0.773 | 0.781
SigLIP 2 | 0.779 | 0.806
CLIP | 0.781 | 0.814
DA3 | 0.770 | 0.803
MoGe-2 | 0.761 | 0.800
SD-VAE | 0.784 | 1.365
DCAE | 0.798 | 1.466
```

### Table 18: Encoder configurations for the controlled comparison. Pooling denotes spatial adaptive average pooling.

```text
Representation | Pretraining objective | Encoder size | Temporal context | Tokenization per frame | Input modality
DINOv3 | Image self-supervision | ViT-B/16, ∼ \sim 86M | 1 frame | Pool to 9 × 15 9\times 15 (135) | 1 front camera
V-JEPA 2.1 | Video predictive self-supervision | ViT-B/16, ∼ \sim 86M | 1 frame | Pool to 9 × 15 9\times 15 (135) | 1 front camera
SigLIP 2 | Language alignment supervision | ViT-B/16, ∼ \sim 86M | 1 frame | Pool to 9 × 15 9\times 15 (135) | 1 front camera
CLIP | Language alignment supervision | ViT-B/16, ∼ \sim 86M | 1 frame | Pool to 9 × 15 9\times 15 (135) | 1 front camera
DA3 | Geometry supervision | ViT-B/14, ∼ \sim 86M | 1 frame | Pool to 9 × 15 9\times 15 (135) | 1 front camera
MoGe-2 | Geometry supervision | ViT-B/14, ∼ \sim 86M | 1 frame | Pool to 9 × 15 9\times 15 (135) | 1 front camera
SD-VAE | Reconstruction supervision | KL-f8, ∼ \sim 34M | 1 frame | Pool to 9 × 15 9\times 15 (135) | 1 front camera
DCAE | Reconstruction supervision | f32-c32, ∼ \sim 123M | 1 frame | Native 9 × 15 9\times 15 (135) | 1 front camera
BEVFormer | Driving perception | R50-base, ∼ \sim 48M | 1 frame | Native 32 × 40 32\times 40 (1,280) | 8 cameras
```

### Table 19: IDM action recovery under the controlled encoder settings.

```text
Metric | DINOv3 | V-JEPA 2.1 | SigLIP 2 | CLIP | DA3 | MoGe-2 | SD-VAE | DCAE | BEVFormer
ADE (m) ↓ \downarrow | 0.572 | 0.594 | 0.710 | 0.753 | 0.720 | 0.613 | 0.955 | 0.977 | 0.919
FDE (m) ↓ \downarrow | 0.941 | 0.936 | 1.189 | 1.204 | 0.983 | 1.030 | 1.227 | 1.270 | 1.383
Overall (m) ↓ \downarrow | 0.757 | 0.765 | 0.950 | 0.979 | 0.852 | 0.822 | 1.091 | 1.124 | 1.151
```

### Table 20: WM world-action consistency under the controlled encoder settings.

```text
Metric | DINOv3 | V-JEPA 2.1 | SigLIP 2 | CLIP | DA3 | MoGe-2 | SD-VAE | DCAE | BEVFormer
ADE (m) ↓ \downarrow | 0.588 | 0.674 | 0.726 | 0.779 | 0.728 | 0.641 | 0.980 | 1.001 | 0.942
FDE (m) ↓ \downarrow | 0.939 | 0.927 | 1.213 | 1.240 | 0.990 | 1.059 | 1.262 | 1.319 | 1.446
Overall (m) ↓ \downarrow | 0.764 | 0.801 | 0.970 | 1.010 | 0.859 | 0.850 | 1.121 | 1.160 | 1.194
```

### Table 21: WAM planning under the controlled encoder settings.

```text
Metric | DINOv3 | V-JEPA 2.1 | SigLIP 2 | CLIP | DA3 | MoGe-2 | SD-VAE | DCAE | BEVFormer
PDMS (v1) ↑ \uparrow | 91.5 | 91.3 | 90.0 | 89.6 | 90.4 | 90.2 | 88.6 | 88.4 | 89.0
EPDMS (v2) ↑ \uparrow | 91.4 | 91.4 | 90.3 | 89.9 | 91.0 | 90.8 | 89.1 | 88.9 | 88.8
EPDMS (navhard) ↑ \uparrow | 38.7 | 37.4 | 33.2 | 33.7 | 35.8 | 35.1 | 31.0 | 30.7 | 29.1
```

### Table 22: Planning comparison on NAVSIM v2 navtest .

```text
Method | NC | DAC | DDC | TLC | EP | TTC | LK | HC | EC | EPDMS
Traditional end-to-end methods
DiffusionDrive ( Liao et al., 2025 ) | 98.2 | 95.9 | 99.4 | 99.8 | 87.5 | 97.3 | 96.8 | 98.3 | 87.7 | 84.5
DiffusionDriveV2 ( Zou et al., 2025 ) | 97.7 | 96.6 | 99.2 | 99.8 | 88.9 | 97.2 | 96.0 | 97.8 | 91.0 | 87.5
SparseDriveV2 ( Sun et al., 2026 ) | 98.1 | 98.1 | 99.6 | 99.8 | 91.1 | 97.3 | 96.9 | 98.2 | 78.4 | 90.1
WAM-Diff ( Xu et al., 2025 ) | 99.0 | 98.4 | 99.3 | 99.9 | 87.0 | 98.6 | 96.2 | 98.1 | 78.5 | 89.7
World-action model methods
DriveWorld-VLA ( Jia et al., 2026 ) | 98.6 | 99.1 | 99.6 | 99.8 | 87.4 | 97.9 | 97.0 | 97.8 | 78.6 | 86.8
DreamerAD ( Yang et al., 2026 ) | 98.0 | 97.2 | 99.5 | 99.8 | 87.8 | 97.4 | 97.5 | 98.3 | 72.4 | 87.7
Latent-WAM ( Wang et al., 2026a ) | 98.1 | 97.3 | 99.6 | 99.8 | 87.7 | 97.3 | 97.6 | 98.1 | 87.3 | 89.3
DriveFuture ( Hong et al., 2026 ) | 98.8 | 99.1 | 99.6 | 99.9 | 86.6 | 98.4 | 96.4 | 98.3 | 74.8 | 89.9
Discrete-WAM ( Yao et al., 2026 ) | 98.5 | 98.2 | 99.7 | 99.8 | 90.5 | 97.9 | 97.2 | 98.3 | 78.1 | 90.4
ReWAM (IWE) | 99.1 | 98.6 | 99.8 | 99.9 | 87.6 | 98.8 | 98.5 | 98.3 | 87.1 | 91.7
ReWAM (ETI-cache) | 99.2 | 98.6 | 99.7 | 99.9 | 87.1 | 98.8 | 98.3 | 98.3 | 88.2 | 91.7
```

### Table 23: Zero-shot closed-loop driving on HUGSIM. All scores use a 0–100 scale, and higher is better. RC denotes route completion, and HD-Score denotes HUGSIM Driving Score.

```text
Method | NC ↑ \uparrow | DAC ↑ \uparrow | TTC ↑ \uparrow | Comfort ↑ \uparrow | PDMS ↑ \uparrow | RC ↑ \uparrow | HD-Score ↑ \uparrow
Easy | Medium | Hard | Extreme | Avg.
DriveVLA-W0 | 42.15 | 92.63 | 32.51 | 78.63 | 40.36 | 40.94 | 52.65 | 36.22 | 24.43 | 12.82 | 31.11
PWM | 42.34 | 90.89 | 31.52 | 72.21 | 35.63 | 39.86 | 55.26 | 34.74 | 22.19 | 10.45 | 30.00
DriveVA | 54.64 | 92.37 | 52.48 | 77.62 | 51.25 | 50.91 | 74.04 | 46.20 | 23.79 | 12.63 | 38.44
ReWAM | 66.31 | 95.14 | 59.11 | 75.46 | 55.40 | 55.07 | 77.21 | 51.65 | 29.44 | 13.58 | 42.46
```

### Table 24: Long-horizon video generation quality. Each column covers an 8-second window (16 frames) after the observed history. Lower is better.

```text
Method | Metric | 0–8 s | 8–16 s | 16–24 s | 32–40 s | 52–60 s
Epona | FID ↓ \downarrow | 9.2 | 46.8 | 158.9 | 174.2 | 173.0
Epona | FVD ↓ \downarrow | 85.6 | 198.5 | 220.5 | 241.3 | 244.7
DriveLaW | FID ↓ \downarrow | 7.8 | 73.2 | 145.2 | 137.8 | 151.5
DriveLaW | FVD ↓ \downarrow | 77.4 | 216.9 | 230.4 | 239.2 | 236.3
DriveVA | FID ↓ \downarrow | 6.9 | 68.5 | 122.8 | 128.4 | 126.6
DriveVA | FVD ↓ \downarrow | 70.6 | 193.8 | 217.0 | 225.2 | 219.3
ReWAM-DINOv3 | FID ↓ \downarrow | 3.4 | 4.9 | 5.2 | 5.3 | 6.0
ReWAM-DINOv3 | FVD ↓ \downarrow | 31.0 | 37.9 | 42.1 | 40.4 | 42.5
```

### Table 25: Long-horizon world-action consistency within ReWAM. Overall action error (m) using a shared IDM, with lower values indicating better action following.

```text
World representation | 0–8 s | 8–16 s | 16–24 s | 32–40 s | 52–60 s
DINOv3 | 0.733 | 0.754 | 0.749 | 0.759 | 0.771
DCAE | 1.482 | 2.576 | 4.192 | 4.305 | 4.206
SD-VAE | 1.341 | 2.180 | 4.097 | 4.425 | 4.501
Real-video reference | 0.699 | 0.733 | 0.721 | 0.740 | 0.747
```

### Table 26: IDM action recovery on the Boston-only navtest subset.

```text
Metric | DINOv3 | SigLIP 2 | DA3 | SD-VAE | BEVFormer
ADE (m) ↓ \downarrow | 0.583 | 0.814 | 0.794 | 1.101 | 1.220
FDE (m) ↓ \downarrow | 0.942 | 1.315 | 1.197 | 1.355 | 1.391
Overall (m) ↓ \downarrow | 0.763 | 1.065 | 0.996 | 1.228 | 1.306
```

### Table 27: WM world-action consistency on the Boston-only navtest subset.

```text
Metric | DINOv3 | SigLIP 2 | DA3 | SD-VAE | BEVFormer
ADE (m) ↓ \downarrow | 0.610 | 0.830 | 0.813 | 1.171 | 1.286
FDE (m) ↓ \downarrow | 0.973 | 1.354 | 1.209 | 1.383 | 1.450
Overall (m) ↓ \downarrow | 0.792 | 1.092 | 1.011 | 1.277 | 1.368
```

### Table 28: WAM planning on the Boston-only navtest and navhard subsets.

```text
Metric | DINOv3 | SigLIP 2 | DA3 | SD-VAE | BEVFormer
PDMS (v1) ↑ \uparrow | 89.9 | 88.3 | 88.8 | 86.1 | 85.9
EPDMS (v2) ↑ \uparrow | 90.2 | 88.4 | 89.0 | 86.5 | 86.3
EPDMS (navhard) ↑ \uparrow | 37.6 | 31.9 | 33.2 | 27.7 | 27.4
```
