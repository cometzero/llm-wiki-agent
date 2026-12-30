---
title: "WAM 대 VLA — 통제 비교와 배포 경계 분석"
source_url: https://arxiv.org/html/2612.41454v1
hf_url: https://huggingface.co/papers/2612.41454
arxiv_id: "2612.41454"
arxiv_url: https://arxiv.org/abs/2612.41454v1
pdf_url: https://arxiv.org/pdf/2612.41454v1
week: 2026-W52
ingested_at_kst: "2026-12-30"
selected_reason: "같은 action expert·demonstration에서 VLA/WAM과 training-only video loss를 분리함"
source_license: "arXiv perpetual non-exclusive distribution license"
---

# 한 문장 결론

**이 연구에서 이기는 것은 모든 WAM이 아니라, 공통 action expert 아래 미래 영상 supervision을 함께 학습한 특정 W-WAM이며, 우위는 데이터·perturbation·집계 방식에 따라 달라진다.**

## 연구 문제와 기여

모델 전체 점수표만으로는 backbone·action decoding·데이터·학습 schedule 중 무엇이 차이를 만들었는지 알 수 없다. 저자는 Qwen3-VL 기반 Q-VLA와 Wan 기반 W-WAM의 action expert 설계를 맞추고, 표준 manipulation·perturbation·Franka 실물을 비교했다. 그 뒤 데이터 범위/epoch, video objective 유무, future-token 접근을 바꾸어 주요 효과를 분해했다.

이는 모델 제안 논문보다는 **controlled empirical study**로 읽는 것이 적절하다. main comparison에 없는 다른 pretrained policy까지 포함한 전 분야 SOTA 주장이 아니다.

## Taxonomy와 입출력

| 축 | Q-VLA | W-WAM |
|---|---|---|
| 위치 | numerical action generator, implicit representation 활용 | video-based world-action policy, training-only future supervision |
| 관측 | RGB views, instruction, robot state | 같은 정보, video VAE와 text encoder 사용 |
| 언어 역할 | backbone context | frozen UMT5 context를 video backbone에 주입 |
| action grounding | layerwise context → continuous action expert | current-frame context → 같은 expert 설계 |
| 출력 | 32-step action chunk | 32-step action chunk |
| 추론 미래 영상 | 없음 | 기본형 없음, Joint만 있음 |

설명용 자유형 CoT를 actuator에 직접 연결하지 않는다. physical action은 dataset별 좌표계·normalization·controller를 거쳐 실행된다. VA/VLA 경계에서 language conditioning을 무시하지 않되, 언어 추론을 별도로 수행한다고 가정하지도 않는다.

## Architecture와 training recipe

```mermaid
flowchart TD
    O[현재 RGB + instruction + robot state] --> Q[Qwen3-VL context]
    O --> W[Wan context + frozen UMT5]
    Q --> AQ[638M action expert Q]
    W --> AW[638M action expert W]
    AQ --> A[32-step numerical action]
    AW --> A
    F[demonstration future frames: training only] --> LV[video objective]
    LV -.representation learning.-> W
    A --> X[일부 chunk 실행]
    X --> O
```

- 두 expert는 동일 설계/독립 weight이며 random initialization이다.
- backbone도 action loss로 학습한다. frozen은 WAM 쪽 UMT5 text encoder이지 전체 video backbone이 아니다.
- Q-VLA의 연결 window 위쪽 layer는 action gradient를 받지 않으며 아래쪽은 context 생성 경로를 통해 받는다.
- AdamW, simulation peak learning rate 1e-4, 5% warm-up, cosine decay, 최종 1e-6. RoboTwin의 batch 1,024와 LIBERO/RoboCasa의 128을 구분한다.
- Franka는 demonstration 1,000개, 30,000 update, peak learning rate 2.5e-5로 simulation과 다르다.
- BF16 attention/feed-forward와 FP32 modulation·normalization·residual을 함께 사용한다. 모든 연산이 BF16이라고 기록하지 않는다.

## 평가 증거의 계층

- **Simulation closed-loop manipulation**: LIBERO, RoboTwin, RoboCasa. action을 실행해 바뀐 관측을 재입력한다.
- **Perturbed simulator evaluation**: LIBERO-Plus/Pro. original LIBERO checkpoint의 transfer와 expanded-data checkpoint를 구분한다.
- **Physical robot closed-loop**: Franka Research 3의 네 tabletop task. highway/urban driving이 아니다.
- **Offline profile**: fixed observation에서 chunk 생성 latency와 GPU memory를 측정한다. robot interaction이나 control deadline을 재현하는 실험이 아니다.
- **없음**: 차량 open-loop trajectory metric, vehicle closed-loop, 실차 intervention, NPU profiler, formal safety proof.

## 비교의 강점

1. action expert를 공통화하여 model-family 비교의 큰 confound를 줄였다.
2. F30/M30/L30으로 VLM 연결 위치의 민감도를 보여 준다.
3. 성공률뿐 아니라 task win/tie/loss와 perturbation별 결과를 공개한다.
4. video loss 제거와 Joint를 나누어 training signal과 test-time computation을 분리한다.
5. pickup과 completion, per-chunk latency와 end-to-end task time을 구분한다.

## 핵심 한계와 반례

- **전체 자원 불일치**: WAM의 별도 5.68B text encoder를 빠뜨리면 parameter·memory 비교가 왜곡된다. 사전학습 분포도 다르다.
- **강한 baseline의 범위**: external π0.5의 standard 실물 성공률은 93%로 W-WAM 78%보다 높다. 그러나 다른 pretraining 때문에 controlled family ranking에서 제외된다.
- **집계 함정**: LIBERO 16/40 task win은 과반이 아니다. Plus language를 뺀 나머지 category에서는 Q-VLA의 pooled 성공 건수가 더 높다.
- **데이터와 schedule**: RoboCasa nominal budget 일치는 정확한 optimizer-update 일치가 아니다. Plus nominal multiplier는 실제 count multiplier가 아니다.
- **일반화 범위**: backbone 한 쌍과 제한된 robot task로 전체 VLA/WAM 계열의 우열을 단정할 수 없다.
- **통계적 해석**: 100건 중 성공 6건 차이를 다중 seed·여러 embodiment의 안정적 우위로 확대하지 않는다. 본 작업에서 유의성 검정이나 정책 재학습을 추가하지 않았다.
- **실시간성**: 더 높은 success를 내는 Joint는 offline chunk latency가 약 400ms다. 기본형의 약 83ms와 섞어 ‘최고 점수·최저 latency’를 동시에 주장하지 않는다.

## Safety·latency·deployment 시사점 — 독자 해석

video prediction은 auxiliary supervision이지 safety verifier가 아니다. 잘못된 target pickup, release 후 잘못된 placement, contact 중 새로운 obstacle 같은 사건은 별도 관찰과 실행 계약이 필요하다. 32 action을 한 번에 예측하더라도 실제 몇 개를 실행한 뒤 재계획할지는 latency·dynamics·risk에 따라 정해야 한다.

자율주행에 옮기는 제안은 다음처럼 **새로운 실험 제안**으로 제한한다.

- trajectory head·센서·route command·training data를 고정하고 training-only future supervision을 on/off한다.
- 일반 aggregate 이외에 construction zone·occlusion·rain·instruction shift를 분리한다.
- offline displacement error와 simulator closed-loop violation을 별도로 측정한다.
- 동일 hardware에서 preprocessing·encoder·expert·controller·feedback age를 각각 profile한다.

본 논문은 위 driving/NPU 실험을 수행하지 않았다.

## 기존 corpus와의 연결 및 모순 점검

- ReWAM의 training-only future supervision/Execute-Then-Imagine 논의와 연결되지만, driving representation 비교와 이 논문의 manipulation backbone 비교는 protocol이 다르다.
- OSWAM의 one-step generation과는 다른 축이다. 본 연구의 expert는 10 Euler step이며 그 속도 결과를 one-step policy로 해석하면 안 된다.
- ScaleVLA는 frozen frontier feature의 transfer를 연구한다. 여기서는 joint backbone adaptation으로 통제 변수가 다르다.
- Native-RUA는 executable subgoal·geometry·runtime contract를 쓰므로 continuous-action expert 비교와 같은 interface가 아니다.
- 직접적인 사실 모순은 확인하지 못했다. 모델 계열에 대한 포괄적 선후·SOTA 결론을 피하면 기존 corpus와 양립한다.

근거: [원문 §3–5](https://arxiv.org/html/2612.41454v1), [실물 protocol](https://arxiv.org/html/2612.41454v1#A4), [offline profile](https://arxiv.org/html/2612.41454v1#A6). 자료 범위: [한국어 해설](paper-ko.md), [학습 예제](learning.md).
