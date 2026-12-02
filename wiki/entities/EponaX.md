---
title: "EponaX"
type: entity
tags: [autonomous-driving, world-action-model, trajectory-planning]
sources: [eponax-2611-35081-paper-ko, eponax-2611-35081-analysis, eponax-2611-35081-references, eponax-2611-35081-learning]
last_updated: 2026-12-02
---

# EponaX

M. Li et al.의 `EponaX: Recipes for Training and Deploying World-Action Models in the Real World` (arXiv:2611.35081, 2026-11-25)는 [[WorldActionModel]]의 training-time future supervision을 compact numerical trajectory planning에 연결한다.

## Architecture

- 정면 DINO-Tok detail과 다섯 surround camera의 MVTok 16× spatial compression, aligned structured-navigation token을 사용한다.
- Qwen3-VL 2B language transformer의 28-layer 최신 frame hierarchy를 [[RecurrentTrajectoryConditioning]]으로 TrajDiT에 연결한다.
- Frozen WALT TrajAE latent에서 5 flow step을 수행한다. Future RGB/depth/semantic head는 학습 중만 쓰고 배포에서는 제거한다.
- Language는 주로 route representation alignment 역할이며 deployment가 자유형 textual action/CoT 생성인 것은 아니다.

## Author-Reported Evaluation

NAVSIM v1 PDMS 91.9/92.5(before/after GRPO), v2 navtest EPDMS 91.1/91.8, navhard combined 48.3. 실차 약 240km/네 route/세 lap씩, dual RTX 5090 parallel replica에서 10Hz planning을 보고한다.

전체 intervention은 64회, safety-related 별도 subset은 12회다. Pooled safety-related 약 5회/100km와 R1 10.3회/100km를 함께 보존한다. 한 도시·finite route·안전운전자 평가이며 formal safety·NPU 성능 근거는 없다.

## Connections

- [[OSWAM]] — generation step reduction과 condition refinement는 다른 효율화 축이다.
- [[eponax-2611-35081-paper-ko]] — CC BY 4.0 본문 기술 번역·수식·원문 표·8개 figure.
- [[eponax-2611-35081-analysis]] — taxonomy·metric·실차 evidence boundary.
- [[eponax-2611-35081-references]] — tokenizer/backbone/action/benchmark 9편.
- [[eponax-2611-35081-learning]] — 최종 Markdown Python 예제 2개 실행 검증.
