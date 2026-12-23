---
title: "Native-RUA 핵심 참고문헌 10편: Code·Geometry·Policy·Evaluation"
source_url: https://arxiv.org/html/2612.28879v1#bib
hf_url: https://huggingface.co/papers/2612.28879
arxiv_id: "2612.28879"
arxiv_url: https://arxiv.org/abs/2612.28879v1
pdf_url: https://arxiv.org/pdf/2612.28879v1
week: 2026-W52
ingested_at_kst: 2026-12-23
selected_reason: "Native-RUA의 code-as-policy 계보, numeric objective, OOD 평가 분모와 baseline 차이를 추적"
---

# Native-RUA 핵심 참고문헌 10편

## 추출과 한계

2026-12-23 Semantic Scholar `paper/arXiv:2612.28879/references`를 조회했습니다. 첫 page 100개와 offset=100의 다음 page 21개, 총 121개의 API record가 반환됐습니다. 원문 HTML에는 bibliography entry 123개가 있습니다. 두 수를 동일시하지 않습니다. API에는 paper 본문 일부를 reference로 잘못 인식한 record도 있어, 아래 목록은 원문 bibliography 번호·title·arXiv 식별자를 대조해 선별했습니다. 아래 요약은 Native-RUA가 각 연구를 사용하는 방식 중심이며 모든 reference 원문 전체를 새로 정독한 서평은 아닙니다. 저자 이름은 원문 이니셜을 임의로 full name으로 확장하지 않습니다.

## 1. Code as Policies: Language Model Programs for Embodied Control

- 원문 reference [59], J. Liang 외, ICRA 2023.
- arXiv:2209.07753 — https://arxiv.org/abs/2209.07753
- DOI:10.1109/ICRA48891.2023.10160591.
- **핵심:** Language model이 robot API를 조합하는 program을 작성하도록 보는 code-as-policy 계보입니다. Loop·condition·계산을 text instruction과 연결합니다.
- **Native-RUA와 관계:** Python 자체가 새로운 것은 아닙니다. Native-RUA는 calibrated pointing과 event receipt를 가진 multi-turn interface에서 grounding·recovery를 post-training하고 task-specific skill 의존을 줄이는 쪽을 강조합니다.
- **읽을 질문:** Code의 표현력이 실제 관측·geometry·motion tool의 능력과 어떻게 분리되는가?

## 2. OpenVLA: An Open-Source Vision-Language-Action Model

- 원문 [47], M. J. Kim 외, CoRL proceedings 표기 2025.
- arXiv:2406.09246 — https://arxiv.org/abs/2406.09246
- **핵심:** Open-source VLA를 통해 visual-language backbone과 robot action prediction을 연결하는 대표 baseline입니다.
- **관계:** Native-RUA Table 4는 OpenVLA의 standard LIBERO 76.5, PRO 47.6, Plus 15.6을 인용합니다. Native-RUA의 claim은 action token의 세부 개선보다 **anchor-relative code와 feedback loop**라는 interface 변경입니다.
- **주의:** 서로 다른 data·post-training·serving stack이므로 representation 하나의 효과로 결과를 귀속할 수 없습니다.

## 3. LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning

- 원문 [61], B. Liu 외, NeurIPS Datasets and Benchmarks 2023.
- arXiv:2306.03310 — https://arxiv.org/abs/2306.03310
- **핵심:** Spatial·Object·Goal·Long suite로 manipulation transfer를 평가하는 공통 기반입니다.
- **관계:** Native-RUA는 standard 40 task에서 train하고 official 2,000-episode convention으로 평가합니다. 이 학습 기반과 OOD extension을 구분해야 합니다.
- **읽을 질문:** Same object·different goal과 long-horizon composition을 어떤 split으로 분리하는가?

## 4. LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization

- 원문 [122], X. Zhou 외, 2025.
- arXiv:2510.03827 — https://arxiv.org/abs/2510.03827
- **핵심:** Task, position swap, language, object perturbation으로 memorization과 robustness를 구분하려는 평가입니다.
- **관계:** Native-RUA의 전체 PRO는 7,900 episode·158 nonempty variant이며 네 axis equal weighting입니다. 800-episode Task+Swap subset만 평가한 harness와 denominator가 다릅니다.
- **읽을 질문:** Aggregate가 episode-weighted인지 axis-equal인지 확인하지 않으면 어떤 순위 오해가 생기는가?

## 5. LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models

- 원문 [21], S. Fei 외, 2025.
- arXiv:2510.13626 — https://arxiv.org/abs/2510.13626
- **핵심:** Camera, lighting, background, noise, instruction, layout, initial robot state의 일곱 robustness axis입니다.
- **관계:** Base-frame anchor가 initial hand pose와 얽히지 않는다는 설명을 평가할 중요한 축입니다. Native-RUA는 Plus-Robot 91.7%, overall 83.3%를 보고합니다.
- **주의:** Full Plus와 ablation subset의 Robot 87.5%는 서로 다른 실험입니다.

## 6. RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation

- 원문 [14], T. Chen 외, 2025.
- arXiv:2506.18088 — https://arxiv.org/abs/2506.18088
- **핵심:** Bimanual manipulation의 data generation과 domain-randomized 평가를 제공합니다.
- **관계:** Native-RUA는 clean-only train으로 50 task의 clean→random transfer를 검사합니다. Randomized 55.6%는 clean 70.8%와 별개이며 10,000 episode main result와 10-seed ablation을 분리해야 합니다.
- **읽을 질문:** Camera change뿐 아니라 support height 변화가 왜 single-plane prior의 문제를 노출하는가?

## 7. RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies

- 원문 [13], T. Chen 외, 2026.
- arXiv:2607.04434 — https://arxiv.org/abs/2607.04434
- **핵심:** Precision·long-horizon·generalization·open instruction·memory의 다차원 bimanual 평가입니다.
- **관계:** Native-RUA의 42-task·6,300-episode result와 partial-progress Score를 제공하는 환경입니다. Agent/Sim protocol과 Open 제외 aggregate를 구분해야 합니다.
- **주의:** Benchmark 이름의 sim-and-real은 Native-RUA가 모든 real benchmark를 대규모 재현했다는 의미가 아닙니다.

## 8. RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation

- 원문 [53], L. Li 외, 2026.
- arXiv:2611.32016 — https://arxiv.org/abs/2611.32016
- **핵심:** VLM agent의 robot manipulation을 RL post-training하는 인접 계열입니다.
- **관계:** Native-RUA는 동일 9B backbone의 RGB-D·SAM 3·GraspNet harness와 pure-RGB native grounding의 차이를 비교합니다. 여기서는 external tool·reasoning·training parameterization이 함께 달라집니다.
- **읽을 질문:** Model과 harness의 기여를 인과적으로 분리하려면 어떤 동일-interface ablation이 추가로 필요한가?

## 9. Training Reasoning Models in Simulation to Natively Use Real Robots (PEAR)

- 원문 [93], J. Tang 외, 2026.
- arXiv:2611.18562 — https://arxiv.org/abs/2611.18562
- **핵심:** Simulation training으로 native robot use reasoning을 학습하는 direct-action 비교 대상입니다.
- **관계:** Native-RUA는 PEAR의 step-level EEF delta·27B·256k context와 자신의 3D-anchored subgoal·9B·32k를 대비합니다. Longer reasoning 자체보다 **호출 단위와 physical evidence 구조**가 중요하다는 논지를 만듭니다.
- **주의:** RoboDojo의 task configuration 수와 episode 수가 다르며 full matched-budget reproduction은 아닙니다.

## 10. Regress, Don't Guess — A Regression-like Loss on Number Tokens for Language Models

- 원문 [114], J. Zausinger 외, ICML 2025.
- arXiv:2411.02083 — https://arxiv.org/abs/2411.02083
- **핵심:** Numeric token에 단순 category CE 외에 ordinal distance 정보를 부여하는 loss 계보입니다.
- **관계:** Native-RUA의 digit-level Wasserstein-1은 2D pixel·3D offset literal을 생성할 때 target digit에서 멀리 간 probability mass를 더 벌합니다. Full-vocabulary CE가 syntax·자리값을 담당합니다.
- **읽을 질문:** Digit-level expected distance가 number-level absolute error와 다른 이유는 무엇인가? 0.099→0.100처럼 자리올림이 있는 경우를 생각해 보십시오.

## 읽기 순서

Code as Policies → OpenVLA → LIBERO/PRO/Plus → RoboTwin/RoboDojo → PEAR·RoboHarness-RL → Number-token loss → Native-RUA 방법·ablation을 다시 읽습니다. 모든 논문을 단일 SOTA ranking으로 묶기보다 input modality, output representation, train split, feedback timing을 먼저 맞춥니다.
