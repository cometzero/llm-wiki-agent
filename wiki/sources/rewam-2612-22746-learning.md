---
title: "ReWAM 핵심 기술 학습"
type: source
tags: [autonomous-driving, world-action-model, hf-weekly]
sources: [rewam-2612-22746-learning]
last_updated: 2026-12-16
date: 2026-12-16
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W51/rewam-2612-22746/learning.md
source_hash: 37a817fdb09fe7ea
arxiv_id: "2612.22746"
---

# ReWAM 핵심 기술 학습

## Summary
IDM consistency, 좌표 grounding, training/runtime dependency를 중급 입문 수준으로 설명한다. 최종 Markdown의 Python 두 block을 실행해 toy ADE/FDE·좌표 round trip·gradient finite difference를 검증했다.

## Key Claims
- Toy가 검증한 것은 숫자·chain rule뿐이며 policy training, NAVSIM/HUGSIM rollout, 실차 안전, NPU 성능은 재현하지 않았다.
- [[ReWAM]]는 language CoT 생성보다 VA latent world-action planning에 가깝다. Driving command는 clean context다.
- IWE: v1 PDMS 91.6, v2 EPDMS 91.7, navhard 39.3, A100 214ms. ETI-cache: 91.6/91.7/37.8, 59ms. 서로 다른 configuration의 값을 합치지 않는다.
- HUGSIM은 436 scenario simulator closed-loop이며 실제 차량·NPU 검증은 아니다.

## Key Quotes
직접 인용을 새로 만들지 않았다. 원문 caption·table 및 한국어 번역은 raw 문서에 구분해 보존한다.

## Connections
- [[WorldActionConsistency]] — 미래 action condition과 recovered action을 비교하는 평가.
- [[ExecuteThenImagine]] — training supervision의 gradient path와 runtime dependency를 분리.
- [[WorldActionModel]] — world prediction과 numerical action의 결합.
- [[EponaX]] — trajectory refinement/auxiliary supervision과 비교하되 현재 SOTA를 단정하지 않는다.

## Contradictions
직접적인 사실 충돌은 확인하지 못했다. ReWAM 논문 비교표의 best와 EponaX 등 기존 corpus의 더 높은 별도 보고값은 비교 범위·protocol을 검토해야 하며 전 분야 최고로 합성하지 않는다.

## Provenance and execution
[arXiv v1](https://arxiv.org/html/2612.22746v1), [HF](https://huggingface.co/papers/2612.22746). NVIDIA EOL HTTP 410 및 한 번의 Codex fallback에서 CLI 부재를 확인해 이 source는 수동 materialization했다. 자동 ingest 성공으로 보고하지 않는다.
