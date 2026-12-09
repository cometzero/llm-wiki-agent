---
title: "VLM-VLA 능력 전이 분석"
type: source
tags: [vla, vlm, robotics, hf-weekly, korean]
sources: [vlm-vla-transfer-2612-05699-analysis]
last_updated: 2026-12-09
date: 2026-12-09
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W50/vlm-vla-transfer-2612-05699/analysis.md
source_hash: 92f224ad96a5b82b
arxiv_id: "2612.05699"
---

## Summary
Backbone benchmark를 control success로 해석하는 과정의 input matching·action capacity·representation intervention·safety 경계를 분석한다. Numerical Action Generator 및 Implicit Representations Transfer와 연결되는 robotics 연구이며 실제 차량 연구는 아니다.

## Key Claims
- Matched MV/MVS Pearson r=0.845/0.694, Spearman exact p=0.133/0.083은 universal ranking이나 0.05 significance를 확정하지 않는다.
- 4B action-head width 1,024→1,536에서 success 79.40→82.32%로 default 2B보다 높아져 capacity confound를 드러낸다.
- Layer-28 q=0.2369/0.2383은 donor 방향 action projection이며 rollout success 증가가 아니다.

## Key Quotes
직접 인용 대신 한국어로 재서술했다. 원문은 https://arxiv.org/html/2612.05699v1 이며 상세 내용은 source_file에 보존한다.

## Connections
- [[VLMVLACapabilityTransfer]] — paper framework 및 evidence boundary.
- [[CapabilityActionTransferAnalysis]] — measurement·association·intervention·outcome 구분.
- [[VisionLanguageModel]] — pretrained backbone.
- [[VisionLanguageAction]] — numerical-action adaptation.
- [[vlm-vla-transfer-2612-05699-paper-ko]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-references]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-learning]] — 동반 기술 자료.

## Contradictions / Evidence Boundary
기존 "더 큰 VLM이면 더 좋은 VLA"라는 단순 해석을 action capacity·data·optimization 의존성으로 제한한다. 기존 source의 숫자와 직접 상충하는 동일 조건 실험은 확인하지 않았다. Selected counterfactual pair와 local prediction effect는 전체 failure population·real-world safety·vehicle/NPU 성능을 보장하지 않는다.

## Materialization
NVIDIA 자동 ingest는 model EOL HTTP 410으로 실패했고, 한 번의 bounded Codex fallback은 CLI 부재로 실패했다. 원문을 직접 읽고 네 raw deliverable의 exact nested path와 final-byte SHA-256 prefix로 source page를 직접 materialize했다. 자동 ingest 성공으로 표기하지 않는다.
