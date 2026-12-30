---
title: "WAM 대 VLA — 핵심 참고문헌 10편"
source_url: https://arxiv.org/html/2612.41454v1#bib
hf_url: https://huggingface.co/papers/2612.41454
arxiv_id: "2612.41454"
arxiv_url: https://arxiv.org/abs/2612.41454v1
pdf_url: https://arxiv.org/pdf/2612.41454v1
week: 2026-W52
ingested_at_kst: "2026-12-30"
selected_reason: "VLA/WAM 비교의 backbone·action head·robustness 평가를 이해할 참고문헌 연결"
source_license: "arXiv perpetual non-exclusive distribution license"
---

# 참고문헌을 세 층으로 읽기

아래 설명은 각 논문의 전문을 새로 번역한 것이 아니라 **선정 논문의 bibliography·related work와 대조하여 작성한 관계 중심 해설**이다. Semantic Scholar references endpoint는 HTTP 200으로 54 record를 반환했고 `next`가 없어 pagination은 종료되었다. 원문 bibliography는 56 entry다. API record 수와 원문 항목 수를 동일하다고 주장하지 않는다. 아래 10편의 제목·identifier·link는 모두 원문 bibliography에서 확인했다.

## A. Representation에서 action으로

### 1. Qwen3-VL Technical Report — 원문 [2]
- 저자 표기: S. Bai et al., 2025.
- [arXiv:2511.21631](https://arxiv.org/abs/2511.21631)
- 읽기 포인트: vision-language backbone의 image/text 처리와 GQA 구조를 이해하는 출발점이다.
- 선정 논문과 관계: Q-VLA의 초기 backbone. 36 layer 전체를 action expert에 연결하지 않고 30-layer window를 선택하므로 layer selection이 별도의 설계 변수다.
- 주의: VLM 자체의 perception/QA 능력이 robot action success와 같은 지표는 아니다.

### 2. π0: A Vision-Language-Action Flow Model for General Robot Control — 원문 [5]
- 저자 표기: K. Black et al., 2025 publication, arXiv 최초 identifier는 2024년.
- [arXiv:2410.24164](https://arxiv.org/abs/2410.24164)
- 읽기 포인트: VLM context와 continuous flow-matching action expert를 결합하는 설계 계보.
- 관계: 공통 action expert와 mixed attention을 사용하는 실험을 이해하는 기반이다. 같은 family 아이디어를 썼다는 것과 동일한 pretrained policy를 평가했다는 것은 다르다.

### 3. Flow Matching for Generative Modeling — 원문 [23]
- 저자 표기: Y. Lipman et al., ICLR 2023.
- [arXiv:2210.02747](https://arxiv.org/abs/2210.02747) · [OpenReview](https://openreview.net/forum?id=PqvMRDCJT9t)
- 읽기 포인트: 주어진 probability path의 velocity를 학습하고 ODE 적분으로 sample을 만드는 일반 원리.
- 관계: Q-VLA/W-WAM action expert의 공통 학습 뼈대. 적분 time과 robot physical time을 구분하는 것이 핵심이다.

### 4. Fast-WAM: Do World Action Models Need Test-time Future Imagination? — 원문 [48]
- 저자 표기: T. Yuan, Z. Dong, Y. Liu, H. Zhao, 2026.
- [arXiv:2603.16666](https://arxiv.org/abs/2603.16666)
- 읽기 포인트: 미래 영상의 학습 supervision과 test-time 생성 의존을 분리한다.
- 관계: W-WAM 기본형과 Joint 비교의 직접 계보. 기본형은 future prediction을 학습하지만 inference에서는 current-frame context에서 action을 바로 생성한다.

## B. 평가 데이터와 분포 이동

### 5. LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning — 원문 [24]
- 저자 표기: B. Liu et al., 2023.
- [arXiv:2306.03310](https://arxiv.org/abs/2306.03310)
- 읽기 포인트: Spatial/Object/Goal/Long에서 task variation과 knowledge transfer를 평가한다.
- 관계: 네 suite를 함께 학습한 40-task 평가의 기준. 선정 논문은 Fast-WAM release의 실제 1,712 demonstration을 사용하므로 명목상 task당 50개와 차이가 있다.

### 6. LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models — 원문 [12]
- 저자 표기: S. Fei et al., 2025.
- [arXiv:2510.13626](https://arxiv.org/abs/2510.13626)
- 읽기 포인트: background, camera, language 등 perturbation을 분리하여 aggregate success의 맹점을 드러낸다.
- 관계: WAM의 language 우세와 background 열세를 동시에 보여 주며, visual demonstration 확장의 효과를 분석하는 평가·학습 source다.

### 7. LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization — 원문 [55]
- 저자 표기: X. Zhou et al., 2025.
- [arXiv:2510.03827](https://arxiv.org/abs/2510.03827)
- 읽기 포인트: 외형·위치 교환·지시·목표·환경 변화가 memorization 의존을 어떻게 드러내는가.
- 관계: pair-level zero-success tie와 task pooling 차이를 확인해야 한다. task 승수가 많아도 모든 category에서 우월하다는 뜻은 아니다.

### 8. RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation — 원문 [8]
- 저자 표기: T. Chen et al., 2025.
- [arXiv:2506.18088](https://arxiv.org/abs/2506.18088)
- 읽기 포인트: bimanual manipulation의 Clean/Randomized scene과 scalable demonstration.
- 관계: 선정 논문은 두 source를 함께 학습하고 같은 checkpoint를 두 조건에서 평가한다. clean-only training의 zero-shot randomized transfer라고 바꾸어 기록하면 안 된다.

### 9. RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots — 원문 [30]
- 저자 표기: S. Nasiriany et al., 2024.
- [arXiv:2406.02523](https://arxiv.org/abs/2406.02523)
- 읽기 포인트: kitchen manipulation을 object·layout·style variation과 함께 평가한다.
- 관계: 24 task의 scaling 실험. seen/unseen style은 kitchen layout과 함께 바뀌므로 style만 고립시킨 intervention으로 해석하면 안 된다.

## C. 계열 우위의 범위

### 10. Do World Action Models Generalize Better than VLAs? A Robustness Study — 원문 [51]
- 저자 표기: Z. Zhang et al., 2026.
- [arXiv:2603.22078](https://arxiv.org/abs/2603.22078)
- 읽기 포인트: WAM/VLA를 일반화와 perturbation 관점에서 비교하는 선행 질문.
- 관계: 선정 논문은 shared expert·matched data와 video loss ablation으로 비교 계약을 더 명시한다. 선행 연구의 제목이나 계열 이름만으로 모든 조건에서 같은 순위를 기대하지 않는다.

## 권장 순서

Flow Matching → π0 → Fast-WAM → LIBERO → Plus/PRO → 선정 논문의 §3·§5.2 → RoboCasa scaling·Appendix B. 모델 architecture에 익숙하면 Qwen3-VL과 layer-window/gradient 경로를 마지막에 추가로 확인한다.

근거: [원문 bibliography](https://arxiv.org/html/2612.41454v1#bib), [Semantic Scholar references endpoint](https://api.semanticscholar.org/graph/v1/paper/arXiv:2612.41454/references?fields=title,authors,year,externalIds,url&limit=100).
