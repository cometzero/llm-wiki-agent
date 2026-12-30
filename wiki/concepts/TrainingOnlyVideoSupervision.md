---
title: "Training-Only Video Supervision"
type: concept
tags: [world-action-model, auxiliary-objective, deployment, representation]
sources: [wam-vs-vla-2612-41454-paper-ko, wam-vs-vla-2612-41454-analysis, wam-vs-vla-2612-41454-learning]
last_updated: 2026-12-30
---

# Training-Only Video Supervision

미래 영상 prediction을 training objective로 사용하되 배포 시 action generation이 미래 영상 생성에 의존하지 않게 설계하는 방식이다. 보조 loss가 shared representation을 바꿀 수 있으므로, 같은 deployment computation이라도 학습된 policy의 성능은 달라질 수 있다.

## Information dependency

[[WAMVLAControlledStudy]]의 기본 W-WAM에서는 action이 current frame을 읽지만 future frame은 읽지 않는다. future는 current를 읽고 예측 loss를 받는다. 따라서 future label을 training action 입력에 그대로 전달하는 teacher-forcing과 구분된다. Joint variant는 future token을 inference에서도 생성하고 action이 참조하도록 계약을 바꾼다.

## Evidence and limits

- 저자 설정의 video objective 제거/복원은 여섯 setting에서 10.65–16.00 pp 차이를 만든다. 모든 auxiliary objective가 모든 환경에서 이득을 보장한다는 뜻은 아니다.
- 같은 offline profile에서 w/o VCT 83.11ms, 기본 WAM 83.25ms로 runtime은 비슷하다. Joint는 399.91ms여서 별도 cost–quality trade-off다.
- [[ControlledPolicyComparison]]을 통해 data·step·protocol을 고정해야 loss의 효과를 더 분명하게 해석할 수 있다.
- [[Fast-WAM]], [[InferenceTimeActionOnlyDeployment]], [[ExecuteThenImagine]]와 연결되지만 attention/gradient 경로는 개별 구현에서 확인한다.
- video loss는 collision check·emergency stop·formal safety proof를 대신하지 않는다.

[[wam-vs-vla-2612-41454-paper-ko]] · [[wam-vs-vla-2612-41454-learning]].
