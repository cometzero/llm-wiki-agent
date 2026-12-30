---
title: "WAM 대 VLA 통제 비교 — 한국어 기술 해설"
type: source
tags: [robotics, vla, wam, controlled-study, technical-synopsis]
sources: [wam-vs-vla-2612-41454-paper-ko]
date: 2026-12-30
last_updated: 2026-12-30
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W52/wam-vs-vla-2612-41454/paper-ko.md
source_hash: 670da9b468cb2786
---

## Summary

arXiv:2612.41454v1은 Qwen3-VL 기반 Q-VLA와 Wan 기반 W-WAM에 동일 설계·독립 weight의 638M action expert를 붙여 manipulation을 비교한다. W-WAM은 training-only future-video loss를 쓰며 기본 배포에서는 미래 영상을 생성하지 않는다. non-exclusive 원문 라이선스로 전문 번역·그림 재배포 대신 독자 한국어 기술 해설과 original diagram을 제공한다.

## Key Claims — 저자 보고

- 표준 세 benchmark의 114 task 중 W-WAM 62승·20무·32패. LIBERO task 승수는 16/40으로 과반이 아니며 aggregate와 다르다.
- video co-training을 제거하면 여섯 설정 모두 Q-VLA보다 낮고, 복원하면 10.65–16.00 pp 개선된다.
- 기본 WAM은 current-frame condition만 읽고 action을 생성한다. Joint는 future token도 생성·참조하여 추가 이득과 비용을 갖는다.
- Plus에서 language 변경에는 강하나 original-data background 변경에는 약하다. 추가 visual demonstration은 background 순위를 뒤집는다.
- Franka standard 78/100 대 72/100이며 external π0.5는 93/100이다. real vehicle·NPU·formal safety 증거는 없다.

## Connections

- [[WAMVLAControlledStudy]] — 연구 단위와 model 구성.
- [[ControlledPolicyComparison]] — expert·data·schedule 통제의 범위.
- [[TrainingOnlyVideoSupervision]] — future objective와 runtime dependency 분리.
- [[wam-vs-vla-2612-41454-analysis]] — 집계·latency·safety 경계.

## Contradictions and provenance

직접적인 사실 모순은 확인하지 못했다. [[ReWAM]]의 driving representation 결과와 manipulation 결과는 protocol이 달라 한 순위로 합치지 않는다.

[원문](https://arxiv.org/html/2612.41454v1) · [HF](https://huggingface.co/papers/2612.41454). 자동 ingest NVIDIA EOL HTTP 410, 단일 Codex fallback CLI 부재 뒤 exact-path/hash로 수동 materialize했다.
