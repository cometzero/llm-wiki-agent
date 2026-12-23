---
title: "Native-RUA 핵심 기술 학습"
type: source
tags: [robotics, learning, geometry, hf-weekly]
sources: [native-rua-2612-28879-learning]
last_updated: 2026-12-23
date: 2026-12-23
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W52/native-rua-2612-28879/learning.md
source_hash: 8a600b84525b7f4f
arxiv_id: "2612.28879"
---

# Native-RUA 핵심 기술 학습

## Summary
Calibrated anchor, object-relative offset, event-bounded loop, state-version memory, recovery mask와 digit Wasserstein를 중급 입문자용 예제로 설명한다. Mermaid sequence, glossary, 단계별 컵 옮기기, Q&A와 reading roadmap을 포함한다.

## Key Claims
- [[CalibratedActionAnchoring]]은 VLM이 semantic pixel을 찾고 geometry가 metric 위치를 계산하도록 책임을 분리한다.
- [[EventBoundedRobotExecution]]의 receipt·version은 action 결과와 관측 freshness를 다음 reasoning에 연결한다.
- Failure evidence는 context에 남기고 failed-action target만 mask해야 recovery 이유를 학습할 수 있다.
- Plane intersection·translation property, digit W1의 CDF equivalence·recovery mask 두 Python block을 최종 Markdown에서 추출해 실행했고 통과했다.

## Key Quotes
직접 인용 없음. Code input은 synthetic 교육 예제임을 명시한다.

## Connections
- [[NativeRUA]] — 원 연구.
- [[native-rua-2612-28879-paper-ko]] — technical context.
- [[native-rua-2612-28879-analysis]] — safety·latency·protocol 해석.

## Contradictions
교육 code는 real robot API를 호출하지 않으며 model gradient·policy training·simulator rollout·hardware safety를 검증하지 않는다. Counterexample·rejection test는 geometry toy의 functional correctness 범위다.
