---
title: "VLM-VLA Capability Transfer Study"
type: entity
tags: [vla, vlm, robotics, benchmark, hf-weekly]
sources: [vlm-vla-transfer-2612-05699-paper-ko, vlm-vla-transfer-2612-05699-analysis, vlm-vla-transfer-2612-05699-references, vlm-vla-transfer-2612-05699-learning]
last_updated: 2026-12-09
---

# VLM-VLA Capability Transfer Study

arXiv:2612.05699, *What Transfers to Action: Linking VLM Capabilities to VLA Performance*는 VLM-VLA-Bench와 VLM-VLA-Analysis를 결합해 manipulation 관련 능력, adapted policy의 closed-loop 성능, 내부 feature 개입을 연결한다. [[VisionLanguageModel]]의 점수를 [[VisionLanguageAction]]의 성공 보증과 동일시하지 않는 것이 핵심이다.

## Framework

- 실제/시뮬레이션 source의 11,376 VQA, 네 능력 범주·네 input setting, 12 VLM 평가.
- 다섯 matched backbone을 [[StarVLA]] PI-v3로 adaptation. MV/MVS 두 policy씩, 450k update·seed 42, RoboTwin 50 task·각 100 episode.
- Layerwise VLM feature → projector → Action DiT → 50×14 absolute joint-position command. Proprioception input 없음, 네 integration step.
- [[CapabilityActionTransferAnalysis]]는 statistical association과 feature intervention을 분리해 읽는 분석 관점이다.

## Findings and boundaries

Matched MV Pearson r=0.845, matched MVS r=0.694이며 exact Spearman p는 각각 0.133/0.083이다. 작은 다섯-backbone cohort에서 conventional 0.05 significance나 universal ranking rule을 주장하지 않는다. Action-head width가 바뀌면 4B/2B success 순위가 뒤집힌다.

Q1 object-position swap과 Q2 instruction-role swap에서 layer-28 projector patching이 action을 donor 방향으로 이동시킨다. q=0.2369/0.2383은 action-direction projection이지 success gain이 아니다. Channel-map Q1 overlap은 21.16 대 random 18.04%, Q2는 15.05 대 14.92%로 후자의 차이는 작다. 양쪽 조건을 이미 맞히는 pair만 선택한 제한을 보존한다.

## Related work

[[ScaleVLA]]가 큰 frozen feature의 continuous-action 활용을 조사한다면, 이 연구는 전체 fine-tuning 후 능력과 행동의 관계를 측정한다. [[LatentInterfaceTraining]]의 interface 개입과 연결되지만, 동일한 architecture·dataset·metric 비교는 아니다. Driving/NPU 적용은 후속 연구 아이디어이며 실차 closed-loop·latency·formal safety 결과는 없다.

## Sources

- [[vlm-vla-transfer-2612-05699-paper-ko]] — CC BY 4.0 기술 번역·수식·원문 표·그림.
- [[vlm-vla-transfer-2612-05699-analysis]] — taxonomy·metric·safety 및 confound.
- [[vlm-vla-transfer-2612-05699-references]] — 핵심 아홉 참고문헌.
- [[vlm-vla-transfer-2612-05699-learning]] — action projection·exact permutation 교육 계산.

Original: https://arxiv.org/html/2612.05699v1
