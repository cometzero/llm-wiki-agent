---
title: "WAM 대 VLA — 통제 실험·flow·attention mask 학습"
source_url: https://arxiv.org/html/2612.41454v1
hf_url: https://huggingface.co/papers/2612.41454
arxiv_id: "2612.41454"
arxiv_url: https://arxiv.org/abs/2612.41454v1
pdf_url: https://arxiv.org/pdf/2612.41454v1
week: 2026-W52
ingested_at_kst: "2026-12-30"
selected_reason: "training-only world supervision을 numerical action·runtime 비용과 분리하여 학습"
source_license: "arXiv perpetual non-exclusive distribution license"
---

# 학습 목표

이 자료는 논문을 대체하는 번역이 아니라 **독자적으로 만든 실험 설계·수식·toy 예제**다. 학습을 마치면 ‘미래를 학습한다’와 ‘배포에서 미래를 생성한다’를 구별하고, 한 점수표에서 공정한 비교를 방해하는 변수를 찾을 수 있어야 한다.

## 1. 선수 지식과 용어

- Transformer의 query/key/value: 현재 token이 어떤 context를 읽을지 정한다.
- supervised imitation learning: demonstration의 action을 목표로 policy를 학습한다.
- continuous action chunk: 여러 시점의 numerical command를 한 번에 예측한다.
- ODE/Euler update: velocity field를 작은 step으로 적분한다.

| 용어 | 여기서의 의미 | 흔한 오해 |
|---|---|---|
| VLA | vision/language context에서 action을 만드는 policy | 항상 자유형 CoT를 출력함 |
| WAM | world prediction과 action learning의 결합 | 항상 배포에서 영상 rollout이 필요함 |
| VCT | video co-training objective | action 입력에 정답 미래를 제공함 |
| Joint | future token과 action의 동시 생성·상호 conditioning 구성 | 기본 WAM과 inference 비용이 같음 |
| MoT | backbone/expert의 layerwise attention 연결 | 같은 설계면 같은 weight를 공유함 |
| chunk latency | 한 번의 chunk 예측 시간 | robot controller Hz의 역수 |
| closed-loop | 실행 결과를 관측하여 다음 action을 갱신 | 어떤 지연에서도 안전함 |

## 2. 먼저 고정할 변수부터 적기

새 policy가 좋아졌다면 다음 네 가지를 먼저 적는다.

1. 같은 observation, action 좌표계, data split인가?
2. action expert의 layer/width와 generation step이 같은가?
3. epoch가 같은가, update가 같은가, 아니면 compute가 같은가?
4. 모델 자체 평가인가, runtime/controller까지 포함한 system 평가인가?

선정 논문은 이 중 여러 항목을 맞추지만 pretrained backbone과 보조 학습 objective까지 같지는 않다. 그래서 ‘내 실험에서 이 조건의 모델이 더 좋았다’와 ‘이 모델 계열이 본질적으로 더 우수하다’의 거리를 유지한다.

## 3. Step-by-step: auxiliary video loss가 배포에 남는 방법

```mermaid
flowchart LR
    D[demonstration: 현재 + 미래 + action] --> R[shared representation]
    R --> AL[action loss]
    R --> VL[training-only video loss]
    AL --> U[backbone / expert update]
    VL --> U
    U --> P[배포된 current-context policy]
    P --> C[numerical action chunk]
```

수업용으로 observation을 x, backbone을 f, action decoder를 g, 미래 predictor를 h라고 쓰자. 학습 objective를 다음처럼 생각할 수 있다.

\[
z=f_\phi(x),\quad
J(\phi,\theta,\psi)=J_{action}(g_\theta(z))+\lambda J_{future}(h_\psi(z)).
\]

배포에서는 h를 호출하지 않고 g(f(x))만 써도 된다. 학습 중 두 loss가 f를 바꾸었기 때문이다. 이것은 모든 auxiliary objective가 성공한다는 증명이 아니다. representation capacity와 loss conflict, target 품질에 따라 악화할 수도 있다. 논문의 w/o VCT ablation은 해당 설정에서 도움이 되었는지를 검사한다.

## 4. Flow time과 physical time을 분리하기

수업용 1D 예제에서 목표 command를 u, noise를 n이라고 하자.

\[
x(t)=(1-t)u+tn,\qquad \frac{dx}{dt}=n-u.
\]

이 parameterization은 t=0이 data, t=1이 noise다. 생성은 t=1→0으로 진행하므로 Euler step의 dt가 음수다. ‘denoising 10 step’은 10개의 robot action이나 10개의 물리 timestep이 아니다. 완성된 chunk 안에는 별도로 32개의 물리 action이 있다.

아래는 **완벽한 target velocity를 이미 아는 수업용 oracle**다. 실제 network를 학습하거나 논문의 policy를 구현한 것이 아니다.

```python
u = [0.25, -0.5, 0.75]
noise = [1.25, 1.5, -0.25]
x = noise.copy()
v = [n - target for n, target in zip(noise, u)]
steps = 10
dt = -1.0 / steps
for _ in range(steps):
    x = [a + dt * b for a, b in zip(x, v)]
assert max(abs(a - b) for a, b in zip(x, u)) < 1e-12
print('oracle reverse-flow endpoint verified:', [round(a, 3) for a in x])
```

실제 모델에서는 v가 context·현재 noisy action·t에 의존하고 오차가 생긴다. 실물 안전을 평가하려면 별도의 simulator/hardware rollout과 실패 감시가 필요하다.

## 5. Attention mask를 작은 계약으로 읽기

future-supervised policy가 정답 미래를 action 입력으로 새게 만들면 action-only deployment와 학습 조건이 달라질 수 있다. 단순화한 세 block을 current/future/action으로 두고, row=query, column=key라고 하자. 기본형에서 action→future는 금지되어야 한다. 그러나 future→current는 허용되어 미래 objective가 current representation을 학습시킬 수 있다.

아래는 mask 구조와 산술의 교육용 검증이다. 신경망 forward/backward를 재현하지 않는다.

```python
from math import isclose
names = ['current', 'future', 'action']
mask = [[1, 0, 0], [1, 1, 0], [1, 0, 1]]
assert mask[names.index('action')][names.index('future')] == 0
assert mask[names.index('future')][names.index('current')] == 1
assert mask[names.index('current')][names.index('action')] == 0
wins, ties, losses = 62, 20, 32
assert wins + ties + losses == 114
assert isclose((399.91 / 83.25), 4.803723723723724)
# nominal data×epoch 일치가 windows/update 일치를 보장하지 않음
assert 2 * 10 == 4 * 5
updates_a = 14 * 3427
updates_b = 48380
assert updates_a == 47978 and updates_a != updates_b
print('mask and denominator checks passed; update gap:', updates_b - updates_a)
```

mask의 영향과 objective의 영향은 다르다. 연결만 열어 놓는다고 학습이 잘되는 것도 아니고, attention score가 높다고 causal safety 근거가 되는 것도 아니다.

## 6. 실행·배포 체크리스트

- **Action schema**: joint target인지 relative end-effector인지 확인하고 bounds·frame·단위를 명시한다.
- **실행 horizon**: prediction horizon과 receding horizon을 구별한다. Franka는 32개를 예측하고 그중 16개를 30Hz로 실행한다.
- **freshness**: observation 취득 시각부터 다음 feedback까지를 기록한다. GPU inference 시간만 측정하지 않는다.
- **profile**: cold compilation/warm-up, batch, image size, text 재인코딩, transport 포함 여부를 고정한다.
- **memory**: text encoder·VAE·precision·optimizer state를 parameter budget에서 누락하지 않는다.
- **objective ablation**: 기존 backbone의 video prior와 downstream VCT 효과를 분리한다.
- **safety**: auxiliary world loss가 force limit·collision check·emergency stop을 대신하지 않는다.
- **NPU 이전**: operator 지원·BF16/FP32 혼합·KV memory·shape·quantization을 실기기에서 확인해야 한다. 이 논문에는 NPU 결과가 없다.

## 7. 질문과 답

**Q1. video objective를 없애도 architecture가 같다면 성능도 같은가?**
아니다. deployment computation이 같아도 학습된 representation이 다르다. 저자의 여섯 설정에서 w/o VCT가 더 낮았다.

**Q2. 62/114 task 승수는 모든 benchmark에서 과반 승리를 뜻하는가?**
아니다. benchmark별 분포가 다르며 LIBERO는 16/40승이다.

**Q3. language perturbation에서 WAM이 높으면 언어 이해가 언제나 더 뛰어나다고 결론내려도 되는가?**
아니다. task conditioning과 특정 instruction shift 결과이지 범용 QA·semantic grounding 전체의 순위가 아니다.

**Q4. Joint가 가장 높으니 무조건 배포해야 하는가?**
아니다. additional success와 약 400ms offline chunk latency를 같은 구성에서 비교하고 시스템 deadline을 검증해야 한다.

**Q5. 실물 78% 대 72%면 최신 최고 성능인가?**
아니다. 같은 실험의 external π0.5는 93%이며 통제 조건이 다르다. 표준 네 task의 결과를 전체 manipulation SOTA로 확대하지 않는다.

**Q6. 학습 예제가 통과하면 policy도 재현한 것인가?**
아니다. 예제는 reverse-flow 방향·mask·분모·update 산술만 검증한다. dataset 학습·simulation success·real robot 안전성은 검증하지 않았다.

## 8. 90분 읽기 로드맵 — 제안

- 15분: [해설](paper-ko.md)의 비교 단위·세 가지 분모.
- 25분: [원문 Method](https://arxiv.org/html/2612.41454v1#S3)와 [Appendix A](https://arxiv.org/html/2612.41454v1#A1), gradient/mask를 손으로 그리기.
- 20분: [원문 §5](https://arxiv.org/html/2612.41454v1#S5), VCT와 Joint의 구분.
- 15분: 위 두 Python block 실행 후 parameterization 방향 바꿔 보기.
- 15분: [분석](analysis.md)의 driving 전이 실험을 한 장의 protocol로 작성하기.

다음 질문: sensor·trajectory decoder·data split을 고정한 AD 실험에서 training-only future prediction은 어떤 perturbation에 도움이 되고, 그 이득은 closed-loop safety에서도 유지될까?
