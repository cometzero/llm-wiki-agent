---
title: "VLM-VLA 핵심 기술 학습"
type: source
tags: [vla, vlm, robotics, hf-weekly, korean]
sources: [vlm-vla-transfer-2612-05699-learning]
last_updated: 2026-12-09
date: 2026-12-09
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W50/vlm-vla-transfer-2612-05699/learning.md
source_hash: 712ad3a3fe1e397c
arxiv_id: "2612.05699"
---

## Summary
Action interface, counterfactual patching, rank permutation 및 channel-map baseline을 예제 중심으로 설명한다. Final Markdown Python 두 block을 실제 실행했고 model training/robot rollout은 재현하지 않았다.

## Key Claims
- 교육 toy에서 q=0.25여도 orthogonal residual squared=9가 남아 projection과 correctness를 구분한다.
- n=5 rank toy의 120 permutation에서 rho=0.9, exact 양측 p=0.083333을 확인했다. 이는 원논문의 full experiment 재현이 아니다.
- 네 integration step을 4Hz로 읽지 않으며 camera/time/action normalization contract와 NPU 별도 검증을 강조한다.

## Key Quotes
직접 인용 대신 한국어로 재서술했다. 원문은 https://arxiv.org/html/2612.05699v1 이며 상세 내용은 source_file에 보존한다.

## Connections
- [[VLMVLACapabilityTransfer]] — paper framework 및 evidence boundary.
- [[CapabilityActionTransferAnalysis]] — measurement·association·intervention·outcome 구분.
- [[VisionLanguageModel]] — pretrained backbone.
- [[VisionLanguageAction]] — numerical-action adaptation.
- [[vlm-vla-transfer-2612-05699-paper-ko]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-analysis]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-references]] — 동반 기술 자료.

## Contradictions / Evidence Boundary
기존 "더 큰 VLM이면 더 좋은 VLA"라는 단순 해석을 action capacity·data·optimization 의존성으로 제한한다. 기존 source의 숫자와 직접 상충하는 동일 조건 실험은 확인하지 않았다. Selected counterfactual pair와 local prediction effect는 전체 failure population·real-world safety·vehicle/NPU 성능을 보장하지 않는다.

## Materialization
NVIDIA 자동 ingest는 model EOL HTTP 410으로 실패했고, 한 번의 bounded Codex fallback은 CLI 부재로 실패했다. 원문을 직접 읽고 네 raw deliverable의 exact nested path와 final-byte SHA-256 prefix로 source page를 직접 materialize했다. 자동 ingest 성공으로 표기하지 않는다.
