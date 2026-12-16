---
title: "ReWAM 핵심 기술 학습: Latent Consistency와 Training-Only World Supervision"
source_url: https://arxiv.org/html/2612.22746v1
hf_url: https://huggingface.co/papers/2612.22746
arxiv_id: "2612.22746"
arxiv_url: https://arxiv.org/abs/2612.22746
pdf_url: https://arxiv.org/pdf/2612.22746
week: "2026-W51"
ingested_at_kst: "2026-12-16"
selected_reason: "Representation→dynamics→numerical action을 예제 중심으로 연결하고 안전한 해석 범위를 학습"
---

# ReWAM 핵심 기술 학습

## 1. 먼저 알아야 할 것

- Transformer의 Q/K/V, attention mask: '어떤 token이 어떤 token을 볼 수 있는가'를 결정합니다.
- Autoencoder와 representation: pixel을 압축하는 것과 action에 유용한 정보를 남기는 것은 다른 목적입니다.
- Imitation learning: expert trajectory를 target으로 action을 학습합니다.
- Flow matching: noise에서 data로 이동하는 vector field를 학습합니다. Denoising time τ와 4초 trajectory의 physical time t를 구분해야 합니다.
- 역전파: inference에 쓰지 않는 branch도 training loss를 통해 쓰이는 parameter를 개선할 수 있습니다.

## 2. 용어 사전

| 용어 | 직관 | 혼동하면 안 되는 것 |
|---|---|---|
| World representation | scene의 학습 가능한 좌표계 | 실제 세계의 완전한 물리 상태 |
| IDM | 움직이는 영상을 보고 어떤 ego motion이었는지 복원 | 미래를 보지 않는 planner |
| WM | action을 주면 future representation을 예측 | 안전하게 action을 선택하는 policy |
| WAM | world와 action을 공동으로 모델링 | 항상 inference에서 둘 다 생성하는 모델 |
| Action grounding | 추상 token을 meter/radian trajectory와 연결 | 자연스러운 설명문 생성 |
| Clean token | noise를 넣지 않는 conditioning token | 측정 오차가 절대 없는 sensor |
| KV cache | attention에서 재사용하는 key/value | 반드시 detach된 상수 tensor |
| Stop-gradient | forward 값은 같지만 backward 연결 차단 | forward branch를 삭제 |
| Appearance-agnostic | RGB decoder 경유 없이 평가 | 편향이 완전히 없는 평가 |
| Closed-loop | action 후 변한 관측으로 다음 action 결정 | 단순 future trajectory 예측 |

## 3. 세 task를 하나의 자동차 장면으로 이해하기

현재 교차로 영상을 f0, 앞으로 이동할 경로를 a라고 합시다.

1. **IDM:** 현재부터 몇 초 뒤까지 영상을 보여 주고 '차가 실제로 어떻게 이동했나요?'를 복원합니다. 관측에 action이 읽혀야 합니다.
2. **WM:** 현재 history와 '이 경로로 우회전한다'는 action을 주고 future latent를 생성합니다.
3. **Consistency test:** 생성 future를 IDM에 다시 넣습니다. IDM이 '직진했다'고 읽으면 우회전 조건과 맞지 않습니다. 영상이 예쁘더라도 action consistency가 부족합니다.
4. **WAM:** 현재 history만으로 future/action을 함께 학습합니다. 어떤 representation이 앞선 두 진단에서 강한지와 실제 planner score를 비교합니다.

```mermaid
flowchart TD
    C[History plus chosen trajectory] --> WM[World model]
    WM --> F[Predicted future latents]
    F --> IDM[Frozen IDM]
    IDM --> A[Recovered trajectory]
    C --> GT[Condition trajectory]
    A --> ERR[ADE FDE Overall]
    GT --> ERR
    F -. not needed for main consistency score .-> RGB[RGB visualization]
```

이 score는 WM이 생성한 latent와 IDM이 읽는 방식에 함께 의존합니다. 그래서 shared-IDM 및 reconstruction-reference control이 필요합니다.

## 4. 숫자로 보는 consistency — 교육 예제 1

아래는 **가상의 2D trajectory**이며 논문 실험값이 아닙니다. 원문은 yaw도 action에 포함하지만 ADE/FDE 예시는 위치만 계산합니다. Overall은 ADE와 FDE의 평균입니다. Heading metric이나 collision 판정이 아닙니다.

```python
from math import hypot, isclose

def metric(condition, recovered):
    assert len(condition) == len(recovered) and len(condition) > 0
    errors = [hypot(a[0]-b[0], a[1]-b[1])
              for a, b in zip(condition, recovered)]
    ade = sum(errors) / len(errors)
    fde = errors[-1]
    return ade, fde, (ade + fde) / 2

chosen = [(1, 0), (2, 0), (3, 0)]
consistent = [(1, 0.1), (2, 0.1), (3, 0.1)]
wrong_turn = [(1, 1), (2, 2), (3, 3)]
good = metric(chosen, consistent)
bad = metric(chosen, wrong_turn)
assert all(isclose(v, 0.1) for v in good)
assert bad == (2.0, 3.0, 2.5)
print('toy consistency:', good, bad)

# 原文 Appendix A.4: last-observed-ego-frame absolute coordinates.
def normalize(x, y, yaw):
    return 2*x/50 - 1, y/10, yaw/1.2

def denormalize(xn, yn, pn):
    return (xn+1)*25, yn*10, pn*1.2

pose = (12.5, -2.0, 0.3)
restored = denormalize(*normalize(*pose))
assert all(isclose(a, b) for a, b in zip(pose, restored))
print('coordinate round trip:', restored)
```

**핵심:** Numerical grounding은 값의 범위뿐 아니라 기준 좌표계·단위·시간까지 계약으로 정의해야 합니다. 위 역변환이 맞더라도 vehicle controller의 안전성은 검증되지 않습니다.

## 5. ETI를 backward 관점에서 이해하기

DIE에서는 world/action future를 서로 보지 않도록 막습니다. 두 branch가 clean context를 공유해도 world loss가 action-specific parameter에 직접 닿는 경로가 약할 수 있습니다. ETI는 world가 action token을 보도록 바꿉니다. Action은 world를 보지 않기 때문에 inference에서 world를 생략할 수 있습니다.

```mermaid
flowchart LR
    C[Clean context] --> A[Action parameters theta_a]
    A --> R[Differentiable 3-step action rollout]
    R --> K[Clean action KV]
    K --> W[World prediction]
    W --> L[World loss]
    L -. gradient through KV and rollout .-> A
```

여기서 'execute-then-imagine'는 **학습 계산의 dependency**입니다. 차량이 실제로 위험한 action을 먼저 실행하고 나중에 미래를 상상한다는 운행 절차가 아닙니다.

### 교육 예제 2: 같은 forward, 다른 gradient

아래 scalar model은 실제 MoT·KV·Euler rollout의 재현이 아닙니다. Chain rule의 의미만 확인합니다. w_pred=θ_w·(θ_a·c), world loss=(w_pred−target)^2라고 합시다. Action cache를 detach하면 forward 값은 그대로지만 world loss의 θ_a gradient는 0입니다.

```python
from math import isclose

def forward(theta_a, theta_w=3.0, c=2.0, target=5.0):
    action_cache = theta_a * c
    world_pred = theta_w * action_cache
    return (world_pred - target)**2

theta_a, theta_w, c, target = 1.0, 3.0, 2.0, 5.0
cache = theta_a * c
loss = forward(theta_a)
analytic = 2 * (theta_w*cache - target) * theta_w * c
h = 1e-6
finite_diff = (forward(theta_a+h) - forward(theta_a-h)) / (2*h)
assert isclose(analytic, finite_diff, rel_tol=1e-8)
stop_gradient = 0.0  # the detached cache is constant for backward
assert loss == (theta_w*cache-target)**2
assert analytic != stop_gradient
print('world-loss forward:', loss)
print('full gradient:', analytic, 'finite difference:', round(finite_diff, 6),
      'detached world-to-action gradient:', stop_gradient)

# Published Table 4 values: compare configurations, not control rates.
iwe_ms, eti_ms = 214, 59
print('reported-latency ratio:', round(iwe_ms / eti_ms, 3))
print('navhard score difference:', round(39.3 - 37.8, 1), 'points')
```

Finite difference는 원래 연결된 함수의 derivative를 확인합니다. Detach된 gradient는 모델이 정의한 autodiff graph에서 차단되는 것이므로 수학적으로 원 함수가 갑자기 변한 것이라고 설명하면 안 됩니다. 실제 ETI는 direct action loss도 함께 가지므로 world-to-action gradient가 0이어도 action expert 전체 gradient가 0인 것은 아닙니다.

## 6. Flow matching 수식과 부호

논문은 x_τ=(1−τ)x+τε, 즉 τ=1에서 noise, τ=0에서 data인 표기입니다. 예측 clean x를 (x_τ−x_hat)/max(τ,0.05)로 velocity화합니다. Euler sampling은 τ가 감소하는 방향으로 진행하므로 update의 dt가 음수입니다. 'velocity가 noise−data 방향인데 왜 data로 가나?'라는 질문은 time 방향을 함께 보면 해결됩니다.

Training time shift τ=5u/(1+4u)는 더 noisy한 상태에 학습 sample을 배치합니다. World/action의 time을 독립적으로 sample하는 것과 두 modality의 physical future timestamp를 다르게 쓰는 것은 전혀 다른 문제입니다.

## 7. 구현·배포 체크리스트 — 제안이며 실행 결과 아님

1. Encoder별 shape, token count, normalization statistics를 고정합니다. Latent scale 차이를 무시하면 loss 비교가 왜곡될 수 있습니다.
2. Mask를 unit test해 future information leakage를 막습니다. IDM/WM/IWE/ETI에서 참조 방향이 다릅니다.
3. ETI-cache rollout·K/V path에 detach/no-grad가 실수로 들어가지 않았는지 gradient hook으로 확인합니다. Inference cache optimization을 training에 그대로 가져오지 않습니다.
4. Inference export는 action-only로 하되 encoder와 action expert의 실제 operator·memory·synchronization을 함께 profile합니다.
5. NPU는 compiler support·quantization 오차·CPU fallback·peak memory·worst-case latency를 별도 측정합니다. 이 논문이 NPU benchmark를 제공하지는 않습니다.
6. 실차라면 input timestamp, ego-frame conversion, trajectory feasibility, collision envelope, independent fallback을 검증합니다.

## 8. 확인 질문과 답

**Q1. 왜 FID가 낮아도 driving이 나쁠 수 있나요?**
A. 영상 분포가 그럴듯해도 ego motion이 조건 trajectory와 다를 수 있고, decoder fidelity도 지표에 섞입니다.

**Q2. World-to-action gradient를 쓰는데 왜 inference world가 필요 없나요?**
A. Training loss의 dependency와 runtime action의 dependency는 다릅니다. ETI에서는 action이 world를 참조하지 않고 world만 action을 참조합니다.

**Q3. 59ms와 39.3을 동시에 달성하나요?**
A. 아닙니다. 59ms ETI-cache의 navhard는 37.8, 39.3 IWE는 214ms입니다.

**Q4. Bench2Drive 표 7은 closed-loop인가요?**
A. 이 표의 zero-shot L2/collision은 fixed-horizon open-loop 평가입니다. 별도의 HUGSIM 부록이 plan execution과 관측 feedback을 제공합니다.

**Q5. Default DINOv3가 모든 metric에서 우수한가요?**
A. 아닙니다. V-JEPA 2.1이 Bench2Drive 평균 collision에서 더 좋고, comfort에서도 다른 model이 우수할 수 있습니다.

**Q6. Generation이 1분 안정적이면 실제로 1분 안전하게 운전하나요?**
A. 아닙니다. Generated latent loop, simulator feedback, real-world driving은 서로 다른 증거 수준입니다.

**Q7. 위 Python 예제로 검증한 것은 무엇인가요?**
A. Toy metric·좌표 역변환·chain rule·표 수치 연산뿐입니다. Learned policy와 simulation performance를 재현하지 않았습니다.

## 9. 짧은 읽기 로드맵

- 1회차: paper-ko.md의 초록·표 4·분석의 protocol 표를 읽고 IWE/ETI configuration을 분리해 말해 보세요.
- 2회차: 수식 1–4와 교육 예제 1로 IDM과 planner 차이를 설명해 보세요.
- 3회차: 수식 6–8과 교육 예제 2로 detach ablation의 의미를 설명해 보세요.
- 4회차: 부록 B.6/B.7을 읽고 evaluator bias·encoder confound의 남은 부분을 적어 보세요.
- 5회차: HUGSIM과 generated one-minute rollout을 비교해 deployment에 부족한 증거를 정리하세요.

출처: [ReWAM v1](https://arxiv.org/html/2612.22746v1), 특히 §2, Appendix A.4–A.6/B.3/B.6/C.2. Toy code와 설명은 독자 작성입니다.
