# Week 08. Dual-System VLA — 느린 추론과 빠른 주행을 연결하는 DriveVLM

- 학습일: 2026-12-01 (Asia/Seoul)
- 주차: 8 / 12
- 집중 논문: **DriveVLM: The Convergence of Autonomous Driving and Large Vision-Language Models**
- 저자: Xiaoyu Tian, Junru Gu, Bailin Li 외 / Tsinghua University · Li Auto
- 원문: https://arxiv.org/abs/2402.12289
- 실제 읽은 본문: https://arxiv.org/html/2402.12289v5 (2024-06-25 버전)
- taxonomy: Dual-System VLA / Explicit Action Guidance; DriveVLM 단독은 Numerical Action Generator 성격도 가짐
- 읽기 모드: DriveVLM 본문 §1–7·실험표·부록의 학습 관련 부분 집중 읽기, LeapAD·Senna·DualAD 방법/실험/한계 부분 skim
- 근거 범위: arXiv HTML에서 본문과 표를 읽었으며, PDF 전체 행별 번역이나 모델 재현 실행은 수행하지 않았습니다. 본문의 한국어 Abstract는 원문 번역이고, 그 밖의 해설·설계 제안은 독립적으로 작성했습니다. 표의 수치는 원문 보고값이며 직접 재실험한 결과가 아닙니다.

## 1. 이번 주 한 문장 결론

**VLM에게 모든 trajectory와 제어를 실시간으로 맡기기보다, 복잡한 장면을 해석하는 느린 시스템의 출력을 빠른 planner에 연결하되, 그 연결부의 시간·좌표·제약·실패 처리를 명시해야 합니다.**

이번 주의 핵심 질문은 “추론이 얼마나 똑똑한가?”보다 **“추론 결과가 지금 이 차량의 실행 가능한 행동을 어떻게 바꾸는가?”**입니다.

| 세 가지 구분 | 혼동하기 쉬운 생각 | 실제 확인할 것 |
|---|---|---|
| 설명 vs action grounding | 설명이 맞으면 주행도 안전하다 | 설명 → meta-action → trajectory → control 연결 |
| 느린 추론 vs 빠른 실행 | 모델 두 개면 안전하다 | 비동기 처리, 오래된 출력 거부, 충돌 제약 |
| open-loop vs closed-loop | nuScenes collision 수치가 낮으면 실도로 안전하다 | 행동으로 바뀐 관측·상호작용·복구 성능 |

## 2. 논문 제목·Abstract 한국어 번역

### 제목

**DriveVLM: 자율주행과 대규모 Vision-Language Model의 융합**

### Abstract 번역

도시 환경에서 자율주행이 마주하는 주요 난관 중 하나는 까다로운 도로 조건이나 미묘한 사람의 행동처럼 복잡하고 long-tail에 해당하는 상황을 이해하는 것입니다. 저자들은 장면 이해와 planning 능력을 향상하기 위해 Vision-Language Model(VLM)을 활용하는 자율주행 시스템 DriveVLM을 제안합니다. DriveVLM은 장면 설명(scene description), 장면 분석(scene analysis), 계층적 planning(hierarchical planning)을 위한 추론 모듈을 독특한 방식으로 결합합니다.

또한 VLM의 공간 추론 한계와 높은 연산 요구량을 고려하여, DriveVLM의 강점과 기존 자율주행 pipeline의 강점을 결합하는 hybrid 시스템 DriveVLM-Dual을 제안합니다. nuScenes와 자체 SUP-AD 데이터셋에서 수행한 실험은 DriveVLM과 DriveVLM-Dual이 복잡하고 예측하기 어려운 주행 조건을 다루는 데 효과적임을 보여줍니다. 마지막으로 DriveVLM-Dual을 양산 차량에 배치하여 실제 자율주행 환경에서의 효과를 확인합니다.

> 해석 주의: 마지막 문장은 저자의 실차 배치 주장입니다. 제한된 실차 demonstration을 모든 ODD에서의 안전성 입증으로 확대하면 안 됩니다. ODD는 시스템이 작동하도록 설계된 운행 조건 범위입니다.

## 3. 핵심 기여 3~5개

원문이 제시하는 세 가지 기여를 한국어로 옮기면 다음과 같습니다.

1. **VLM 기반 장면 이해·planning과 hybrid 시스템 제안.** DriveVLM으로 복잡한 장면을 이해하고, 기존 자율주행 pipeline과 결합한 DriveVLM-Dual로 공간 추론과 실시간 planning 능력을 보완합니다.
2. **SUP-AD 데이터 구축 pipeline과 평가법 제안.** long-tail 장면을 수집하고 장면 설명·분석·planning을 annotation하는 절차와 평가 지표를 제시합니다.
3. **양산 차량 배치와 추론 가속 전략 검토.** 실제 차량에 dual system을 배치하고 VLM을 차량에서 실행하기 위한 여러 가속 전략을 시험합니다.

학습 관점에서 가장 중요한 구현 포인트는 **언어가 그럴듯한 설명으로 끝나지 않고, 저주파 trajectory라는 명시적인 interface를 거쳐 고주파 planner에 들어간다**는 점입니다.

### 논문 절별 읽기 지도

| 원문 절 | 한국어 요약 | 읽을 때 던질 질문 |
|---|---|---|
| §1 Introduction | 기존 3D perception·prediction·planning이 놓치는 희귀 객체와 의도 수준의 상호작용을 문제로 설정 | 객체 검출 성공과 상황 이해 성공은 같은가? |
| §2 Related Works | VLM, learning-based planning, driving caption 데이터를 연결 | 단순 caption 데이터가 안전 중요 장면을 충분히 포함하는가? |
| §3 DriveVLM | description → analysis → hierarchical planning; Dual에서 3D 정보와 빠른 planner 추가 | 중간 추론을 제거하면 무엇이 나빠지는가? |
| §4 Task and Dataset | SUP task 정의, CLIP 기반 mining, 행동 변화 전 keyframe, 사람 annotation | 정답 작성자가 본 미래 정보가 모델 입력에 새지 않는가? |
| §5 Experiments | SUP-AD의 의미 이해 점수와 nuScenes의 trajectory 지표를 따로 평가 | 텍스트 점수와 실제 action 개선을 분리했는가? |
| §6 Onboard Deployment | 두 OrinX에 느린 VLM과 빠른 주행 시스템을 나누어 배치·가속 | 평균 latency 외 tail latency와 deadline miss는? |
| §7 Conclusion | VLM과 기존 stack의 상호 보완 가능성 정리 | 범용 안전성 보장과는 무엇이 다른가? |
| Appendix A/B | 시나리오 분포, meta-action annotation, GPT-4/동적 계획법 평가 | 의미적 동등성이 물리적으로도 안전한 동등성인가? |

## 4. VLA for AD taxonomy 위치

```mermaid
flowchart TD
    A[Vision 기반 주행] --> VA[VA: language 없이 action]
    A --> VLA[VLA: vision + language + action]
    VLA --> N[Numerical Action Generator]
    VLA --> E[Explicit Action Guidance]
    VLA --> T[Implicit Representation Transfer]
    N --> D[DriveVLM 단독: waypoint를 token으로 생성]
    E --> DD[DriveVLM-Dual: reference trajectory로 planner 안내]
    E --> S[Senna: meta-action으로 E2E planner 조건화]
    E --> L[LeapAD: dual-process decision + executor]
    E --> U[DualAD: 구조화 상태의 LLM 추론으로 속도 조정]
```

- **End-to-End VLA**: vision/language에서 수치 action을 직접 예측하는 연결에 초점이 있습니다. 모듈이 전혀 없다는 뜻은 아닙니다.
- **Dual-System VLA**: 추론과 실행의 책임·시간 스케일을 분리합니다. 모든 모듈을 공동 학습했다는 뜻도, 느린 시스템이 매번 호출된다는 뜻도 아닙니다.
- **DriveVLM과 DriveVLM-Dual을 구분**해야 합니다. 전자는 autoregressive waypoint를 생성하고, 후자는 이를 기존 planner의 추가 입력으로 사용합니다.
- **DualAD의 경계 사례**: 원시 영상을 직접 읽는 VLM이 아니라 구조화된 상태를 text encoder로 바꿔 LLM에 줍니다. 기능적으로 explicit guidance 계열과 비교할 수 있지만, raw-image VLA와 동일한 perception 조건은 아닙니다.
- 이번 논문의 핵심은 **world model이 아니라 scene reasoning과 planning의 결합**입니다. 미래 영상·occupancy rollout을 생성하는 모델로 읽으면 안 됩니다.

## 5. Architecture / pipeline 시각화

### 5.1 원문 기반 구조

```mermaid
flowchart LR
    I[카메라 image sequence] --> V[Vision Encoder + Adapter + LLM]
    V --> SD[Scene Description\n환경 + critical object의 2D box]
    SD --> SA[Scene Analysis\n속성·운동·특이 행동·ego 영향]
    P[3D perception] --> M[2D projection + category/aIoU matching]
    SD --> M
    M --> SA
    R[Route + ego pose + velocity] --> HP[Hierarchical Planning]
    SA --> HP
    HP --> A[Meta-action sequence]
    A --> B[Decision description\naction + subject + duration]
    B --> WS[Low-frequency waypoints: W_slow]
    WS --> FP[Fast Planner\nreference / initial solution / query]
    F[최신 perception·planner feature] --> FP
    FP --> WF[Refined trajectory: W_fast]
    WF --> C[차량 실행 계층]
```

마지막 차량 실행 계층은 trajectory가 실제 움직임이 되기 위한 개념적 표시입니다. 원문이 모든 actuator-level interface를 상세 공개했다는 뜻은 아닙니다.

**3D grounding의 세부 포인트**

1. VLM은 critical object의 종류와 대략적인 2D box를 출력합니다.
2. 기존 3D detector의 box를 영상에 투영합니다.
3. category 일치와 approximate IoU 조건으로 대응시킵니다.
4. matched object에는 3D 중심·방향·과거 trajectory를 prompt로 제공합니다.
5. unmatched object는 이미지 유래 language token으로 분석합니다. 이는 희귀 객체를 버리지 않는 장점이지만, 그 객체의 정확한 metric geometry가 자동으로 해결된다는 뜻은 아닙니다.

원문의 aIoU 분모는 **투영된 2D box 면적**입니다. 일반적인 intersection-over-union과 동일한 식으로 구현하면 안 됩니다.

### 5.2 slow-fast 연결의 정확한 의미

원문 §3.5의 핵심 식:

```text
W_fast = Planner([W_slow, f])

W_slow: VLM이 낮은 빈도로 생성한 reference trajectory
f: 기존 planning branch의 추가 feature
W_fast: 빠른 planner가 refine한 최종 trajectory
```

- Optimization-based planner: `W_slow`를 초기 해로 사용할 수 있습니다.
- Neural planner: `W_slow`를 query로 받아 scene feature와 결합합니다.
- 두 branch는 비동기로 작동하고, 빠른 branch가 VLM trajectory를 선택적으로 입력받습니다.
- **고주파 planner가 있다는 사실과 hard safety guarantee는 별개**입니다. 잘못된 reference가 planner에 어떤 편향을 주는지 검증해야 합니다.

### 5.3 실차 deployment를 읽는 방법

원문 §6은 OrinX-1에서 고주파 end-to-end 시스템, OrinX-2에서 DriveVLM을 실행하고 비동기로 협력한다고 설명합니다. 최적화된 DriveVLM의 평균 추론 시간은 **410 ms**로 보고합니다.

이 수치를 §5의 기본 Qwen-VL 9.6B 모델이 아무 변경 없이 같은 속도로 동작했다는 뜻으로 읽으면 안 됩니다. §6에서는 작은 LLM, visual encoder, token compression, video input, speculative sampling 등의 가속 선택을 별도로 다룹니다. **평균 추론 시간은 sensor-to-actuator 전체 지연이나 p99 지연과 같지 않습니다.**

## 6. Input → Reasoning → Action Grounding 분석

| 단계 | 입력 | 출력 | language 역할 | grounding에서 확인할 것 |
|---|---|---|---|---|
| Scene description | 주변 영상 sequence | 환경 조건·critical object category/2D box | 장면을 의미 단위로 압축 | 중요한 객체 누락, box 대응 오류 |
| Scene analysis | description, 선택적 3D 정보 | 객체 특성·동작·ego 영향 | 의도와 위험의 해석 | “위험하다”를 실제 상대 위치·운동과 연결 |
| Hierarchical planning | scene summary, route, ego pose/velocity | meta-action → decision → waypoint | 의사결정과 수치 trajectory 생성 | 좌표계, 시간 간격, 차량 운동학 |
| Fast refinement | `W_slow`와 최신 feature | `W_fast` | 언어 결과가 수치 reference로 간접 작용 | stale reference, 장애물·주행 가능 영역 |
| Execution | 실행 가능한 trajectory | 실제 차량 움직임 | 직접 역할 없음 | 추종 오차, actuator 한계, emergency path |

### 이해용 예시: 적재물이 차선을 침범한 트럭

> 아래는 개념 설명용 예시이며 원문 실험 로그가 아닙니다.

```text
관측: 앞 트럭의 적재물이 오른쪽으로 돌출 + 오른쪽 차선에 이륜차
  ↓
Description: 중요한 객체는 트럭과 이륜차
  ↓
Analysis: 트럭 차체 box만으로 안전한 측면 간격을 판단하기 어려움
  ↓
Meta-action: 감속 → 대기
  ↓
Decision: 이륜차가 지나갈 때까지 무리한 측방 회피를 하지 않음
  ↓
W_slow: 감속하면서 현재 차로 안에 머무는 reference
  ↓
Fast planner: 최신 상대 위치·가용 공간으로 실행 trajectory 재계산
```

**학습 포인트:** “트럭이 위험하다”는 설명이 아니라, 회피 방향·속도·시간 조건이 planner의 결과를 어떻게 바꾸는지가 action grounding입니다.

### safety-critical interface: 원문 구현과 학습용 제안을 분리

원문은 저주파 trajectory와 비동기 refinement를 제안합니다. 아래는 **배포 설계를 위한 추가 제안**이며 DriveVLM이 모두 구현·검증했다고 주장하지 않습니다.

| Interface 계약 | 필요한 이유 | 실패 시 정책 예시 |
|---|---|---|
| 관측 timestamp·reference 생성 시각·유효 기간 | 느린 답변이 도착할 때 장면이 달라짐 | 만료 reference 폐기 |
| ego 좌표계·단위·waypoint 시간 간격 | 같은 숫자가 다른 경로가 될 수 있음 | 변환 실패 시 입력 거부 |
| 유한값·길이·속도·곡률 검사 | 문법적 성공과 물리적 실행 가능성은 다름 | planner 기본 경로로 복귀 |
| 최신 occupancy·collision 검사 | VLM의 오래된 안전 판단을 그대로 실행하지 않기 | 해당 후보 제외 또는 감속 |
| 우선권과 emergency channel | 추론이 급제동 경로를 막아서는 안 됨 | 독립 안전 계층 우선 |
| reference 수용·거절 로그 | 추론의 실제 효용과 위험을 재현 | 관측/추론/action의 시간 정렬 저장 |

```mermaid
flowchart TD
    A[VLM reference 도착] --> B{시간·좌표·형식 유효?}
    B -- 아니오 --> F[Reference 거부\n기본 planner / 최소위험 정책]
    B -- 예 --> C{최신 장면에서 feasible?}
    C -- 아니오 --> F
    C -- 예 --> D[Fast planner의 후보/조건으로 사용]
    D --> E[독립 안전 검사 후 실행]
```

## 7. Training recipe

### 7.1 DriveVLM 원문에서 확인한 구성

| 항목 | 원문 내용 | 재현 시 주의 |
|---|---|---|
| 기본 VLM | Qwen-VL, 총 9.6B: visual encoder 1.9B, adapter 0.08B, LLM 7.7B | rounded component 수치로 표기된 원문 구성 |
| 이미지 | 448×448; 현재 T와 T−1/T−2/T−3초 후보에서 sequence 선택 | 현재 frame 포함, 시간 순서 유지 |
| 주행 학습 | SUP-AD와 nuScenes의 task supervision | 설명·분석·계층적 planning과 수치 target 구분 |
| SUP-AD label | 사람이 설명·분석·계획 작성, waypoint는 IMU 기록 기반 자동 label | 전문가 주행 모방과 안전 최적화는 다름 |
| Co-tuning | Talk2Car, BDDX, Drama, SUTD, LLaVA 데이터 추가 | domain adaptation 중 일반 능력 보존 목적 |
| Dual 결합 | 3D prompt와 conventional planner의 trajectory refinement | 단일 joint loss로 모든 stack이 학습됐다고 단정하지 않음 |

Co-tuning 문단은 SUP-AD·nuScenes 데이터 규모에 대응하는 1:1 sampling을 설명합니다. 이를 전체 데이터가 몇 개의 균등 batch로 섞였다는 임의의 recipe로 구체화하지 않았습니다. optimizer, 전체 학습 step, 각 parameter freeze 범위 등 완전 재현 recipe는 이 노트에서 확정하지 않습니다.

### 7.2 Training과 inference를 구분하기

```mermaid
flowchart LR
    A[기존 VLM의 시각·언어 지식] --> B[주행 task fine-tuning]
    S[SUP-AD: description / analysis / planning] --> B
    N[nuScenes: trajectory task] --> B
    G[일반·주행 보조 데이터 co-tuning] --> B
    B --> V[DriveVLM]
    V --> D[3D grounding + fast planner 연결]
```

원문을 **RL로 안전 reward를 직접 최적화한 논문**이나 **VLM teacher를 완전히 제거하는 distillation 논문**으로 분류하면 부정확합니다. inference 시에도 VLM branch가 남는 hybrid 구조입니다.

## 8. Dataset / Benchmark / Metric 분석

### 8.1 평가 데이터의 역할

| 데이터/환경 | 목적 | 방식 | 알 수 있는 것 | 알 수 없는 것 |
|---|---|---|---|---|
| SUP-AD | long-tail 장면 이해·결정 | 기록 영상 기반, 텍스트/sequence 비교 | 의미 이해와 meta-action 품질 | 실제 충돌 회피·누적 복구 |
| nuScenes validation | planning trajectory | open-loop | expert trajectory와 차이, 기록 객체 기준 collision | ego 행동에 반응하는 다른 차량의 변화 |
| 양산 차량 demonstration | 시스템 배치 가능성 | 실제 실행 | 비동기 stack 구현 사례 | 공개 표준 대규모 closed-loop 성능·안전 보장 |

SUP-AD는 **1,000 video clip, 40개가 넘는 scenario category**, train/validation/test 비율 **7.5:1:1.5**를 보고합니다. CLIP 기반 long-tail object 검색과 조작 변화 기반 challenging scenario mining을 수행합니다. 행동 변화가 필요한 시점의 **0.5–1초 전** keyframe을 선택하며, annotation은 세 명이 확인합니다.

읽을 때의 비판적 질문:
- 미래 영상을 보고 작성한 label이 현재 frame에서 실제로 추론 가능한가?
- 비슷한 clip과 장소가 train/test에 겹치지 않는가?
- critical object 중심 압축 때문에 나중에 중요해질 객체를 빠뜨리지 않는가?

### 8.2 원문 Table 1: SUP-AD

| 모델 | Scene Description ↑ | Meta-actions ↑ |
|---|---:|---:|
| Fine-tuned Lynx | 0.46 | 0.15 |
| Fine-tuned CogVLM | 0.49 | 0.22 |
| GPT-4V, in-context learning | 0.38 | 0.19 |
| DriveVLM, Qwen backbone | **0.71** | **0.37** |

GPT-4V와 fine-tuned 모델은 학습 조건이 다릅니다. 이 표를 범용 모델의 절대 능력 순위로 읽으면 안 됩니다. 특히 원문은 annotation에 없는 추가 설명이 hallucination으로 감점될 수 있음을 설명합니다.

### 8.3 원문 Table 2: nuScenes open-loop planning

| 모델 | L2 1s | L2 2s | L2 3s | L2 Avg. (m) ↓ | Collision Avg. (%) ↓ |
|---|---:|---:|---:|---:|---:|
| UniAD | 0.48 | 0.96 | 1.65 | 1.03 | 0.31 |
| VAD-Base | 0.17 | 0.34 | 0.60 | 0.37 | 0.14 |
| DriveVLM | 0.18 | 0.34 | 0.68 | 0.40 | 0.27 |
| DriveVLM-Dual + VAD | **0.15** | **0.29** | **0.48** | **0.31** | **0.10** |

수치는 원문 표 그대로 옮겼습니다. 중요한 관찰은 **DriveVLM 단독이 VAD보다 모든 지표에서 좋은 것은 아니지만, 결합된 Dual이 이 표에서 더 좋다**는 것입니다. “언어 모델로 기존 planner를 모두 교체하면 된다”는 결론을 지지하지 않습니다.

### 8.4 지표 자체의 한계

- **Scene Description:** GPT-4가 정답과 출력의 key information을 비교합니다. 부록 식은 완전 일치에 1.0, 부분 일치에 0.5, hallucination에 −0.25의 가중치를 주고 정답 정보 수로 정규화합니다. LLM judge의 편향·재현성과 정답의 불완전성을 고려해야 합니다.
- **Meta-actions:** 순서와 누락/추가를 동적 계획법으로 비교합니다. 일부 conservative action에는 작은 penalty를 주고, GPT-4가 만든 의미상 대안 sequence도 고려합니다.
- **L2/DE:** expert와 다른 trajectory가 항상 위험한 것은 아니며, expert와 비슷하다고 항상 안전한 것도 아닙니다.
- **Collision:** 기록된 객체 trajectory와 비교하는 open-loop 값입니다. 상호작용 후 누적 충돌 확률로 해석하지 않습니다.
- **실차 demonstration:** 실제 작동의 증거지만, route 수·개입률·노출 거리·희귀 사고 확률을 모두 대체하지 못합니다.

### 추가로 요구하고 싶은 평가 matrix — 학습용 제안

| 평가 축 | 실험 | 관찰할 실패 |
|---|---|---|
| 시간 지연 | VLM 출력 지연·순서 역전 주입 | stale trajectory 채택 |
| 인과적 효용 | reference 제거·교체·오류 주입 ablation | 설명만 달라지고 action은 동일 |
| long-tail | 미지 객체, 수신호, 돌발 보행자 | 의미 해석 오류 또는 geometry 누락 |
| closed-loop | 반응형 교통의 반복 rollout | 재계획 진동, 교착, 누적 위험 |
| fallback | timeout·형식 오류·branch 중단 | VLM 장애가 전체 주행 장애로 전파 |
| 계산 비용 | 전체 pipeline p50/p95/p99와 메모리 | 평균 속도 뒤에 숨은 deadline miss |

## 9. 관련 논문 비교표

### 9.1 이번 주 필수 산출물: End-to-End VLA vs Dual-System VLA

| 비교 축 | End-to-End VLA | Dual-System VLA |
|---|---|---|
| 대표 연결 | vision/language → 수치 action head | slow reasoning → interface → fast planner |
| language 역할 | action 생성 과정과 밀접하게 결합 | 상황 해석·전략·reference·constraint 제공 |
| action grounding | waypoint/action token/continuous head | trajectory reference, meta-action feature, 목표 속도 등 |
| 시간 구조 | action 경로가 큰 모델 latency에 영향받기 쉬움 | 두 branch의 비동기 운용 가능 |
| 장점 | 직접적인 action 학습·통합 최적화 가능 | 기존 planner 활용, 역할 분리, 계산 자원 분담 |
| 새로 생기는 위험 | reasoning/action mismatch, 지연 | interface mismatch, stale guidance, 권한 충돌 |
| 안전성 | 모델 크기나 end-to-end만으로 보장되지 않음 | planner 분리만으로 보장되지 않음 |
| 평가 핵심 | action 품질 + 전체 latency + closed-loop | guidance의 추가 효용 + 실패 전파 + closed-loop |
| 주의 | 하나의 모델이어도 내부 모듈은 있을 수 있음 | 두 시스템이어도 공동 학습·보증이 자동인 것은 아님 |

### 9.2 무엇을 주고받는가?

| 논문 | taxonomy / 입력 | language 역할 | 느린/상위 출력 → 실행 | 학습 recipe |
|---|---|---|---|---|
| DriveVLM-Dual | Explicit Guidance; 영상 sequence·route·ego·선택적 3D | 장면 설명·분석·계층적 planning | 저주파 waypoint → fast planner refinement | Qwen-VL 기반 task fine-tuning + co-tuning |
| LeapAD | Dual-process Guidance; 주변 영상→critical object 설명·ego | analytic reasoning, reflection, memory retrieval | meta-action → action executor → control | VLM SFT; GPT-4 경험·reflection memory로 Qwen1.5-1.8B SFT |
| Senna | Explicit Guidance; multi-view image·instruction·navigation | 고수준 의사결정 | 자연어 meta-action → embedding → E2E trajectory | mixed pre-training → driving fine-tuning → planning fine-tuning; E2E 별도 학습 |
| DualAD | LLM-assisted planning; 구조화된 주행 상태→text | 위험 해석과 desired speed 결정 | 목표 속도/긴급 제동 조정 → rule-based planner | zero-shot pretrained LLM; task-specific 학습 없이 평가 |

### 9.3 Benchmark·안전·한계까지 같은 축으로 보기

| 논문 | Dataset / benchmark | Open-loop vs closed-loop | safety / long-tail | 핵심 한계 |
|---|---|---|---|---|
| DriveVLM-Dual | SUP-AD, nuScenes; 실차 demo | 정량 핵심은 기록 데이터/open-loop; 실차 배치는 별도 증거 | 희귀 객체·특이 행동 이해, 3D grounding 보완 | unmatched 객체 geometry, latency, 제한된 안전 검증 |
| LeapAD | Rank2Tell·DriveLM·CARLA 기반 SFT; CARLA Town05 Short/Long | closed-loop DS·RC·IS | 실패 reflection과 memory로 경험 축적 | test town 적응 유무에 따라 조건 다름; single-frame 한계·sim-to-real |
| Senna | DriveX, nuScenes; planning QA 자동 생성 | 논문 주된 정량은 open-loop planning·decision 평가 | VLM을 정밀 수치 생성에서 분리 | train GT meta-action vs inference predicted meta-action의 gap, latency |
| DualAD | nuPlan mini; Hard-55 / SuperHard-24 | non-reactive / reactive closed-loop | 상위 reasoning이 위험 시 속도 조정 | perception이 주어진 상태 입력; steering 결정 없음; 지도·history 정보 제약 |

### LeapAD skim: 경험을 빠른 모델로 옮기는 dual process

- 한국어 제목: **지속적으로 학습하고 적응하며 개선하기: 자율주행을 위한 이중 처리 접근법**.
- VLM은 critical object를 설명하고, GPT-4 Analytic Process가 reasoning과 reflection 경험을 만듭니다. 작은 Heuristic Process가 SFT와 memory retrieval로 이를 활용합니다.
- 원문은 VLM fine-tuning에 11K instruction data를 사용하고, Heuristic Process는 memory sample로 Qwen1.5-1.8B를 학습한다고 설명합니다. decision module의 meta-action 출력은 2 Hz로 보고합니다. 이는 모든 perception·actuator loop의 속도를 뜻하지 않습니다.
- CARLA Town05에서 DS(Driving Score), RC(Route Completion), IS(Infraction Score)를 평가합니다. memory에 Town05 경험이 있는 경우와 없는 경우가 분리되어 있습니다. 최고 점수만 떼어 “미지 환경 zero-shot”이라고 부르지 않아야 합니다.
- DriveVLM-Dual과의 차이: 단순한 저주파 trajectory 전달보다 **reflection → memory → fast heuristic**의 경험 이전이 중심입니다.

### Senna skim: trajectory 대신 meta-action을 연결하기

- 한국어 제목: **Senna: 대규모 Vision-Language Model과 End-to-End 자율주행의 연결**.
- VLM이 정밀 좌표를 생성하도록 강요하지 않고, 고수준 meta-action을 생성해 embedding으로 E2E 모델에 전달합니다.
- Senna-E2E는 VADv2를 확장하며, nuScenes의 공정 비교 실험에서는 VAD를 사용한다고 원문이 구분합니다.
- VLM 학습은 mixed pre-training → driving fine-tuning → planning fine-tuning입니다. 첫 단계는 adapter를 학습하고, 이후 두 단계에서는 vision encoder를 고정한 채 나머지를 fine-tuning합니다.
- **중요한 한계:** E2E 학습 시 GT meta-action, 추론 시 VLM 예측 meta-action을 넣습니다. 잘못된 고수준 결정에 대한 robust training과 error injection을 별도로 검토해야 합니다.
- DriveX·nuScenes의 open-loop 개선을 실도로 closed-loop 안전성으로 바꾸어 표현하지 않습니다.

### DualAD skim: 원시 vision 모델이 아닌 LLM 보조 planner

- 한국어 제목: **DualAD: 자율주행 추론을 위한 이중 계층 planning**.
- rule-based text encoder가 구조화 상태를 설명으로 바꾸고, LLM은 목표 속도를 조정하거나 긴급 제동을 유도합니다. 하위에는 IDM, Lattice-IDM, Frenetix 같은 planner를 연결합니다.
- nuPlan mini에서 어려운 subset을 구성하며, Hard-55는 IDM의 reactive closed-loop 점수가 낮은 55개, SuperHard-24는 PDM-Closed로 2,000개 scenario를 실행한 뒤 점수가 낮은 24개를 선택합니다. 무작위 전체 nuPlan 평가와 동일하지 않습니다.
- 15초 rollout, 10 Hz simulation, LQR trajectory tracking을 설명합니다. 이 수치는 LLM이 10 Hz로 응답한다는 뜻이 아닙니다.
- non-reactive closed-loop와 reactive closed-loop를 분리합니다. 전자는 ego는 재계획하지만 배경 교통은 log replay이고, 후자는 배경도 반응합니다.
- 이미지 자체를 이해하는 능력을 평가한 것이 아니며, 현재 설명에 map detail과 history가 부족하고 조향 결정은 제공하지 않는 한계를 명시합니다.

## 10. 강점과 한계

### 강점

1. **역할 분리가 명확합니다.** VLM의 의미 이해와 기존 stack의 metric geometry·고주파 planning을 결합합니다.
2. **intermediate output을 볼 수 있습니다.** description·critical object·meta-action·waypoint를 관찰해 오류 위치를 추적할 수 있습니다.
3. **다양한 planner에 연결할 여지가 있습니다.** reference를 초기 해나 query로 사용하는 명시적인 결합입니다.
4. **실차 deployment 관점이 있습니다.** onboard hardware, 비동기 구성, 가속 전략을 논문에 포함합니다.

### 한계와 반례

| 위험 | 왜 발생하는가 | 확인 방법 |
|---|---|---|
| 설득력 있는 hallucination | 텍스트 생성 성공이 상황 판단 성공은 아님 | 객체·관계·규칙 오판별 error analysis |
| stale reasoning | 긴 추론 중 주변 상태 변화 | timestamp 기반 지연 주입 실험 |
| 2D–3D 연결 실패 | 투영·category mismatch, detector 누락 | matched/unmatched 별 성능 분리 |
| 수치 waypoint 부정확 | autoregressive 숫자 생성과 차량 동역학 차이 | curvature·acceleration·collision 검사 |
| 잘못된 reference로 편향 | fast planner가 느린 branch를 과도하게 신뢰 | reference corruption ablation |
| 평균 지표에 가려진 위험 | 희귀 상황이 적거나 집계에서 희석 | scenario별 실패율·tail latency |
| 텍스트 평가 편향 | judge와 annotation의 관점에 종속 | 사람 검토·여러 judge·action 기반 평가 |

**중요한 비판:** “느린 시스템은 지능, 빠른 시스템은 안전”이라는 역할 배분은 설계 의도일 뿐입니다. 빠른 시스템이 실제로 enforce하는 제약과 실패 시 동작을 확인하기 전에는 안전한 구조라고 단정할 수 없습니다.

## 11. 실전 학습 포인트

### 11.1 설계 질문을 바꾸기

- “어떤 VLM을 쓸까?” 전에 **어떤 interface가 필요한가?**를 정합니다.
- 숫자 trajectory, meta-action, desired speed는 서로 다른 정보량과 오류 형태를 가집니다.
- language 설명의 정확도와 action의 정확도를 별도로 측정합니다.
- 느린 시스템이 실패해도 빠른 시스템이 **언제까지 어떤 정보로 주행할지** 정의합니다.

### 11.2 작은 사고 실험

같은 돌발 보행자 장면에서 세 가지 입력을 fast planner에 줬다고 가정합니다.

| 조건 | 느린 시스템 출력 | 검증할 것 |
|---|---|---|
| A | 올바른 감속 reference | baseline보다 얼마나 일찍 안전하게 대응하는가? |
| B | 오래된 직진 reference | 최신 perception이 위험한 reference를 무시하는가? |
| C | timeout, 출력 없음 | fallback이 원래 planner 성능을 유지하는가? |

실험 결과 없이 “A가 좋아지니 B와 C도 안전하다”고 결론 내리면 안 됩니다.

### 11.3 재현을 한다면 우선순위

1. 좌표계·시간 간격·timestamp가 있는 reference schema 작성.
2. 기존 planner만으로 baseline 확보.
3. 기록 데이터에서 VLM guidance 유무 비교.
4. closed-loop에서 guidance latency·noise·누락 주입.
5. route completion뿐 아니라 collision·개입·교착·comfort·tail latency 기록.
6. 오류를 perception / reasoning / grounding / execution으로 분리.

이 순서는 학습용 제안입니다. 이번 주에는 자료 분석과 노트 작성을 수행했으며 시뮬레이터나 차량 제어 코드를 실행하지 않았습니다.

### 11.4 복습 체크

- [ ] DriveVLM과 DriveVLM-Dual의 출력 차이를 설명할 수 있다.
- [ ] aIoU가 일반 IoU와 왜 다른지 설명할 수 있다.
- [ ] `W_slow`와 meta-action embedding의 interface trade-off를 설명할 수 있다.
- [ ] nuScenes collision rate와 reactive closed-loop collision을 구분한다.
- [ ] stale reference를 거부하는 조건과 fallback을 문장으로 적을 수 있다.
- [ ] DualAD를 raw-image VLM과 같은 perception 조건으로 비교하지 않는다.

## 12. 다음 주 질문

**Week 09: VLM supervision / distillation — DiMA 또는 VLM-AD 집중 읽기**

1. 느린 VLM을 runtime에 남기지 않고 training-time teacher로만 써도 장면 이해의 이점이 남을까요?
2. transfer 대상은 language token, intermediate feature, meta-action, trajectory 중 무엇이 적절할까요?
3. teacher의 잘못된 reasoning이 student에 전파되지 않게 하려면 어떤 supervision이 필요할까요?
4. inference latency는 줄었지만 long-tail generalization이 사라지는지 어떻게 검사할까요?
5. 같은 perception·data·compute 조건에서 직접 VLA, Dual-System, distilled policy를 어떻게 공정 비교할까요?

다음 주 산출물: **Direct VLA vs Distilled VLA 비교표**.

## 13. 참고 링크

모든 링크는 2026-12-01 학습에 사용한 식별자 기준입니다. 최신 논문 전체를 망라한 주간 동향 순위가 아니라 커리큘럼 지정 논문 비교입니다.

1. DriveVLM abstract: https://arxiv.org/abs/2402.12289
2. DriveVLM 읽은 HTML 버전: https://arxiv.org/html/2402.12289v5
3. DriveVLM project: https://tsinghua-mars-lab.github.io/DriveVLM/
4. 논문 §6에서 연결한 실차 영상: https://www.youtube.com/watch?v=MMCO0TLMT74
5. LeapAD: https://arxiv.org/abs/2405.15324 / https://arxiv.org/html/2405.15324
6. Senna: https://arxiv.org/abs/2410.22313 / https://arxiv.org/html/2410.22313
7. DualAD: https://arxiv.org/abs/2409.18053 / https://arxiv.org/html/2409.18053
8. VLA4AD taxonomy anchor: https://worldbench.github.io/vla4ad
9. Awesome VLA for AD: https://github.com/worldbench/awesome-vla-for-ad

### 근거 추적

| 본 노트 주장 | 원문 위치 |
|---|---|
| 3단계 CoT와 waypoint token 생성 | DriveVLM §3.1–3.4 |
| 3D matching, 비동기 refinement, planner 초기 해/query | DriveVLM §3.5 |
| keyframe·annotation·데이터 구축 | DriveVLM §4.3, Appendix A |
| Qwen-VL·이미지 크기·history sampling·co-tuning | DriveVLM §5.1 |
| SUP-AD 0.71/0.37, nuScenes L2·collision 표 | DriveVLM Table 1/2 |
| 두 OrinX와 평균 410 ms | DriveVLM §6 |
| GPT-4 judge·meta-action sequence 평가 | DriveVLM §4.2, Appendix B |
| reflection·memory·heuristic SFT·CARLA | LeapAD §3–4 및 Appendix A/E |
| meta-action embedding·3-stage training·GT/predicted 차이 | Senna §III–IV |
| 상태 text encoding·속도 조정·nuPlan closed-loop | DualAD 방법·실험·한계 절 |

### 읽기 한계

HTML 텍스트에서 표와 본문을 확인했으며 수식 변환 중 중복 문자열은 원문 문맥으로 판독했습니다. 원본 figure 이미지와 실차 영상 전체를 별도로 시청·검증하거나 공개 코드·checkpoint를 실행하지 않았습니다. 따라서 architecture 그림은 본문을 토대로 다시 그린 학습용 도식이며, safety interface 검사·fallback matrix는 별도로 표시한 설계 제안입니다.
