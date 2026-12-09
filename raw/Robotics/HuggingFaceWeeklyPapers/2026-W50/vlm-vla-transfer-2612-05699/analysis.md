---
title: "VLM-VLA 능력 전이 분석: 점수·행동·기제를 분리해서 읽기"
source_url: https://arxiv.org/html/2612.05699v1
hf_url: https://huggingface.co/papers/2612.05699
arxiv_id: "2612.05699"
arxiv_url: https://arxiv.org/abs/2612.05699
pdf_url: https://arxiv.org/pdf/2612.05699
week: 2026-W50
ingested_at_kst: "2026-12-09 09:40 KST"
selected_reason: "VLM backbone 선택을 closed-loop control 및 counterfactual feature intervention과 연결"
---

# 요약 정리: VLM-VLA 능력 전이

## 한 문장 결론

**Manipulation에 맞춘 multi-view VLM 능력은 VLA 성능의 유용한 선별 지표일 수 있지만, 작은 backbone cohort의 상관관계와 제한된 feature intervention을 보편적 action competence나 안전 보증으로 확대하면 안 된다.**

## 1. 문제와 기여

기존 VQA leaderboard는 '답변을 잘하는가'를 평가하지만 로봇에는 '무엇을 어떻게 움직일 것인가'가 필요하다. 논문은 11,376문항의 VLM-VLA-Bench, 12 VLM 평가, 다섯 backbone × MV/MVS의 열 policy 학습, counterfactual patching 및 channel mapping을 연결한다. 새로운 SOTA policy architecture 자체보다 **능력 측정 → 학습된 policy → 내부 representation**의 연결 방법이 핵심 기여다.

## 2. Architecture / pipeline

```mermaid
flowchart LR
 D[실제·시뮬레이션 robot execution] --> Q[11,376 VQA: 네 능력·네 input]
 Q --> V[12 pretrained VLM 평가]
 V --> B[5 matched backbone]
 B --> M[PI-v3 전체 fine-tuning]
 M --> A[Layerwise projector + Action DiT]
 A --> O[50 × 14 joint-position chunk]
 O --> R[RoboTwin closed-loop 50 tasks]
 V --> C[점수·성공률 correlation]
 R --> C
 B --> I[Q1/Q2 feature intervention]
 A --> I
```

Training은 450k update, seed 42, batch 64이며 backbone/projector/action model을 모두 학습한다. Action expert는 backbone 각 depth의 feature에 cross-attend한다. MV는 3 camera current frame, MVS는 3 camera × 3 timepoint다. Proprioception input은 없다.

## 3. Input → language → action grounding

| 항목 | 본 연구 |
|---|---|
| Perception input | 동기 camera RGB, 또는 history를 포함한 9 image |
| Language input | task instruction; VQA에서는 질문·후보 |
| Representation | VLM layerwise hidden feature → projector |
| Numerical output | absolute joint-position, 14D, 50-step chunk |
| Generation | flow-based action modeling, 4 inference integration steps |
| Explicit CoT | 실제 policy가 text reasoning을 출력해야 한다는 설계가 아님 |
| Grounding 검증 | learned action chunk의 방향 변화를 feature intervention으로 측정 |

Language는 instruction을 condition하며 semantic target/reference 역할을 전달한다. Q2는 이미지를 고정하고 그 역할만 바꿔 language에 따른 action-sensitive representation을 조사한다. 이를 '설명을 읽고 planner가 실행한다'는 dual-system 방식으로 오해하면 안 된다.

## 4. Taxonomy와 사용자 관심사

WorldBench의 Numerical Action Generator 및 Implicit Representations Transfer와 연결되는 **robotics 연구**다. Direct numerical action과 pretrained representation transfer를 함께 조사하지만 driving model은 아니다. Foundation/Benchmark 트랙 및 VLM supervision/representation transfer 트랙에서 읽기 좋다.

- 자율주행 연구 질문: camera/temporal evidence를 맞춘 VQA가 route-conditioned trajectory policy 선택을 예측하는가?
- E2E AD 연구 질문: backbone을 키웠는데 driving score가 오르지 않으면 action-head capacity·data·optimization이 병목인가?
- NPU 연구 질문: depth별 cross-attention이 latency, activation memory, transfer bandwidth에 미치는 비용은 무엇인가?
- **위 세 항목은 편집자의 연구 제안이다.** 논문이 실제 차량, CARLA/nuPlan, NPU에서 검증한 결과가 아니다.

## 5. Dataset / benchmark / metric

- VQA source: AgiBotWorld, DROID, RoboTwin 2.0, ViFailback.
- Four categories: spatial, semantic, planning, progress/failure; 10 task.
- VQA overall: 모든 question의 pooled accuracy. Task 간 동일 가중 평균 아님.
- VLA: 50 task × task당 100 episode; mean은 task-unweighted success.
- Model comparison: main correlation은 **다섯 backbone**; training seed는 하나.
- External comparison: CALVIN ABC-D completed-task 지표를 재사용. RoboTwin success와 다른 metric.
- Counterfactual: local action prediction intervention. Patching한 정책의 full closed-loop rollout score가 아님.

## 6. 주요 결과와 해석

저자 보고:

1. Qwen3.5-9B/4B/2B overall VQA는 44.64/43.58/36.35%다. Bigger/newer가 대체로 좋지만 task별 예외가 있다.
2. MV policy success와 matched MV VQA의 Pearson r=0.845, SV와는 0.693이다.
3. MVS policy에서는 matched MVS r=0.694. 모든 backbone에서 history가 success를 올리지만 linear correlation의 강도는 별개다.
4. Spearman exact p는 MV 0.133, MVS 0.083. 0.05 유의성의 증거라고 쓰지 않는다.
5. 4B MV default success 79.40%는 2B 81.14%보다 낮다. Wider action head를 주면 4B는 82.32%다. Backbone 점수가 policy 성능의 충분조건은 아니다.
6. Layer 28에서 Q1/Q2 평균 action-difference recovery q는 0.2369/0.2383. q를 23.69/23.83% success gain으로 읽지 않는다.
7. Channel overlap Q1은 21.16 대 random 18.04%; Q2는 15.05 대 14.92%. 후자는 특히 작은 차이다. Held-out pair는 각 8개뿐이다.

편집자 해석: '어떤 능력을 측정할 것인가'와 '그 능력을 action head가 어떻게 읽는가'는 분리된 연구 축이다. Input-matched benchmark와 capacity-controlled adaptation을 함께 설계해야 좋은 backbone을 저평가하거나 반대로 과신하지 않는다.

## 7. 강점

- Task·input type·policy evaluation을 명시적으로 맞춰 generic VQA ranking보다 embodied interface에 가깝다.
- Real/simulation source와 temporal/multiview evidence를 함께 사용한다.
- Correlation에 그치지 않고 fixed recipient/noise 아래의 feature intervention을 제공한다.
- History·head capacity·update budget의 상호작용과 대형 모델의 개별 실패 사례를 공개한다.

## 8. 한계와 반증 가능성

- 작은 n, Qwen family 집중, native processor 차이와 backbone별 action-model depth가 confound다.
- 동일 recipe는 동일 최적화 정도를 보장하지 않는다. Capacity와 compute를 여러 기준으로 통제해야 한다.
- Selected pair는 factual/counterfactual 모두 맞힌 VLM과 intended target을 이미 선호하는 VLA만 포함한다. Failure population에 일반화하기 어렵다.
- Single-projector whole-tensor replacement는 scene-specific 정보 전체를 바꾼다. 하나의 인간 명명 능력에 대응하는 독립 causal circuit을 확정하지 않는다.
- Channel map은 작은 held-out set에서 partial overlap을 보여 주며 Q2는 random 대비 차이가 작다.
- SV/MV/SQ/MVS question subset 차이 때문에 raw accuracy 차이가 view/history의 인과효과는 아니다.
- Progress label은 temporal position의 proxy이며 physical completion의 직접 측정과 다를 수 있다.
- 실제 제어 safety, OOD recovery, latency deadline, deployment cost의 별도 검증이 필요하다.

## 9. 안전·latency·deployment

논문의 closed-loop는 simulator robot manipulation이다. Offline VQA는 open-loop trajectory metric도 아니며, simulator success는 real-world safety certification도 아니다. Temporal input은 perception 비용을 늘리고 layerwise projector는 intermediate activation을 유지해야 할 수 있지만, 논문은 NPU latency나 memory profile을 제공하지 않는다. Four integration steps를 4 Hz나 250ms로 변환해서도 안 된다.

추가 실험 제안은 camera fault/time skew, action amplitude/confidence, collision clearance, unseen object, instruction override와 no-op/recovery case다. 차량으로 전이하려면 route/ego/sensor interface를 새로 정의하고 trajectory/control 및 closed-loop safety metric으로 검증해야 한다.

## 10. 검증 현황과 연결

이 자료는 원문 CC BY 4.0 기술 번역과 독자 분석이다. Model training/rollout은 재현하지 않았다. Local figure decode/hash, literal table extraction, 최종 Markdown의 교육 계산만 별도로 점검한다.

- [paper-ko.md](paper-ko.md): 본문·부록 기술 설명, 수식 및 원문 표 데이터.
- [references.md](references.md): 원문 bibliography와 대조한 핵심 9편.
- [learning.md](learning.md): correlation·projection·action interface 학습.
- Taxonomy: https://worldbench.github.io/vla4ad 및 https://github.com/worldbench/awesome-vla-for-ad
