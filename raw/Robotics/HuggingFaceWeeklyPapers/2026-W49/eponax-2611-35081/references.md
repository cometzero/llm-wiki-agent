---
title: "EponaX 핵심 참고문헌 9편: Representation부터 Pseudo-Closed-Loop까지"
source_url: "https://arxiv.org/html/2611.35081v1#bib"
hf_url: "https://huggingface.co/papers/2611.35081"
arxiv_id: "2611.35081"
arxiv_url: "https://arxiv.org/abs/2611.35081"
pdf_url: "https://arxiv.org/pdf/2611.35081"
week: "2026-W49"
ingested_at_kst: "2026-12-02"
selected_reason: "EponaX의 tokenizer/backbone/action/RL/evaluation 계보를 주제별로 학습"
---

# EponaX 참고문헌 지도

## 수집과 신뢰 경계

2026-12-02에 Semantic Scholar `paper/arXiv:2611.35081/references?fields=title,authors,year,externalIds,url&limit=100`가 HTTP 200을 반환했다. 첫 page에는 100 record, `next=100`이 있다. 따라서 이 API 결과를 전체 reference 수라고 주장하지 않는다. 원문 HTML bibliography는 130 항목이며, 아래 9편의 제목·arXiv 연결은 **원문 번호와 원문 hyperlink를 교차 확인**했다. 참고 논문 전문을 모두 다시 읽은 것이 아니며 각 설명은 EponaX에서 사용되는 역할 중심이다. Initial만 있는 저자명을 임의 확장하지 않는다.

## 1. Qwen3-VL Technical Report — 원문 [1]

- 저자: S. Bai et al.; 2025; arXiv **2511.21631**.
- 원문: https://arxiv.org/abs/2511.21631
- 핵심: 범용 vision-language foundation의 technical report다. EponaX는 그 **2B language transformer**를 temporal backbone initialization과 frozen navigation alignment model로 사용한다.
- 관계: Qwen의 original vision encoder를 camera 입력 전체에 그대로 쓰는 설계라고 가정하면 안 된다. EponaX camera tokenizer는 DINO-Tok/MVTok이다.
- 읽기 질문: Frozen LM을 통해 navigation input embedding을 학습하는 것과 LM weight를 fine-tune하는 것은 어떻게 다른가?

## 2. DINO-Tok: Adapting DINO for Visual Tokenizers — 원문 [33]

- 저자: M. Jia et al.; 2025; arXiv **2511.20565**, 원문 link는 v2.
- 원문: https://arxiv.org/abs/2511.20565v2
- 핵심: DINO semantic feature와 shallow appearance 정보를 reconstruction 가능한 visual token으로 연결한다.
- 관계: EponaX는 정면에 detail-rich frozen feature를 사용하고, surround view는 별도 MVTok으로 16배 spatial compression한다. Semantic-only feature가 detail reconstruction에 충분하다고 가정하지 않는 설계다.
- 읽기 질문: Semantic/detail branch를 분리하면 spatial compression에서 무엇을 보존할 수 있나?

## 3. WALT: Learning World-Model-Aligned Latent Trajectories for Autonomous Driving — 원문 [32]

- 저자: M. Jia, J. Guo, Z. Shu, J. Xu, M. Li, J. Cheng, P. Tan, W. Yin; 2026; arXiv **2609.30436**.
- 원문: https://arxiv.org/abs/2609.30436
- 핵심: Waypoint trajectory를 compact latent로 바꾸되 world-model semantics와 정렬하는 표현이다.
- 관계: Frozen TrajAE encoder/decoder가 EponaX의 target latent와 trajectory reconstruction을 제공한다. Reconstruction·semantic channel을 함께 생성하며, planner의 diffusion/flow는 실제 pose가 아니라 이 latent에서 진행된다.
- 읽기 질문: Latent capacity와 world alignment를 바꾸면 reconstruction 정확도·planning quality·latency가 어떻게 trade-off할까?

## 4. Epona: Autoregressive Diffusion World Model for Autonomous Driving — 원문 [115]

- 저자: K. Zhang et al.; ICCV 2025; arXiv **2506.24113**.
- 원문: https://arxiv.org/abs/2506.24113
- 핵심: Autoregressive/diffusion 기반 driving world modeling 계열이다.
- 관계: EponaX의 conditional latent flow future visual prediction이 이 계보를 따른다. 새 논문은 multi-view compression·structured navigation·layer-aligned trajectory generation을 추가해 실제 차량 예산으로 옮긴다.
- 읽기 질문: Future generation을 위한 representation과 deployment planner가 읽는 representation을 공유하는 이점/위험은 무엇인가?

## 5. EponaV2: Driving World Model with Comprehensive Future Reasoning — 원문 [97]

- 저자: J. Xu et al.; 2026; arXiv **2605.14696**.
- 원문: https://arxiv.org/abs/2605.14696
- 핵심: Future appearance·geometry·semantics와 planning의 공동 학습을 다룬다.
- 관계: EponaX가 직접 이어받는 기반이다. EponaX는 6 camera, navigation alignment, TrajLoop, compact trajectory와 real-world evaluation을 확장한다. EponaV2 6.7B와 EponaX 3.1B 비교는 architecture/data/hardware가 모두 같다는 통제실험은 아니다.
- 읽기 질문: Current+future supervision의 효과를 future-only와 분리해 어떻게 검증할까?

## 6. Flow Matching for Generative Modeling — 원문 [58]

- 저자: Y. Lipman, R. T. Q. Chen, H. Ben-Hamu, M. Nickel, M. Le; ICLR 2023; arXiv **2210.02747**.
- 원문: https://arxiv.org/abs/2210.02747
- 핵심: Noise와 target 사이 transport path의 velocity field를 학습하는 generative formulation이다.
- 관계: EponaX trajectory는 Gaussian latent에서 5 Euler step으로 생성된다. TrajLoop는 그 위에 condition recurrence를 추가한다. Flow time은 **generation variable**이며 6초 future trajectory의 physical time과 다르다.
- 읽기 질문: `x <- x + dt*v`의 부호·time direction을 바꾸면 어떤 오류가 생길까?

## 7. Flow-GRPO: Training Flow Matching Models via Online RL — 원문 [59]

- 저자: J. Liu et al.; NeurIPS 2025; arXiv **2505.05470**.
- 원문: https://arxiv.org/abs/2505.05470
- DOI: https://doi.org/10.52202/085713-1362
- 핵심: Flow-matching generator에 stochastic transition과 online reward optimization을 연결하는 계열이다.
- 관계: EponaX는 8 candidate의 within-scene normalized advantage로 TrajDiT만 post-train하고 imitation regularizer를 더한다. Training candidate sampling 수와 inference single-trajectory 평가를 구분해야 한다.
- 읽기 질문: 낮은 reward variance에서 advantage denominator floor가 왜 필요한가?

## 8. NAVSIM: Data-Driven Non-Reactive Autonomous Vehicle Simulation and Benchmarking — 원문 [14]

- 저자: D. Dauner et al.; NeurIPS 2024 Datasets and Benchmarks; arXiv **2406.15349**.
- 원문: https://arxiv.org/abs/2406.15349
- 핵심: Driving trajectory를 log-derived non-reactive simulation과 metric으로 평가하는 benchmark다.
- 관계: EponaX v1 PDMS의 기반이며 scene당 하나의 committed trajectory를 평가한다. Recorded-trajectory L2와 달리 simulated trajectory quality를 평가하지만 실세계 interactive autonomy와 동일하지 않다.
- 읽기 질문: Non-reactive 주변 agent가 ego의 공격적인 행동에 반응하지 않으면 어떤 blind spot이 생길까?

## 9. Pseudo-Simulation for Autonomous Driving — 원문 [7]

- 저자: W. Cao et al.; CoRL 2025; arXiv **2506.04218**.
- 원문: https://arxiv.org/abs/2506.04218
- 핵심: NAVSIM v2의 pseudo-simulation evaluation 계보다.
- 관계: Human penalty를 포함한 navtest, reactive traffic과 두 stage를 결합한 navhard를 해석하는 데 필요하다. v1 PDMS 92.5와 navhard EPDMS 48.3은 같은 difficulty/metric scale에서의 하락률이 아니다.
- 읽기 질문: Aggregated EPDMS에서 no-collision/traffic-light와 progress/comfort의 역할을 왜 따로 봐야 할까?

## 권장 읽기 순서

- **표현:** DINO-Tok → WALT → EponaV2.
- **생성·최적화:** Flow Matching → Flow-GRPO → EponaX 3.5/4.4절.
- **검증:** NAVSIM → Pseudo-Simulation → EponaX 5.4/5.5절의 intervention taxonomy.
- **Foundation 연결:** Qwen3-VL report에서 backbone 입력 계약과 navigation alignment의 gradient 경로를 확인한다.

이 자료의 모든 최신 수치·특정 ablation은 선택 논문 EponaX 본문에서 확인해야 한다. 인용된 이전 논문이 EponaX의 실차 결과를 독립 검증했다는 뜻은 아니다.
