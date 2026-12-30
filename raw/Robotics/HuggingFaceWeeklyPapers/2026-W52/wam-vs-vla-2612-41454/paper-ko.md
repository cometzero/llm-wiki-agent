---
title: "WAM 대 VLA 통제 비교 — 한국어 기술 해설"
source_url: https://arxiv.org/html/2612.41454v1
hf_url: https://huggingface.co/papers/2612.41454
arxiv_id: "2612.41454"
arxiv_url: https://arxiv.org/abs/2612.41454v1
pdf_url: https://arxiv.org/pdf/2612.41454v1
week: 2026-W52
ingested_at_kst: "2026-12-30"
selected_reason: "미분석 후보 중 VLA/WAM action expert·학습 데이터 통제 비교가 가장 직접적이며 기존 world-action 연구와 연결됨"
source_license: "arXiv perpetual non-exclusive distribution license"
translation_scope: "독자적으로 작성한 한국어 기술 synopsis; 원문 전문·Abstract 번역이 아님"
---

# WAM과 VLA를 무엇까지 같게 맞추어 비교했는가?

원제: **WAM Beats VLA on Most Tasks in a Controlled Comparison**. Ying Wu 외 8인, arXiv v1, 2026-12-24 제출.

> **이 파일의 범위**: 원문은 CC BY가 아닌 arXiv non-exclusive 배포 라이선스다. 번역·재배포 허락이 확인되지 않아 전문 번역, 원문 표 전체와 그림 복제를 제공하지 않는다. 아래는 원문의 발견을 독립적으로 설명하는 한국어 기술 해설이다. 상세 실험 설정·전체 문장·부록은 연결된 원문을 읽어야 한다. 수치·설정은 저자 보고이며 이 작업에서 policy 학습이나 robot rollout을 재현하지 않았다.

## 읽기 관점: 승자 이름보다 비교 계약

여러 로봇 policy를 비교할 때 모델 계열, 데이터 양, action head와 학습 예산이 동시에 달라지면 점수 차이의 원인을 알기 어렵다. 이 연구의 가치는 ‘WAM이 항상 더 좋다’는 선언보다, 바꿀 변수와 고정할 변수를 나누어 비교했다는 데 있다. 두 policy에 같은 설계의 action expert를 붙이고 같은 demonstration·평가 절차를 사용하되, backbone과 보조 학습 목표는 다르다.

**독자 요약**: 현재 관측으로 action만 생성하는 배포 형태를 유지하면서, 학습 단계의 미래 영상 예측이 action에 유용한 표현을 만들 수 있다. 다만 이 결과는 특정 backbone 쌍과 manipulation protocol에서 나온 것이며 자율주행 성능의 직접 증거가 아니다.

## 1. 비교 단위와 남아 있는 차이

- Q-VLA: Qwen3-VL-8B를 사용한다. 기본 연결은 36개 language layer 중 4–33이며, 1–30/F30과 7–36/L30도 비교한다.
- W-WAM: Wan2.2-TI2V-5B와 별도의 frozen UMT5-XXL text encoder 약 5.68B를 사용한다. ‘5B 대 8B’만으로 전체 모델·메모리 비용을 비교하면 안 된다.
- 각 policy의 action expert는 30 layer, 약 638M parameter이며 별도로 random initialize한다. 같은 설계이지 동일한 학습 weight가 아니다.
- 추가 embodied pretraining은 하지 않는다. 그러나 원래 backbone의 사전학습 데이터와 목적까지 같지는 않다.
- observation view와 처리 후 visual token 수, demonstration, schedule, numerical precision, 평가 protocol을 맞춘다. 이것은 FLOPs·전체 parameter·사전학습 경험까지 동등한 완전한 인과 실험은 아니다.

원문 대응: [Method §3](https://arxiv.org/html/2612.41454v1#S3), [Appendix A](https://arxiv.org/html/2612.41454v1#A1).

## 2. 언어가 action에 도달하는 경로

Q-VLA에서는 영상·instruction·projected robot-state token이 backbone context를 만든다. W-WAM에서는 VAE가 현재 영상을 latent로 바꾸고, text embedding과 state가 video backbone에 cross-attention으로 들어간다. 두 기본 action expert 모두 language나 proprioception을 별도의 지름길로 직접 읽지 않고 backbone key/value를 통해 받는다.

그 다음 action token은 context와 같은 chunk의 다른 action token을 함께 참조한다. Qwen의 8개 KV head는 action expert의 24개 query head에 맞추어 반복하며, Wan은 native 24개 KV head를 사용한다. 따라서 head interface 차이는 명시적으로 처리하지만 backbone의 의미 표현까지 같아지는 것은 아니다.

출력은 문장이나 추론 설명이 아니라 **32-step numerical action chunk**다. LIBERO·RoboCasa는 relative end-effector command와 gripper, RoboTwin은 absolute joint target을 사용한다. Franka 실물에서는 7개 absolute joint target과 binary gripper command다. 같은 ‘action’이라는 이름 아래 서로 다른 단위·좌표계가 있으므로 그대로 교환할 수 없다.

![직접 작성한 학습·배포 구분도](figures/training-deployment.svg)

## 3. 핵심 개입: 미래를 배우되 배포에서 반드시 생성하지는 않는다

두 policy는 demonstration action과 Gaussian noise 사이의 연속 경로를 학습하는 flow-matching expert를 쓴다. 추론에서는 noise를 열 번의 Euler update로 action chunk로 바꾼다. action loss는 두 모델 모두에 존재하며 W-WAM만 미래 video latent 예측 loss를 추가한다.

중요한 것은 attention 방향이다. 기본 W-WAM에서 action은 **현재 frame**을 읽고 미래 frame token은 읽지 못한다. 미래 영상의 학습 신호는 shared representation을 개선할 수 있지만, 배포에서 정답 미래를 전달하는 것은 아니다. current-frame loss는 video target에서 제외되고 action/video의 noise와 timestep은 독립적으로 뽑는다.

구분해야 하는 세 설정은 다음과 같다.

| 설정 | 학습 중 video objective | 배포 중 future-token 생성·참조 |
|---|---|---|
| W-WAM w/o VCT | 없음 | 없음 |
| 기본 W-WAM | 있음 | 없음 |
| W-WAM-Joint | 있음 | 있음 |

이 구분 없이 ‘world model이니까 추론 때 영상을 그려야 한다’고 이해하면 학습 효과와 runtime 비용을 혼합하게 된다. 원문 대응: [§3.3](https://arxiv.org/html/2612.41454v1#S3.SS3), [§5.2](https://arxiv.org/html/2612.41454v1#S5.SS2).

## 4. 실험 결과를 읽는 세 가지 분모

아래는 저자가 보고한 대표 **aggregate success**만 골라 정리한 것으로 원문 전체 표를 재현하지 않는다.

| 평가 | W-WAM | Q-VLA | 해석 조건 |
|---|---:|---:|---|
| LIBERO | 97.30% | 96.25% | 40 task, 2,000 episode |
| RoboTwin | 91.91% | 89.06% | Clean·Randomized 동등 가중 |
| RoboCasa | 60.25% | 57.25% | held-out object, seen/unseen kitchen 혼합 |
| LIBERO-Plus | 71.05% | 64.62% | 10,030 perturbation trial |
| LIBERO-Pro | 43.55% | 34.47% | 200 task-category pair, 10,000 episode |

첫째, **benchmark 평균**과 **task 승수**는 다르다. 표준 세 benchmark를 합친 task별 비교는 W-WAM 62승·20무·32패/114개다. LIBERO만 보면 16승·12무·12패로 승수가 과반이 아니지만 Long suite 이득이 aggregate를 끌어올린다.

둘째, task 안의 perturbation을 pool할지 task-category pair를 각각 셀지에 따라 인상이 달라진다. Pro에서 W-WAM은 Q-VLA 대비 32/40 base task를 이기지만 pair 수준에서는 81/200만 이긴다. 88개 tie 중 71개는 양쪽 모두 성공하지 못한 경우다. 이는 robustness를 완전히 해결했다는 결과가 아니다.

셋째, 분포 이동의 종류가 중요하다. 원래 demonstration만 쓴 Plus에서 language 변경은 W-WAM에 유리하지만 background 변경은 반대다. language 외 여섯 category를 합치면 Q-VLA가 성공 34건 더 많다. 그래서 전체 점수를 ‘모든 시각 변화에 더 강함’으로 확대하면 안 된다.

원문 대응: [Experiments §4](https://arxiv.org/html/2612.41454v1#S4), [전체 task별 결과](https://arxiv.org/html/2612.41454v1#A5).

## 5. 더 많은 데이터와 더 오래 학습은 다른 개입

RoboCasa의 2×→4× 비교에서는 epoch를 10→5로 낮추면서 demonstration 범위를 넓힌다. W-WAM은 60.25→64.92%, Q-VLA는 57.25→51.50%다. 하지만 이 ‘고정 예산’은 nominal trajectory presentation 기준이며 trajectory 길이가 달라 optimizer update가 완전히 같지는 않다. 또 Q-VLA 대신 L30을 비교하면 하락이 아니라 57.83→58.75% 상승이다. 기본 한 변형의 하락을 모든 VLA의 scaling law로 부르면 안 된다.

LIBERO-Plus에서는 epoch를 고정한 채 background·camera·sensor noise demonstration을 추가한다. W-WAM의 background 약점이 뒤집히므로 초기 계열 차이 일부는 coverage 문제다. 이 실험의 nominal 1.25×·1.5×·2×는 실제 trajectory 수 기준 약 1.28×·1.56×·2.19×다. 원래 dataset이 task당 50개씩 총 2,000개가 아니라 **1,712개**이기 때문이다. 데이터 확장과 update 증가를 별도 기록해야 한다.

원문 대응: [§5.1](https://arxiv.org/html/2612.41454v1#S5.SS1), [Appendix B](https://arxiv.org/html/2612.41454v1#A2).

## 6. Ablation과 latency가 주는 결론

video objective를 제거한 W-WAM은 여섯 설정 모두 Q-VLA보다 낮았다. 이를 복원하면 10.65–16.00 percentage point가 개선된다. 따라서 video backbone이라는 출신만으로 이득이 설명되지는 않는다. 반면 future token을 추론에서도 생성하는 Joint는 추가 이득이 있지만 runtime 비용이 커진다.

하나의 RTX 5090에서 수행한 offline profile은 32-action chunk당 W-WAM 83.25ms, Q-VLA 67.57ms, Joint 399.91ms다. 이 profile과 연결된 1.5× Plus success는 기본 W-WAM 87.17%, Joint 90.31%다. 이 숫자를 기본 1× checkpoint의 robustness 점수와 섞으면 안 된다. robot 통신·실행 시간은 profile에서 빠진다.

Franka standard successful-trial timing에서는 별도로 W-WAM 80.06ms, Q-VLA 63.64ms가 보고된다. 이 값은 실제 task 성공 episode를 이용한 집계이며 위의 고정 입력 offline profile과 모집단이 다르다. chunk latency의 역수를 control Hz로 쓰는 것도 틀리다.

원문 대응: [§5.2](https://arxiv.org/html/2612.41454v1#S5.SS2), [Appendix F](https://arxiv.org/html/2612.41454v1#A6).

## 7. 실물·안전·자율주행으로 옮길 때 남는 질문

Franka standard 네 task에서 W-WAM은 78/100, Q-VLA는 72/100을 성공했다. task별로는 각각 둘씩 우세하다. distractor 조건의 full completion은 48/120 대 32/120이며 target pickup과 최종 completion을 따로 센다. 외부 참고 policy π0.5는 standard 93/100으로 더 높지만 pretraining·adapter가 달라 통제 비교의 순위에는 넣지 않는다.

실물 robot은 16 action을 30Hz로 실행한 뒤 새 관측을 받고 다음 예측을 기다린다. controller rate·feedback freshness·모델 추론 시간은 서로 다르다. 빠른 policy라도 목표 선택이나 정밀 배치에 실패할 수 있다. 영상 예측 loss는 collision avoidance나 정형 안전성을 보장하지 않는다.

자율주행 연구에는 ‘공통 numerical-action interface를 유지한 채 training-only world supervision을 평가하자’는 실험 설계가 유용하다. 그러나 본 논문에는 vehicle closed-loop, CARLA/nuPlan/NAVSIM 결과, 실차 주행, NPU 측정이 없다. 로봇 task success를 곧바로 도로 안전·주행 성공으로 옮기지 않는다.

## 8. 원문 그림과 부록을 이어 읽기

원본 그림은 재배포 허락이 확인되지 않아 저장하지 않았다. 아래 설명은 독자적으로 작성한 읽기 가이드이며 원문 caption 번역이 아니다.

- [Figure 2](https://arxiv.org/html/2612.41454v1#S4.F2): task 승수와 task-category 승수를 나란히 비교해 분모 차이를 확인한다.
- [Figure 3](https://arxiv.org/html/2612.41454v1#S4.F3): 성공 episode의 task 완료 시간과 inference request 수를 함께 읽는다.
- [Figure 4](https://arxiv.org/html/2612.41454v1#S4.F4): irrelevant/similar/task-related distractor가 서로 다른 실패를 유발한다.
- [Figure 5](https://arxiv.org/html/2612.41454v1#S5.F5): demonstration 증가와 epoch 감소를 동시에 확인한다.
- [Figures 6–8](https://arxiv.org/html/2612.41454v1#S5): expanded data·video loss·Joint의 효과를 분리한다.
- [Appendices A–B](https://arxiv.org/html/2612.41454v1#A1): 정확한 architecture, 데이터 수와 update 예산 확인.
- [Appendices C–F](https://arxiv.org/html/2612.41454v1#A3): 추가 결과, 실물 scoring, 전체 task 수치, timing protocol. 본 문서는 이 부록의 대체 번역이 아니다.

함께 읽기: [분석](analysis.md) · [참고문헌](references.md) · [학습 자료](learning.md).
