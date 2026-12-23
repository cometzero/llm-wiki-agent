---
title: "Native-RUA 한국어 기술 번역"
type: source
tags: [robotics, vla, hf-weekly]
sources: [native-rua-2612-28879-paper-ko]
last_updated: 2026-12-23
date: 2026-12-23
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W52/native-rua-2612-28879/paper-ko.md
source_hash: e1620226f458f10b
arxiv_id: "2612.28879"
---

# Native-RUA 한국어 기술 번역

## Summary
CC BY 4.0 원문의 본문 1–6절 기술 내용 중심 번역·압축, 핵심 수식 1–4, 선별 부록 C–F 해설을 보존한다. 부록 A–B 상세 문장은 생략하고 Table 1–12 caption/cell은 별도 original-tables.txt에 보존한다. 모든 문장 일대일 번역은 아니다.

## Key Claims
- [[NativeRUA]]는 VLM 2D pointing·analytic 3D anchor·object-relative code와 event-bounded execution을 결합한다.
- Shared CPT 후 Stage 2–3는 benchmark별 specialization이다. Pure RGB는 calibration 불필요를 뜻하지 않는다.
- RoboDojo SR 51.3%, clean-trained RoboTwin randomized 55.6%, LIBERO 세 benchmark mean 84.4%는 저자 보고다. 마지막 수치는 pooled episode SR이 아니다.
- RTX 5090 mixed FP4/FP8 0.75s/call의 별도 latency-evaluation SR은 92.8%다. Main BF16 결과와 섞지 않는다.
- Simulation reasoning 동안 physics가 pause한다. Physical dual-arm은 정성적 demonstration이며 차량·NPU·formal safety 증거가 아니다.

## Key Quotes
직접 인용을 새로 만들지 않았다. 원문 attribution·caption 번역·수식·표는 raw에 구분해 보존한다.

## Connections
- [[CalibratedActionAnchoring]] — learned semantics와 computed geometry의 분리.
- [[EventBoundedRobotExecution]] — completion·contact·slip에서 guard와 fresh receipt 반환.
- [[native-rua-2612-28879-analysis]] — protocol·weighting·latency 경계.
- [[native-rua-2612-28879-learning]] — offline 교육 toy 두 개.

## Contradictions
원문 best claim은 해당 비교표·modality·protocol 범위다. 모든 suite 최고·single universal checkpoint·physical safety 보증으로 확장하지 않는다. Figure 1은 PNG truncation으로 local 보존에 실패했고 원문 링크를 남겼다.
