---
title: "Native-RUA 핵심 참고문헌 10편"
type: source
tags: [robotics, references, hf-weekly]
sources: [native-rua-2612-28879-references]
last_updated: 2026-12-23
date: 2026-12-23
source_file: raw/Robotics/HuggingFaceWeeklyPapers/2026-W52/native-rua-2612-28879/references.md
source_hash: 7fcc9d80a4c058be
arxiv_id: "2612.28879"
---

# Native-RUA 핵심 참고문헌 10편

## Summary
Semantic Scholar의 두 page 121 record와 원문 HTML bibliography 123 entry를 구분하고 title·ID·원문 번호를 대조해 열 편을 선별한다. API가 본문 일부를 reference로 오인한 경우를 그대로 채택하지 않았다.

## Key Claims
- Code as Policies는 code interface의 선행 연구다. [[NativeRUA]]의 기여를 Python 사용 자체로 축소하지 않는다.
- OpenVLA·PEAR·RoboHarness-RL는 action representation·external tool·reasoning granularity가 다른 비교 대상이다.
- LIBERO·PRO·Plus 및 RoboDojo·RoboTwin은 학습 split·perturbation·weighting·episode denominator를 맞춰 읽어야 한다.
- Number-token loss는 digit ordinal distance를 CE에 추가한다. Full-number metric error와 동일하지 않다.

## Key Quotes
직접 인용 없음. 각 reference 요약은 Native-RUA bibliography·본문에서의 관계 중심이며 모든 선행 논문 전체를 새로 정독한 서평이 아니다.

## Connections
- [[native-rua-2612-28879-analysis]] — comparison boundary.
- [[native-rua-2612-28879-learning]] — geometry·numeric loss 교육 예제.
- [[ActionGrounding]] — semantic understanding과 physical action의 접점.

## Contradictions
API reference count와 원문 bibliography count는 다르며 누락·오인식이 존재한다. 동일 training/data/compute의 causal ranking으로 baseline 표를 해석하지 않는다.
