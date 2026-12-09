---
title: "VLM-VLA 능력 전이 한국어 기술 번역"
type: source
tags: [vla, vlm, robotics, hf-weekly, korean]
sources: [vlm-vla-transfer-2612-05699-paper-ko]
last_updated: 2026-12-09
date: 2026-12-09
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W50/vlm-vla-transfer-2612-05699/paper-ko.md
source_hash: 2e177060a8a187b3
arxiv_id: "2612.05699"
---

## Summary
CC BY 4.0 원문의 Abstract·본문 1–5절 및 선별 부록 6–9절을 한국어로 상세 기술 번역했다. 문장별 전면 대체 번역은 아니며 원문 수식 1–5, 표 1–14의 전체 literal row 데이터, 검증한 figure 1–15를 보존한다.

## Key Claims
- 11,376 VQA·12 VLM·다섯 backbone의 MV/MVS adaptation과 Q1/Q2 projector/channel intervention을 연결한다.
- VQA는 pooled accuracy, policy는 50-task unweighted mean이며 exact permutation의 관측 단위는 다섯 backbone이다.

## Key Quotes
직접 인용 대신 한국어로 재서술했다. 원문은 https://arxiv.org/html/2612.05699v1 이며 상세 내용은 source_file에 보존한다.

## Connections
- [[VLMVLACapabilityTransfer]] — paper framework 및 evidence boundary.
- [[CapabilityActionTransferAnalysis]] — measurement·association·intervention·outcome 구분.
- [[VisionLanguageModel]] — pretrained backbone.
- [[VisionLanguageAction]] — numerical-action adaptation.
- [[vlm-vla-transfer-2612-05699-analysis]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-references]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-learning]] — 동반 기술 자료.

## Contradictions / Evidence Boundary
기존 "더 큰 VLM이면 더 좋은 VLA"라는 단순 해석을 action capacity·data·optimization 의존성으로 제한한다. 기존 source의 숫자와 직접 상충하는 동일 조건 실험은 확인하지 않았다. Selected counterfactual pair와 local prediction effect는 전체 failure population·real-world safety·vehicle/NPU 성능을 보장하지 않는다.

## Materialization
NVIDIA 자동 ingest는 model EOL HTTP 410으로 실패했고, 한 번의 bounded Codex fallback은 CLI 부재로 실패했다. 원문을 직접 읽고 네 raw deliverable의 exact nested path와 final-byte SHA-256 prefix로 source page를 직접 materialize했다. 자동 ingest 성공으로 표기하지 않는다.
