---
title: "ReWAM 핵심 참고문헌 9편: Representation·Flow·Benchmark 지도"
source_url: https://arxiv.org/html/2612.22746v1
hf_url: https://huggingface.co/papers/2612.22746
arxiv_id: "2612.22746"
arxiv_url: https://arxiv.org/abs/2612.22746
pdf_url: https://arxiv.org/pdf/2612.22746
week: "2026-W51"
ingested_at_kst: "2026-12-16"
selected_reason: "ReWAM의 representation과 world-action supervision 계보를 학습하기 위한 원문 기반 reference 선택"
---

# ReWAM 핵심 참고문헌 9편

## 수집 경로와 범위

2026-12-16 Semantic Scholar의 `paper/arXiv:2612.22746/references?fields=title,authors,year,url,externalIds&limit=100`을 조회했으나 **HTTP 404**였습니다. 신규 paper의 indexing gap으로 보고 [원문 v1 bibliography](https://arxiv.org/html/2612.22746v1#bib)의 **81개 항목**으로 fallback했습니다. 아래 9편은 실제 bibliography에 등장하는 문헌이며 본문·부록에서 ReWAM과 연결된 역할을 한국어로 정리했습니다. 각 reference 전문을 모두 다시 읽은 독립 systematic review는 아닙니다. 저자 이름은 원문 initials를 임의 확장하지 않습니다.

## 1. DINOv3 — O. Siméoni et al., 2025

- [arXiv:2508.10104](https://arxiv.org/abs/2508.10104), ReWAM bibliography `bib.bib1`.
- **개념:** Language label이나 pixel reconstruction만이 아닌 image self-supervision으로 풍부한 visual feature를 얻는 foundation encoder입니다.
- **ReWAM 관계:** Default frozen representation입니다. Feature-space future prediction과 action recovery에 쓰고 optional RAE decoder로 시각화합니다. 원문 실험에서 IDM/WM/planning이 강하지만 이 결과를 모든 perception·driving setting의 보편적인 우위로 해석하지 않습니다.
- **읽을 질문:** Pixel을 잘 복원하는 feature와 downstream action에 유리한 feature는 왜 다를까요?

## 2. V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning — L. Mur-Labadia et al., 2026

- [arXiv:2603.14482](https://arxiv.org/abs/2603.14482), `bib.bib7`.
- **개념:** Video self-supervised feature를 dense visual/temporal representation으로 활용하는 계열입니다.
- **ReWAM 관계:** DINOv3와 함께 self-supervision family입니다. Main setup에서 four-frame/tubelet 처리가 필요하며 untubelet decoder로 frame별 복원을 지원합니다. Bench2Drive zero-shot 평균 L2는 DINOv3와 같고 collision은 더 낮아, 'default 모델이 모든 metric 최고'라는 단순화를 막아 줍니다.
- **읽을 질문:** Temporal context 이득과 pretraining objective 이득을 어떻게 분리할까요?

## 3. Diffusion Transformers with Representation Autoencoders — B. Zheng, N. Ma, S. Tong, S. Xie, 2026

- [원문 bibliography 항목](https://arxiv.org/html/2612.22746v1#bib.bib11), ICLR 2026로 기재됨.
- **개념:** 고차원 semantic representation을 생성 모델의 latent로 사용할 때 decoder와 denoiser를 설계하는 RAE 계보입니다.
- **ReWAM 관계:** Optional representation-to-RGB decoder, shallow wide denoising head, x-prediction/flow training 설계에 연결됩니다. World latent가 implicit하더라도 시각적으로 inspection할 수 있다는 점이 중요합니다.
- **주의:** ReWAM이 cited paper의 arXiv ID를 이 항목에 표기하지 않았으므로 기억으로 ID를 채우지 않았습니다. 안정적인 원문 bibliography anchor를 제공합니다.

## 4. Improved Baselines with Representation Autoencoders — J. Singh et al., 2026

- [arXiv:2605.18324](https://arxiv.org/abs/2605.18324), `bib.bib62`.
- **개념:** RAE를 사용하는 generator의 feature extraction·normalization·training baseline을 개선하는 계열입니다.
- **ReWAM 관계:** Foundation encoder의 일곱 layer 사용, encoder statistics normalization, auxiliary encoder prediction 등의 구현 기반입니다. Encoder와 decoder를 고정된 관례로 맞추는 것이 representation 비교의 재현성에 중요합니다.
- **읽을 질문:** Latent feature scale이 달라지면 동일 flow loss가 실제로 공평한 비교일까요?

## 5. Flow Matching for Generative Modeling — Y. Lipman et al., 2023

- [원문 bibliography 항목](https://arxiv.org/html/2612.22746v1#bib.bib12), ICLR 2023.
- **개념:** Noise와 data를 잇는 probability path의 vector field를 학습하고 수치 적분해 sample을 생성합니다.
- **ReWAM 관계:** World와 action의 두 expert가 flow matching을 사용합니다. Clean x-prediction을 velocity로 재매개화하고 Gaussian noise에서 세 번 Euler update합니다. 여기의 denoising time은 차량의 physical time과 다릅니다.
- **읽을 질문:** Noise→data 적분 시 time 방향과 velocity 부호를 잘못 쓰면 어떤 문제가 생길까요?

## 6. Fast-WAM: Do World Action Models Need Test-Time Future Imagination? — T. Yuan, Z. Dong, Y. Liu, H. Zhao, 2026

- [arXiv:2603.16666](https://arxiv.org/abs/2603.16666), `bib.bib18`.
- **개념:** World supervision을 학습에 남기면서 test time future imagination을 생략할 수 있는지 묻습니다.
- **ReWAM 관계:** Action-only inference의 직접 배경입니다. ReWAM은 DIE와 ETI를 구분하고 future branch를 생략하더라도 **world loss가 action expert로 전달되는 gradient 경로**가 중요하다고 분석합니다.
- **읽을 질문:** Auxiliary task를 학습한다는 것과 auxiliary loss가 action-specific parameter를 실제 업데이트한다는 것은 어떻게 다를까요?

## 7. NAVSIM: Data-Driven Non-Reactive Autonomous Vehicle Simulation and Benchmarking — D. Dauner et al., 2024

- [원문 bibliography 항목](https://arxiv.org/html/2612.22746v1#bib.bib14), NeurIPS Datasets and Benchmarks Track.
- **개념:** Recorded driving data를 바탕으로 action planning을 scoring하는 non-reactive evaluation framework입니다.
- **ReWAM 관계:** navtrain/navtest, IDM·WM·WAM 비교의 중심 protocol입니다. PDMS는 단순 imitation L2와 달리 여러 주행 요소를 통합합니다. 전체 reactive traffic closed-loop나 real-vehicle safety를 대체하지 않습니다.
- **읽을 질문:** Recorded other-agent trajectory를 그대로 쓰면 ego가 크게 다른 행동을 할 때 평가가 어떻게 달라질까요?

## 8. Pseudo-Simulation for Autonomous Driving — W. Cao et al., 2025

- [원문 bibliography 항목](https://arxiv.org/html/2612.22746v1#bib.bib15), CoRL, pp. 4709–4722.
- **개념:** 기록된 관측의 단일 예측을 넘어 perturbation 및 후속 관측에서 planner를 평가하는 pseudo-simulation 계열입니다.
- **ReWAM 관계:** NAVSIM v2/navhard의 어려운 사례와 two-stage evaluation을 해석하는 기반입니다. Real observation S1과 synthetic follow-up S2를 합친 EPDMS를 구분해야 합니다.
- **읽을 질문:** 높은 navtest와 낮은 navhard 점수 차이는 representation·distribution shift·action-world coupling 중 무엇을 의심하게 할까요?

## 9. HUGSIM: A Real-Time, Photo-Realistic and Closed-Loop Simulator for Autonomous Driving — H. Zhou et al., 2024

- [arXiv:2412.01718](https://arxiv.org/abs/2412.01718), `bib.bib81`.
- **개념:** Reconstructed real-world scene에서 plan을 실행하고 바뀐 관측을 되돌려 주는 photorealistic closed-loop simulator입니다.
- **ReWAM 관계:** 부록 C.2의 436 scenario zero-shot 평가입니다. 본문 nuScenes/Bench2Drive fixed-horizon 지표와는 달리 새 관측 feedback을 받습니다. 그래도 simulator이고 실차 validation은 아닙니다.
- **읽을 질문:** Simulator에서의 collision/comfort/route completion을 실제 도로로 전이하려면 어떤 추가 검증이 필요할까요?

## 짧은 읽기 순서

1. NAVSIM·Pseudo-Simulation·HUGSIM을 비교해 먼저 **평가가 무엇을 증명하는지** 고정합니다.
2. DINOv3·V-JEPA 2.1에서 representation과 action-relevant information을 공부합니다.
3. Flow Matching→RAE→Improved RAE 순서로 high-dimensional latent generation을 연결합니다.
4. Fast-WAM과 ReWAM ETI를 비교해 runtime dependency와 training gradient dependency를 분리합니다.
