---
title: "Native-RUA 핵심 기술 학습: Calibrated Anchor·Event Loop·Recovery Loss"
source_url: https://arxiv.org/html/2612.28879v1
hf_url: https://huggingface.co/papers/2612.28879
arxiv_id: "2612.28879"
arxiv_url: https://arxiv.org/abs/2612.28879v1
pdf_url: https://arxiv.org/pdf/2612.28879v1
week: 2026-W52
ingested_at_kst: 2026-12-23
selected_reason: "Geometry와 model reasoning의 책임 분리, evidence freshness, recovery supervision을 예제 중심으로 학습"
---

# Native-RUA 핵심 기술 학습

## 1. 준비 지식과 학습 목표

필수는 pinhole camera, vector·matrix, robot base/camera/EEF coordinate frame, imitation learning과 CE입니다. GRPO·PPO는 뒤에서 읽어도 됩니다. 이 문서는 real robot 실행 지침이 아니라 논문을 이해하기 위한 **offline 교육 자료**입니다.

학습 뒤 설명할 수 있어야 할 것:

1. VLM의 semantic pointing과 analytic 3D lifting을 왜 분리하는가?
2. Object-relative offset이 initial hand pose delta와 어떻게 다른가?
3. Python cell이 길어도 왜 blind open-loop script와 같지 않은가?
4. Persistent variable와 fresh visual evidence가 왜 별도의 상태인가?
5. 실패 action을 모방하지 않으면서 recovery를 어떻게 학습하는가?

## 2. 용어 사전

| 용어 | 의미 | 흔한 오해 |
|---|---|---|
| RUA | Robot-use agent; robot primitive를 사용하는 agent | 모든 RUA가 Native-RUA와 같은 interface인 것은 아님 |
| Anchor | calibrated base frame의 object 위치·yaw estimate | ground truth·영구 유효 coordinate가 아님 |
| Triangulation | 여러 view의 ray로 3D 위치를 추정 | 단일 pixel로 depth가 자동 정해지는 것은 아님 |
| Reprojection | 3D estimate를 각 image로 돌려 consistency 검사 | semantic correspondence correctness의 proof는 아님 |
| Object-relative | anchor + affordance offset | 현재 손 위치 + delta와 다름 |
| Event-bounded | 완료·unexpected contact·slip 등에서 control 반환 | force limit 없는 arbitrary long script 아님 |
| Receipt | actual execution status·budget의 구조화된 evidence | model이 상상한 성공 설명 아님 |
| State version | 관측 당시 physical state 식별 | token index와 같지 않음 |
| Context projection | archive에서 bounded prompt를 선택·요약 | full archive를 무조건 삭제하는 것이 아님 |
| Recovery mask | 실패 action loss=0, evidence는 context 유지 | 실패 episode 전체 삭제와 다름 |
| Digit W1 | digit probability와 target 간 ordinal distance | 전체 metric coordinate 오차와 같지 않음 |

## 3. 전체 pipeline을 먼저 보기

```mermaid
sequenceDiagram
 participant V as VLM
 participant G as Geometry
 participant S as Sandbox
 participant R as Robot Adapter
 V->>G: RGB에서 target pixel 지정
 G-->>V: Calibrated anchor + validity diagnostic
 V->>S: Object-relative Python subgoal
 S->>R: Guarded move, close, holding check
 R-->>S: Completion / unexpected contact / slip
 S-->>V: Fresh RGB + receipt + state version
 Note over V,S: Static variable 유지, moved object anchor refresh
```

그림의 model call은 motor servo tick과 다릅니다. Low-level controller는 motion을 feedback으로 처리하고 model은 subgoal transition에서 호출합니다. Simulation reasoning pause 조건 때문에 servo와 VLM의 실제 시간 지연을 따로 생각해야 합니다.

## 4. Step by step: 컵 옮기기

### Step 1 — 무엇이 target인가?

VLM이 image instruction을 보고 컵과 destination pixel을 지목합니다. 여기에는 language·appearance understanding이 필요합니다. 단순한 color mask가 scene 전체에서 일반화할 것이라고 가정하지 않습니다.

### Step 2 — 실제로 어디에 있는가?

Intrinsic으로 pixel을 camera ray로 만들고 extrinsic으로 base frame에 옮깁니다. 두 view 이상이면 ray 간 distance를 최소화합니다. Near-parallel ray, camera 뒤의 point, 큰 reprojection error는 거부합니다. 한 view라면 known support plane을 가정할 수 있지만 컵 중심이 plane 위가 아니라면 height offset을 별도로 고려해야 합니다.

### Step 3 — 어떻게 움직이는가?

`anchor + hover_offset`, `anchor + grasp_offset`, `anchor + lift_offset`처럼 geometry와 skill을 나눕니다. 컵이 이동했으면 새 anchor에 같은 relative skill을 적용할 수 있습니다. 손이 출발한 위치에 delta를 누적하는 것과 다릅니다. Reachability·collision·grasp yaw가 여전히 맞아야 합니다.

### Step 4 — 무엇을 확인하고 언제 멈추는가?

Gripper close 후 holding을 검사합니다. Empty grasp면 lift/place로 넘어가지 않고 fresh RGB에서 다시 localize합니다. Unexpected contact는 cell 나머지를 중단하고 receipt를 남깁니다. Contact-expected flag는 force limit를 지우는 허가가 아닙니다.

### Step 5 — 무엇을 기억하는가?

움직이지 않은 destination은 가려져도 variable로 기억할 수 있습니다. 잡혀 이동한 컵의 과거 anchor는 stale입니다. Version tag는 refresh 필요를 알려 주고 receipt는 어떤 object가 영향을 받았는지 판단하는 근거가 됩니다. Global state가 변했다고 모든 numeric variable이 자동 틀려지는 것도, variable이 남았다고 항상 맞는 것도 아닙니다.

## 5. 수식 읽기

Multi-view ray의 perpendicular projector P_v=I−d_vd_vᵀ에 대해 p_hat=(ΣP_v)⁻¹ΣP_vo_v입니다. 이는 squared point-to-ray distance를 최소화하는 해입니다. 코드에서는 inverse 대신 solve와 condition check를 사용하십시오. 다음 예제는 더 간단한 single-ray support-plane geometry와 relative trajectory의 translation property만 검증합니다.

### 교육 예제 1 — Plane intersection과 relative offset

외부 library·robot API 없이 실행됩니다. 수치는 설명용 synthetic input이며 실제 benchmark·calibration 측정값이 아닙니다. Output은 코드가 계산한 값이며 원문 실험 재현이 아닙니다.

```python
from math import isclose

def add(a, b):
    return tuple(x + y for x, y in zip(a, b))

def plane_hit(origin, direction, z):
    if abs(direction[2]) < 1e-9:
        raise ValueError("ray parallel to plane")
    t = (z - origin[2]) / direction[2]
    if t <= 0:
        raise ValueError("intersection behind camera")
    return add(origin, tuple(t * d for d in direction))

anchor = plane_hit((0.0, 0.0, 1.0), (0.2, 0.1, -1.0), 0.0)
assert all(isclose(a, b, abs_tol=1e-12)
           for a, b in zip(anchor, (0.2, 0.1, 0.0)))
offsets = [(0.0, 0.0, 0.1), (0.0, 0.0, 0.02)]
shift = (0.3, -0.2, 0.0)
original = [add(anchor, offset) for offset in offsets]
shifted = [add(add(anchor, shift), offset) for offset in offsets]
for p, q in zip(original, shifted):
    assert all(isclose(qi - pi, di, abs_tol=1e-12)
               for pi, qi, di in zip(p, q, shift))
try:
    plane_hit((0.0, 0.0, 1.0), (1.0, 0.0, 0.0), 0.0)
    raise AssertionError("parallel ray was not rejected")
except ValueError:
    pass
print("geometry toy passed", anchor, shifted)
```

이 예제는 correspondence·noise·inverse conditioning·collision을 검증하지 않습니다. Translation equivariance는 fixed offsets라는 조건에서 좌표 표현의 property이지 task success proof가 아닙니다.

## 6. 실패를 학습하되 모방하지 않는 법

성공 episode가 `관측→grasp 실패→재관측→regrasp 성공`이었다고 합시다. 실패 grasp token을 그대로 target으로 학습하면 나쁜 action을 흉내 냅니다. 반대로 실패 evidence를 history에서 제거하면 왜 재관측·regrasp가 필요했는지 알 수 없습니다. 그래서 anomaly turn의 loss만 0으로 두고 다음 recovery turn의 input context에 receipt를 남깁니다.

Numeric CE는 target category를 맞히지만 5 대신 4와 9를 고르는 거리 차이를 직접 표현하지 않습니다. Renormalized digit distribution p(d)에 대해 W1=Σp(d)|d−target|를 더하면 ordinal 정보가 들어갑니다. 다음은 CDF 방식과 expected-distance 방식의 동등성 및 loss-mask 의미를 검증합니다.

### 교육 예제 2 — Digit Wasserstein와 recovery mask

```python
from math import isclose

def w1_expected(probs, target):
    assert len(probs) == 10 and isclose(sum(probs), 1.0)
    return sum(p * abs(d - target) for d, p in enumerate(probs))

def w1_cdf(probs, target):
    cumulative = 0.0
    distance = 0.0
    for d in range(9):
        cumulative += probs[d]
        distance += abs(cumulative - int(target <= d))
    return distance

near = [0.0] * 10
far = [0.0] * 10
near[4], near[5] = 0.5, 0.5
far[9], far[5] = 0.5, 0.5
assert isclose(w1_expected(near, 5), 0.5)
assert isclose(w1_expected(far, 5), 2.0)
for probs in (near, far):
    assert isclose(w1_expected(probs, 5), w1_cdf(probs, 5))

turns = [
    {"receipt": "observe", "mask": 1, "ce": 0.2},
    {"receipt": "empty_grasp", "mask": 0, "ce": 9.0},
    {"receipt": "reobserve_and_regrasp", "mask": 1, "ce": 0.4},
]
loss = sum(t["mask"] * t["ce"] for t in turns)
assert isclose(loss, 0.6)
assert turns[1]["receipt"] == "empty_grasp"  # evidence remains in history
print("loss toy passed", w1_expected(near, 5), w1_expected(far, 5), loss)
```

이 코드는 실제 tokenizer·model gradient·GRPO training을 실행하지 않습니다. Digit W1가 전체 number error와 다르다는 한계도 남습니다. Numeric precision·syntax를 위해 CE를 함께 사용합니다.

## 7. Guarded RL를 이해하는 순서

1. 같은 task/initial state의 rollout group을 모읍니다.
2. Reward가 모두 같으면 group-relative 정보가 없으므로 해당 group을 제외합니다.
3. Reward−group mean으로 advantage를 만듭니다. 원문은 std로 나누지 않습니다.
4. 실패 rollout의 초기 관측까지 무차별적으로 negative update하지 않습니다.
5. Negative update 크기를 제한하고 KL·SFT anchor를 둡니다.
6. 새로 해결한 concise rollout을 supervision pool에 넣고 다음 round 전에 consolidation합니다.

Reward가 episode 끝에만 있으면 correct perception과 later contact error를 구분하기 어렵습니다. Guardrail은 이 credit assignment 문제를 완화하는 heuristic입니다. 신뢰 가능한 oracle·safe exploration·safety proof의 대체물은 아닙니다.

## 8. 구현·배포 checklist — 제안, 재현 결과 아님

- Image crop/resize 뒤 pixel index와 intrinsic의 frame convention을 test합니다.
- Camera pose의 방향(camera→base vs base→camera), metric unit, quaternion convention을 명시합니다.
- Geometry validity gate를 통과하지 못하면 motion이 아니라 재관측을 요청합니다.
- API allowlist, per-cell budget, read-only evaluator separation, abort propagation을 검증합니다.
- Scene version·object identity·observation timestamp를 receipt와 함께 저장합니다.
- Static landmark도 human interaction으로 바뀔 수 있으므로 refresh policy를 test합니다.
- Model decode p50/p95/p99와 sensor/controller latency, abort response, full task time을 별도 측정합니다.
- Quantization SR과 BF16 SR을 분리합니다. GPU 0.75s를 NPU 성능으로 옮기지 않습니다.
- Simulation physics pause 상태와 wall-clock continuous hardware를 별도 protocol로 관리합니다.

## 9. 학습 질문과 답

**Q1. Pure RGB이면 calibration도 필요 없나요?** 아니요. Depth sensor를 안 쓴다는 뜻이며 intrinsic/extrinsic과 robot kinematics가 중요합니다.

**Q2. Code를 출력하면 textual action generator인가요?** Text로 serialization하지만 실행 결과는 metric trajectory·gripper command입니다. Representation format과 executable semantics를 나눠 설명해야 합니다.

**Q3. Event-bounded cell은 open-loop인가요?** VLM을 매 servo step에 호출하지 않지만 primitive 내부 feedback과 abort guard가 있습니다. 따라서 blind open-loop script와 구분합니다.

**Q4. Memory를 늘리면 projection이 필요 없나요?** 원문은 overflow가 적어도 projection 제거 시 long-horizon이 약해지는 결과를 보입니다. Stale evidence interference가 별개 문제입니다.

**Q5. Main 84.4%와 quantized 92.8% 중 무엇이 더 좋은가요?** 분모와 configuration이 다릅니다. 전자는 세 benchmark mean, 후자는 latency 평가의 held-out LIBERO subset SR입니다. 직접 비교할 수 없습니다.

**Q6. 자율주행에 바로 사용할 수 있나요?** 아니요. Manipulation의 rigid anchor·contact event를 dynamic road actor에 그대로 적용할 수 없고 vehicle closed-loop·safety layer 검증이 필요합니다.

## 10. 짧은 roadmap

- 1회차: Camera ray·plane toy를 실행하고 frame convention을 그립니다.
- 2회차: Figure 2와 §3.2를 읽어 learned/computed/controlled 책임을 세 색으로 표시합니다.
- 3회차: Recovery mask와 digit-loss toy를 실행합니다. Fail action target과 fail evidence를 분리합니다.
- 4회차: Table 2–4의 modality·train split·denominator·weighting을 정리합니다.
- 5회차: Figure 3의 timing selection과 quantization trade-off를 설명합니다.
- 6회차: §6의 fast dynamics·real RL·unified checkpoint 한계를 바탕으로 후속 실험 하나를 설계합니다.

## 검증 기록의 의미

문서의 두 Python block은 최종 Markdown에서 추출해 실행하는 대상입니다. 통과 여부는 이 작업의 실행 로그와 최종 검증 보고에 기록합니다. 이 교육 toy의 성공을 policy training·robot benchmark·real-world safety 재현으로 확장하지 않습니다.
