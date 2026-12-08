# Week 09. VLM을 운전자 대신 교사로 쓰기: supervision과 distillation

- 날짜: 2026-12-08 (Asia/Seoul)
- 주차: 9 / 12
- Deep-read: **DiMA — Distilling Multi-modal Large Language Models for Autonomous Driving**
- 원문: https://arxiv.org/abs/2501.09757 (분석 기준: v1, 2025-01-16)
- 저자: Deepti Hegde 외 9명, Johns Hopkins University / Qualcomm AI Research
- Taxonomy: **Implicit Representations Transfer**, training-time language supervision
- Reading mode: DiMA HTML 본문 §1–6·Appendix A–D 정독, VLP·VLM-AD·ALN-P3·VERDI abstract 및 HTML 방법·평가 관련 문단 발췌 읽기
- 이번 주 산출물: Direct VLA vs Distilled VLA 비교표, BEAM architecture, 평가·배포 체크리스트
- 범위: 한국어 학습 해설이며 논문 전체 번역이 아닙니다. Abstract 번역과 핵심 기여 번역을 제외한 해설·도식은 독립적으로 재구성했습니다. DiMA 원문 표시 라이선스는 CC BY-NC-ND 4.0이며 원문 그림·PDF는 복제하지 않았습니다.
- 검증 한계: 논문 텍스트와 표를 확인했으나 코드를 실행하거나 학습·평가 결과를 재현하지 않았습니다. 수치는 모두 저자 보고값입니다. 관련 논문은 latest HTML을 읽었으므로 DiMA v1과 발표·수정 시점이 다르며, 서로 다른 평가 수치를 하나의 순위로 합치지 않습니다.

## 1. 이번 주 한 문장 결론

**큰 VLM을 매 순간 호출하지 않아도, 학습 중 scene representation과 planning feature를 언어 의미에 맞춰 정렬하면 빠른 vision planner에 지식을 남길 수 있습니다. 다만 feature alignment가 곧 안전한 reasoning의 증명은 아닙니다.**

지난주의 Dual-System은 느린 reasoning과 빠른 planner를 **추론 시 연결**했습니다. 이번 주는 그 연결을 **학습 시점으로 옮기는 것**이 핵심입니다.

```mermaid
flowchart LR
    A[Direct VLA] --> B[주행 중 VLM 호출]
    C[Dual-System] --> D[주행 중 slow VLM과 fast planner 연결]
    E[Distilled planner] --> F[학습 중 VLM으로 지식 전달]
    F --> G[주행 중 vision planner만 실행 가능]
```

## 2. 논문 제목·Abstract 한국어 번역

### 제목

**자율주행을 위한 멀티모달 대규모 언어 모델 지식 증류**

### Abstract 번역

자율주행에는 안전한 motion planning이 필요하며, 특히 중요한 long-tail 상황에서 그러합니다. 최근 end-to-end 자율주행 시스템은 드문 사건에 대한 일반화 능력을 높이기 위해 대규모 언어 모델(LLM)을 planner로 활용합니다. 그러나 테스트 시 LLM을 사용하면 계산 비용이 커집니다. 이를 해결하기 위해, LLM의 세계 지식을 활용하면서도 LLM이 없는, 즉 vision 기반 planner의 효율을 유지하는 end-to-end 자율주행 시스템 DiMA를 제안합니다.

DiMA는 특별히 설계한 surrogate task들을 통해 멀티모달 LLM의 정보를 vision 기반 end-to-end planner로 증류합니다. 공동 학습 전략에서 두 네트워크가 공유하는 scene encoder는 의미적으로 grounding되어 있으면서 최종 planning 목표에도 정렬된 구조화 representation을 만듭니다. 특히 추론 시 LLM 사용은 선택 사항이므로 효율을 희생하지 않고 강건한 planning을 수행할 수 있습니다.

DiMA로 학습하면 vision 기반 planner의 L2 trajectory 오차는 37%, collision rate는 80% 감소하며, long-tail 상황의 trajectory 오차는 44% 감소합니다. 또한 DiMA는 nuScenes planning benchmark에서 당시 state-of-the-art 성능을 달성합니다.

> 위 비율은 Abstract의 저자 주장입니다. 어떤 baseline·split·평가 방식·평균을 사용했는지 고정하지 않은 채 모든 DiMA 모델에 적용하면 안 됩니다. §8에서는 비교 조건이 명확한 표의 원시 수치를 사용합니다. 여기서 SOTA는 논문 발표 당시의 주장이지 2026-12 현재 순위를 뜻하지 않습니다.

## 3. 핵심 기여 3~5개

논문 기여를 학습 관점에서 네 항목으로 나눠 번역·정리했습니다.

1. **효율을 유지하는 MLLM → vision planner 지식 전달**: DiMA는 long-tail 강건성을 높이면서도 추론 시 언어 모델을 제거할 수 있는 end-to-end framework입니다. MLLM branch는 planning과 VQA를 수행합니다.
2. **Planning과 language에 함께 맞춰지는 구조화 scene token**: 공유하고 학습 가능한 scene encoder가 BEV·ego·agent·map token을 생성합니다. 일반 image token이나 고정 tokenizer와 달리 주행 목표에 따라 representation 자체를 갱신합니다.
3. **명시적 distillation과 surrogate task 결합**: hidden feature distillation에 masked token reconstruction, future token prediction, scene editing을 결합하여 두 branch의 목표를 정렬합니다.
4. **nuScenes와 long-tail 실험**: vision planner 및 LLM planner와 비교하고 구성 요소별 ablation을 제시합니다. 단, 이 논문의 주행 성능 근거는 open-loop입니다.

**쉬운 비유:** 숙련 교사가 시험장까지 동행해 답을 대신 말하는 방식이 Direct VLA라면, DiMA는 연습할 때 교사가 상황을 보는 법을 가르치고 시험장에는 학생만 보내는 방식입니다. 학생이 교사의 말을 외웠다는 사실과 실제 돌발상황에 잘 대처한다는 사실은 별도 검증해야 합니다.

## 4. VLA for AD taxonomy 위치

| 분류 | Language의 위치 | 주행 중 VLM | Action grounding |
|---|---|---|---|
| Textual Action Generator | 행동을 텍스트로 표현 | 보통 필요 | 텍스트를 downstream planner/control로 변환 |
| Numerical Action Generator | reasoning·instruction을 수치 action에 연결 | 보통 필요 | waypoint·trajectory decoder 등 |
| Explicit Action Guidance | 느린 모델이 빠른 planner를 명시적으로 안내 | 보통 필요 | interface와 planner가 연결 |
| **Implicit Representations Transfer** | **학습 중 feature·label·loss로 전달** | **제거 가능** | **학습된 representation → 수치 planner** |

DiMA의 기본 배포 경로는 네 번째입니다. **학습 계보는 VLA이지만 배포 graph만 보면 VA**라고 표현하는 편이 정확합니다. 따라서 VLA 여부를 논할 때는 `training-time language`와 `inference-time language`를 구분해야 합니다.

DiMA-MLLM은 언어 branch의 waypoint head를 쓰는 변형이고, DiMA-Dual은 두 branch를 함께 쓰는 선택적 hybrid입니다. 이 변형까지 전부 “LLM-free”라고 부르면 틀립니다.

## 5. Architecture / pipeline 시각화

### BEAM: 무엇을 token으로 만드는가?

| Token | 뜻 | 쉬운 해석 | 주의 |
|---|---|---|---|
| B | Bird's-Eye-View | 도로를 위에서 본 공간 feature | RGB 이미지 그 자체가 아님 |
| E | Ego | 내 차의 주행·상호작용 query | 차량 제어 명령 그 자체가 아님 |
| A | Agent | 주변 차량·보행자 등 객체 feature | 객체 annotation과 latent feature를 구분 |
| M | Map | 차선·도로 구조 feature | 외부 HD map 입력과 동일시하지 않음 |

```mermaid
flowchart TD
    I[Multi-view image sequence] --> S[공유하고 학습 가능한 scene encoder]
    S --> T[BEAM: BEV / Ego / Agent / Map tokens]
    T --> V[Vision planning transformer]
    V --> W[수치 waypoint trajectory]
    T --> Q[종류별 Q-former adapter]
    P[질문 text prompt] --> L[LLaVA-v1.5-7B의 language model + LoRA]
    Q --> L
    L --> H[MLLM planning head]
    H --> HW[Teacher branch waypoint]
    L --> A[VQA head]
    L --> R[Reconstruction / future BEV / scene editing heads]
    H -. ego hidden feature KL distillation .-> V
    A -. language supervision .-> S
    R -. surrogate supervision .-> S
```

점선은 학습 목적의 연결을 간소화한 것으로, 모든 loss의 정확한 autograd 경로·stop-gradient 구현을 명시한 도식은 아닙니다.

### 실제 배포 경로

```text
기본: Cameras → scene encoder → vision planning transformer → trajectory
제거 가능: Q-formers + language model + VQA / surrogate task heads
선택형: MLLM planning 또는 DiMA-Dual → 언어 branch 비용이 다시 발생
경계 밖: trajectory → controller → steering / throttle / brake
```

DiMA-Dual은 두 branch의 penultimate feature를 max-pooling한 결과를 prediction에 다시 사용하는 방식입니다(§5). 기본 distilled planner와 latency를 섞으면 안 됩니다.

### 원문 section-by-section 요약

| 원문 | 한국어 핵심 | 읽을 때 확인할 질문 |
|---|---|---|
| §1 Introduction | LLM 세계 지식과 vision planner 효율을 동시에 얻자 | LLM을 어디서 제거하는가? |
| §2 Related Work | end-to-end planner와 LLM planner, frozen tokenizer의 한계 | “LLM 사용”과 “LLM 필요”가 같은가? |
| §3 Framework | BEAM, Q-former, VQA, distillation, surrogate task | 어떤 supervision이 어떤 representation을 바꾸는가? |
| §4 Setup | VAD/UniAD, 두 단계 학습, nuScenes, 평가 규약 | ego status·평균 방식이 같은가? |
| §5 Results | 일반·targeted·long-tail 성능과 ablation | 추가 학습량과 언어 지식 효과를 분리했는가? |
| §6 Conclusion | LLM 없는 효율적 planner의 강건성 개선 | open-loop 밖으로 결론을 확장하고 있지 않은가? |
| Appendix A–D | surrogate head, QA 생성, 실패 예시, UniAD 추가 결과 | synthetic QA의 오류와 teacher의 실패가 남는가? |

## 6. Input → Reasoning → Action Grounding 분석

| 단계 | 입력 | 처리 / language 역할 | 출력 | Action grounding 근거 |
|---|---|---|---|---|
| Scene encoding | 다중 카메라 시퀀스 | BEV와 객체·지도·ego interaction 학습 | BEAM | 주행 task supervision |
| MLLM 학습 | BEAM + 질문 | VQA·주행 관련 추론 | 답변 text + hidden features | text만으로 실행 가능하지 않음 |
| MLLM planning | language hidden feature | task-specific 수치 decoder | future waypoint | 수치 action과 planning loss |
| Distillation | MLLM ego hidden feature / vision planning feature | feature distribution KL 정렬 | 개선된 planner representation | vision branch가 직접 trajectory 예측 |
| 기본 inference | 이미지와 해당 planner 입력 | language branch 없이 실행 | 수치 trajectory | 학습된 planning transformer |
| 차량 실행 | trajectory | controller 필요 | 저수준 control | 논문의 open-loop 평가 범위 밖 |

예시로 “왼쪽 차가 끼어드니 속도를 줄여야 한다”라는 답변은 language reasoning입니다. 실제 action grounding은 **그 상황을 반영한 ego feature가 waypoint의 위치·진행 간격을 바꾸는 것**입니다. 자연어 답변이 그럴듯하다는 것만으로 이 인과 연결이 입증되지는 않습니다.

**중요한 구분:** teacher가 상용 배포 중 chain-of-thought를 내보내는 구조가 아닙니다. shared encoder와 feature distillation을 통해 학습 효과가 남습니다. 또한 future BEV prediction은 보조 학습 목표이며, 이를 곧바로 inference-time rollout을 수행하는 world model planner라고 부를 수 없습니다.

## 7. Training recipe

### 단계와 데이터

| 단계 | 학습 대상 | 목표 | 원문 설정 |
|---|---|---|---|
| 1. Vision pretraining | vision planner | perception / prediction / planning | 60 epochs |
| 2. Joint training | 공유 encoder·planner·adapter·task heads, LM은 LoRA | planning + VQA + distillation + surrogate tasks | 추가 30 epochs |
| 3. Deployment | 학습된 vision planner 선택 | trajectory inference | MLLM 제거 가능 |

Appendix B.1: AdamW, cosine annealing, learning rate `2e-4`, weight decay `0.01`, random masking ratio `[0.2, 0.4]`. Q-former는 component별로 두며, surrogate decoder는 3개 Linear layer와 ReLU를 사용합니다. 이 정보만으로 완전한 재현 설정이 갖춰졌다고 볼 수는 없습니다.

### Loss map

| Loss / task | 무엇을 배우게 하는가? | 주의할 해석 |
|---|---|---|
| Planning | 전문가 trajectory와 기존 planner의 constraint | 기본 action supervision을 대체하지 않음 |
| VQA cross-entropy | 질문에 맞는 언어 표현·주행 맥락 | 답변 정확성과 안전 성능은 별개 |
| Masked reconstruction | 빠진 BEV feature를 문맥으로 복원 | 객체 hallucination 방지 보장은 아님 |
| Future BEV prediction | 이후 BEV representation 예측 | 관측 가능한 미래 전체를 완벽히 예측하지 않음 |
| Scene editing | agent 추가·삭제 후 ego 행동과 충돌 제약 이해 | 현실의 모든 반사실 장면을 생성한 것이 아님 |
| Distillation | MLLM ego hidden distribution을 vision planning hidden distribution에 전달 | 단순 action label imitation과 다름 |

원문 Eq. (3):

\[
\mathcal L_{distill}=D_{KL}(P_{llm}\Vert P_{vis})
\]

여기서 P는 penultimate hidden feature에 대응합니다. **KL을 적용할 distribution 구성·차원 정렬·detach 설정은 구현에서 추가 확인할 항목**이며, 본 노트에서 softmax temperature 등 미확인 설정을 가정하지 않습니다.

원문 Eq. (4)는 planning, LLM, reconstruction, future, distillation loss의 합을 제시합니다. 본문은 각 loss가 비슷한 scale이 되도록 가중치를 고른다고 설명합니다. Scene editing은 별도 이름의 항이 Eq. (4)에 없지만 기존 planning constraint와 VQA supervision에 기여합니다.

### QA annotation 생성 경로

```mermaid
flowchart LR
    N[nuScenes 수치 GT annotation] --> R[객체 속성 / 이동 / 상호작용 rule-based text]
    R --> G[Llama3-70B + in-context examples]
    G --> Q[Perception / Prediction / Planning QA]
    E[Ego 미래 trajectory와 속도] --> B[Rule-based behavior QA]
    Q --> J[DriveLM QA와 함께 joint training]
    B --> J
```

기존 DriveLM annotation이 없는 샘플에도 QA를 생성합니다. 미래 GT를 학습 target 생성에 쓰는 것은 그 자체로 오류가 아니지만, **추론 입력에 미래가 섞이거나 validation scene이 annotation·학습 경로에 유입되면 leakage**입니다. train/validation 분리와 QA 생성 provenance를 scene 단위로 감사해야 합니다.

### Ablation: “VLM을 붙이면 무조건 좋아진다”는가?

DiMA Table 4, VAD evaluation, VAD-Tiny 구성. 아래 수치는 해당 ablation 표 내부에서만 비교합니다.

| ID / 구성 | L2 Ave all (m) ↓ | Collision Ave all (%) ↓ |
|---|---:|---:|
| 1: baseline | 0.60 | 0.29 |
| 2: BEV만 + VQA / LLM planning | 0.62 | 0.26 |
| 4: 모든 BEAM + VQA / LLM planning | 0.52 | 0.21 |
| 5: 위 구성 + distillation | 0.48 | 0.19 |
| 6: + masked reconstruction | 0.42 | 0.18 |
| 7: + future prediction | 0.39 | 0.16 |
| 8: + scene editing | 0.38 | 0.15 |

BEV만 연결한 ID 2는 L2가 오히려 나빠집니다. 이는 “모델 규모”보다 **구조화 입력과 학습 목표 정렬**이 중요하다는 근거입니다. 단, 단계적 추가 실험이 모든 task 사이 상호작용을 분리하는 완전 factorial ablation은 아닙니다. Table 2의 VAD-Tiny baseline 값과 Table 4 baseline 값도 다르므로 한 실험처럼 섞지 않습니다.

## 8. Dataset / Benchmark / Metric 분석

### 무엇을 평가했는가?

| 데이터 / split | 용도 | 평가 성격 | 답할 수 없는 질문 |
|---|---|---|---|
| nuScenes planning | future ego trajectory | **open-loop** | 행동 후 주변 차량의 반응 |
| Full validation 6,019 samples | 일반 성능 | 기록 기반 | 장시간 실패 누적 |
| Targeted 689 samples | 주로 turning 난도 | 기록 기반 어려운 subset | 모든 long-tail 유형 |
| Long-tail subset | 3-point turn / resume / overtake | 선별된 드문 maneuver | 미지의 ODD 전체 안전성 |
| DriveLM + 생성 QA | 언어 supervision, qualitative VQA | language·planning 학습 | 차량 control 안정성 |

원문은 planning용 약 28k samples(22k/6k split), DriveLM 약 4k samples·300k QA를 기술합니다. 이는 해당 논문이 사용한 범위이며 데이터셋 전체 규모의 보편적 정의가 아닙니다. 평가 horizon은 3초, 초당 2 waypoint입니다.

### Standardized evaluation 원시 수치

DiMA Table 1, **ego status 미사용**, full validation. 두 L2 평균을 구별합니다.

| 모델 | L2 Ave 1,2,3s (m) ↓ | L2 Ave all (m) ↓ | Collision Ave all (%) ↓ |
|---|---:|---:|---:|
| VAD-Base | 0.91 | 0.78 | 0.30 |
| PARA-Drive | 0.66 | 0.56 | 0.17 |
| TOKEN | 0.81 | 0.68 | 0.15 |
| DiMA (VAD-Tiny) | 0.61 | 0.51 | 0.06 |
| DiMA (VAD-Base) | 0.57 | 0.47 | 0.06 |

Standardized evaluation은 기존 방식의 temporal averaging, noisy/invalid frame 처리, BEV collision discretization 불일치를 다룹니다. **VAD evaluation의 숫자와 교차 비교하지 않습니다.** Collision `0.06%`는 기록 기반 metric이지 실차 사고 확률 예측값이 아닙니다.

### Latency와 deployment realism

DiMA Table 2, VAD evaluation에 함께 보고된 inference 비용:

| 모델 | Latency (ms) | FPS | 해석 |
|---|---:|---:|---|
| VAD-Tiny | 59.5 | 16.8 | baseline |
| DiMA (VAD-Tiny) | 59.5 | 16.8 | 기본 inference 경로 비용 유지 |
| VAD-Base | 224.3 | 4.5 | 큰 vision backbone 비용 |
| DiMA (VAD-Base) | 226 | 4.5 | VLM 제거 ≠ 항상 고속 |
| DiMA-Dual+ (VAD-Tiny) | 286 | 3.5 | 선택적 MLLM branch 사용 시 비용 증가 |

저자 측 측정이며 여기서 재측정하지 않았습니다. GPU server latency를 차량 SoC 성능으로 그대로 옮길 수 없습니다. 실제 배포 판단에는 preprocessing, controller, memory bandwidth, batch=1, p95/p99 latency, thermal throttling, sensor-to-action 지연을 포함해야 합니다. “추론 비용 추가 없음”도 **학습·QA 생성 비용이 없음**을 뜻하지 않습니다.

### Long-tail과 안전 해석

Table 3에서 overtake의 L2 Ave all은 VAD-Base `1.06 m` → DiMA(VAD-Base) `0.66 m`지만 collision은 `2.49%` → `1.29%`로 여전히 남습니다. TOKEN은 같은 subset에서 L2 `0.74 m`, collision `0.00%`입니다. 따라서 “DiMA가 모든 metric에서 모든 방법보다 우수”라는 요약은 틀립니다.

3-point turn에서 VAD-Base와 DiMA(VAD-Base) 모두 collision `0.00%`인데 L2는 `1.57 m`와 `1.05 m`입니다. 이는 **충돌 0만으로 진행·trajectory 품질을 판단할 수 없음**을 보여줍니다.

| 평가 층 | DiMA 확인 범위 | 추가로 필요한 증거 |
|---|---|---|
| Open-loop planning | 있음 | seed별 편차·통계적 불확실성 |
| Long-tail subset | 있음 | 빈도·표본 수·ODD별 breakdown |
| Closed-loop interaction | 이 논문에서 보고하지 않음 | route completion, collision/km, intervention |
| Real-vehicle safety | 이 논문 근거 없음 | target hardware·실차·safety case |

## 9. 관련 논문 비교표

### 이번 주 핵심 산출물: Direct VLA vs Distilled VLA

| 축 | Direct VLA | Distilled / supervised planner |
|---|---|---|
| 주행 중 language | VLM forward·reasoning 경로에 존재 | 기본 경로에서 제거 가능 |
| 지식 전달 | 현재 입력을 VLM이 해석 | annotation·feature alignment·auxiliary loss |
| Action grounding | VLM 출력과 action head / controller 연결 | vision representation과 trajectory head 연결 |
| 장점 | instruction 대응·온라인 설명 가능성 | inference graph와 latency 유지 용이 |
| 약점 | latency·memory·hallucination의 실시간 영향 | teacher 오류의 내재화·새 지시 대응 한계 |
| 안전 근거 | 설명 text만으로 부족 | alignment loss 감소만으로 부족 |
| 비용 | training + runtime VLM 비용 | teacher QA 생성·joint training 비용 |
| 대표 배치 | numerical VLA, 일부 explicit guidance | VLP, VLM-AD, DiMA, ALN-P3, VERDI |

### 지식 전달 위치가 어떻게 다른가?

| 논문 / 한국어 제목 | Taxonomy / I→O | Language 역할·training recipe | Dataset·evaluation | 안전·한계 |
|---|---|---|---|---|
| **DiMA: 자율주행을 위한 멀티모달 LLM 지식 증류** | implicit transfer; multi-view→BEAM→waypoint | shared encoder + LoRA MLLM, KL hidden distillation, surrogate task | nuScenes·DriveLM, open-loop·long-tail | structured representation, 하지만 closed-loop 근거 없음 |
| **VLP: 자율주행을 위한 비전·언어 planning** | implicit transfer; camera→BEV/ego→trajectory | GT-derived prompt를 pretrained CLIP LM으로 encoding; agent-wise ALP와 sample-wise SLP contrastive learning | nuScenes planning, new-city generalization·long-tail 실험; 본 skim에서 closed-loop 근거 확인 안 함 | VLM teacher가 장면을 자유롭게 reasoning하는 구조와 다름; GT 재표현 효과와 지식 효과 구분 필요 |
| **VLM-AD: VLM supervision을 통한 end-to-end 자율주행** | implicit transfer; driving backbone→trajectory | VLM의 freeform reasoning + structured action annotation; text alignment와 action classification auxiliary head | nuScenes(UniAD/VAD/SparseDrive), CARLA Town05 closed-loop DS·RC | inference VLM 불필요; synthetic teacher label의 오류·편향 가능 |
| **ALN-P3: 자율주행 perception·prediction·planning의 통합 언어 정렬** | implicit transfer / co-distillation; visual instance/motion/ego token→P3 output | P1A·P2A·P3A로 full-stack visual/language alignment; alignment module은 학습 전용 | nuScenes·Nu-X·TOD3Cap·nuScenes QA; 본 skim에서 주행 closed-loop 근거 확인 안 함 | 단일 planning feature보다 넓은 정렬; language score 개선을 안전성으로 치환하면 안 됨 |
| **VERDI: VLM reasoning을 내재화한 자율주행** | implicit transfer; modular differentiable AD→trajectory | images + GT trajectory를 teacher에 제공해 module별 explanation 생성; text feature와 perception/prediction/planning latent cosine alignment | nuScenes open-loop, HugSim closed-loop NC·DAC·TTC·COM·RC·HDScore | runtime VLM 없음; 안전 조기 정지에 따른 RC trade-off, GT-conditioned explanation의 사후 합리화 위험 |

모든 행에서 action grounding의 마지막 주체는 **수치 trajectory를 내는 AD stack**입니다. teacher가 “멈춰라”라고 설명했다고 해서 controller의 braking 안전성이 입증되지는 않습니다.

### 짧은 읽기 포인트

- **VLP:** 기존 GT를 언어 공간에 옮기는 방식과 VLM이 새로운 reasoning annotation을 만드는 방식을 구분합니다. “language 사용”이 항상 거대한 generative VLM 사용을 뜻하지 않습니다.
- **VLM-AD:** frozen/offline teacher annotation 중심이므로 DiMA처럼 LLM을 joint fine-tuning하는 recipe와 다릅니다. 주행 성능은 CARLA Town05 closed-loop까지 확인하되 실차 검증으로 확대 해석하지 않습니다.
- **ALN-P3:** perception·prediction·planning 각각에 언어 정렬을 넣습니다. P1A의 MSE, P2A의 CLIP-style contrastive loss 등 정렬 목표도 동일하지 않습니다. 각 task가 충분히 학습되는지 gradient conflict를 점검해야 합니다(학습자 제안).
- **VERDI:** 세 module의 reasoning feature를 정렬하고 HugSim을 평가합니다. latest HTML은 inference가 4.5 Hz 수준임을 기술하므로 “VLM 없음 = 모든 차량에서 고주파 실시간”이라는 주장을 피합니다. 논문의 NC 개선을 절대 percentage point 개선으로 임의 환산하지 않습니다.

## 10. 강점과 한계

### 강점

- **배포 경로 보존:** vision planner를 유지하면서 training-time 개선을 붙일 수 있습니다.
- **Structured token:** BEAM으로 공간·객체·주행 맥락을 분리하고 language와 연결합니다.
- **복수 supervision:** 답변 생성만이 아니라 trajectory·future feature·scene editing을 함께 최적화합니다.
- **비교 규약 인식:** standardized와 VAD evaluation을 나누고 ego status 조건을 표시합니다.

### 한계와 critical commentary

1. **Reasoning transfer의 식별 문제:** 성능 향상에는 language knowledge뿐 아니라 추가 epochs, multi-task regularization, synthetic labels도 기여할 수 있습니다. 동일 compute·annotation 양의 control이 중요합니다.
2. **Shared teacher의 의미:** 독립적인 고정 teacher → student 한 방향 증류만이 아닙니다. scene encoder를 공유하는 joint training이므로 서로의 representation 변화가 얽힙니다.
3. **Teacher 오류의 내재화:** runtime hallucination 경로는 줄어도 잘못된 설명·안전 판단이 학습 target으로 남습니다. VLM 제거가 오류 제거를 뜻하지 않습니다.
4. **Counterfactual realism:** latent agent 추가·삭제는 유용하지만 현실의 가림, 마찰, intent, 모든 sensor 변화까지 일관되게 모델링했다고 볼 수 없습니다.
5. **Planning과 control 경계:** open-loop waypoint 개선은 closed-loop 안정성·실차 안전 인증과 다릅니다.
6. **온라인 언어 유연성 감소:** teacher를 제거한 student가 새로운 자연어 instruction에 자동 대응한다고 주장할 수 없습니다.
7. **Long-tail 표본의 대표성:** 선별된 maneuver 개선을 모든 미지 상황의 강건성으로 일반화하면 안 됩니다. overtake 충돌이 남는 사례도 확인했습니다.
8. **설명 인과성 미검증:** post-hoc text·feature similarity가 실제 decision 원인과 일치하는지 별도의 intervention 실험이 필요합니다.

```mermaid
flowchart TD
    T[Teacher 오류 / 편향] --> S[잘못된 학습 supervision]
    S --> F[Student feature에 내재화]
    F --> O[새 환경에서 trajectory 실패]
    O --> C[Closed-loop 상호작용으로 오류 누적]
    A[Annotation audit / 데이터 분리] -. 완화 .-> S
    B[Counterfactual / OOD 평가] -. 진단 .-> O
    D[Safety monitor / fallback] -. 배포 시 보완 .-> C
```

마지막 safety monitor와 fallback은 본 노트의 설계 제안이며 DiMA가 검증해 제공하는 구성으로 오해하면 안 됩니다.

## 11. 실전 학습 포인트

### 11.1 장면 하나로 이해하기

**상황:** 우회전 중 횡단보도 옆 보행자와 정차 차량이 보입니다.

1. Vision encoder는 이미지에서 BEV·보행자 agent·차선 map·ego query를 만듭니다.
2. Teacher는 학습 중 “어떤 객체에 주의해야 하는가?”, “안전한 다음 행동은 무엇인가?” 같은 QA와 waypoint 예측을 배웁니다.
3. Shared encoder와 distillation으로 vision planner가 보행자·진행 경로 관계를 담도록 유도합니다.
4. Scene editing으로 주변 agent 구성을 바꾼 경우의 planning 제약도 학습합니다.
5. 배포 시 teacher 없이 vision planner가 trajectory를 만듭니다.
6. 검증에서는 보행자를 제거·추가했을 때 student trajectory가 적절히 달라지는지 확인해야 합니다.

이 예시는 이해를 위한 가상 장면이며 논문의 실측 성공 사례가 아닙니다.

### 11.2 재현·확장 실험 설계안 — 이번 작업에서 실행하지 않음

| 실험 | 통제 | 확인할 주장 |
|---|---|---|
| 같은 epochs vision-only baseline | 학습량·optimizer 동일 | 언어 없이 추가 학습만 해도 개선되는가? |
| GT prompt vs generated reasoning | annotation 수와 encoder 고정 | 새 reasoning 정보가 유용한가? |
| 정답 text vs 의미 뒤섞은 text | 길이·loss 규모 통제 | 단순 regularizer가 아닌가? |
| distillation on/off | BEAM·surrogate 동일 | hidden transfer의 독립 기여 |
| agent counterfactual | 다른 요소를 고정 | action이 중요한 객체 변화에 반응하는가? |
| OOD + closed-loop | route·seed·ODD 사전 고정 | 학습 지식이 행동 결과로 이어지는가? |
| Target SoC profiling | batch=1, 동일 precision | p99 latency·memory·thermal 만족 여부 |

### 11.3 배포 판단 체크리스트

- [ ] 기본 inference graph에서 language model과 auxiliary head가 실제 제거되는가?
- [ ] teacher annotation 생성과 validation scene을 분리했는가?
- [ ] 기본 planner와 DiMA-Dual latency를 분리했는가?
- [ ] standardized / VAD evaluation, ego status, temporal average가 일치하는가?
- [ ] collision뿐 아니라 progress·comfort·rule compliance도 측정했는가?
- [ ] teacher uncertainty나 annotation disagreement를 감사했는가?
- [ ] missed pedestrian·occlusion·construction 등 OOD failure를 확인했는가?
- [ ] trajectory-to-control와 emergency fallback을 별도로 검증했는가?

**이번 주 셀프 테스트:** “VLM을 제거했는데 language의 효과는 어디에 남는가?”에 대해 **encoder weight, structured representation, planning feature**를 연결해 설명해 보세요. “답변 text에 남는다”만으로 답하면 기본 배포 경로를 잘못 이해한 것입니다.

## 12. 다음 주 질문

다음 주 Week 10은 **Dataset & Benchmark 집중**, deep-read는 **DriveBench**입니다.

1. Open-loop L2가 낮은 모델이 closed-loop에서도 안전한가? 기록된 미래와 상호작용하는 미래의 차이는 무엇인가?
2. VQA·reasoning 점수와 실제 action 품질을 어떻게 분리해야 하는가?
3. CoVLA·ImpromptuVLA·DriveAction은 어떤 modality, annotation, action representation을 제공하는가?
4. Teacher-generated label을 평가 정답으로 쓰면 순환 평가가 되지 않는가?
5. ODD별 long-tail coverage, annotation provenance, route split을 어떻게 matrix로 정리할 것인가?

## 13. 참고 링크

1. DiMA abstract: https://arxiv.org/abs/2501.09757
2. DiMA v1 HTML — 본문 및 Appendix: https://arxiv.org/html/2501.09757v1
3. DiMA PDF — 원문 확인용: https://arxiv.org/pdf/2501.09757
4. VLP abstract / HTML: https://arxiv.org/abs/2401.05577 · https://arxiv.org/html/2401.05577
5. VLM-AD abstract / HTML: https://arxiv.org/abs/2412.14446 · https://arxiv.org/html/2412.14446
6. ALN-P3 abstract / HTML: https://arxiv.org/abs/2505.15158 · https://arxiv.org/html/2505.15158
7. VERDI abstract / HTML: https://arxiv.org/abs/2505.15925 · https://arxiv.org/html/2505.15925
8. VLA4AD taxonomy anchor: https://worldbench.github.io/vla4ad
9. Awesome VLA for AD — Implicit Representations Transfer: https://github.com/worldbench/awesome-vla-for-ad#four-implicit-representations-transfer
10. 다음 주 DriveBench: https://arxiv.org/abs/2501.04003

출처 구분: DiMA 구체 수치와 architecture는 v1 §3–5 및 Appendix A–D, 관련 논문 설명은 각 abstract·HTML 발췌, taxonomy는 위 두 anchor에 근거합니다. 재현 제안·배포 체크리스트·비유는 학습자 해설입니다. 접근일: 2026-12-08.
