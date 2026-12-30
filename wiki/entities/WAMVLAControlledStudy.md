---
title: "WAM–VLA Controlled Study"
type: entity
tags: [robotics, vla, wam, empirical-study]
sources: [wam-vs-vla-2612-41454-paper-ko, wam-vs-vla-2612-41454-analysis, wam-vs-vla-2612-41454-references, wam-vs-vla-2612-41454-learning]
last_updated: 2026-12-30
---

# WAM–VLA Controlled Study

Ying Wu 외 8인의 **WAM Beats VLA on Most Tasks in a Controlled Comparison**, arXiv:2612.41454v1(2026-12-24)은 Qwen3-VL-8B의 Q-VLA와 Wan2.2-TI2V-5B의 W-WAM을 같은 638M expert 설계·demonstration·schedule로 비교한다. Wan의 별도 frozen 5.68B UMT5 encoder와 backbone pretraining 차이는 남는다.

## Findings and scope

- [[ControlledPolicyComparison]]: 114 standard manipulation task에서 62승/20무/32패. LIBERO만 보면 16/40승이므로 전체 task win을 모든 benchmark 과반으로 읽지 않는다.
- [[TrainingOnlyVideoSupervision]]: 기본 WAM은 future-video objective를 쓰지만 runtime action은 current context만 읽는다. VCT 제거는 여섯 setting에서 Q-VLA보다 낮다.
- Joint의 additional gain과 latency 증가를 함께 비교한다. 기본 WAM의 offline 83.25ms를 Joint의 success와 합치지 않는다.
- Franka standard 78/100 대 72/100, distractor 48/120 대 32/120. external π0.5는 standard 93/100이나 native pretraining이 달라 controlled ranking에서는 제외한다.
- vehicle closed-loop·NPU·formal safety 검증은 없다.

## Connections

- [[Fast-WAM]] — training-only future prediction의 직접 method 계보.
- [[ReWAM]] — driving representation/gradient 설계의 관련 연구, 다른 benchmark.
- [[OSWAM]] — generation step reduction은 별도 비교 축.
- [[wam-vs-vla-2612-41454-paper-ko]] — non-exclusive source license로 전문 번역 대신 독자 한국어 해설.
- [[wam-vs-vla-2612-41454-analysis]] — protocol·latency·safety 경계.
- [[wam-vs-vla-2612-41454-references]] — bibliography 검증된 10편.
- [[wam-vs-vla-2612-41454-learning]] — 독자 교육 Python 두 block, 정책 재현 아님.

[원문](https://arxiv.org/html/2612.41454v1) · [code](https://github.com/iPPLab/WAM-vs-VLA).
