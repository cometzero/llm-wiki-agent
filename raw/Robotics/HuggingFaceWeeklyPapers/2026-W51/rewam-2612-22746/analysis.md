---
title: "ReWAM 분석: 좋은 World Representation과 Action-Only Planning"
source_url: https://arxiv.org/html/2612.22746v1
hf_url: https://huggingface.co/papers/2612.22746
arxiv_id: "2612.22746"
arxiv_url: https://arxiv.org/abs/2612.22746
pdf_url: https://arxiv.org/pdf/2612.22746
week: "2026-W51"
ingested_at_kst: "2026-12-16"
selected_reason: "현재 주차의 자율주행 representation·world-action training·배포 지연 직접 분석"
---

# ReWAM 분석

## 한 문장 결론

**미래 영상을 잘 복원하는 representation보다 action과 일관된 dynamics를 담는 representation을 선택하고, world loss가 action expert에 닿는 경로를 유지하면 future video를 생성하지 않는 빠른 planner를 학습할 수 있다.** 이는 저자 실험에서 지지되는 설계 방향이지 실차 안전 증명이 아닙니다.

## 문제와 기여

기존 WAM의 representation·backbone·interaction·decoder가 함께 바뀌어 무엇이 planning을 개선하는지 분리하기 어렵습니다. ReWAM은 공통 MoT–DDT 아래 아홉 representation과 세 task를 비교합니다. 특히 IDM으로 world latent에서 action을 되찾아, 영상의 아름다움이 아니라 **조건 action을 실제로 따르는 world prediction인지** 평가합니다. ETI는 world supervision의 gradient를 action으로 보내면서 inference path에서는 world prediction을 제거합니다.

## Taxonomy 위치와 언어의 역할

[vla4ad](https://worldbench.github.io/vla4ad)와 [awesome-vla-for-ad](https://github.com/worldbench/awesome-vla-for-ad)의 구분에서 핵심은 **VA → Latent-Based World Model / numerical trajectory planning**입니다. 일부 encoder가 language alignment로 pretrain되었다고 전체 모델이 explicit language-reasoning VLA인 것은 아닙니다. Default DINOv3는 visual self-supervision이며 driving command는 clean context입니다. 자유형 CoT·설명문·언어 action을 출력하지 않습니다. VLA 연구와의 연결점은 representation transfer와 action grounding interface입니다.

## Architecture / pipeline

```mermaid
flowchart LR
    I[Front-camera history] --> E[Frozen encoder: default DINOv3]
    E --> W[World tokens]
    C[Ego state / past actions / route command] --> A[Action expert]
    W --> A
    A --> P[3-step flow sampling]
    P --> N[Normalized x y yaw]
    N --> T[Metric trajectory]
    P -. training-only differentiable rollout .-> K[Clean action KV cache]
    K -. world loss gradient returns to action .-> M[World expert]
    W --> M
    M --> F[Future latent prediction]
    F -. optional visualization .-> D[RAE decoder]
```

위 그림은 ETI-cache에 맞춘 학습/추론 분리입니다. IWE에서는 action이 future world를 참조하므로 같은 그림으로 설명하면 안 됩니다.

## Input / output / action grounding

| 항목 | 명세 |
|---|---|
| Visual input | 기본 front camera, 2Hz history 4 frame; BEV variant만 8 camera |
| Other condition | past action, current (v_x,v_y,a_x,a_y), driving command |
| World target | representation별 future latent 8 frame |
| Action target | 마지막 관측 ego pose 기준 8개 (x,y,ψ), 4초 horizon |
| Action grounding | normalized trajectory를 meter/radian으로 역변환 후 scoring/controller interface에 전달 |
| 직접 하지 않는 것 | 언어 설명을 steering/throttle로 직접 번역; 실차 actuator integration 검증 |

IDM은 future observation을 이미 본 상태에서 action을 복원하는 진단 task입니다. 이를 future observation 없이 운전하는 planner 성능과 혼동하면 안 됩니다.

## Training recipe

- Visual encoder frozen, representation마다 IDM/WM/WAM을 각각 독립 학습합니다.
- nuPlan에서 RAE decoder·WM을 학습하고 WM을 NAVSIM으로 fine-tune합니다. WAM은 matching WM에서 초기화합니다.
- MoT–DDT가 world/action expert를 masked attention으로 연결합니다. Noise time은 독립 sample, shift=5; future는 flow matching으로 3-step Euler sampling합니다.
- WAM loss는 world loss + 5×action loss입니다. ETI-cache는 self-predicted action rollout와 clean KV path를 detach하지 않습니다.
- 8×A100 학습, batch/GPU 16(디코더는 32), BF16를 사용합니다. 이번 작업에서는 학습을 재현하지 않았습니다.

## 핵심 결과: configuration을 섞지 않기

| 설정 | v1 PDMS | v2 EPDMS | navhard EPDMS | latency |
|---|---:|---:|---:|---:|
| DINOv3 IWE | 91.6 | 91.7 | **39.3** | 214ms |
| DINOv3 ETI-cache | 91.6 | 91.7 | **37.8** | **59ms** |
| ETI-cache stop-grad | 91.0 | 91.2 | 36.3 | 원문 이 표에 미제시 |
| ETI-cache no-world | 89.9 | 90.2 | 31.8 | 원문 이 표에 미제시 |

59ms에서 navhard 39.3이라는 결과는 없습니다. A100·batch 1·BF16·encoder 포함, RGB decoder 제외입니다. Reciprocal latency를 실제 차량 control/feedback 주기로 주장하지 않습니다.

## Dataset / benchmark / metric와 증거 수준

| 평가 | 측정 대상 | 해석 경계 |
|---|---|---|
| IDM NAVSIM navtest | ADE/FDE와 평균 Overall | 관측 sequence의 action recovery |
| WM latent consistency | condition action 대 IDM-recovered action | WM·IDM 모두 반영, dynamics oracle 아님 |
| NAVSIM v1/v2/navhard | PDMS/EPDMS | data-driven non-reactive/pseudo-simulation; synthetic follow-up 포함 |
| nuScenes·Bench2Drive 표 7 | 1/2/3초 L2·collision | zero-shot open-loop; benchmark 이름만으로 closed-loop라고 부르지 않음 |
| HUGSIM 부록 C.2 | plan 실행 후 새 관측, PDMS/RC/HD-Score | 실제 feedback을 쓰는 simulator closed-loop, 실차 아님 |
| 1분 generated rollout | FID/FVD·정성적 coherence | 생성 context 누적; 실제 세상의 ground truth 아님 |
| C.3 action-following | shared IDM recovery error | ground-truth action condition이 있는 별도 실험 |

HUGSIM 436 scenario에서 ReWAM PDMS 55.40/RC 55.07/HD-Score 42.46입니다. Extreme HD-Score 13.58과 comfort의 비우위도 남습니다. 실차 실험·formal safety·NPU deployment 결과는 없습니다.

## 강점

1. Reconstruction quality와 action-consistent prediction을 분리합니다.
2. Representation별 IDM bias를 공유 IDM으로 재확인하고, encoder 크기·token budget·시간 context를 줄여 통제한 비교도 제공합니다.
3. Stop-gradient ablation은 같은 forward에서 training gradient 통로만 끊어 ETI의 작동 가설을 검사합니다.
4. City-disjoint Boston, zero-shot domain, HUGSIM closed-loop, long horizon을 서로 다른 protocol로 제시합니다.

## 한계·주의

- 아홉 representation의 correlation은 적은 수의 모델 family 비교입니다. Pretraining corpus와 encoder-specific 처리까지 완전히 같지는 않습니다.
- Controlled ViT-B 비교도 BEV의 8 camera·native grid는 유지합니다. 모든 BEV 설계가 열등하다는 증거가 아닙니다.
- Shared DINOv3 IDM은 evaluator choice와 decode/re-encode path가 남고 BEV는 제외됩니다.
- ETI는 navtest는 유지해도 navhard가 IWE보다 낮습니다. Latency와 hard-case 성능의 trade-off가 있습니다.
- Video plausibility는 collision absence·traffic-rule compliance를 보장하지 않습니다. WAM이 자기 생성 context에서 안정적이라는 것이 실세계 오차 누적의 해결을 뜻하지 않습니다.
- 전체 generative backbone의 driving-only 학습과 visual encoder의 대규모 사전학습을 구분해야 합니다.

## Safety / latency / NPU 배포 함의 — 해석과 제안

다음은 논문의 실험 결과가 아니라 엔지니어링 해석입니다. Action-only path는 future-world generation·KV memory·통신 비용을 줄일 수 있는 구조적 후보입니다. 하지만 NPU에서의 이득은 attention kernel, BF16/INT8 지원, feature shape, memory bandwidth, compiler partition과 operator fallback에 달려 있습니다. 저자 A100 59ms를 NPU 수치로 옮기지 않습니다.

실차를 고려한다면 trajectory bounds·좌표계·timestamp/freshness·collision checking·independent safety controller·failure fallback을 추가 검증해야 합니다. World loss가 action을 학습시키는 것은 좋은 supervision 경로이지 runtime safety monitor가 아닙니다.

## 기존 corpus와의 연결·모순 검사

- EponaX는 world-side auxiliary supervision과 trajectory refinement, OSWAM은 structured initialization을 이용한 step reduction을 다룹니다. ReWAM은 representation 선택과 training gradient direction을 분리해 보완합니다.
- D-JEPA의 decision alignment와는 action-relevant representation을 강조한다는 공통점이 있으나, objective·benchmark·world readout이 같지는 않습니다.
- 기존 VLA capability-transfer 연구가 backbone score만으로 action 성능을 설명하지 못했듯, 여기서도 encoder 계열만으로 deployment/safety를 결정할 수 없습니다.
- 기존 corpus의 EponaX는 NAVSIM v1 91.9/92.5 및 navhard 48.3을 보고합니다. ReWAM 본문의 'best'는 해당 표에 포함된 비교군(예: Epona/EponaV2) 안의 저자 주장입니다. EponaX까지 포함한 현재 전 분야 최고라고 확장하지 않습니다. 두 논문의 setting·학습·평가 경로를 독립 대조하지 않았으므로 이 수치 차이만으로 공정한 순위를 새로 만들지 않습니다.
- 기존 corpus의 일반적 'world model은 inference 때 future를 생성한다'는 서술은 IWE/ITE에 해당하며 ETI/DIE에는 해당하지 않습니다. **설정 차이지 논문 간 직접 모순으로 단정하지 않습니다.**

## 출처

판단 근거는 [ReWAM v1 본문·부록](https://arxiv.org/html/2612.22746v1), 숫자 원문은 paper-ko.md에 보존한 표 1–28입니다. 독자 분석이며 저자 승인을 받은 검토가 아닙니다.
