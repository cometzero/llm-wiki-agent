---
title: "Execute-Then-Imagine"
type: concept
tags: [world-action-model, training, efficient-inference]
sources: [rewam-2612-22746-paper-ko, rewam-2612-22746-analysis, rewam-2612-22746-learning]
last_updated: 2026-12-16
---

# Execute-Then-Imagine

[[ReWAM]]의 ETI는 **action은 future-world token을 보지 않고 world가 future-action token을 보는** 비대칭 학습 dependency다. World loss가 action expert를 학습시키되 planning inference에서는 action path만 실행할 수 있다. 실제 차량이 위험한 action을 실행한 뒤 안전성을 생각한다는 뜻이 아니다.

## Variants and gradient

ETI-sync는 noisy action token으로 world를 condition한다. ETI-cache는 3-step differentiable action rollout 후 clean action을 τ_a=0에서 다시 처리한 layerwise K/V를 world expert에 제공한다. Rollout/cache는 detach하지 않아 world supervision이 action expert로 역전파된다. World prediction을 할 때만 cache path가 필요하고 action-only planning에는 생략한다.

Stop-gradient ablation은 forward cache value를 유지하면서 backward만 차단한다. Navhard EPDMS는 ETI-cache 37.8, stop-grad 36.3, no-world 31.8로 보고된다. 이는 해당 학습 통로의 기여를 지지하지만 차량 안전 보장은 아니다.

## Trade-off

A100 encoder 포함·decoder 제외 complete planning path에서 ETI-cache는 59ms로 navtest 91.6 PDMS를 유지한다. IWE는 214ms, navhard 39.3이며 ETI-cache의 navhard는 37.8이다. 모든 benchmark에서 무손실인 가속이나 NPU 수치가 아니다.

## Connections

- [[WorldActionConsistency]] — training interaction이 아니라 future action-following의 평가.
- [[WorldActionModel]] — runtime future generation과 training supervision을 구분.
- [[OSWAM]] — structured initial action과 denoising step reduction은 다른 효율화 축.
- [[rewam-2612-22746-learning]] — chain-rule toy와 forward/gradient 구분; 실제 policy 재현 아님.
