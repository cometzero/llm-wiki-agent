---
title: "ReWAM"
type: entity
tags: [autonomous-driving, world-action-model, representation]
sources: [rewam-2612-22746-paper-ko, rewam-2612-22746-analysis, rewam-2612-22746-references, rewam-2612-22746-learning]
last_updated: 2026-12-16
---

# ReWAM

D. Wei et al.의 arXiv:2612.22746(v1, 2026-12-14)은 아홉 world representation을 공통 MoT–DDT의 IDM/WM/WAM에서 비교하는 자율주행 프레임워크다. Encoder는 frozen pretrained이며 세 task는 같은 architecture를 쓰되 독립 학습한다.

## Method

- [[WorldActionConsistency]]로 생성 latent의 action following을 frozen IDM을 통해 평가한다. RGB decoder 의존을 줄이지만 WM과 IDM의 오류를 함께 반영한다.
- Image/video self-supervision DINOv3·V-JEPA 2.1이 이 설정에서 강하며 representation-family 경향은 shared evaluator 및 encoder-factor control에서도 유지된다. 모든 BEV/VAE 설계의 보편적인 열등함을 뜻하지 않는다.
- [[ExecuteThenImagine]]은 world loss가 action expert에 전달되면서 action-only inference를 가능하게 한다. Clean-action rollout/cache는 training에서 detach하지 않는다.
- 입력은 기본 front-camera history와 ego/past action/driving command, 출력은 마지막 관측 ego 기준 numerical (x,y,yaw) trajectory다. Explicit language-reasoning VLA로 단정하지 않는다.

## Author-reported evidence

IWE는 NAVSIM v1/v2/navhard 91.6/91.7/39.3, A100 batch=1 BF16 encoder 포함 decoder 제외 214ms다. ETI-cache는 91.6/91.7/37.8, 59ms다. 59ms/39.3을 한 configuration으로 합치지 않는다.

HUGSIM 436 scenario에서 PDMS/RC/HD-Score 55.40/55.07/42.46을 보고하나 실제 차량·NPU 결과는 없다. Generated 1분 latent rollout과 ground-truth-action-conditioned consistency도 다른 실험이다.

## Connections and limitations

- [[EponaX]] — 기존 corpus에 더 높은 NAVSIM 보고값이 있어 ReWAM의 best를 최신 전 분야 최고로 해석하지 않는다. 공정한 cross-paper protocol 비교는 미수행이다.
- [[OSWAM]] — structured initialization/step reduction과는 다른 representation·gradient interface 축.
- [[WorldActionModel]] — future generation이 runtime 필수인지와 training-only supervision인지 구분.
- [[rewam-2612-22746-paper-ko]] — CC BY 4.0 기술 번역·선별 부록·표 28개·figure asset 14개.
- [[rewam-2612-22746-analysis]] — taxonomy·protocol·latency/safety 경계.
- [[rewam-2612-22746-references]] — 원문 81개에서 핵심 9편 선정; Semantic Scholar 404 fallback.
- [[rewam-2612-22746-learning]] — 최종 Markdown Python toy 두 개 실행; policy 재현은 아님.
