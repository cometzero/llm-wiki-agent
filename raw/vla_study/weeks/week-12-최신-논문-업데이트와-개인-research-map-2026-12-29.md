# Week 12. 최신 논문 업데이트와 개인 research map

- 날짜: 2026-12-29 (Asia/Seoul), 주차: 12 / 12
- 중심 논문: **Learning Vision-Language-Action World Models for Autonomous Driving** (VLA-World)
- 한국어 제목: **자율주행을 위한 Vision-Language-Action world model 학습**
- 저자: Guoqing Wang, Pin Tang, Xiangxuan Ren, Guodongfang Zhao, Bailan Feng, Chao Ma
- 원문: https://arxiv.org/abs/2604.09059 ; 확인 버전: v1, 2026-04-10
- Taxonomy: End-to-End VLA / Numerical Action Generator × image-based world model
- Reading mode: arXiv HTML 본문·부록과 공식 project page 상세 읽기; 지정 네 편 및 최신 후보는 arXiv API Abstract skim
- 근거 표기: **[원문]** 저자 보고, **[해석]** 학습용 설명, **[제안]** 개인 연구 설계. 모든 성능 수치는 저자 보고이며 독립 재현 결과가 아닙니다.
- 범위: 전체 PDF 줄별 번역·모델 실행은 수행하지 않았습니다. HTML 수식은 중복 렌더링되어 서술·표를 우선 확인했습니다. Skim 논문에서 Abstract에 없는 loss·split·hardware·action shape는 추정하지 않습니다.
- 이번 순환의 업데이트: 10월 노트를 복사하는 대신 12월 29일 원문과 최신 API를 재확인했습니다. 특히 **SpanVLA v2의 제목·데이터셋 변경**과 12월의 knowing–doing gap, adaptive compute, budgeted verification을 research map에 반영했습니다.

## 1. 이번 주 한 문장 결론

**미래를 생성하거나 위험을 설명하는 능력이 있어도 그 정보를 action이 사용한다는 보장은 없으므로, world model의 가치는 closed-loop 행동 개선·위험 정보 보존·실시간성으로 검증해야 합니다.**

[원문] VLA-World는 `현재 관찰 → 0.5초 short plan → 미래 이미지 → reflective reasoning → 3초 trajectory`를 연결합니다. [해석] 12월 RAWD 논문이 지적하는 knowing–doing gap은 이 구조를 읽는 데 중요한 반대 질문을 제공합니다. “미래에 위험이 보인다”와 “그 위험을 피한다”는 서로 다른 능력입니다. 두 논문을 동일 모델에 대한 직접 검증으로 혼동하지는 않습니다.

## 2. 논문 제목·Abstract 한국어 번역

### 제목 번역

**자율주행을 위한 Vision-Language-Action world model 학습**

### Abstract 번역

Vision-Language-Action(VLA) 모델은 지각, 추론, 제어를 하나의 multimodal framework에 통합하면서 최근 end-to-end 자율주행에서 주목할 만한 진전을 이루었습니다. 그러나 시간에 따른 dynamics와 전역적인 world consistency를 명시적으로 모델링하지 않는 경우가 많아 미래를 내다보는 능력과 안전성이 제한됩니다. 반면 world model은 그럴듯한 미래 장면을 시뮬레이션할 수 있지만, 자신이 생성한 미래를 추론하거나 평가하는 데 일반적으로 어려움을 겪습니다.

이 연구에서는 주행의 foresight를 개선하기 위해 예측적 imagination과 reflective reasoning을 통합한, 단순하지만 효과적인 VLA world model인 VLA-World를 제안합니다. VLA-World는 먼저 action에서 도출한 실행 가능한 trajectory로 다음 프레임 이미지 생성을 유도하여 주변 환경의 변화에 관한 풍부한 공간·시간 단서를 담습니다. 이어서 자신이 생성한 미래 프레임을 추론하여 예측 trajectory를 보정하고, 더 높은 성능과 해석 가능성을 얻습니다.

이 pipeline을 지원하기 위해 nuScenes에서 생성·추론 데이터셋인 nuScenes-GR-20K를 구성하고, pretraining, supervised fine-tuning, reinforcement learning으로 이루어진 3단계 학습 전략을 사용합니다. 다양한 실험에서 VLA-World는 planning과 미래 생성 benchmark 모두에서 기존 최신 VLA 및 world-model baseline을 일관되게 능가합니다.

> 마지막 문장은 저자의 주장입니다. 원문의 실제 실험은 nuScenes 중심이며, 모든 조건·metric에서 절대 우위이거나 실제 도로 안전성이 검증됐다는 뜻은 아닙니다.

## 3. 핵심 기여 3~5개

1. **Imagination과 reflection 통합:** 짧은 ego trajectory로 미래 이미지의 조건을 설정하고, 생성된 미래의 위험을 추론하여 최종 계획을 보정합니다.
2. **nuScenes-GR-20K 구성:** perception, prediction, visual generation, thinking, action, trajectory를 연결하는 생성·추론 학습 데이터를 제시합니다.
3. **3단계 학습:** visual pretraining → SFT → GRPO로 생성 능력, 주행 개념, 의사결정 최적화를 순차적으로 학습합니다.
4. **Planning·generation 공동 평가:** trajectory L2·collision, maneuver F1, 미래 이미지 FID와 stage·pipeline·reward ablation을 보고합니다.

[해석] 핵심은 미래 이미지가 단순한 시각화 결과가 아니라 다음 판단에 들어가는 **가설적 evidence**라는 점입니다. 모델이 만든 evidence를 실제 센서 관측처럼 취급하면 안 됩니다.

## 4. VLA for AD taxonomy 위치

| 분류 축 | VLA-World | 경계 조건 |
|---|---|---|
| VA / VLA | 시각·언어 reasoning·수치 action이 결합된 VLA | 미래 영상을 생성하는 것만으로 VLA는 아님 |
| Action output | maneuver + ego-centric 2D waypoints | 직접 steering/throttle 제어 실험과 구분 |
| 시스템 책임 | 공유 autoregressive transformer 기반 End-to-End | 내부 단계가 여러 개라는 이유로 Dual-System이라 하지 않음 |
| World representation | VQGAN visual codebook의 image tokens | BEV/occupancy/latent future와 별도 축 |
| 언어 역할 | instruction, perception 서술, 위험 reasoning, maneuver | 설명의 타당성과 행동 기여를 따로 평가 |
| 평가 형태 | nuScenes open-loop planning + future generation | 내부 imagination loop ≠ 환경 closed-loop |

```mermaid
flowchart TD
  AD[Autonomous Driving] --> VA[Vision-Action]
  AD --> VLA[Vision-Language-Action]
  VA --> IW[Image World Model]
  VA --> OW[Occupancy World Model]
  VA --> LW[Latent World Model]
  VLA --> NA[Numerical Action]
  VLA --> TA[Textual Action]
  VLA --> EG[Explicit Action Guidance]
  VLA --> RT[Representation Transfer]
  IW --> VW[VLA-World]
  NA --> VW
  VW --> Q[Does imagined evidence change safe action?]
```

[해석] world model은 표현 방식의 축이고 End-to-End/Dual-System은 실행 책임의 축입니다. 둘을 하나의 배타적 분류표로 압축하지 않는 것이 좋습니다.

## 5. Architecture / pipeline 시각화

```mermaid
flowchart LR
  I[Six-view RGB] --> P[Perception]
  S[Ego state / history / goal] --> P
  P --> T[0.5s waypoint and direction]
  T --> G[Action-conditioned visual generation]
  I --> G
  G --> F[Imagined future tokens]
  F --> R[Reflective reasoning]
  P --> R
  R --> A[High-level maneuver]
  A --> W[3s trajectory]
  W -. deployment needs .-> C[Controller / safety monitor]
```

```text
공유 backbone: Qwen2-VL-2B
  <Perception> 주변 agent·공간 관계
  <Prediction> 가까운 미래의 waypoint·방향
  <Visual>     VQGAN codebook에 속하는 미래 이미지 tokens
  <Think>      가정한 미래의 위험·충돌 가능성 평가
  <Action>     횡방향·종방향 maneuver
  <Answer>     0.5초 간격의 3초 trajectory
```

[원문] pretraining은 여러 camera viewpoint의 미래 생성을 학습하고, formulation은 선택한 camera/view의 다음 프레임을 다룹니다. 매 inference에 여섯 미래 영상을 모두 생성한다고 단정하지 않습니다.

### Section별 한국어 요약

| 원문 | 요약 | 비판적으로 읽을 질문 |
|---|---|---|
| 1 Introduction | VLA의 temporal foresight와 world model의 reflective reasoning을 연결 | “이해한다”를 어떤 metric으로 측정하는가? |
| 2 Related Work | VLA, world model, FSDrive와 비교 | 생성 뒤 reasoning이 실제 차별점인가? |
| 3.1–3.2 | 관찰·goal·trajectory·미래 이미지의 joint modeling과 refinement | 수정된 trajectory에도 이전 imagined future가 유효한가? |
| 3.3 | multi-view 조건부 next-visual-token pretraining | 장면 consistency와 위험 객체 보존은 같은가? |
| 3.4 | perception부터 final trajectory까지 구조화된 imitation | annotation 오류·미래 정보 leakage를 어떻게 통제하는가? |
| 3.5 | format·prediction·visual·action·trajectory reward로 GRPO | proxy reward가 보수적 정지만 유도하지 않는가? |
| 4 | nuScenes planning·generation·action 및 ablation | protocol·ego-state·resolution을 맞췄는가? |
| 5 / Appendix A | 결론, GRPO, kinematic prior, joint objective의 이론적 동기 | 표현력 증가가 일반화·안전 보증은 아님 |
| Appendix B | 데이터·학습·GPU 설정, resolution·model-size·mixed-task 비교 | 차량 compute에서 latency가 유지되는가? |

### 초보 연구자를 위한 직관

[해석용 가상 예시] 횡단보도 앞에서 현재 속도를 유지하는 short plan을 만들고, 그 계획대로 움직인 미래 장면을 그립니다. 그 장면에서 보행자와 경로가 겹친다면 감속 trajectory로 수정해야 합니다. 다만 생성기가 보행자를 지우거나 action head가 위험 tokens를 무시하면, 유창한 설명은 안전에 도움이 되지 않습니다.

## 6. Input → Reasoning → Action Grounding 분석

| 단계 | 입력 → 출력 | Language role | Action grounding | 대표 실패 |
|---|---|---|---|---|
| Observe | 6-camera RGB·kinematics·history·goal → context | 좌표·단위·목표 instruction | ego-centric 계획의 기준 설정 | timestamp·단위 오류 |
| Perceive | context → agent·도로 경계 서술 | scene grounding | 위험 객체를 계획 context에 연결 | 작은 보행자 누락 |
| Predict | context·history → short waypoint·방향 | 단기 motion 표현 | generation의 geometric prior | 잘못된 prior가 미래를 편향 |
| Imagine | 관찰·short plan → future tokens | 생성 요청·view 지정 | action-conditioned 미래 가설 | 객체 삭제·가짜 여유 공간 |
| Reflect | context·future → 위험 reasoning | 미래의 의미 해석 | 안전한 maneuver 선택 근거 | self-confirming hallucination |
| Plan | reasoning → maneuver·waypoints | symbolic intent와 수치 계획 연결 | trajectory가 실행 가능한 핵심 출력 | reasoning을 읽지 않는 action |
| Execute | waypoints → control | 원문 실험 밖 | controller·tracking·fallback 필요 | deadline miss·동역학 불일치 |

**Action grounding 점검 예시:** reasoning에는 “감속”이라고 쓰였는데 waypoint 간 이동량이 그대로라면 언어–행동 정렬 실패입니다. 같은 현재 관찰에서 위험 객체를 보존한 future와 삭제한 future를 번갈아 넣어 trajectory가 달라지는지 검사하면, 이미지가 장식인지 실제 의사결정 입력인지 진단할 수 있습니다. 이는 실험 제안이지 이번 실행 결과가 아닙니다.

## 7. Training recipe

| Stage | 목적·데이터 | 원문 설정 |
|---|---|---|
| Visual pretraining | 약 500k visual-generation samples; future-image token prediction | 30 epochs, AdamW, LR 5e-4, per-device batch 16 |
| SFT | 약 20k generation-reasoning samples와 multitask mixed training | 12 epochs, AdamW, LR 1e-4 |
| GRPO | SFT checkpoint에서 후보 sequence의 rule-based reward 비교 | 1 epoch, LR 1e-6, global batch 16, prompt당 8 candidates |

[원문 Appendix B.2] 학습은 8 A100 GPUs, inference는 4 A100 GPUs입니다. Gradient accumulation 2, cosine scheduler, warm-up ratio 0.1, KL coefficient 1e-2를 사용합니다. GPU 개수는 latency 수치가 아닙니다.

```mermaid
flowchart LR
  V[Visual pretraining: dynamics prior] --> S[SFT: structured driving knowledge]
  S --> R[GRPO: compare candidate outputs]
  RF[Format / short prediction / visual validity] --> R
  RA[Action F1 / trajectory and kinematics] --> R
  R --> M[VLA-World]
```

| Reward | 원문이 유도하는 것 | 안전성 해석의 한계 |
|---|---|---|
| Format | 필요한 tag와 순서 준수 | 형식 정답 ≠ 위험 판단 정답 |
| Prediction | 단기 예측 정확도·최종 trajectory와 consistency | 일관되게 잘못될 수 있음 |
| Visual | token 길이·codebook 유효성 | decodable image ≠ 보행자 보존 |
| Action | ground-truth maneuver F1 | 가능한 안전 행동이 하나만은 아님 |
| Trajectory | 위치 정확도·kinematic consistency | 로그 imitation ≠ 반응하는 환경의 안전 |

[해석] 여기서 RL은 offline prompt에 대한 후보 output 최적화입니다. CARLA나 실차에서 지속적으로 상호작용하는 online RL이라고 쓰지 않습니다. KL 제약 역시 reward hacking을 완전히 방지하는 보증이 아닙니다.

### Ablation: 효과의 존재와 원인의 증명은 다름

| Table 4 조건 | ST-P3 Avg. L2(m) |
|---|---:|
| Full | 0.30 |
| w/o pretraining | 0.57 |
| w/o SFT | 0.85 |
| w/o RL | 0.71 |
| w/o generation | 0.68 |
| w/o reasoning | 0.85 |

구성요소 제거로 결과가 나빠지지만, retraining ablation은 inference-time causal intervention과 다릅니다. 동일 backbone·데이터·compute budget의 no-future 대조군도 필요합니다. 원문은 많은 visual tokens가 gradient를 지배하는 문제도 논의합니다.

## 8. Dataset / Benchmark / Metric 분석

[원문] nuScenes는 1,000 scenes, scene당 약 20초와 6 cameras 등을 포함합니다. Appendix B는 28,130 train, 6,019 validation, 193,082 unlabeled samples를 기재합니다. Dataset에 LiDAR가 있다는 사실과 이 camera 기반 모델이 LiDAR를 입력으로 쓴다는 주장은 다릅니다.

| 평가 축 | 데이터·metric | 확인 결과 | 입증하지 않는 것 |
|---|---|---|---|
| Open-loop planning | nuScenes L2·collision | Table 1에서 ST-P3 / UniAD protocol 분리 | 반복 재계획·주변 agent 반응 |
| Future generation | nuScenes FID | VLA-World 9.8, FSDrive 10.1 | 물리 정확도·위험 객체 보존 |
| Maneuver | nuScenes F1 | forward 95.88, left 74.22, right 75.06 | 직접 제어 성공률 |
| Closed-loop environment | CARLA·Bench2Drive·실차 rollout | 해당 원문 결과 미보고 | 실주행 collision rate |
| Long-tail / OOD | 독립 분포·rare-event matrix | 충분한 별도 정량표 미확인 | 희귀 위험의 상한 |
| Deployment | GPU·latency | inference 4 A100; p99 profile 미확인 | edge 장치의 실시간 deadline |

### 동일 논문 내에서도 protocol·입력 조건을 분리

| 모델 | 추가 ego-state | ST-P3 Avg. L2(m) | ST-P3 Avg. collision(%) | UniAD Avg. L2(m) | UniAD Avg. collision(%) |
|---|---|---:|---:|---:|---:|
| FSDrive | 없음 | 0.53 | 0.17 | 0.96 | 0.40 |
| VLA-World | 없음 | 0.30 | 0.10 | 0.83 | 0.16 |
| FSDrive* | 있음 | 0.28 | 0.10 | 0.45 | 0.16 |
| VLA-World* | 있음 | 0.26 | 0.08 | 0.42 | 0.12 |

[비판] 저자는 전반적 우위를 강조하지만 개별 horizon까지 항상 우위는 아닙니다. 예를 들어 ego-state 사용 시 UniAD 3초 L2는 FSDrive* 0.77m, VLA-World* 0.80m입니다. 평균 개선과 모든 세부 metric의 개선을 구분해야 합니다.

UniAD는 각 시점의 metric, ST-P3/VAD는 앞선 시점들을 포함한 평균을 사용합니다. FID 비교도 resolution이 서로 다릅니다. VLA-World와 FSDrive는 모두 128×192지만 다른 baseline과 동일한 해상도 조건은 아닙니다.

### 개인 평가 matrix [제안]

| 실험 | 통제할 것 | 핵심 출력 |
|---|---|---|
| No-future / blank / shuffled future | context·sampling seed·예산 | trajectory 변화·안전 지표 |
| 위험 객체 삭제·추가 | 나머지 장면·geometry | 위험 정보에 대한 action 민감도 |
| Oracle future | 진단용만 사용 | 생성 오류와 action 사용 실패 분해 |
| Image vs occupancy vs latent | 동일 action head·compute | 효율–risk Pareto |
| Replanning rollout | controller·route·seed·반응 모델 | collision·progress·comfort·intervention |
| Latency stress | hardware·batch·camera 수 | p50/p95/p99·deadline miss |

Oracle future는 deployment 입력으로 쓰면 미래 정보 leakage입니다. 또한 NAVSIM의 로그 기반 simulator 평가를 모든 주변 agent가 반응하는 장기 closed-loop 주행과 동일시하지 않습니다.

## 9. 관련 논문 비교표

### 지정 네 편: 2026-12-29 Abstract 재확인

| 논문·버전 | Taxonomy / Input → Output | Language·action grounding | Training recipe | Dataset·평가 | Safety·long-tail·한계 |
|---|---|---|---|---|---|
| **SpanVLA v2** (10/7 갱신) | numerical VLA; 주행 context·history → trajectory | autoregressive reasoning → sparse-layer KV cache 조건의 flow-matching bridge | Negative–Recovery RFT, advantage correction; history 기반 action 초기화 | NAVSIM v1/v2, nuReasoning, nuReasoning-NR | 실패 회피·회복 학습; 완전 interactive rollout·latency 수치는 Abstract 미확인 |
| **OneDrive v1** | unified numerical VLA; visual/structured queries → text·detection·trajectory | 단일 causal decoder와 structured trajectory queries | heterogeneous multitask joint optimization; 세부 loss 미확인 | nuScenes open-loop, NAVSIM PDMS | backbone 공유·efficient mode; Abstract의 약 40% latency 감소는 절대 deadline 증거가 아님 |
| **ExploreVLA v2** | world-model-enhanced numerical VLA; context → trajectory·future RGB/depth | understanding/generation과 action을 결합; 언어 prompt 세부 미확인 | dense generation supervision + safety-gated uncertainty reward + GRPO | NAVSIM·nuScenes; Abstract PDMS 93.7 / EPDMS 88.8 | novelty 기반 탐색; uncertainty가 유용한 novelty인지 모델 오류인지 분리 필요 |
| **UniDriveVLA v1** | unified VLA; scene context → understanding·perception·planning | 세 expert를 masked joint attention으로 연결 | sparse perception + 3-stage progressive training | nuScenes open-loop·Bench2Drive closed-loop | 공간·semantic 충돌 완화; 실차 안전·latency·loss 세부는 Abstract 미확인 |

**SpanVLA 갱신 주의:** 이번에 확인한 제목은 *Learning from Negative-Recovery Samples with Fast Action Bridging for Vision-Language-Action Model*입니다. nuReasoning-NR은 36K reasoning-intensive scenes에 3K suboptimal 및 3K expert recovery trajectories를 포함한다고 보고합니다. 이전 노트의 mReasoning 설명을 현재 버전에 그대로 옮기면 안 됩니다. 버전 간 정확한 변경 이력 전체는 이번에 비교하지 않았습니다.

### 최신 검색 범위와 변화

조회: 2026-12-29, arXiv API `all:"vision-language-action" AND all:"driving"`, `submittedDate` 내림차순 상위 12건. 검색 결과는 12/17–12/24 제출 논문이며, 전체 2026년 문헌을 포괄하는 systematic review는 아닙니다. WorldBench 페이지·README는 각각 October 16 갱신을 표기하지만 README에 더 나중 ID도 존재하므로, freshness 판정은 README footer가 아니라 개별 arXiv metadata에 근거했습니다.

| 최신 후보 | Taxonomy / Input → Output | Language·grounding | Training | Dataset·평가 | Safety / 미확인 |
|---|---|---|---|---|---|
| **RAWD / Knowing Is Not Doing** (2612.36909, 12/22) | representation transfer; 기존 VLA scene/hazard tokens → trajectory | action expert가 자체 예측 위험 tokens를 활용하도록 attention 유도 | hazard attention을 높인 teacher → self-distilled student | Qwen-Drive·DriveVLA-W0; NAVSIM·nuReasoning, held-out AlpaSim closed-loop | 추가 inference 비용 없이 collision 감소 보고; model-specific 효과·학습 세부는 본문 후속 확인 |
| **RT-Glance** (2612.35707, 12/21) | VLA adaptive inference; 이전 trajectory·새 frames·cached tokens → 기존 planner action | 이전 trajectory의 camera corridor로 processing 위치 선택; 새 language reasoning recipe는 아님 | learned token scorer; 구체 학습 objective Abstract 미확인 | Alpamayo 2B–10B, H100·Jetson AGX Thor; 평가 benchmark 이름·closed-loop 구성 미확인 | token age 상한·저속 full refresh; corridor 밖 갑작스러운 위험 검증 필요 |
| **TestDrive** (2612.41273, 12/24) | policy가 아닌 verification agent; 질문·조건·simulation outcomes → behavioral answer | LLM prior를 action-level correction으로 갱신; 대상 policy는 SimLingo·ORION | session 간 correction memory; policy 학습과 구분 | B2D-VerQA-192·CVC-VerQA-50, 독립 closed-loop reference | 제한 예산 검증; 정답률 개선은 차량 안전 인증이 아님 |
| **PAIR** (2612.40282, 12/24) | latent-reasoning VLA; ego·future latent world → interaction tokens → plan | Stable/Conflict/Fade routing으로 planner-facing 표현 형성 | 학습 objective 세부 Abstract 미확인 | nuScenes·NAVSIM V2, paired bootstrap | progress 이득과 safety·comfort trade-off; aggregate score의 일괄 개선 아님 |

[원문] RAWD는 NAVSIM에서 두 모델의 collision을 각각 29%·27% 줄였다고 보고하고, held-out AlpaSim에서 TTC infractions 감소도 보고합니다. 서로 다른 benchmark의 수치를 같은 단위처럼 합치지 않습니다.

[원문] RT-Glance는 H100에서 약 81ms/step, 100ms deadline을 99% steps에서 충족한다고 보고합니다. 이 수치를 VLA-World의 runtime으로 옮기거나 모든 위험 장면의 deadline 보장이라고 쓰면 안 됩니다.

추가 발견 후보는 ORIGIN-0, ReTranDrive, Driving-OPD, PhiDrive, REnF, R²-VLA, DriveTutor, open-loop/closed-loop corruption 비교 연구입니다. 이번 연구 map은 world-model 활용과 직접 연결되는 위 네 편을 우선 분석했습니다. ORIGIN-0처럼 language가 핵심 입력인지 불명확한 action-centric latent model은 제목 검색에 걸려도 자동으로 VLA로 분류하지 않습니다.

## 10. 강점과 한계

### 강점

- 생성–추론–계획을 한 sequence로 연결하여 중간 표현을 검사할 수 있습니다.
- pretraining·SFT cold start·RL의 역할을 나누고 component ablation을 제공합니다.
- planning만 아니라 generation과 maneuver도 함께 평가합니다.
- short-term kinematic prior가 generation을 ego motion과 연결합니다.

### 한계

1. **Self-confirming hallucination:** 위험 객체가 미래에서 사라지면 reflection이 잘못된 판단을 강화할 수 있습니다.
2. **Knowing–doing gap:** 위험을 표현했더라도 action expert가 읽지 않을 수 있습니다. RAWD는 다른 VLA들에서 이 문제를 보여주므로 VLA-World에도 별도 검증 질문을 던질 근거가 됩니다.
3. **Plan–future 불일치:** initial plan으로 만든 미래가 refined plan에도 맞는지 다시 확인해야 합니다.
4. **Horizon mismatch:** 0.5초 미래 한 프레임이 3초 interaction을 충분히 설명하는지 불명확합니다.
5. **Proxy reward:** token 유효성·F1·로그 trajectory 정확도는 deployment safety specification이 아닙니다.
6. **Evaluation gap:** open-loop 평균 지표로 장기 interactive 안전·OOD robustness를 보장할 수 없습니다.
7. **Runtime gap:** 생성 token이 늘면 latency·메모리·gradient competition이 악화됩니다.
8. **이론 해석:** joint factorization과 ELBO 설명은 설계 동기입니다. 직접 marginal policy 학습이 본질적으로 항상 열등하거나 joint model이 반드시 더 안전하다는 일반 정리로 읽지 않습니다.

### Open problems 5개 [제안]

| # | 문제 | 검증 가능한 가설 | 최소 실험·실패 기준 |
|---|---|---|---|
| 1 | Future representation의 action utility | pixel fidelity보다 위험 객체 보존이 action 개선을 더 잘 예측 | future 교체·agent 삭제; 안전 변화와 연결되지 않으면 가설 기각 |
| 2 | Knowing–doing alignment | hazard token 활용을 높이면 risk-aware trajectory가 증가 | attention 유도·counterfactual reasoning; 설명만 바뀌면 실패 |
| 3 | Hallucination-aware fallback | calibrated uncertainty가 위험 장면의 잘못된 imagination 사용을 줄임 | OOD·occlusion; collision뿐 아니라 progress·과잉 정지도 보고 |
| 4 | Sequential plan–world consistency | scene 변화로 정당화되지 않는 plan oscillation만 억제하면 comfort와 safety가 함께 개선 | 연속 재계획; 긴급 제동까지 억제하면 실패 |
| 5 | Budgeted deployment and verification | selective compute와 adaptive test allocation이 같은 예산의 위험 발견·deadline 충족을 개선 | 전체 latency 분포·route/seed 반복·검증 calibration; 평균만 좋으면 불충분 |

## 11. 실전 학습 포인트

### 개인 research map

```mermaid
flowchart TD
  Q[목표: Future knowledge becomes safe action] --> A[Future representation]
  Q --> B[Action use and causality]
  Q --> C[Temporal coherence]
  Q --> D[Deployment and verification]
  A --> A1[VLA-World / ExploreVLA]
  A --> A2[Drive-WM / OccWorld]
  B --> B1[RAWD / hazard attention]
  B --> B2[SpanVLA / negative recovery]
  C --> C1[ReTranDrive / plan transitions]
  C --> C2[PAIR / future interactions]
  D --> D1[RT-Glance / selective compute]
  D --> D2[TestDrive / budgeted tests]
  A1 --> E[첫 실험: future intervention + hazard response]
  B1 --> E
  E --> F[동일 protocol로 open-loop 진단]
  F --> G[반복 seed의 closed-loop 검증]
  G --> H[latency / progress / safety Pareto]
```

**추천 개인 방향:** 대형 world model을 새로 pretrain하기 전에, 공개 policy의 intermediate future/hazard 정보를 바꾸었을 때 action이 실제로 반응하는지 보는 작은 평가 도구부터 만듭니다. 사용자 hardware와 연구 예산은 이번 실행에서 확인하지 않았으므로 자원 배정이 아닌 제안입니다.

### 작은 재현 실험 설계 [제안]

1. 보행자·합류·교차로를 scenario-disjoint split으로 구성합니다.
2. 현재 관찰은 고정하고 future를 original / blank / shuffled / hazard-deleted로 바꿉니다.
3. 같은 seed·sampling·token budget에서 trajectory를 비교합니다.
4. hazard 보존, 최소 거리, collision/TTC, progress, comfort, latency를 함께 기록합니다.
5. oracle future는 진단용으로만 넣어 generation error와 action-use error를 나눕니다.
6. 가능한 simulator에서 route별 여러 seed로 재검증하고 uncertainty 또는 hazard attention 개입을 비교합니다.
7. 통계가 부족하면 “차이가 없다”가 아니라 “현재 반복 수로 차이를 분해하지 못했다”고 기록합니다.

```text
제안 record schema (이번 실행에서 실험 데이터를 생성한 것은 아님)
scenario_id, split, seed, observation_timestamp,
future_intervention, reasoning_intervention, hazard_preserved,
trajectory, minimum_distance, collision, ttc_violation,
progress, comfort, latency_ms, deadline_miss
```

### 읽을 논문 20개 우선순위

**Backlog이지 20편 모두 상세 분석 완료 목록은 아닙니다.** 상세 분석은 VLA-World, 지정 네 편과 최신 네 편은 Abstract skim입니다. ReTranDrive·마지막 corruption 연구도 최신 API Abstract를 확인했으며 나머지 기초 논문은 curriculum·기존 노트·현재 awesome list에 근거한 후속 읽기입니다.

| 순위 | 논문 | 읽을 이유·필수 산출물 |
|---:|---|---|
| 1 | [VLA-World](https://arxiv.org/abs/2604.09059) | imagination→reflection→trajectory map |
| 2 | [Knowing Is Not Doing / RAWD](https://arxiv.org/abs/2612.36909) | hazard knowledge와 action-use 진단표 |
| 3 | [SpanVLA v2](https://arxiv.org/abs/2604.19710) | negative/recovery 비대칭 supervision·flow bridge |
| 4 | [ExploreVLA](https://arxiv.org/abs/2604.02714) | world-model uncertainty와 safety gate |
| 5 | [RT-Glance](https://arxiv.org/abs/2612.35707) | token staleness·p99 latency·위험 camera 누락 |
| 6 | [TestDrive](https://arxiv.org/abs/2612.41273) | simulation budget과 verification QA calibration |
| 7 | [ReTranDrive](https://arxiv.org/abs/2612.38559) | 연속 plan transition과 credit assignment |
| 8 | [PAIR](https://arxiv.org/abs/2612.40282) | interaction 표현과 progress/safety trade-off |
| 9 | [UniDriveVLA](https://arxiv.org/abs/2604.02190) | expert 분리·Bench2Drive evaluation |
| 10 | [OneDrive](https://arxiv.org/abs/2604.17915) | structured queries와 공유 causal attention |
| 11 | [Measuring the Model, Not the Drive](https://arxiv.org/abs/2612.29585) | open-loop 민감도와 closed-loop 통계 검정력 구분 |
| 12 | [AutoVLA](https://arxiv.org/abs/2506.13757) | adaptive reasoning·RL·compute trade-off |
| 13 | [OpenDriveVLA](https://arxiv.org/abs/2503.23463) | 공개 numerical VLA baseline |
| 14 | [FSDrive](https://arxiv.org/abs/2505.17685) | visual CoT와 reflection 추가 효과 분리 |
| 15 | [Drive-WM](https://arxiv.org/abs/2311.17918) | multiview world-model planning interface |
| 16 | [OccWorld](https://arxiv.org/abs/2311.16038) | pixel future와 occupancy future 비교 |
| 17 | [LMDrive](https://arxiv.org/abs/2312.07488) | language instruction의 closed-loop 평가 |
| 18 | [DriveVLM](https://arxiv.org/abs/2402.12289) | slow reasoning–fast planner 책임 분리 |
| 19 | [DriveBench](https://arxiv.org/abs/2501.04003) | VLM reliability·data·metric 맹점 |
| 20 | [UniAD](https://arxiv.org/abs/2212.10156) | planning-oriented 기본기·평가 protocol |

### 읽기 완료 기준

- input → intermediate representation → executable output을 직접 그립니다.
- language 역할을 instruction / reasoning / explanation / supervision으로 구분합니다.
- training data·split·ego-state·hardware·evaluation protocol을 별도 기록합니다.
- 대표 failure mode와 그것을 드러낼 intervention 하나를 적습니다.
- score 하나로 논문을 순위화하지 않고 safety·progress·comfort·latency를 함께 봅니다.

## 12. 다음 주 질문

12주 순환 완료 후 `next_week`는 지시대로 **1**로 돌아갑니다. 다음 주 주제는 **VLA for AD 지형도와 taxonomy**, 중심 source는 *Vision-Language-Action Models for Autonomous Driving: Past, Present, and Future*입니다. 이번 실행은 기존 주간 작업만 수행하며 새 스케줄을 만들지 않습니다.

1. World-model-enhanced VLA를 representation과 실행 책임의 두 축으로 어떻게 분류할까요?
2. RAWD 같은 teacher/student 개입과 직접 language-conditioned action generation은 어떻게 구별할까요?
3. ORIGIN-0 같은 action-centric latent model은 VA/VLA 구분에서 어떤 language evidence가 필요할까요?
4. NAVSIM, Bench2Drive, AlpaSim, 실차 평가를 어느 수준까지 비교할 수 있을까요?
5. 평균 성능이 좋아도 closed-loop 통계 검정력과 p99 deadline이 부족하면 어떤 주장을 보류해야 할까요?

## 13. 참고 링크

### 상세 읽기
- VLA-World Abstract: https://arxiv.org/abs/2604.09059
- 읽은 HTML 본문·부록: https://arxiv.org/html/2604.09059v1
- PDF 링크(별도 전체 추출·줄별 번역하지 않음): https://arxiv.org/pdf/2604.09059
- 확인한 공식 project: https://vlaworld.github.io

### 지정 skim 및 버전
- SpanVLA v2: https://arxiv.org/abs/2604.19710v2
- OneDrive v1: https://arxiv.org/abs/2604.17915v1
- ExploreVLA v2: https://arxiv.org/abs/2604.02714v2
- UniDriveVLA v1: https://arxiv.org/abs/2604.02190v1
- 실제 API: https://export.arxiv.org/api/query?id_list=2604.19710,2604.17915,2604.02714,2604.02190

### 최신 논문·검색
- RAWD: https://arxiv.org/abs/2612.36909
- RT-Glance: https://arxiv.org/abs/2612.35707
- TestDrive: https://arxiv.org/abs/2612.41273
- PAIR: https://arxiv.org/abs/2612.40282
- ReTranDrive: https://arxiv.org/abs/2612.38559
- Open/closed-loop corruption 비교: https://arxiv.org/abs/2612.29585
- 실제 최신 검색: https://export.arxiv.org/api/query?search_query=all:%22vision-language-action%22+AND+all:%22driving%22&sortBy=submittedDate&sortOrder=descending&max_results=12

### Taxonomy anchors
- https://worldbench.github.io/vla4ad
- https://github.com/worldbench/awesome-vla-for-ad
- 조회한 README: https://raw.githubusercontent.com/worldbench/awesome-vla-for-ad/main/README.md
- 다음 주 survey: https://arxiv.org/abs/2512.16760

조회 기준일: 2026-12-29. 원문 저자 보고와 개인 해석·실험 제안을 구분했으며, 모델 학습·주행 실험의 독립 재현은 수행하지 않았습니다.
