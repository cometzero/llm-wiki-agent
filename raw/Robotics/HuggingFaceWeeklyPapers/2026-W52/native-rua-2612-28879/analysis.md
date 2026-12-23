---
title: "Native-RUA 분석: Geometry·Event·Memory를 연결하는 Robot-Use Agent"
source_url: https://arxiv.org/html/2612.28879v1
hf_url: https://huggingface.co/papers/2612.28879
arxiv_id: "2612.28879"
arxiv_url: https://arxiv.org/abs/2612.28879v1
pdf_url: https://arxiv.org/pdf/2612.28879v1
week: 2026-W52
ingested_at_kst: 2026-12-23
selected_reason: "당주 신규 VLM/VLA 관련 후보; 3D action grounding과 closed-loop 실행·memory contract를 함께 분석"
---

# Native-RUA 분석

## 1. 한 문장 결론

**2D semantic localization·object-relative skill은 학습하고, metric geometry는 계산하며, contact event에서 실행과 memory를 갱신하는 code-generating VLM**입니다. Action head만 바꾼 VLA가 아니라 decision interface와 학습 단위를 함께 바꾼 연구입니다.

## 2. 문제와 기여

- **공간 entanglement**: image-to-action 학습이 appearance·camera geometry·scene placement를 한 weight에 섞습니다. 2D point→calibrated 3D anchor→relative offset으로 분리합니다.
- **시간 granularity**: step마다 VLM을 부르면 느리고 context가 커지며, 긴 script를 무조건 실행하면 실패 후에도 계속 움직입니다. Event-bounded subgoal을 한 cell로 표현합니다.
- **Memory freshness**: token을 더 남기는 것보다 좌표가 언제 측정됐고 어떤 event로 stale해졌는지 관리하는 것이 중요합니다.
- **Training**: 실패 evidence를 context에 남기되 failed action imitation을 mask하고, digit-aware SFT와 guarded GRPO·consolidation을 결합합니다.

## 3. Architecture / input→output

```mermaid
flowchart LR
 RGB[Calibrated RGB + robot state] --> VLM[Qwen3.5-9B VLM]
 H[Instruction + bounded history] --> VLM
 VLM --> Code[Reasoning + Python subgoal]
 Code --> Geo[2D pointing + analytic 3D geometry]
 Geo --> Anchor[Object-relative waypoint]
 Anchor --> Guard[Guarded motion and gripper primitives]
 Guard --> Event[Completion / contact / slip]
 Event --> Receipt[Fresh views + structured receipts]
 Receipt --> Memory[State-version archive + persistent variables]
 Memory --> H
```

| 구성 | 역할 | 의존 조건 |
|---|---|---|
| RGB | 2D visual evidence | calibration·visibility·synchronization |
| VLM | semantic pointing·plan·offset·recovery | pretrained prior와 post-training |
| Geometry | metric anchor 계산 | correct correspondence·intrinsic/extrinsic |
| Python | conditional multi-step subgoal | sandbox와 primitive contract |
| Controller | low-level feedback·guard | contact/holding detection·reachability |
| Memory | variable와 fresh evidence 구분 | object change attribution·version policy |

Output은 text-only action label도, 직접 motor torque도 아닙니다. Python code가 metric waypoint·gripper command를 실행하는 **executable intermediate representation**입니다. End-to-end라는 표현도 controller와 calibration까지 neural weight로 대체한다는 뜻은 아닙니다.

## 4. Language role과 taxonomy

Language는 instruction 이해, online diagnosis, code synthesis와 control flow를 담당합니다. Native-RUA는 AD survey의 numerical action/explicit action guidance와 연결되지만 원래 실험은 manipulation입니다. Worldbench taxonomy의 AD model로 직접 편입하거나 E2E driving 성능으로 해석하지 않습니다.

- VLA action chunk: fixed-horizon numerical output.
- WAM: future visual dynamics와 action을 결합.
- Native-RUA: calibrated primitive를 조합한 event-bounded code, feedback receipt를 다음 reasoning에 condition.

기존 corpus의 ScaleVLA가 frozen frontier feature의 transfer, ODE Policy가 physical-time action dynamics, ReWAM이 representation/action consistency를 다뤘다면, 여기서는 **model–runtime contract와 decision granularity**가 중심입니다. 이 비교는 설계 축을 연결하는 해석이지 공통 benchmark 재실험 결과가 아닙니다.

## 5. Training recipe와 data

1. Shared CPT: cross-benchmark robot code + 127k embodied-relevant VQA.
2. Benchmark별 SFT: ViT freeze, visual projector·language backbone update. Recovery mask CE + digit Wasserstein loss.
3. Online multi-turn GRPO: mixed pass/fail group, early negative exemption, negative-gradient cap·KL·SFT anchor.
4. Newly solved concise trajectory를 SFT pool에 넣고 consolidation, 다음 reference로 반복.

RoboDojo/RoboTwin은 clean training protocol, LIBERO만 standard asset perturbation을 사용합니다. Stage 2–3 weights는 benchmark별입니다. One unified checkpoint·unlimited zero-shot generality를 입증하지 않습니다.

## 6. 평가 matrix와 저자 보고

| Evidence | 결과 | 정확한 해석 |
|---|---|---|
| RoboDojo | 51.3% SR, 59.8 Score | 42-task 6,300-episode post-training 평가 |
| RoboTwin | clean 70.8 / rand 55.6 / mean 63.2 | clean-only 학습, 외부 perception 없는 RGB |
| LIBERO series | 95.8 / 74.2 / 83.3, mean 84.4 | 세 benchmark equal mean, pooled episode SR 아님 |
| Single RTX 5090 FP4/FP8 | 0.75s/call, 1,009.7tok/s | 별도 1,200-episode SR 92.8%와 짝지어야 함 |
| Actual dual-arm robot | drawing·covering·pen capping·board play | qualitative demonstration, multi-trial success rate 아님 |

모든 simulation 결과는 action 후 관측을 갱신하는 closed-loop manipulation입니다. Reasoning 중 simulation physics가 pause하므로 fully asynchronous physical-time deployment와 다릅니다. Open-loop trajectory error benchmark나 autonomous-driving CARLA/nuPlan evaluation이 아닙니다.

**SOTA 범위:** Main table의 특정 protocol·modality에서 우수합니다. RoboDojo Memory, standard LIBERO, LIBERO-Plus는 더 높은 baseline이 있으며 RGB-D randomized RoboTwin도 더 높은 framework가 있습니다. 논문은 일부 proprietary aggregate-only·rule-deviating leaderboard를 따로 설명합니다. 이를 무조건적 전체 최고로 일반화하지 않습니다.

## 7. Ablation에서 믿을 수 있는 것과 아닌 것

- Same-runtime inference ablation은 event re-observation·sandbox persistence·context projection을 제거했을 때 long-horizon이 약해짐을 뒷받침합니다.
- Coordinate-grid/3D와 absolute/relative trajectory ablation은 geometric factorization의 유용성을 보입니다.
- CPT는 aggregate를 항상 개선하지 않습니다. No-CPT와 full SFT aggregate가 모두 75.2인 조건에서도 OOD axis 차이는 있습니다.
- Negative guardrail 없는 GRPO가 악화되는 사례는 episode-level reward의 credit assignment 문제를 보여 줍니다. 모든 robot RL에서 동일 guardrail이 최적이라는 증거는 아닙니다.
- 작은 996-scored-episode ablation, 1,066 telemetry trial, full main evaluation은 분모가 다릅니다. Figure 10의 83.9와 main 84.4를 섞지 않습니다.

## 8. Safety·latency·deployment

### 장점

- Known geometry를 network가 다시 학습하지 않아 coordinate prediction의 부담을 줄입니다.
- Receipt에 실패 종류와 budget을 구조화해 recovery decision을 관측과 연결합니다.
- State version은 가려진 정적 target과 움직여 stale해진 target을 구분하는 출발점입니다.
- Low-precision serving과 speculation을 분리해 latency/quality trade-off를 제시합니다.

### 미해결 위험

- Camera drift·wrong correspondence·near-parallel ray·occlusion이 anchor를 오염시킬 수 있습니다.
- Contact-expected flag와 force limit의 구현 오류는 실제 damage로 이어질 수 있습니다. Runtime guard는 formal safety proof가 아닙니다.
- Generated code에는 syntax validity 외에 motion workspace·API allowlist·resource·termination·human zone 제약이 필요합니다. 이는 배포 제안이며 원문에 대한 완전한 구현 검증이 아닙니다.
- Static anchor도 외력이 바꾸면 stale합니다. Object별 change detection 없이 global version만 두면 과도한 invalidate 또는 unsafe reuse가 생길 수 있습니다.
- Rigid anchor·autoregressive call은 fast dynamics와 deformable object에 제한됩니다.
- 0.75s model call을 high-frequency robot control rate로 광고하면 안 됩니다. NPU 측정, 차량 real-time reaction, end-to-end worst-case latency는 없습니다.

## 9. 찬호님 관심 주제에 주는 연구 질문

1. AD의 lane·map·object track도 semantic inference와 known geometry를 분리할 수 있을까요? 가능성을 탐구할 수 있으나 dynamic actor prediction은 triangulation으로 대체되지 않습니다.
2. Slow VLM을 event-triggered planner로 둘 때 어떤 event가 mandatory refresh여야 할까요? Contact 대신 occlusion·route change·uncertainty spike를 검토하되 차량 safety layer는 독립적으로 유지해야 합니다.
3. Memory를 token count가 아니라 **evidence timestamp·state version·validity condition**으로 평가하면 어떨까요?
4. NPU에서는 model decode뿐 아니라 camera readout→geometry→controller receipt의 전체 p50/p95/p99 latency와 numerical precision을 측정해야 합니다. 본 논문은 그 수치를 제공하지 않습니다.

## 10. 검증 경계

원문·HF·arXiv license·bibliography와 표를 확인했습니다. PNG/SVG asset 검증 및 learning 문서의 교육용 code 실행은 repository artifact correctness 검증입니다. 정책 training, simulator rollout, real hardware, benchmark success·safety는 재현하지 않았습니다.

원문: https://arxiv.org/html/2612.28879v1 . 관련 taxonomy: https://worldbench.github.io/vla4ad 및 https://github.com/worldbench/awesome-vla-for-ad .
