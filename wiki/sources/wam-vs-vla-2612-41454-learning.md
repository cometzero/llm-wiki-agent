---
title: "WAM 대 VLA — 핵심 기술 학습"
type: source
tags: [robotics, educational, flow-matching, attention-mask]
sources: [wam-vs-vla-2612-41454-learning]
date: 2026-12-30
last_updated: 2026-12-30
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W52/wam-vs-vla-2612-41454/learning.md
source_hash: c0e17310864e13bb
---

## Summary

독자 학습 자료는 auxiliary objective가 shared representation에 남는 이유와 flow time/physical time, attention dependency, 비교 예산을 설명한다. Python 두 block은 oracle reverse-flow와 mask/분모/update 산술의 toy 검증이며 학습된 policy 재현은 아니다.

## Key Claims

- 미래 predictor를 학습하고 배포에서 제거해도 shared backbone은 바뀔 수 있다. 이득의 유무는 ablation으로 확인한다.
- data-at-zero/noise-at-one 경로에서 생성 적분은 음수 timestep으로 진행한다. denoising step 수는 physical action 개수가 아니다.
- current/future/action mask에서 action→future는 기본형에서 금지된다. 이것이 physical safety proof라는 뜻은 아니다.
- chunk latency·controller rate·feedback age와 prediction/execution horizon을 별도 측정해야 한다.

## Connections

- [[TrainingOnlyVideoSupervision]] — loss와 runtime dependency 분리.
- [[ControlledPolicyComparison]] — expert/data/step/update/compute의 통제.
- [[FlowMatching]] — oracle 예제의 일반 원리.
- [[wam-vs-vla-2612-41454-analysis]] — simulator/physical/offline 증거 구분.

## Contradictions

없음. toy assertion 통과를 neural network 학습·simulation success·real robot safety 재현으로 해석하지 않는다. [원문](https://arxiv.org/html/2612.41454v1).
