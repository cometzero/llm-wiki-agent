---
title: "VLM-VLA 능력 전이 — 핵심 기술 학습"
source_url: https://arxiv.org/html/2612.05699v1
hf_url: https://huggingface.co/papers/2612.05699
arxiv_id: "2612.05699"
arxiv_url: https://arxiv.org/abs/2612.05699
pdf_url: https://arxiv.org/pdf/2612.05699
week: 2026-W50
ingested_at_kst: "2026-12-09 09:40 KST"
selected_reason: "상관관계·counterfactual intervention·representation mapping을 numerical-action VLA 관점에서 학습"
---

# 핵심 기술 학습: 잘 보는 능력이 행동에 어떻게 연결되는가

## 1. 준비 지식과 이번 주 학습 목표

Image token, Transformer hidden state, supervised learning, gradient, vector inner product, train/test split을 알고 시작하면 좋다. 이번 목표는 이름을 외우는 것이 아니라 아래 네 질문에 답하는 것이다.

1. VQA accuracy와 policy success는 어떤 의미에서 다른 metric인가?
2. Strong backbone을 써도 action 성능이 낮을 수 있는 이유는 무엇인가?
3. Activation patching은 correlation보다 어떤 추가 증거를 주며 무엇은 주지 못하는가?
4. Robot joint-position chunk 실험을 driving trajectory 연구로 옮기려면 무엇을 다시 검증해야 하는가?

## 2. Glossary

| 용어 | 쉬운 설명 | 혼동하지 말 것 |
|---|---|---|
| VLM | 이미지와 언어를 함께 처리하는 model | Robot actuator가 자동으로 연결되는 것은 아님 |
| VLA | 시각·언어 context에서 실행 action을 생성하는 policy | Text explanation만 잘하는 모델과 구분 |
| Action grounding | Instruction/visual evidence를 실제 action 표현으로 연결 | 문장이 그럴듯한 것과 다름 |
| MV / MVS | 여러 camera / 여러 camera와 시간 history | 같은 question에 input만 추가한 실험이라고 자동 가정하지 않기 |
| Projector | Backbone feature를 action model feature space로 바꾸는 module | 고정 좌표의 camera projection과 다른 의미 |
| Action DiT | Action token을 condition에 맞게 처리하는 diffusion/flow 계열 Transformer | Video 생성 module이 아님 |
| Counterfactual | 다른 요소는 고정하고 원인 후보를 바꾼 조건 | 모든 현실 변수를 완벽 통제한 세계라는 보장은 없음 |
| Activation patching | 한 run의 hidden tensor를 다른 run에 주입 | Weight fine-tuning과 다름 |
| Pearson r | 값의 선형 동행 | Causality나 확정적 예측 아님 |
| Spearman rho | 순위의 동행 | 작은 표본의 불확실성을 제거하지 않음 |
| Layer-matched random | Layer별 channel 수를 맞춘 random baseline | 위치·분포를 전혀 맞추지 않은 무작위와 구분 |
| Ridge regression | 큰 weight를 벌점으로 억제하는 linear regression | Channel overlap을 robot success로 바꾸지 않음 |

## 3. Architecture를 한 단계씩 이해하기

```mermaid
flowchart TD
 I[3 camera current / 3 camera × 3 time] --> V[VLM vision encoder + language backbone]
 L[Task instruction] --> V
 V --> P[각 layer feature projector]
 N[Noisy numerical action tokens] --> A[Action DiT]
 P --> A
 A --> F[4 flow integration steps]
 F --> C[50 × 14 normalized absolute joint command]
 C --> E[Environment execution / new observation]
 E --> I
```

### 3.1. 이해와 실행을 분리하기

'빨간 block을 파란 block 왼쪽으로 옮겨라'를 이해하는 것은 target/reference와 방향을 해석하는 일이다. 실제 실행은 어떤 joint position을 언제 명령할지 정하는 일이다. Semantics가 맞아도 grasp·placement가 실패할 수 있다. 논문에서 큰 모델의 block sorting 실패는 이 간극을 보여 주는 사례다.

### 3.2. Layerwise feature의 의미

마지막 layer만 읽는 대신 여러 depth의 feature를 action model에 전달한다. Depth마다 visual detail, semantic relation, instruction-conditioned context가 다른 형태로 표현될 수 있다. 그렇다고 'layer 28은 특정 인간 능력의 전용 회로'라고 이름 붙일 수는 없다. Patching은 그 tensor가 selected pair의 action 방향에 영향을 줄 수 있음을 보여 준다.

### 3.3. Flow generation과 physical control time

논문의 chunk는 50개 command이며 각 command는 14D다. 네 integration step은 하나의 chunk를 생성하는 algorithmic step 수다. Controller가 명령을 몇 Hz로 소비하는지, chunk 중 몇 개를 실행하고 언제 새 observation으로 replan하는지는 별도의 contract다. 네 step을 4Hz로 읽으면 안 된다.

## 4. 핵심 식을 숫자로 이해하기: action 방향 projection

Recipient action a_r, donor action a_d, patched action a_p가 있다고 하자. d=a_d−a_r가 우리가 관심 있는 변화 방향이다. q=dot(a_p−a_r,d)/dot(d,d)는 patched 변화 중 d 방향의 비중이다.

- q=0: donor 방향 성분이 없다. Orthogonal action 변화는 있을 수 있다.
- q=1: donor 방향 성분을 전부 복원했다. Orthogonal error까지 0이라는 뜻은 아니다.
- q<0: donor의 반대 방향으로 움직였다.
- q>1: donor 방향을 지나쳤다. Success가 100%를 넘었다는 뜻이 아니다.

다음 예제는 논문의 모델을 실행하는 코드가 아니라 식 (2)의 의미를 검증하는 **독립 교육 toy**다.

```python
from math import isclose

recipient = [0.0, 0.0]
donor = [2.0, 0.0]
patched = [0.5, 3.0]
direction = [d - r for d, r in zip(donor, recipient)]
shift = [p - r for p, r in zip(patched, recipient)]
denominator = sum(x*x for x in direction)
assert denominator > 0  # donor/recipient가 같으면 이 지표는 정의되지 않음
q = sum(x*y for x, y in zip(shift, direction)) / denominator
assert isclose(q, 0.25)
# q는 x 방향 1/4 이동만 읽는다. y 방향의 큰 오차는 가려져 있다.
residual_sq = sum((s - q*d)**2 for s, d in zip(shift, direction))
assert isclose(residual_sq, 9.0)
print(f"projection q={q:.2f}; orthogonal residual squared={residual_sq:.1f}")
```

실무 메모: q만 보고 model이 correct action을 생성했다고 주장하지 말고 residual norm, physical bounds, rollout outcome을 함께 확인한다. Fixed inference noise도 중요하다. Noise가 달라지면 patch 효과와 generation stochasticity가 섞인다.

## 5. Correlation을 읽을 때 sample의 정체부터 보기

논문에는 수천 VQA question과 task별 100 rollout이 있다. 하지만 main correlation의 점은 **다섯 backbone**이다. Task episode 수는 policy success 추정의 noise를 줄일 수 있어도 새로운 backbone을 만들어 주지 않는다. Training seed 42 하나는 optimizer/seed variance를 충분히 평가하지 못한다.

다섯 점의 exact rank permutation은 가능한 success 순서 전체를 열거할 수 있다. 아래 예제는 의도적으로 논문 값의 재현이 아닌 인공 rank 데이터다. Near-perfect ranking도 n=5에서는 양측 p가 작아지기 어렵다는 감각을 준다.

```python
from itertools import permutations
from math import isclose

x = (1, 2, 3, 4, 5)
y = (1, 2, 3, 5, 4)

def rho_of_ranks(a, b):
    n = len(a)
    return 1 - 6*sum((u-v)**2 for u, v in zip(a, b))/(n*(n*n-1))

observed = rho_of_ranks(x, y)
null = [rho_of_ranks(x, p) for p in permutations(y)]
p_value = sum(abs(r) >= abs(observed)-1e-12 for r in null)/len(null)
assert len(null) == 120
assert isclose(observed, 0.9)
assert isclose(p_value, 1/12)
print(f"n={len(x)}, permutations={len(null)}, rho={observed:.1f}, exact two-sided p={p_value:.6f}")
```

이 toy가 논문의 correlation을 독립 재현한 것은 아니다. 실제 재현에는 input별 VQA 정확도, policy success, cohort, ties 처리, permutation protocol을 맞춰야 한다. P-value는 effect size·실무 가치·안전성의 대체 지표가 아니다.

## 6. Channel mapping을 단계별로 읽기

1. 같은 scene의 Q1 또는 Q2 counterfactual pair를 만든다.
2. VLM에서 answer-logit 차이, VLA에서 donor action 방향을 readout으로 정한다.
3. Gradient × activation difference로 channel별 intervention sensitivity를 근사한다.
4. 양방향에서 안정적인 channel을 고르고 layer/channel 위치를 binary vector로 만든다.
5. 120 pair에서 ridge map을 fit한다. 같은 pair의 x와 y를 단순 비교하는 대신 VLM 위치가 VLA 위치를 예측하는지 조사한다.
6. 8 held-out pair에서 top-K overlap을 측정한다.
7. Layer별 개수를 맞춘 random VLM channel, 자주 등장한 VLA channel baseline과 비교한다.

중요한 질문은 '얼마나 overlap하는가'뿐 아니라 '기본 빈도만 알아도 얼마나 맞히는가'다. Q2의 15.05 대 14.92%는 작은 차이이므로 강한 semantic-transfer localization이라고 포장하지 않는다. Train/test pair가 비슷한 scene을 공유한다면 scene-level split이나 object/layout hold-out을 추가하는 것이 좋은 후속 실험이다. 이는 본 자료의 제안이다.

## 7. Implementation·deployment checklist

### Data contract

- Camera order와 timestamp를 고정하고 MVS를 earliest→latest 순으로 구성한다.
- Frame offset −30/−15/0은 30fps에서의 −1/−0.5/0초다. 다른 fps에 그대로 복사하지 않는다.
- RGB preprocessing과 image-grid strategy가 backbone마다 다름을 metadata에 기록한다.
- Action normalization/denormalization, joint ordering, absolute/relative convention을 분명히 한다.

### Training contract

- Backbone size와 action expert depth/width를 구분한다.
- Equal update, equal token, equal FLOPs, equal wall-time는 서로 다른 비교다.
- 2B/4B reversal을 보고 backbone capability가 쓸모없다고도, head width만 늘리면 항상 된다고도 결론짓지 않는다.

### Runtime/safety contract

- Layerwise hidden tensor의 lifetime·memory·device transfer 비용을 profile한다.
- Observation timestamp와 action execution timestamp 사이 age를 기록한다.
- Joint limit, velocity/acceleration, collision check, stop/recovery는 별도로 설계한다.
- Patching은 실험적 intervention이지 production safety correction 알고리즘으로 검증된 것이 아니다.
- NPU로 옮길 때 operation support·attention shape·dynamic image count·quantization sensitivity를 따로 시험한다. 논문에는 해당 benchmark가 없다.

## 8. 자율주행으로 사고 실험하기

Robot의 target/reference object를 driving의 lead vehicle/lane relation으로 바꿔 보자. Image와 route를 고정하고 상대 차량의 위치만 바꾸는 Q1형 실험, image를 고정하고 route instruction을 바꾸는 Q2형 실험을 제안할 수 있다. 다만 image edit의 physical plausibility, map와 sensor consistency, trajectory feasibility를 검증해야 한다. Joint command의 q 대신 trajectory direction projection을 쓰더라도 collision/TTC/comfort와 closed-loop success는 별도다.

이는 **전이 가능한 연구 설계 아이디어**이지 논문에서 수행한 autonomous driving 실험이 아니다. WorldBench taxonomy에서는 numerical action과 implicit representation transfer의 접점에 놓고 읽는다.

## 9. 학습 질문과 답

**Q1. 왜 'VLM이 더 좋으면 VLA도 항상 좋다'가 틀린가?**
Action expert, training data, optimization budget, input interface가 backbone 능력을 활용하는 정도를 바꾼다. Main MV 실험의 4B/2B 순위 역전이 반례다.

**Q2. q=0.2369이면 성공률이 23.69% 증가했는가?**
아니다. Normalized action difference의 donor 방향 성분을 측정한 값이다. 전체 command error나 outcome success와 다르다.

**Q3. History가 success를 올리는데 matched correlation은 왜 낮아질 수 있나?**
모든 모델의 absolute success가 올라도 모델별 변화량과 순위·선형 간격이 달라질 수 있다. Ceiling, head capacity, sample size 등의 영향도 가능하다.

**Q4. Task separability 감소는 catastrophic forgetting의 증거인가?**
그 자체로 충분하지 않다. Task label을 구별하는 geometry가 바뀐 것이지 모든 정보가 사라졌음을 증명하지 않는다. Capability output 및 causal action test를 함께 봐야 한다.

**Q5. Closed-loop라면 실제 deployment에 충분한가?**
아니다. 본 연구는 simulator robot suite다. Real-world distribution, perturbation, sensor timing, safety fallback, latency deadline은 추가 검증 대상이다.

## 10. 짧은 reading roadmap

- 1일차: paper-ko.md Abstract·1절·3절을 읽고 네 category/네 input을 직접 분류한다.
- 2일차: PI-v3 I/O와 50×14 representation을 그림 없이 설명한다. π0와 StarVLA 참고문헌을 확인한다.
- 3일차: 위 projection toy를 바꾸어 q<0, q>1, orthogonal residual 사례를 만든다.
- 4일차: 다섯 backbone correlation의 분모·seed·p-value를 설명한다. Input-matched subset의 의미를 정리한다.
- 5일차: Q1/Q2 설계와 baseline을 비판하고 driving용 후속 실험 하나를 구상한다. 안전 보증과 연구 evidence의 경계를 함께 적는다.

이 자료의 Python 두 block은 final Markdown에서 추출해 실행 검증한다. 모델 학습이나 robot policy 성능을 재현하는 code는 포함하지 않는다.
