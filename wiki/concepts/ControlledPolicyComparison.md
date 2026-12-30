---
title: "Controlled Policy Comparison"
type: concept
tags: [evaluation, robotics, confounding, experimental-design]
sources: [wam-vs-vla-2612-41454-paper-ko, wam-vs-vla-2612-41454-analysis, wam-vs-vla-2612-41454-learning]
last_updated: 2026-12-30
---

# Controlled Policy Comparison

서로 다른 policy를 비교할 때 action expert, observation, demonstration/split, normalization, training schedule, numerical precision, execution protocol을 가능한 한 고정하고 남은 차이를 명시하는 실험 설계다. parameter·epoch·update·FLOPs·trajectory presentation은 서로 대체 가능한 예산 단위가 아니다.

## Operational checklist

1. 같은 expert 설계라도 weight는 독립 학습일 수 있다.
2. backbone의 전체 parameter에는 frozen text encoder도 포함한다. 같은 model-family 크기 표기가 compute 일치를 뜻하지 않는다.
3. 데이터 확대 시 trajectory 길이에 따라 action-window/update 수가 달라진다.
4. task-equal win count, episode-pooled success, task-category comparison을 별도로 보고한다.
5. 특정 layer-window variant가 하락해도 모든 VLA가 하락한 것으로 해석하지 않는다.
6. simulator score, physical outcome, offline latency는 다른 evidence다.

## Example and boundaries

[[WAMVLAControlledStudy]]는 shared expert 설계와 data로 confound를 줄였지만 backbone pretraining·architecture·video objective까지 같지는 않다. [[TrainingOnlyVideoSupervision]]을 on/off하는 동일 WAM 내 ablation은 family 이름만 바꾸는 비교보다 구체적인 개입이다. [[ReWAM]]도 representation 비교에서 shared architecture와 protocol을 명시하지만 다른 task/evaluator이므로 수치를 바로 합치지 않는다.

[[wam-vs-vla-2612-41454-analysis]] · [[wam-vs-vla-2612-41454-learning]].
