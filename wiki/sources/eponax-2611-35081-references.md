---
title: "EponaX 핵심 참고문헌 9편"
type: source
tags: [autonomous-driving, world-action-model, hf-weekly, korean]
sources: [eponax-2611-35081-references]
last_updated: 2026-12-02
date: 2026-12-02
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W49/eponax-2611-35081/references.md
source_hash: 29e39214f9e2c847
arxiv_id: "2611.35081"
---

## Summary
Qwen3-VL, DINO-Tok, WALT, Epona, EponaV2, Flow Matching, Flow-GRPO, NAVSIM, Pseudo-Simulation을 원문 번호·hyperlink와 교차 확인했다. [[EponaX]]는 [[RecurrentTrajectoryConditioning]]으로 shared temporal hierarchy를 trajectory generation에 연결한다.

## Key Claims
- Semantic Scholar 첫 page 100 record와 next=100, 원문 bibliography 130항목을 구분한다.
- 각 참고문헌은 선택 논문에서 사용되는 역할 중심으로 해설했으며 9편 전체의 독립 재현·전문 재독을 주장하지 않는다.
- 정면 detail과 주변 5-view geometry-aware compression을 결합하며, aligned route token은 language의 representation 역할을 제공한다. 자유형 text-action generator라는 주장은 아니다.

## Key Quotes
직접 인용 대신 위에서 한국어로 재서술했다. 세부 수식·표·원문 위치는 source_file과 원문 https://arxiv.org/html/2611.35081v1 을 참조한다.

## Connections
- [[EponaX]] — 선택 논문 및 평가 범위.
- [[RecurrentTrajectoryConditioning]] — block별 condition을 flow step에 걸쳐 갱신.
- [[WorldActionModel]] — training-time future supervision과 deployment prediction 경로를 구분.
- [[OSWAM]] — generation step 수를 줄이는 별도 효율화 축.
- [[eponax-2611-35081-paper-ko]] — 본문·원문 표·그림.
- [[eponax-2611-35081-analysis]] — metric와 실차 안전성의 검증 경계.
- [[eponax-2611-35081-references]] — 핵심 9편의 기술 계보.
- [[eponax-2611-35081-learning]] — 실행한 교육 예제와 학습 질문.

## Contradictions / Evidence Boundary
기존 문헌의 WAM 정의를 모든 deployment에서 explicit future rollout을 실행한다는 뜻으로 읽으면 이 사례와 맞지 않는다. EponaX는 미래 prediction을 training supervision으로 사용하고 deployment head를 제거한다. Benchmark/실차 intervention은 다른 protocol이며 기존 robotics 결과의 직접 비교나 formal safety 근거가 아니다.

## Materialization
NVIDIA auto-ingest는 EOL HTTP 410, bounded Codex fallback은 CLI 부재로 실패했다. 본 source page는 원문을 읽고 deterministic nested path·final-byte hash로 직접 생성했다.
