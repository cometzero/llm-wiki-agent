---
title: "VLM-VLA 핵심 참고문헌 9편"
type: source
tags: [vla, vlm, robotics, hf-weekly, korean]
sources: [vlm-vla-transfer-2612-05699-references]
last_updated: 2026-12-09
date: 2026-12-09
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W50/vlm-vla-transfer-2612-05699/references.md
source_hash: 3d20b2356efaac29
arxiv_id: "2612.05699"
---

## Summary
원문 bibliography 57개와 Semantic Scholar HTTP 200의 46 record를 구분하고 핵심 아홉 논문의 identifier를 원문과 대조했다. RT-2·pi0·robot dataset·StarVLA·VLM4VLA·VLA-Trace·knowledge insulation의 관계를 정리한다.

## Key Claims
- API count를 전체 원문 bibliography 개수로 취급하지 않는다.
- Direct backbone comparison과 capability-specific transfer mechanism은 다른 연구 축이다.
- 인용된 선행 논문을 이번 주에 모두 전문 번역하거나 독립 재현했다는 의미는 아니다.

## Key Quotes
직접 인용 대신 한국어로 재서술했다. 원문은 https://arxiv.org/html/2612.05699v1 이며 상세 내용은 source_file에 보존한다.

## Connections
- [[VLMVLACapabilityTransfer]] — paper framework 및 evidence boundary.
- [[CapabilityActionTransferAnalysis]] — measurement·association·intervention·outcome 구분.
- [[VisionLanguageModel]] — pretrained backbone.
- [[VisionLanguageAction]] — numerical-action adaptation.
- [[vlm-vla-transfer-2612-05699-paper-ko]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-analysis]] — 동반 기술 자료.
- [[vlm-vla-transfer-2612-05699-learning]] — 동반 기술 자료.

## Contradictions / Evidence Boundary
기존 "더 큰 VLM이면 더 좋은 VLA"라는 단순 해석을 action capacity·data·optimization 의존성으로 제한한다. 기존 source의 숫자와 직접 상충하는 동일 조건 실험은 확인하지 않았다. Selected counterfactual pair와 local prediction effect는 전체 failure population·real-world safety·vehicle/NPU 성능을 보장하지 않는다.

## Materialization
NVIDIA 자동 ingest는 model EOL HTTP 410으로 실패했고, 한 번의 bounded Codex fallback은 CLI 부재로 실패했다. 원문을 직접 읽고 네 raw deliverable의 exact nested path와 final-byte SHA-256 prefix로 source page를 직접 materialize했다. 자동 ingest 성공으로 표기하지 않는다.
