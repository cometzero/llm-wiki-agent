---
title: "Calibrated Action Anchoring"
type: concept
tags: [robotics, geometry, action-grounding]
sources: [native-rua-2612-28879-paper-ko, native-rua-2612-28879-analysis, native-rua-2612-28879-learning]
last_updated: 2026-12-23
---

# Calibrated Action Anchoring

[[NativeRUA]]에서 semantic 2D localization·analytic calibrated 3D lifting·object-relative manipulation offset을 분리하는 설계를 설명하는 개념이다. 여기서 쓰는 정리용 이름이며 별도 표준의 명칭이라고 주장하지 않는다.

VLM이 target pixel을 찾고 camera intrinsic/extrinsic으로 ray를 계산한다. Multi-view point-to-ray squared distance 최소화로 anchor를 추정하고, parallax·positive depth·reprojection gate를 통과한 뒤 anchor+relative offset으로 waypoint를 구성한다. Single-view plane intersection에는 known support-plane 가정이 필요하다.

Object translation에 따른 waypoint equivariance와 initial hand pose 분리는 올바른 correspondence·calibration·visibility·reachability를 전제한다. Semantic error, calibration drift, deformable geometry, collision safety는 이 식만으로 해결되지 않는다.

[[ActionGrounding]]의 구현 사례이며 [[EventBoundedRobotExecution]]의 state version·receipt와 함께 움직인 object의 anchor를 refresh한다. [[native-rua-2612-28879-learning]]의 plane/translation toy는 offline functional check이지 policy success 재현이 아니다.
