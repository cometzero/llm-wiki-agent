---
title: "Capability–Action Transfer Analysis"
type: concept
tags: [vla, representation-transfer, interpretability, evaluation]
sources: [vlm-vla-transfer-2612-05699-paper-ko, vlm-vla-transfer-2612-05699-analysis, vlm-vla-transfer-2612-05699-learning]
last_updated: 2026-12-09
---

# Capability–Action Transfer Analysis

[[VLMVLACapabilityTransfer]]를 바탕으로, pretrained VLM의 능력이 numerical action에 관여한다는 주장을 **측정·상관관계·개입·배포 outcome** 네 단계로 구분해 읽는 분석 관점이다. 원논문의 독립 알고리즘 명칭이 아니라 wiki의 종합 개념명이다.

## Evidence ladder

1. **Measurement:** Spatial·semantic·planning·progress/failure VQA는 특정 입력에서 답을 고르는 능력을 측정한다. Input별 subset 구성이 다르면 차이를 sensor/history 추가의 인과효과로 단정할 수 없다.
2. **Association:** Matched input VQA와 [[VisionLanguageAction]] success를 backbone별로 비교한다. Episode가 많아도 독립 backbone 수가 늘어나지는 않는다. Family·processor·action-head·update budget을 함께 검토한다.
3. **Intervention:** Recipient input과 generation noise를 고정하고 donor feature를 한 projector에 주입한다. Action 차이의 donor 방향 projection q는 영향의 방향을 측정하지만 orthogonal error나 rollout safety를 측정하지 않는다.
4. **Outcome:** Full closed-loop success, collision/constraint, observation freshness, runtime latency는 별도 평가다. Feature sensitivity가 곧 safety certificate는 아니다.

## Channel localization

Gradient × counterfactual activation difference로 VLM answer-sensitive/VLA action-sensitive channel을 고른다. Layer/channel 위치 binary vector 사이 ridge map을 fit하고 held-out top-K overlap을 frequency baseline 및 layer-matched random과 비교한다. Partial location predictability는 개별 capability의 유일한 causal circuit을 발견한 것과 다르다.

## Connections

- [[VisionLanguageModel]] — pretrained representation의 출발점.
- [[ScaleVLA]] — frozen feature 활용과 full adaptation의 구분.
- [[LatentInterfaceTraining]] — perception→action interface를 바꾸는 별도 intervention 축.
- [[vlm-vla-transfer-2612-05699-learning]] — q와 exact rank permutation의 실행 가능한 교육 예제.

## Limits

Task separability가 adaptation 후 낮아져도 모든 지식이 지워졌다는 뜻은 아니다. Counterfactual 둘 다 맞히는 pair의 결과를 failure population으로 무조건 확장하지 않는다. Robot joint action을 driving trajectory로 바꿀 때에는 물리적 counterfactual validity와 vehicle closed-loop를 다시 검증해야 한다.
