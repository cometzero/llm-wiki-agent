# Week 11. RL / Reasoning 강화: 추론을 잘하는 VLM이 실제로도 잘 운전할까?

- 작성일: 2026-12-22 (Asia/Seoul)
- 주차: 11 / 12
- Deep read: **Drive-R1: Bridging Reasoning and Planning in VLMs for Autonomous Driving with Reinforcement Learning**
- 저자: Yue Li, Meng Tian, Dechang Zhu, Jiangtong Zhu, Zhenyu Lin, Zhiwei Xiong, Xinhai Zhao
- 원문: https://arxiv.org/abs/2506.18234v1 (2025-06-23)
- Taxonomy: **Numerical Action Generator**, reasoning-conditioned trajectory planning, SFT + GRPO
- Reading mode: Drive-R1 HTML 본문의 방법·실험·ablation 중심 정독; AlphaDrive 및 DriveAgent-R1 v3 방법·평가 중심 skim
- 이번 주 산출물: **RL for VLA 분석표**, reward 설계 및 reasoning-action alignment 검증 체크리스트
- 읽기 범위: arXiv abstract와 HTML 본문을 사용했다. PDF 전체의 문장별 번역이나 모델 학습·실험 재현은 수행하지 않았다. 그림은 원문 이미지를 복제하지 않고 학습용 Mermaid로 재구성했다.
- 번역·권리: Drive-R1 원문 HTML은 **CC BY-NC-SA 4.0**을 표시한다. 아래 제목·Abstract·기여 번역은 위 저자들의 원문을 한국어로 옮긴 것이며, 번역·각색 부분에도 동일한 라이선스를 적용한다. 다른 논문은 원문을 길게 번역하지 않고 독립적으로 요약했다.

## 1. 이번 주 한 문장 결론

**RL의 핵심은 CoT를 길게 만드는 것이 아니라, 시각적 근거와 중간 meta-action, 최종 trajectory가 같은 결정을 지지하도록 보상하는 것이다. 다만 open-loop 개선만으로 closed-loop 안전성이나 추론의 인과적 충실성이 입증되지는 않는다.**

지난주에는 dataset과 benchmark가 무엇을 측정하지 못하는지 살폈다. 이번 주에는 그 문제가 reward로 옮겨 온다. 사람이 주행한 trajectory를 잘 맞추는 reward는 유용하지만, 새로운 상황에서 안전하게 상호작용하는 능력을 직접 보장하지 않는다.

> 읽기 원칙: 아래의 **원문 보고**와 **학습용 해석·제안**을 구분한다. 표에 있는 수치는 저자 보고값이며 이번 실행에서 재현한 결과가 아니다.

## 2. 논문 제목·Abstract 한국어 번역

### 제목 번역

**Drive-R1: 강화학습으로 자율주행 VLM의 추론과 planning을 연결하기**

### Abstract 번역

자율주행(AD)을 위한 대규모 vision-language model(VLM)은 지각과 인지 작업을 넘어 motion planning으로 발전하고 있다. 그러나 이 방향에는 두 가지 중요한 문제가 있다. 첫째, VLM은 과거 입력 정보에 크게 의존하는 shortcut을 학습하는 경향이 있어, 시각 입력을 실제로 이해하지 않고도 겉보기에는 우수한 planning 결과를 낼 수 있다. 둘째, chain-of-thought(CoT) 추론 과정과 motion planning 결과가 어긋나며, 복잡한 추론 능력을 planning 개선에 효과적으로 활용하는 방법은 아직 충분히 탐구되지 않았다.

이 논문은 소규모 domain-specific VLM에서 출발하여 자율주행의 장면 추론과 motion planning을 연결하도록 설계한 Drive-R1을 제안한다. 먼저 긴 CoT와 짧은 CoT를 모두 포함하도록 정교하게 구성한 dataset으로 supervised fine-tuning을 수행한다. 이를 통해 Drive-R1이 시각 입력에서 최종 planning 결정까지 단계적으로 추론하도록 유도한다.

그다음에는 예측 trajectory와 meta-action에 기반한 reward의 안내 아래, planning에 더 유용한 추론 경로를 발견하도록 장려하는 reinforcement learning framework로 학습한다. nuScenes와 DriveLM-nuScenes benchmark 실험에서 Drive-R1은 기존 최첨단 VLM 대비 우수한 성능을 보였다. 저자들은 Drive-R1이 자율주행에서 추론과 planning을 연결하는 유망한 방향을 제시하며, 향후 연구와 응용에 방법론적 시사점을 제공한다고 본다.

### Abstract를 읽을 때 주의할 표현

- “추론과 결과가 어긋난다”는 저자들의 문제 제기다. 모든 VLM의 모든 CoT가 항상 잘못되었다는 보편적 사실로 확대하지 않는다.
- “최첨단 대비 우수”는 논문의 비교표와 평가 조건 안에서 읽는다. 실차·closed-loop 전반의 우위를 뜻하지 않는다.
- RL은 여기서 새로운 운전 능력의 무조건적 출현보다 **이미 가능한 좋은 출력의 선택 확률을 높이는 post-training alignment**로 설명된다.

## 3. 핵심 기여 3~5개

원문의 세 가지 핵심 기여를 한국어로 정리하고, 방법 분석을 한 항목 덧붙였다.

1. **시각 입력을 무시하는 shortcut과 reasoning-planning 불일치를 문제로 특정했다.** 과거 trajectory·ego 정보만으로 좋은 점수를 얻는 현상을 보여, 숫자 성능만으로 visual grounding을 판단해서는 안 된다고 지적한다.
2. **Domain-specific VLM과 RP-CoT를 결합했다.** 주행 도메인 QA로 먼저 적응시킨 뒤, 장면 난도에 맞는 짧고 긴 CoT를 섞어 시각 관찰에서 planning까지 연결한다.
3. **SFT 이후 GRPO를 적용하고 trajectory와 meta-action reward를 함께 사용했다.** 최종 숫자와 중간 고수준 결정을 함께 개선하는 방향이다.
4. **nuScenes 및 DriveLM-nuScenes에서 성능과 ablation을 제시했다.** 학습용 해석상 특히 중요한 것은 평균 점수보다 domain adaptation의 선행 필요성, CoT 길이 혼합의 효과, rollout 증가 시 불안정성이다.

## 4. VLA for AD taxonomy 위치

| 축 | Drive-R1 | 왜 중요한가 |
|---|---|---|
| VA vs VLA | VLA | 시각 입력·언어 추론·수치 trajectory가 연결됨 |
| 세부 분류 | Numerical Action Generator | 최종 출력은 단순한 “감속” 문장이 아니라 미래 좌표 |
| 언어 역할 | 장면 이해, CoT, meta-action 표현 | 언어가 explanation에만 머무르지 않고 planning sequence 앞에 놓임 |
| action 표현 | 3초 미래의 6개 trajectory point | 숫자를 text sequence에 담아 내지만 의미는 numerical action |
| 학습 패러다임 | domain SFT → RP-CoT SFT → GRPO | RL 이전에 주행 이해와 출력 형식을 갖춤 |
| world model | 명시적 learned world model이 핵심 구성은 아님 | imagined rollout 기반 RL로 혼동하지 말 것 |
| 평가 | logged-data open-loop planning | 실제 환경과 상호작용하는 driving policy 평가와 다름 |

```mermaid
flowchart TD
    AD[Autonomous Driving] --> VA[Vision-Action]
    AD --> VLA[Vision-Language-Action]
    VLA --> TXT[Textual Action Generator]
    VLA --> NUM[Numerical Action Generator]
    VLA --> GUIDE[Explicit Action Guidance]
    VLA --> TRANSFER[Implicit Representation Transfer]
    NUM --> DR[Drive-R1: CoT와 trajectory 공동 생성]
    TXT --> AL[AlphaDrive: high-level meta-action]
    GUIDE --> DA[DriveAgent-R1: meta-action과 MLP executor 확장]
```

이 도식은 **학습용 분류**다. 특히 DriveAgent-R1은 핵심 task만 보면 textual meta-action generator이며, v3의 motion-head 확장을 포함하면 numerical executor에 대한 explicit guidance로도 해석할 수 있다.

## 5. Architecture / pipeline 시각화

### A. 학습 pipeline

```mermaid
flowchart LR
    BASE[InternVL2-4B] --> DS[주행 QA 3M: domain SFT]
    DS --> COT[RP-CoT SFT: short와 long 혼합]
    COT --> SAMPLE[같은 장면의 후보 응답 생성]
    SAMPLE --> REWARD[Trajectory / Meta-action / Repetition / Format]
    REWARD --> GRPO[GRPO update]
    GRPO --> FINAL[Drive-R1]
```

### B. 추론 시 정보 흐름

```mermaid
flowchart LR
    V[주행 장면 이미지] --> MODEL[Domain-specific VLM]
    H[History / Ego context] --> MODEL
    P[Planning prompt] --> MODEL
    MODEL --> THINK[think: 장면 해석과 meta-action]
    THINK --> TRAJ[trajectory: 3초 6 points]
    TRAJ -. 실행에 추가로 필요 .-> CTRL[Controller / Feasibility / Safety monitor]
```

점선 오른쪽은 **학습용 배포 인터페이스 제안**이다. 논문에서 이 전체 안전 제어 stack을 검증했다는 뜻이 아니다.

### C. RP-CoT annotation

| 단계 | 입력 | 산출물 / 검수 |
|---|---|---|
| 근거 수집 | 주행 scene, description, QA | 장면별 정보 |
| 구조화 | 다수 QA | ChatGPT가 truth events 생성 |
| 추론 초안 | events + history trajectory + ego status + meta-action | 5개 주행 domain에 따른 RP-CoT |
| 시각 정합 | 이미지와 초안 | GPT-4o가 visual grounding 보정 |
| 최종 검수 | 보정된 annotation | 사람의 일관성·정확성·planning validity 검수 |

다섯 domain은 traffic knowledge, 일반 요소 인식, traffic graph, 대상 속성 이해, ego decision/planning이다. **GT action을 보며 만든 설명에는 사후 정당화 위험이 있다.** 사람 검수가 있더라도 inference 당시 관찰만으로 같은 결론에 도달하는지 별도 확인해야 한다.

## 6. Input → Reasoning → Action Grounding 분석

| 구간 | 실제 역할 | 확인할 실패 모드 |
|---|---|---|
| Input: vision | 주변 traffic element와 장면 단서 | 이미지가 없어도 같은 답이면 history shortcut 가능 |
| Input: history / ego | 기존 운동 상태 제공 | 계속 직진하는 dataset prior에 과도하게 의존 |
| Reasoning | traffic 이해 → 관계/속성 → ego 결정 | 그럴듯하지만 잘못된 신호등·보행자 해석 |
| Meta-action | 단기 lateral / longitudinal 선택 | “정지”를 쓰고도 trajectory는 계속 진행 |
| Numerical output | 3초 미래 6 points | 숫자 parsing 성공과 물리적 실행 가능성은 별개 |
| Action grounding | CoT 뒤 trajectory 생성 + 공동 reward | 언어·좌표의 상관은 인과적 충실성 증거와 다름 |

### 학습용 사례: 설명이 맞아도 실행은 틀릴 수 있다

```text
입력: 보행자가 횡단보도에 진입, ego는 진행 중
CoT: 보행자를 우선해야 하므로 감속 후 정지
Meta-action: decelerate / straight
Trajectory: 정지선 너머까지 계속 전진

판정: 설명의 설득력 ≠ 행동의 안전성
필요한 검사: meta-action과 좌표 변화의 일치 + 보행자와의 충돌/거리 검사
```

위 예시는 원문 실험 샘플이 아니라 이해를 돕기 위한 가상 사례다.

### Reasoning-action alignment 증거의 단계

1. **Format alignment:** 필요한 tag와 숫자 형식이 맞는가?
2. **Semantic alignment:** 설명한 meta-action과 출력 trajectory가 일치하는가?
3. **Visual grounding:** 이미지의 중요한 부분이 바뀌면 적절히 행동을 바꾸는가?
4. **Causal faithfulness:** 근거나 reasoning을 개입했을 때 action 변화가 그 설명과 일관적인가?
5. **Closed-loop utility:** 실제 feedback 환경에서도 위험을 줄이는가?

Drive-R1은 공동 reward와 open-loop ablation을 제공하지만 위 모든 단계를 충분히 증명하지는 않는다.

## 7. Training recipe

### A. Drive-R1의 실제 recipe

| 단계 | Data / 모델 | 목적 | 원문 근거 |
|---|---|---|---|
| SFT-1 | InternVL2-4B, 주행 QA 약 3M | domain 이해, 시각 입력 활용 강화 | §3.2, §4.1 |
| SFT-2 | RP-CoT, 핵심 pool 4,072 samples | 장면 난도에 따른 short/long reasoning | §3.1–3.2 |
| RFT | RP-CoT에서 선택한 sample, GRPO | reasoning과 trajectory 정렬 | §3.3 |
| 구현 | InternVL2 code, ms-swift | SFT / RL 수행 | §4.2 |
| 주요 RL 설정 | batch 16, rollout 6, context 4096 | 후보 상대 비교 | §4.2 |

원문은 SFT-1/SFT-2/RL hardware를 각각 **32/16/2 V100 nodes**로 기술한다. node당 GPU 개수를 확정할 근거 없이 이를 GPU 장수로 환산하지 않는다.

**Data 수량 주의:** §4.1은 RP-CoT 핵심 pool 4,072와 함께, nuScenes 비교용 long/short 수를 24,058/4,072, DriveLM 비교용을 2,036/2,036으로 적는다. 이들을 모두 같은 단위의 독립 scene 수로 합산하지 않는다. 재현 전에는 annotation 구성과 split manifest를 확인해야 한다.

### B. Short / Long CoT를 섞는 이유

- 쉬운 장면: 긴 설명을 강제하면 불필요한 추론과 잘못된 세부가 들어갈 수 있다.
- 어려운 장면: trajectory만 바로 맞히게 하면 중요한 시각 단서를 건너뛸 수 있다.
- 원문은 CoT 없는 trajectory model의 planning error를 난도 proxy로 활용해 supervision을 나눈다.
- 이는 **training annotation의 난도 적응**이다. inference 때 별도 runtime router가 항상 안전하게 reasoning 길이를 선택한다고 확대하지 않는다.

### C. Reward design 분석표

| Reward | 무엇을 보상하는가 | 장점 | proxy의 빈틈 |
|---|---|---|---|
| Trajectory | GT trajectory와의 L2 proximity, sigmoid 변환 | 수치 planning과 직접 연결 | GT와 다른 안전한 선택도 불리할 수 있음 |
| Meta-action | reasoning의 lateral / longitudinal 정답, 각각 0.5 기여 | 중간 결정과 결과를 함께 유도 | 전체 CoT의 진실성을 검증하는 reward는 아님 |
| Repetition penalty | 반복·장황한 reasoning 억제 | 불필요한 생성 감소 | 필요한 재검토까지 줄일 가능성 |
| Format | 구조적 출력 준수 | parsing 안정화 | 유효한 syntax가 안전한 행동을 뜻하지 않음 |

원문의 trajectory reward는 `d = ||predicted trajectory − GT trajectory||₂`에 대해 `R_traj = 2 exp(-d) / (1 + exp(-d))`다. 여기서는 원문 식을 옮겼으며, distance reduction·좌표 단위 등의 구현 상세는 재현 시 확인 대상이다. 원문에 확인되지 않은 reward 가중치나 safety penalty를 임의로 추가하지 않는다.

### D. GRPO를 직관적으로 이해하기

같은 scene에 대해 여러 후보 응답을 생성하고, **그 그룹 안에서 상대적으로 reward가 좋은 응답의 생성 확률을 올린다.** KL 제약은 reference policy에서 지나치게 멀어지는 것을 억제한다.

> 여기서 rollout은 주로 **응답 후보 sampling**이다. simulator에서 실제 ego를 움직이며 얻는 interactive driving rollout과 동일한 뜻이 아니다.

### E. Self-reflection과의 관계

- Drive-R1의 GRPO는 후보 응답을 보상으로 선택·정렬하는 방법이지, inference 때 반드시 “행동 → 결과 관찰 → 자기수정”을 반복하는 self-reflection controller가 아니다.
- DriveAgent-R1의 tool loop는 추가 시각 근거를 얻어 판단을 수정할 수 있다. 그러나 이것도 물리적 행동 후 feedback까지 포함한 closed-loop 운전 검증과 구별해야 한다.
- 학습용 확장 질문: 잘못된 meta-action을 스스로 발견하는 능력과 잘못된 sensor evidence를 고치는 능력을 각각 측정할 수 있는가?

## 8. Dataset / Benchmark / Metric 분석

### A. 평가 매트릭스

| Paper | Data / benchmark | 출력 / metric | 평가 성격 | 아직 답하지 못하는 질문 |
|---|---|---|---|---|
| Drive-R1 | nuScenes, DriveLM-nuScenes | trajectory L2, collision proxy | open-loop | ego가 다른 행동을 했을 때 타 차량은 어떻게 반응하는가? |
| AlphaDrive | MetaAD: 110K train / 10K val, 3초 clip | meta-action Acc / class F1, BLEU-4·CIDEr·METEOR | logged-data high-level 평가 | 숫자 trajectory와 제어로 실행해도 좋은가? |
| DriveAgent-R1 v3 | Drive-Internal, nuScenes, DriveBench | joint action Acc, MSA, motion-head ADE / CR | 주로 open-loop / offline | tool latency와 오검출이 실제 회피 성능에 어떤 영향을 주는가? |

### B. Drive-R1의 nuScenes 결과 — 원문 Table 2

| Model | L2 1s / 2s / 3s (m) | Avg L2 (m) | Avg Collision, 원문 표 값 |
|---|---|---:|---:|
| VAD-E | 0.17 / 0.34 / 0.60 | 0.37 | 0.14 |
| RDA-Driver | 0.17 / 0.37 / 0.69 | 0.40 | 0.10 |
| OmniDrive | 0.14 / 0.29 / 0.55 | 0.33 | 0.30 |
| EMMA | 0.14 / 0.29 / 0.54 | 0.32 | 미제시 |
| **Drive-R1** | **0.14 / 0.28 / 0.50** | **0.31** | **0.09** |

- Collision 열은 원문 Table 2의 수치를 그대로 보존했다. HTML 표에 단위가 명확히 표시되지 않아 여기서 확률이나 %로 자의적으로 변환하지 않는다.
- logged future에서 계산하는 collision proxy는 실제 traffic participant의 상호작용을 재현한 충돌 확률이 아니다.
- EMMA의 collision 값은 비어 있으므로 해당 지표까지 모두 앞섰다고 주장할 수 없다.
- dataset, ego-status 제공 여부, post-processing, metric 구현이 다르면 숫자 순위만으로 공정 비교하기 어렵다.

### C. DriveLM-nuScenes ablation — 원문 Table 1·3

| 조건 | Avg L2 (m) | Avg Collision, 원문 값 | 읽을 점 |
|---|---:|---:|---|
| Base + short supervision | 0.59 | 0.22 | 주행 domain 이해가 충분하지 않음 |
| 같은 base, 이미지 없이 추론 | 0.56 | 0.18 | vision을 없애도 나빠지지 않는 shortcut 경고 |
| Domain model + short | 0.45 | 0.16 | domain adaptation 효과 |
| Domain model + long only | 0.56 | 0.27 | 긴 CoT가 항상 유리하지 않음 |
| Domain model + short & long | 0.41 | 0.11 | 난도에 맞는 혼합 |
| 위 모델 + RL | 0.37 | 0.10 | 정렬 후 개선 |

| Reward / rollout 조건 | Avg L2 (m) | Avg Collision, 원문 값 |
|---|---:|---:|
| Trajectory + Format, 6 | 0.37 | 0.18 |
| 위 + Repetition penalty, 6 | 0.37 | 0.14 |
| 위 + Meta-action, 6 | 0.37 | 0.10 |
| 전체 reward, 12 | 0.37 | 0.11 |
| 전체 reward, 24 | 0.37 | 0.08 |

**중요:** 24-rollout 결과는 training collapse 이전 checkpoint다. 6 → 12 → 24에서 collision 값도 단조 개선이 아니다. 원문 설명의 “0.10에서 0.11로 감소”라는 표현은 표의 숫자와 맞지 않으므로, 이 노트는 표를 기준으로 비단조적이라고 해석한다.

### D. 별도의 closed-loop acceptance matrix — 학습용 제안

| 검사 | 필요한 결과 | 이 논문 결과만으로 통과 가능한가? |
|---|---|---|
| 로그 trajectory fitting | L2 / collision proxy | 해당 범위 내 가능 |
| 반응형 주변 차량 | reactive simulator rollouts | 불가 |
| Long-tail safety | 가림·공사·비정형 객체별 실패율 | 충분하지 않음 |
| Runtime safety | tail latency, deadline miss, fallback | 충분하지 않음 |
| 물리적 실행 | curvature·가속·jerk·제어 안정성 | 추가 검증 필요 |
| 시각적 충실성 | image intervention / evidence ablation | shortcut 관련 실험은 있으나 더 강한 개입 필요 |

## 9. 관련 논문 비교표

### RL for VLA 분석표

| 분석 축 | Drive-R1 v1 — deep | AlphaDrive — skim | DriveAgent-R1 v3 — skim |
|---|---|---|---|
| Taxonomy | numerical trajectory generator | textual high-level action | high-level agent + executor 확장 |
| Input | 주행 이미지, history / ego context, prompt | front view, speed, navigation text | front view, speed, navigation, 필요 시 추가 visual evidence |
| Output | CoT + 3초 6-point trajectory | lateral / longitudinal meta-action | 8초 4-step meta-action sequence; 확장 head는 3초 2Hz waypoint |
| Language role | reasoning과 planning sequence 연결 | planning rationale + high-level decision | text CoT 또는 tool-augmented CoT, mode token |
| Action grounding | trajectory/meta-action 공동 reward | 숫자 action model은 별도 downstream 과제 | one-hot meta-action + visual tokens + ego-status → MLP executor |
| Training | domain SFT → RP-CoT SFT → GRPO | reasoning distillation / SFT warm-up → GRPO | domain alignment → DM-SFT → FCM-RL → AMS-RL |
| Reward | trajectory, meta-action, repetition, format | planning accuracy, action weighting, diversity, format | sequence accuracy, format; 마지막 단계에 conditional tool utility |
| Data | 주행 QA 3M, RP-CoT, nuScenes 계열 | MetaAD 120K clips, reasoning용 30K | domain QA 530K, Drive-Internal 35K clips, SFT 4K / RL 15K instances |
| Benchmark | nuScenes / DriveLM-nuScenes | MetaAD offline validation | Drive-Internal / nuScenes / DriveBench, nuScenes motion-head 평가 |
| Open / closed-loop | open-loop | offline high-level 평가 | offline high-level + open-loop trajectory |
| Safety / long-tail | collision proxy, 시각 shortcut 진단 | action imbalance와 다중 해법 고려 | long-tail internal data, active perception; tool 실패·지연 위험 |
| Self-reflection | 명시적 runtime 자기수정 loop가 핵심 아님 | 후보 다양성은 reflection과 다름 | 추가 근거를 얻으며 추론 갱신; 행동 feedback과는 구별 |
| 핵심 한계 | GT fitting과 실제 안전의 차이 | meta-action만으로 물리 실행 보장 불가 | private data, tool 신뢰성, latency, mode-selection 오류 |

### DriveAgent-R1 v3에서 놓치기 쉬운 최신 변경

이번에 열람한 HTML은 **2507.20879v3, 2026-04-20**이다. 오래된 버전의 설명을 섞지 않는다.

- Base는 Qwen2.5-VL-3B이며 domain QA 530K로 DriveAlign-3B를 만든다.
- Vision Toolkit은 Retrieve View, RoI Inspection, Depth Estimation, 3D Object Detection을 포함한다.
- FCM-RL은 text/tool 양쪽 후보를 강제로 생성해 처음 약한 mode가 탐색에서 사라지는 문제를 줄인다. MP-GRPO는 양쪽 후보를 합친 그룹에서 reward를 정규화한다.
- AMS-RL은 mode token 자체를 고르게 학습한다. tool path는 text-only 후보 평균보다 유의미한 정확도 이득이 있을 때 보상받는다.
- frozen agent에 **MLP motion head**를 붙인 확장이 있다. 따라서 “meta-action만 내고 numerical grounding은 전혀 평가하지 않았다”는 설명은 v3에는 맞지 않는다. 원문 §3.3은 nuScenes Avg ADE 0.28 m를 보고하지만, 이는 open-loop이며 Drive-R1과 같은 controlled protocol에서 재평가한 head-to-head 결과가 아니다.
- “human 수준”이라는 표현도 해당 offline task와 scoring 안의 주장이다. 실제 운전 면허 수준이나 실차 안전성을 의미하지 않는다.

### AutoDrive-R2 확인 상태

Curriculum의 식별자 **`AutoDrive-R2`**는 그대로 보존했다. 이번 실행에서 arXiv `ti:AutoDrive-R2` 검색은 0건이었고, `all:"AutoDrive R2" OR ti:AutoDrive`로 확장한 검색에도 해당 이름의 원문을 식별하지 못했다. Awesome list에서도 해당 항목을 확인하지 못했다.

이는 논문이 존재하지 않는다는 증명이 아니다. **공식 title·arXiv ID가 확인되지 않아 taxonomy, architecture, reward, benchmark 비교를 보류한다.** 이름이 비슷한 AutoVLA나 다른 R1/R2 논문으로 임의 대체하지 않았다.

## 10. 강점과 한계

### 강점

1. **좋은 benchmark 숫자와 실제 시각 이해를 분리한다.** image removal 결과는 향후 VLA를 읽을 때 반복해서 사용할 diagnostic이다.
2. **긴 CoT 만능론을 피한다.** 작은 모델과 numerical task에서는 reasoning 오류가 final coordinate로 전파될 수 있음을 보여 준다.
3. **중간 meta-action과 최종 trajectory를 함께 평가한다.** rationale을 예쁘게 쓰는 것보다 planning에 연결되는 reward를 중시한다.
4. **불안정한 RL 설정까지 읽을 단서를 제공한다.** rollout 수와 training collapse를 함께 보고 있어 단일 best checkpoint의 함정을 생각할 수 있다.

### 한계와 safety / long-tail risk

| 문제 | 왜 발생하는가 | 학습·재현 시 확인할 것 |
|---|---|---|
| Reward와 safety의 차이 | GT proximity가 risk 자체는 아님 | collision / off-road / rule / comfort를 별도 측정 |
| Explanation faithfulness | meta-action 정답이 전체 CoT의 원인성을 뜻하지 않음 | evidence와 reasoning에 대한 intervention |
| Dataset leakage / shortcut | history cue, annotation에 제공된 GT 정보 | scene-level split, future leakage audit |
| GT의 단일성 | 같은 장면에 안전한 trajectory가 여러 개 | safe multimodal solution의 보존 |
| CoT latency | token 생성이 제어 deadline과 충돌 | p50뿐 아니라 tail latency와 timeout |
| Visual hallucination | 신호등·가림 객체·거리 인식 오류 | sensor corruption / occlusion slice |
| RL instability | rollout 확장이 variance·cost·collapse로 이어짐 | 여러 seed, 전체 learning curve, best-checkpoint 편향 |
| 재현성 | QA/annotation 구성과 일부 in-house 평가 상세 | 공개 manifest·code·checkpoint의 실제 가용성 |

원문 결론은 Ascend 910 기반 대규모 in-house 실험도 언급한다. 그러나 공개 본문에서 확인한 정보만으로 독립 재현 가능한 상세한 추가 성능표처럼 다루지 않는다. NPU 실시간 배포가 검증되었다고도 말하지 않는다.

## 11. 실전 학습 포인트

### A. 세 문장으로 설명하기

- **SFT:** 좋은 주행 설명과 출력 형식을 먼저 배운다.
- **GRPO:** 같은 장면에서 여러 답을 비교해 planning에 도움이 되는 답을 더 자주 내게 만든다.
- **검증:** 그 개선이 시각적 근거 때문인지, 안전한 행동으로 이어지는지는 별도 실험으로 확인한다.

### B. 학습용 실험 설계 — 실행 결과가 아님

| Experiment | 비교 | 알고 싶은 것 |
|---|---|---|
| Vision dependence | 정상 이미지 vs 제거 vs shuffle vs 핵심 RoI 개입 | vision을 실제로 쓰는가? |
| CoT budget | no / short / long / adaptive supervision | reasoning 비용 대비 이익이 있는가? |
| Reward ablation | trajectory only vs +meta-action vs +safety proxy | 어떤 신호가 어떤 failure를 줄이는가? |
| History stress | history 정상 vs 노이즈 vs 누락 | 숫자 fitting이 history 의존성 때문인가? |
| Tool usefulness | text-only vs forced tools vs adaptive tools | 추가 관찰의 이익이 latency를 상쇄하는가? |
| Faithfulness | meta-action만 수정, evidence만 수정 | 말과 좌표가 실제로 연결되어 있는가? |
| Closed-loop transfer | 로그 점수 vs reactive simulator | 낮은 L2가 좋은 운전으로 이어지는가? |

위 표의 safety proxy 추가는 **후속 연구 제안**이며 Drive-R1의 원래 reward 구성에 포함됐다는 뜻이 아니다. 실제 차량에서 시험하기 전에 simulator와 비실행 offline 환경에서 검증해야 한다.

### C. 논문을 다시 볼 때의 체크리스트

- [ ] action의 표현이 text인지, waypoint인지, control인지 확인했는가?
- [ ] reasoning token이 policy 입력/출력 경로 어디에 있는지 그릴 수 있는가?
- [ ] reward가 전체 CoT를 평가하는지 meta-action만 평가하는지 구분했는가?
- [ ] RL rollout이 response sampling인지 simulator interaction인지 구분했는가?
- [ ] long/short CoT 개선과 runtime reasoning router를 혼동하지 않는가?
- [ ] collision 표의 단위·구현을 확인하기 전 임의로 해석하지 않는가?
- [ ] offline accuracy를 closed-loop safety로 확대하지 않는가?
- [ ] best checkpoint 외 seed·variance·training collapse를 확인했는가?

### D. 개념 지도

```mermaid
flowchart TD
    Q[Reasoning이 운전에 도움이 되는가?] --> V[Visual grounding]
    Q --> A[Action grounding]
    Q --> E[Evaluation realism]
    V --> I[이미지 및 근거 개입]
    V --> TOOL[필요할 때 추가 관찰]
    A --> META[Meta-action consistency]
    A --> TRAJ[Trajectory quality]
    E --> OPEN[Open-loop fitting]
    E --> CLOSED[Closed-loop interaction]
    META --> REWARD[Reward는 proxy]
    TRAJ --> REWARD
    REWARD --> LIMIT[Safety와 faithfulness는 별도 검증]
```

## 12. 다음 주 질문

다음은 **Week 12. 최신 논문 업데이트와 개인 research map**이다. Curriculum의 중심 자료는 *Learning Vision-Language-Action World Models for Autonomous Driving*이며, 실제 학습 시 metadata와 최신 version을 다시 확인한다.

1. World model이 rollout reward를 제공할 때, model error를 이용해 높은 점수만 받는 문제를 어떻게 구별할까?
2. Numerical action generation, dual-system, distillation, world model의 네 축에서 내가 우선 읽을 논문 20편은 무엇일까?
3. 연구 문제 5개를 **질문 → 최소 실험 → 필요한 data → metric → 반증 조건**으로 쓸 수 있을까?
4. Reasoning을 더 잘하게 만드는 대신 representation이나 planner를 고치는 접근은 언제 더 효율적인가?
5. Tool-augmented 판단과 multimodal trajectory 선택을 결합하면 평균 trajectory의 위험을 줄일 수 있을까?

### 이번 실행의 최신 논문 scan — abstract만 확인한 후속 후보

2026-12-22 arXiv API에서 `all:"vision language action" AND all:"autonomous driving"`를 submittedDate 내림차순으로 조회했다. 아래는 검색으로 확인한 후보이며 이번 주 deep-read와 동등한 근거로 쓰지 않는다.

| 게시일 | 후보 | 다음 주 연결 질문 |
|---|---|---|
| 2026-12-18 | R²-VLA: From Post-training to Representation Repair for Driving VLAs — 2612.30211v1 | RL post-training 대신 frozen VLA feature repair로 무엇을 고칠 수 있나? |
| 2026-12-15 | Agent-Guided Ensemble Planning: nuReasoning Challenge 2026 1st Place Solution — 2612.24279v1 | mode 안에서는 평균하고 mode 사이에서는 agent가 고르면 어떨까? |
| 2026-12-14 | DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models — 2612.21380v1 | time-critical action과 optional post-hoc language를 분리하면 무엇이 달라지나? |

## 13. 참고 링크

### 주 논문과 비교 논문

- [Drive-R1 abstract / metadata](https://arxiv.org/abs/2506.18234v1)
- [Drive-R1 HTML: §3 방법, §4 실험, Tables 1–3](https://arxiv.org/html/2506.18234v1)
- [Drive-R1 PDF](https://arxiv.org/pdf/2506.18234v1)
- [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- [AlphaDrive abstract](https://arxiv.org/abs/2503.07608)
- [AlphaDrive HTML](https://arxiv.org/html/2503.07608)
- [AlphaDrive GitHub — awesome list에 연결된 공식 repo](https://github.com/hustvl/AlphaDrive)
- [DriveAgent-R1 v3 abstract](https://arxiv.org/abs/2507.20879v3)
- [DriveAgent-R1 v3 HTML: §2 학습, §3.3 motion planning](https://arxiv.org/html/2507.20879v3)
- [DriveAgent-R1 project — 원문에 연결된 주소](https://tsinghua-mars-lab.github.io/DriveAgent-R1/)

### Taxonomy 및 metadata 확인

- [VLA4AD project](https://worldbench.github.io/vla4ad)
- [Awesome VLA for AD](https://github.com/worldbench/awesome-vla-for-ad)
- [AutoDrive-R2 title 검색 — 이번 실행 0건](https://export.arxiv.org/api/query?search_query=ti:AutoDrive-R2&max_results=3)

### 후속 후보

- [R²-VLA](https://arxiv.org/abs/2612.30211v1)
- [Agent-Guided Ensemble Planning](https://arxiv.org/abs/2612.24279v1)
- [DriveDistill](https://arxiv.org/abs/2612.21380v1)
- [Week 12 curriculum source — 다음 실행에서 재검증](https://arxiv.org/abs/2604.09059)

---

**학습 정리:** reward는 “무엇을 잘 맞힐지”를 정한다. 좋은 reasoning 문장, 정확한 meta-action, 낮은 trajectory error, 실제 안전한 주행은 서로 관련되어 있지만 같은 목표는 아니다. 이 네 가지를 분리해서 측정하는 습관이 이번 주의 핵심이다.
