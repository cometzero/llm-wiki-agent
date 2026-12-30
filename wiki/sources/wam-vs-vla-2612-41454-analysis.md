---
title: "WAM 대 VLA — 통제 비교 분석"
type: source
tags: [robotics, vla, wam, evaluation, latency]
sources: [wam-vs-vla-2612-41454-analysis]
date: 2026-12-30
last_updated: 2026-12-30
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W52/wam-vs-vla-2612-41454/analysis.md
source_hash: a58021813e435e41
---

## Summary

[[WAMVLAControlledStudy]]는 특정 backbone pair를 동일 action-expert 설계·demonstration 아래 비교한 empirical study다. 우위는 perturbation·data coverage·집계 방식에 의존하며 전체 WAM/VLA의 보편적 순위가 아니다. 입력은 RGB/instruction/state, 출력은 32-step numerical action이며 action 단위는 benchmark별로 다르다.

## Key Claims

- WAM의 별도 frozen 5.68B text encoder와 backbone 사전학습 차이가 남아 완전한 resource-matched causal comparison은 아니다.
- Pro의 32/40 base-task win과 81/200 task-category win은 다른 통계다. tie에는 양쪽 모두 zero-success인 pair가 많다.
- RoboCasa 2×→4×에서 기본 Q-VLA는 하락하지만 L30은 상승한다. nominal presentation budget과 exact optimizer update도 다르다.
- Offline RTX 5090 32-action chunk latency는 W-WAM 83.25ms, Q-VLA 67.57ms, Joint 399.91ms. 성공 실물 trial latency 80.06/63.64ms와 다른 profile이다.
- Simulation manipulation·physical Franka·offline profile을 분리한다. vehicle driving·NPU·formal safety 실험은 없다.

## Connections

- [[ControlledPolicyComparison]] — 어떤 변수를 고정했는가.
- [[TrainingOnlyVideoSupervision]] — deployment computation을 고정한 loss ablation.
- [[ReWAM]] — training-only world signal의 driving 맥락, 다른 protocol.
- [[OSWAM]] — generation step reduction과 다른 연구 축.
- [[wam-vs-vla-2612-41454-paper-ko]] — 독자 한국어 해설; 전문 번역 아님.

## Contradictions

없음으로 확인하되, controlled subset의 best를 전 분야 SOTA나 차량 안전으로 확대하면 기존 증거와 충돌할 수 있다. [Method/experiments](https://arxiv.org/html/2612.41454v1).
