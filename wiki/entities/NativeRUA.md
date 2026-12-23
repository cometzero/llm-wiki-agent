---
title: "Native-RUA"
type: entity
tags: [robotics, robot-use-agent, vlm, hf-weekly]
sources: [native-rua-2612-28879-paper-ko, native-rua-2612-28879-analysis, native-rua-2612-28879-learning]
last_updated: 2026-12-23
---

# Native-RUA

arXiv:2612.28879v1, Zidong Wang 외. Qwen3.5-9B를 CPT·recovery-aware SFT·guarded online GRPO와 consolidation으로 학습해 calibrated RGB 및 robot state에서 executable Python subgoal을 생성한다.

- [[CalibratedActionAnchoring]]: semantic 2D pointing은 학습하고 metric 3D는 camera geometry로 계산한다. Object-relative offset을 base-frame anchor에 결합한다.
- [[EventBoundedRobotExecution]]: subgoal cell을 contact/slip/completion에서 끊고 fresh RGB·structured receipt를 다음 reasoning으로 전달한다. Persistent variable·state-version archive·bounded context가 연결된다.
- RoboDojo 51.3%, clean-trained RoboTwin randomized 55.6%, LIBERO 세 benchmark mean 84.4%는 원문 보고다. Main BF16 result와 RTX 5090 FP4/FP8 0.75s/call·SR 92.8% latency track을 혼합하지 않는다.
- Shared CPT지만 이후 weights는 benchmark별이다. Simulation은 reasoning 중 physics가 pause하고 physical dual-arm은 qualitative demonstration이다. Real-vehicle·NPU·formal safety 결과는 없다.

[[ScaleVLA]]의 frozen feature transfer, [[ReWAM]]의 world/action consistency, [[ODEPolicy]]의 physical-time numerical dynamics와 다른 model–runtime interface 축이다. [[native-rua-2612-28879-analysis]]와 [[native-rua-2612-28879-references]]에서 protocol 경계를 다룬다.
