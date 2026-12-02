---
title: "EponaX 핵심 기술 학습: Token Budget, Recurrent Conditioning, Evaluation Contract"
source_url: "https://arxiv.org/html/2611.35081v1"
hf_url: "https://huggingface.co/papers/2611.35081"
arxiv_id: "2611.35081"
arxiv_url: "https://arxiv.org/abs/2611.35081"
pdf_url: "https://arxiv.org/pdf/2611.35081"
week: "2026-W49"
ingested_at_kst: "2026-12-02"
selected_reason: "World-action planning을 중급 입문자가 실행 interface와 metric 경계까지 이해하도록 학습"
---

# EponaX 핵심 기술 학습

## 학습 목표와 선행 지식

이 문서를 읽고 나면 (1) 6 camera를 같은 token 예산으로 다루는 법, (2) depth 방향과 flow-step 방향 recurrence의 차이, (3) training-only world prediction의 역할, (4) simulation/실차/intervention metric 계약을 설명할 수 있어야 한다.

선행 지식은 Transformer token·attention, autoencoder, imitation learning, MSE, Euler integration, ego/world coordinate다. 어려운 부분은 아래 예제로 분리해 학습한다. 이 예제는 **원 논문 구현이나 trained policy의 재현이 아닌 교육용 scalar bookkeeping**이다.

## 용어 사전

| 용어 | 쉬운 설명 | 혼동 방지 |
|---|---|---|
| World-action model | 미래 장면 표현과 행동 생성을 연결하는 모델 | 반드시 배포 때 미래 video를 생성하지 않음 |
| Action grounding | 장면/의도를 실행 가능한 action 좌표와 의미로 연결 | 설명 문장이 그럴듯한 것과 다름 |
| MVTok | 주변 camera feature를 geometry-aware하게 압축 | raw image 단순 resize와 다름 |
| Pixel unshuffle | 이웃 spatial sample을 channel로 이동 | 정보를 즉시 평균내는 pooling과 다름 |
| Structured navigation | waypoint/link/lane/speed field | 자유형 natural-language instruction과 다름 |
| TrajAE | trajectory↔compact latent 변환기 | image autoencoder가 아님 |
| Flow time | noise→trajectory 생성의 진행도 | 미래 physical time 6초와 다름 |
| Recurrent condition | 같은 block에서 다음 생성 step으로 남는 context | 다음 camera tick에 stale state를 재사용하라는 뜻 아님 |
| PDMS/EPDMS | 여러 driving property를 반영한 benchmark score | road success 확률이나 인증 등급 아님 |
| Intervention | driver가 개입한 event | 전체/safety-related/rule-related 범주를 보존 |

## 1. 왜 모든 camera를 동일하게 처리하지 않을까?

교차로를 향하는 차량은 정면 detail이 중요하지만 옆/뒤 actor를 무시할 수도 없다. 모든 camera에 정면과 같은 dense representation을 주면 attention memory가 커진다. EponaX는 정면 DINO-Tok의 2048 spatial token을 2×2 shuffle로 512개로 줄이고, 주변 다섯 view는 10240→640개로 압축한다. Navigation 9개와 boundary 2개를 더하면 frame당 1163개다.

핵심은 **정보 중요도와 기하학적 일관성을 보존한 비대칭 압축**이다. Camera order·intrinsic/extrinsic·ray embedding을 빠뜨리면 같은 feature index가 어느 방향의 물체인지 모호해진다.

### 실행 예제 A: Token budget와 intervention 분모

아래는 논문의 수치 bookkeeping을 검증한다. Token count 비율은 attention FLOP나 end-to-end speedup과 동일하지 않다. Safety subset과 전체 intervention의 rate를 구분한다.

```python
from math import isclose
front_dense = 32 * 64
front_compact = front_dense // (2 * 2)
surround_dense = 5 * front_dense
surround_compact = 5 * 8 * 16
navigation = 1 + 4 + 1 + 3
per_frame = front_compact + surround_compact + navigation + 2
assert surround_dense // surround_compact == 16
assert navigation == 9 and per_frame == 1163
assert 3 * per_frame == 3489
assert 4 * per_frame == 4652
# Approximate pooled rates use the paper's rounded 240 km total.
all_events, safety_events, km = 64, 12, 240.0
all_rate = all_events / km * 100
safety_rate = safety_events / km * 100
assert isclose(safety_rate, 5.0)
assert all_rate > 26 and all_rate < 27
print({'tokens_per_frame': per_frame,
       'vehicle_history_tokens': 3 * per_frame,
       'navsim_history_tokens': 4 * per_frame,
       'all_interventions_per_100km_approx': round(all_rate, 2),
       'safety_subset_per_100km_approx': safety_rate})
```

분모가 달라지지 않아도 numerator category가 달라지면 해석이 달라진다. 약 5회/100 km는 safety subset이며 모든 intervention은 아니다. R1 등 route별 rate를 pooled 수치로 덮어쓰지 않아야 한다.

## 2. Backbone은 한 번, trajectory는 여러 번

```mermaid
flowchart TB
  O[Current observation history] --> B[Run backbone once]
  B --> H1[Layer 1 feature]
  B --> H2[Layer 2 feature]
  B --> HL[Layer 28 feature]
  H1 --> C1[Block 1 condition]
  H2 --> C2[Block 2 condition]
  HL --> CL[Block 28 condition]
  X[Noisy trajectory latent] --> T1[Step r: block 1 to 28]
  C1 --> T1
  C2 --> T1
  CL --> T1
  T1 --> XN[Updated trajectory]
  T1 --> CN[Updated per-block condition]
  XN --> T2[Step r+1]
  CN --> T2
  T2 --> Y[After 5 steps decode trajectory]
```

한 flow step 안에서는 trajectory hidden token이 block 1→28로 이동한다. 다음 flow step에는 각 block의 local condition output을 **동일 block 위치**로 되돌린다. 따라서 condition array는 `[block, token, channel]` 계약을 유지해야 한다. 이를 마지막 layer condition 하나로 대체하면 논문의 hierarchy interface가 사라진다.

### 실행 예제 B: Fixed condition과 recurrent condition의 차이

실제 joint attention 대신 작은 scalar 함수를 써 state lifecycle만 보여 준다. 이 toy의 수치가 trajectory 성능을 뜻하지 않는다. Python list의 shallow aliasing이나 scene 간 condition leakage를 피하기 위해 매 call 초기화한다.

```python
def toy_planner(recurrent):
    initial_conditions = [0.2, 0.8]
    conditions = initial_conditions[:]
    x = 0.0  # scalar placeholder for Gaussian trajectory latent
    states = []
    for step in range(5):
        hidden = x
        next_conditions = []
        for local in conditions:
            # Stand-in for joint attention, not the paper's operator.
            next_conditions.append(local + 0.1 * hidden)
            hidden = 0.5 * hidden + local
        velocity = hidden
        x += 0.2 * velocity
        if recurrent:
            conditions = next_conditions
        states.append((x, conditions[:]))
    return x, states
fixed, fixed_states = toy_planner(False)
recurrent, recurrent_states = toy_planner(True)
assert all(c == [0.2, 0.8] for _, c in fixed_states)
assert recurrent_states[-1][1] != [0.2, 0.8]
assert recurrent != fixed
# Same scene initialized afresh must reproduce the result.
assert toy_planner(True)[0] == recurrent
print({'fixed': round(fixed, 6), 'recurrent': round(recurrent, 6),
       'steps': len(recurrent_states)})
```

## 3. 왜 future head를 배포에서 끌 수 있을까?

Future RGB/depth/semantics는 **shared backbone을 학습시키는 supervision**이다. 최종 trajectory가 그 representation을 읽으므로 future head를 inference 때 매번 실행하지 않아도 training benefit을 남길 수 있다. 이것은 frozen teacher의 feature를 student에게 distill하는 것과 닮았지만 EponaX에서는 shared backbone과 action pathway를 joint train한다.

Recorded displacement와 future frame을 training에 넣는 위치가 중요하다. 원문은 future head condition을 backbone 뒤에 제공한다. 그렇지 않고 미래 pose를 policy input으로 새어 넣으면 deployment에 없는 privileged information을 이용한 leakage가 된다.

## 4. Flow matching을 읽는 최소 수식

Noise \(\epsilon\)와 demonstration latent \(z\)를 잇는 path에서 target velocity는 \(z-\epsilon\)이다. EponaX는 다섯 step을 unroll하고,

\[
x_{r+1}=x_r+\Delta\tau_r v_\phi(x_r,c_r,\tau_r)
\]

로 적분한다. Loss는 terminal \(d(x_R,z)\)와 각 step velocity error의 평균을 합한다. 이때 \(c_r\)도 attention으로 갱신된다. `detach(c_r)`하면 recurrent condition에 흐르는 gradient가 달라져 논문 학습과 달라진다. 하지만 실제 구현에서는 memory 비용·checkpointing이 필요할 수 있으며, 이는 implementation 검토 항목이지 여기서 실험한 결과가 아니다.

GRPO에서는 같은 scene의 여러 candidate reward를 normalize한다. Reward는 progress/comfort/demo deviation의 조합이므로 **그 안에 명시적 모든 traffic rule/formal constraint가 들어 있다고 추정하지 않는다.** 높은 reward와 안전 인증은 다른 목표다.

## 5. 구현·배포 체크리스트

- **Coordinate:** ego `(x,y,heading)`, yaw 단위, camera frame, waypoint 시간 간격을 선언한다.
- **Mask:** missing route link/lane와 padded token을 attention/reconstruction에서 mask한다.
- **State:** candidate별·block별 condition을 독립 보관한다. 새로운 camera tick에는 fresh backbone initialization을 사용한다.
- **Train/infer:** teacher/future head/frozen decoder의 trainability와 실행 여부를 따로 관리한다.
- **Hardware:** NAVSIM RTX 4090과 실차 dual RTX 5090을 분리한다. 10Hz cadence, per-replica latency, sensor age, p99, controller queue를 각각 측정한다.
- **Safety:** safety-driver 개입에 의존한 실험을 자동 safe fallback으로 바꾸어 서술하지 않는다.
- **NPU 전이:** recurrent attention operator·KV/condition bandwidth·static shape·quantization drift를 측정해야 한다. 이 논문은 NPU 결과를 제공하지 않는다.
- **Metric:** v1/v2/navhard, single-sample/best-of-N, 전체/safety intervention을 명시한다.

## 6. 확인 질문과 답

**Q1. Qwen3-VL을 쓰면 EponaX는 자연어로 운전하는 VLA인가요?**

A. Language backbone과 navigation semantic alignment는 사용하지만 deployment action은 numeric trajectory다. 자유형 text instruction·CoT의 실제 action 영향은 별도 실험이 필요하다.

**Q2. 왜 latest frame row만 읽어도 history를 활용하나요?**

A. Causal backbone이 과거 관측에 attention한 hidden state이기 때문이다. 최종 frame의 raw feature만 읽는 것과 다르다.

**Q3. 10Hz이면 inference latency는 반드시 100ms인가요?**

A. 아니다. Parallel replica의 steady-state update cadence와 단일 요청의 observation-to-output latency가 다를 수 있다. Sensor-to-actuator delay도 별도다.

**Q4. NAVSIM 점수가 유사한데 실차 intervention이 다르면 무엇을 해야 하나요?**

A. Benchmark를 버리기보다 start-up·brake/avoid·traffic-light·navigation event를 분리하고 동일 traffic 조건의 반복 평가를 추가한다.

**Q5. Attention overlay가 보행자에 집중하면 안전한가요?**

A. 아니다. Saliency는 causality나 correct action을 보장하지 않는다. Target perturbation·counterfactual replay·failure review가 필요하다.

**Q6. Safety-related 12회만 보고 64회를 무시해도 되나요?**

A. 아니다. 두 범주 모두 중요하다. Rule-related error도 safety implication이 있으며 원문 category가 어떤 기준인지 함께 보존해야 한다.

## 7. 3회 학습 Roadmap

1. **45분:** `paper-ko.md` 3절+token 예제. 입력 shape와 recurrent state를 종이에 그린다.
2. **60분:** 4절+`references.md` WALT/Flow Matching/Flow-GRPO. Frozen/trainable module, reward와 time axis를 구분한다.
3. **45분:** 5절+`analysis.md`. Intervention category와 hardware/protocol 차이를 찾고 한 페이지 replication checklist를 작성한다.

## 검증 범위

이 문서의 두 Python fence는 생성 후 실제 interpreter로 실행하고 assertion을 확인한다. 실행 결과는 본 문서에 가짜로 기입하지 않고 run 검증 artifact에 남긴다. Trained network·dataset rollout·real vehicle·NPU benchmark는 실행하지 않았다. Figure 원문/라이선스 정보는 `paper-ko.md`와 `metadata.json`을 참조한다.
