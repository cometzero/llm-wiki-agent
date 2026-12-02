---
title: "Recurrent Trajectory Conditioning"
type: concept
tags: [trajectory-planning, flow-matching, recurrent-conditioning, autonomous-driving]
sources: [eponax-2611-35081-paper-ko, eponax-2611-35081-analysis, eponax-2611-35081-learning]
last_updated: 2026-12-02
---

# Recurrent Trajectory Conditioning

[[EponaX]]의 TrajLoop는 trajectory denoising/flow integration 동안 **block-local scene condition을 recurrent state로 갱신**한다. 기존 fixed-condition planner가 모든 flow step에서 동일한 scene token을 읽는 것과 다르다.

## State Contract

Backbone은 camera/navigation history에 한 번 실행한다. Layer i의 최신 frame feature로 block i의 condition을 초기화한다. Flow step r의 joint attention은 trajectory token과 condition을 함께 갱신한다.

- Trajectory token: 같은 flow step 안에서 다음 block으로 전달.
- Condition output: 같은 block의 다음 flow step에 전달.
- Candidate마다 independent state; 새 observation tick에는 fresh hierarchy로 초기화.
- Training은 5-step unroll에서 trajectory/condition 양쪽으로 gradient를 흘린다.

이는 slow/fast dual-system이나 deployment future-video rollout을 필수로 요구하는 개념이 아니다. [[WorldActionModel]] representation과 trajectory generator 사이의 interface 설계다.

## Evidence / Limitations

TrajDiT→+TrajLoop는 NAVSIM v1 PDMS 91.1→91.4, +TrajAE는 91.9를 보고한다. All-layer/last-layer 실차 ablation은 별도의 hierarchy-access 비교이며 TrajLoop 단독의 causal effect로 혼합하면 안 된다. R1 lap별 traffic이 다르며, condition recurrence는 formal safety mechanism이 아니다.

[[OSWAM]]의 structured initialization은 generation step 수를 줄이는 축, TrajLoop는 같은 생성 과정의 조건 갱신 축이다. Activation bandwidth/precision·camera freshness·cache isolation은 실제 accelerator 배포에서 별도로 검증해야 한다.

## Sources

- [[eponax-2611-35081-paper-ko]] — 수식 7/12와 architecture.
- [[eponax-2611-35081-analysis]] — hierarchy 접근·condition recurrence·실차 metric의 구분.
- [[eponax-2611-35081-learning]] — scalar state-lifecycle 교육 예제(실제 policy 재현 아님).
