---
title: "Event-Bounded Robot Execution"
type: concept
tags: [robotics, closed-loop, memory, runtime]
sources: [native-rua-2612-28879-paper-ko, native-rua-2612-28879-analysis, native-rua-2612-28879-learning]
last_updated: 2026-12-23
---

# Event-Bounded Robot Execution

[[NativeRUA]]에서 여러 low-level motion을 하나의 Python subgoal cell에 묶되 completion·unexpected contact stall·slip·empty-grasp 확인을 경계로 fresh observation과 structured receipt를 반환하는 방식이다.

- Fixed servo step마다 VLM reasoning을 하지 않으면서도 primitive 내부 feedback과 abort를 유지한다. Blind open-loop script와 다르다.
- Contact-expected operation도 safety force limit를 유지한다. Abort propagation·contact detection·sandbox API contract가 정확해야 한다.
- State-version archive는 이전 perceptual evidence를 stale로 표시한다. Persistent variable의 정적 landmark 재사용과 움직인 object의 재측정을 구분한다.
- Bounded context projection은 최근 raw image와 concise ledger를 구성하고 full evidence archive는 query 가능하게 남긴다.

[[CalibratedActionAnchoring]]은 무엇을 기억할지, event/receipt는 언제 refresh할지 연결한다. [[native-rua-2612-28879-analysis]]에서 simulation reasoning 동안 physics pause 조건을 보존한다. Sub-second model call은 controller Hz·real-vehicle reaction·formal safety 보증이 아니다.
