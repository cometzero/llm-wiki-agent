---
title: "Native-RUA 분석"
type: source
tags: [robotics, vla, closed-loop, hf-weekly]
sources: [native-rua-2612-28879-analysis]
last_updated: 2026-12-23
date: 2026-12-23
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W52/native-rua-2612-28879/analysis.md
source_hash: abc2e04d94578dda
arxiv_id: "2612.28879"
---

# Native-RUA 분석

## Summary
[[NativeRUA]]를 model–runtime contract와 decision granularity 관점에서 분석한다. Spatial semantic learning·analytic camera geometry·feedback controller를 분리하고 evidence freshness와 recovery supervision을 연결한다.

## Key Claims
- Output은 Python으로 직렬화한 executable metric subgoal이며 text action label·직접 torque와 다르다.
- [[CalibratedActionAnchoring]]의 geometric property는 correct correspondence·calibration·visibility·reachability를 전제한다. Policy success의 무조건적 invariance가 아니다.
- [[EventBoundedRobotExecution]]은 servo tick마다 reasoning하지 않되 primitive feedback과 abort guard를 유지한다.
- LIBERO 84.4%는 benchmark-equal mean이며 Plus·standard LIBERO에는 더 높은 baseline이 있다. RoboDojo subset·RGB-D RoboTwin framework와의 protocol 차이를 보존한다.
- [[ScaleVLA]]의 feature transfer, [[ReWAM]]의 representation consistency, [[ODEPolicy]]의 physical-time action dynamics와 달리 code/runtime interface가 중심이다.

## Key Quotes
새 직접 인용 없음. 정량값은 저자 보고이며 model·robot training을 재현하지 않았다.

## Connections
- [[native-rua-2612-28879-paper-ko]] — technical translation과 original table evidence.
- [[native-rua-2612-28879-references]] — baseline·benchmark 계보.
- [[ActionGrounding]] — language intent를 executable behavior에 연결하는 경계.

## Contradictions
AD로의 event-triggered planner·freshness contract 전이는 연구 제안이다. Native-RUA는 real-vehicle closed-loop·NPU latency·formal safety를 측정하지 않는다. 0.75s quantized model call과 main BF16 benchmark SR을 하나의 configuration으로 표현하지 않는다.
