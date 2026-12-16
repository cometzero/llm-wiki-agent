---
title: "World-Action Consistency"
type: concept
tags: [world-model, autonomous-driving, evaluation]
sources: [rewam-2612-22746-paper-ko, rewam-2612-22746-analysis]
last_updated: 2026-12-16
---

# World-Action Consistency

[[ReWAM]]의 action-conditioned world prediction이 주어진 action을 따르는지 평가하는 관점이다. History와 condition trajectory로 future latent를 생성하고, frozen inverse dynamics model(IDM)이 읽어 낸 trajectory와 condition trajectory의 ADE/FDE 및 평균 Overall을 비교한다.

## Why not only FID/FVD?

영상이 시각적으로 그럴듯해도 ego motion이 condition action과 다를 수 있다. Latent를 IDM에 바로 넣으면 representation별 RGB decoder fidelity의 영향을 줄인다. 다만 이 수치는 WM dynamics와 IDM recovery를 함께 반영하며 순수한 safety oracle은 아니다.

## Controls

- Representation별 IDM readout의 능력 차이를 공유 DINOv3 IDM으로 보강 검사한다. Decode/re-encode 및 reconstruction-reference control을 사용하고 RGB decoder가 없는 BEV는 제외한다.
- 원 비교 correlation의 표본은 아홉 representation, shared-IDM 비교는 여덟 representation이다. 많은 frame이 있다고 독립 model 표본 수가 늘어나는 것은 아니다.
- Long-horizon visual rollout과 ground-truth-action-conditioned consistency는 조건이 다르다.

## Connections

[[ExecuteThenImagine]]은 world supervision을 action에 보내는 학습 설계이며 이 평가 지표 자체와는 다르다. [[WorldActionModel]]의 image quality·planning score·simulator closed-loop·real-world safety를 구분하는 진단으로 활용한다. 근거는 [[rewam-2612-22746-paper-ko]]와 [[rewam-2612-22746-analysis]]다.
