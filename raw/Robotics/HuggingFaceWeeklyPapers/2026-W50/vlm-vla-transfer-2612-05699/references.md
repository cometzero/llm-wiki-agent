---
title: "VLM-VLA 능력 전이 — 핵심 참고문헌 9편"
source_url: https://arxiv.org/html/2612.05699v1#bib
hf_url: https://huggingface.co/papers/2612.05699
arxiv_id: "2612.05699"
arxiv_url: https://arxiv.org/abs/2612.05699
pdf_url: https://arxiv.org/pdf/2612.05699
week: 2026-W50
ingested_at_kst: "2026-12-09 09:40 KST"
selected_reason: "VLM 능력 측정, VLA adaptation, robot benchmark 및 transfer mechanism의 선행 연구 연결"
---

# 핵심 참고문헌 9편

## 수집·선정 방식

Semantic Scholar의 `paper/arXiv:2612.05699/references?fields=title,externalIds,url&limit=100`를 조회했다. HTTP 200이며 46개 reference record를 반환했다. 원문 HTML bibliography는 57개 항목이다. API와 원문 수가 다르므로 API를 완전한 bibliography로 간주하지 않고 **원문 번호·title·identifier를 대조해** 아래 아홉 편을 선정했다. 저자 이름은 원문에 나온 initials를 임의로 풀지 않는다. 아래 설명은 원문 citation 맥락을 중심으로 작성한 관계 요약이며, 아홉 논문을 모두 이번 주에 독립 재현하거나 전문 번역한 것은 아니다.

## 1. π0 — Action expert의 출발점

- 원문 [6]: K. Black, N. Brown, D. Driess 외, *π0: A Vision-Language-Action Flow Model for General Robot Control*.
- Identifier: arXiv:2410.24164 — https://arxiv.org/abs/2410.24164
- 핵심: 시각·언어 context를 continuous robot action generation과 연결하는 flow-based VLA의 대표 사례다.
- 본 논문과 관계: 직접 π0만 비교하는 것이 아니라 StarVLA의 PI-v3 변형으로 다섯 VLM을 adaptation한다. Backbone interface와 action expert를 나눠 읽는 기초다.
- 읽을 질문: Language backbone feature가 action expert에 어느 depth에서, 어떤 tensor contract로 전달되는가?

## 2. RT-2 — Web knowledge가 action으로 전이된다는 출발 가설

- 원문 [7]: A. Brohan, N. Brown, J. Carbajal 외, *RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control*.
- Identifier: arXiv:2307.15818 — https://arxiv.org/abs/2307.15818
- 핵심: vision-language 사전학습에서 배운 지식을 robot action에 활용하는 VLA 방향을 정립한 초기 연구다.
- 관계: VLM-VLA는 그 전이 주장을 능력별 benchmark와 activation intervention으로 더 세분화해서 조사한다.
- 읽을 질문: 성공 사례를 보이는 것과 어떤 capability가 실제 action에 기여했는지 보이는 것은 어떻게 다른가?

## 3. Robo2VLM — Robot demonstration으로 VQA 만들기

- 원문 [9]: K. Chen, S. Xie, Z. Ma, P. R. Sanketi, K. Goldberg, *Robo2VLM: Visual Question Answering from Large-Scale In-the-Wild Robot Manipulation Datasets*.
- Identifier: arXiv:2505.15517 — https://arxiv.org/abs/2505.15517
- 핵심: 실제 robot manipulation 자료를 language/visual question 평가로 전환하는 관점이다.
- 관계: VLM-VLA-Bench의 manipulation-centric question 설계 배경. 본 연구는 질문 점수에서 VLA로 adaptation한 뒤의 closed-loop와 internal feature로 분석 범위를 확장한다.
- 읽을 질문: 자연 영상 VQA와 robot execution record VQA는 evidence와 label ambiguity가 어떻게 다른가?

## 4. RoboTwin 2.0 — Closed-loop의 공통 실험장

- 원문 [10]: T. Chen, Z. Chen, B. Chen 외, *RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation*.
- Identifier: arXiv:2506.18088 — https://arxiv.org/abs/2506.18088
- 핵심: 다양한 domain randomization을 포함하는 bimanual manipulation data generator/benchmark다.
- 관계: VQA의 simulation source이면서 policy training과 full 50-task closed-loop evaluation의 환경이다. VQA의 실제 source를 포함한다는 사실이 policy의 real-robot 검증을 뜻하지는 않는다.
- 읽을 질문: Task당 100 episode와 하나의 training seed는 각각 어떤 uncertainty를 측정하고 놓치는가?

## 5. DROID — 실제 관측의 다양성

- 원문 [23]: A. Khazatsky, K. Pertsch, S. Nair 외, *DROID: A Large-Scale In-the-Wild Robot Manipulation Dataset*.
- Identifier: arXiv:2403.12945 — https://arxiv.org/abs/2403.12945
- 핵심: 다양한 실제 현장의 robot manipulation observation을 제공하는 dataset이다.
- 관계: VLM-VLA-Bench가 simulation에만 치우치지 않도록 실제 visual evidence를 공급하는 네 source 중 하나다. 본 연구의 policy 학습은 RoboTwin mixture로 구분한다.
- 읽을 질문: 실제 VQA와 simulator rollout 사이 domain gap은 어떤 방식으로 남는가?

## 6. StarVLA — Adaptation framework

- 원문 [43]: StarVLA Community, *StarVLA: A Lego-Like Codebase for Vision-Language-Action Model Developing*.
- Identifier: arXiv:2604.05014 — https://arxiv.org/abs/2604.05014
- 핵심: 서로 다른 component를 조합하는 VLA 개발 framework다.
- 관계: PI-v3 기반으로 다섯 VLM을 MV/MVS policy화하는 구현 바탕이다. 동일 framework를 쓰더라도 backbone의 depth/width 및 processor는 다르다.
- 읽을 질문: Shared recipe가 보장하는 통제와 여전히 남는 architecture confound를 분리할 수 있는가?

## 7. VLM4VLA — Backbone 비교의 직접 선행 연구

- 원문 [53]: J. Zhang, X. Chen, Q. Wang 외, *VLM4VLA: Revisiting Vision-Language-Models in Vision-Language-Action Models*.
- Identifier: arXiv:2601.03309 — https://arxiv.org/abs/2601.03309
- 핵심: VLA의 backbone으로서 VLM이 어떤 영향을 주는지 비교하는 연구다.
- 관계: 본 논문은 general VLM score 대신 manipulation/input-matched score를 제안한다. 부록에서는 이 선행 연구의 CALVIN ABC-D 결과를 재사용해 9-model correlation도 조사한다.
- 읽을 질문: External published score를 재사용할 때 training recipe와 model cohort를 어느 수준까지 맞춰야 하는가?

## 8. VLA-Trace — Representation과 behavior의 연결

- 원문 [40]: H. Shi, X. Ren, Y. Zhang 외, *VLA-Trace: Diagnosing Vision-Language-Action Models through Representation and Behavior Tracing*.
- Identifier: arXiv:2605.30117 — https://arxiv.org/abs/2605.30117
- 핵심: VLA 진단을 내부 representation과 behavior tracing 관점에서 다룬다.
- 관계: 단순 backbone ranking을 넘어 어떤 정보가 adaptation 이후 남고 action에 관여하는지 조사하는 mechanistic 연구 축에 속한다.
- 읽을 질문: Representation에서 정보를 읽을 수 있음과 그 정보를 바꿨을 때 action이 바뀜은 왜 다른 증거인가?

## 9. Knowledge Insulating VLA — Pretrained capability 보존

- 원문 [14]: D. Driess, J. T. Springenberg, B. Ichter 외, *Knowledge Insulating Vision-Language-Action Models: Train Fast, Run Fast, Generalize Better*.
- Identifier: arXiv:2505.23705 — https://arxiv.org/abs/2505.23705
- 핵심: Action learning 과정에서 pretrained knowledge를 다루고 일반화를 유지하려는 adaptation 방향이다.
- 관계: VLM-VLA는 능력이 adaptation 이후 action에 관여하는지 측정한다. 이 선행 연구는 그런 pretrained capability를 보존하는 설계 방향을 이해하는 연결고리다. 본 논문의 post-adaptation task separability 감소를 곧바로 forgetting의 증명으로 읽지 않도록 돕는다.
- 읽을 질문: Output VQA 능력, hidden representation, control utility를 같은 'knowledge retention'으로 묶어도 되는가?

## 읽기 순서

RT-2 → π0 → StarVLA로 model interface를 잡고, DROID/RoboTwin/Robo2VLM으로 data와 evaluation을 이해한다. 이후 VLM4VLA로 backbone 비교의 confound를 정리한 뒤 VLA-Trace와 Knowledge Insulating VLA를 읽는다. 마지막으로 본 논문의 Q1/Q2, exact permutation, held-out channel overlap을 다시 검토한다.

## 원문과 추가 anchor

- Main paper: https://arxiv.org/html/2612.05699v1
- HF selection page: https://huggingface.co/papers/2612.05699
- Driving taxonomy anchor: https://worldbench.github.io/vla4ad
- Structured collection: https://github.com/worldbench/awesome-vla-for-ad

두 taxonomy anchor는 driving 분류를 위한 외부 자료이며 본 논문의 bibliography 57개 항목에 추가로 섞어 세지 않는다.
