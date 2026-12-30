# Wiki Overview

## 2026-W52/12-30: Controlled WAM–VLA Comparison과 Training-Only Video Signal
- [[WAMVLAControlledStudy]]는 동일 설계 638M expert·demonstration 아래 Qwen/Wan policy를 비교한다. [[ControlledPolicyComparison]]은 backbone pretraining·별도 5.68B text encoder·nominal budget의 차이가 남음을 명시한다.
- [[TrainingOnlyVideoSupervision]]은 current-context action을 유지한 채 future prediction을 학습한다. VCT 제거가 여섯 설정에서 순위를 바꾸며, Joint의 additional success와 약 400ms chunk 비용은 기본형 약 83ms와 분리한다.
- 62/114 standard-task win, Plus language 우세/background 열세, Pro base-task 대 task-category 분모 차이를 보존한다. Franka standard 78/100 대 72/100은 vehicle closed-loop·NPU·formal safety 결과가 아니다. [[ReWAM]]의 driving 결과와 한 순위로 합치지 않는다.
- non-exclusive source license로 전문 번역/그림 복제 대신 독자 한국어 기술 synopsis·분석·참고문헌 10편·학습 자료와 original diagram을 추가했다. NVIDIA EOL HTTP 410·단일 Codex fallback CLI 부재 뒤 exact-path/hash source를 수동 materialize했으며 기존 corpus synthesis를 유지한다.

## 2026-12-17 LWN Weekly: Authority, Evaluation Time, and Resource Lifecycle
- [[OpenSUSEGovernance]]는 비공식 기여 기반 자율성과 명시적 다영역 결정 권한의 균형을, [[PythonLateBoundDefaults]]는 정의 시점과 호출 시점의 평가 계약을 다룬다. 기사 시점 투표·PEP 논의를 현재 확정 결과로 해석하지 않는다.
- [[HighMemoryRetirement]]의 주소 공간·DMA/application 호환성과 [[BPFCancellation]]의 resource cleanup은 추상화 단순화에도 기존 lifecycle·실패 경로 검증이 남음을 보여 준다. BPF maintainer-tree 병합과 모든 배포 커널 지원은 다르다.
- [[HeterogeneousResponseTime]]는 task 선택 외에도 CPU capacity·frequency·utilization 추정의 반응 지연을 다룬다. 기존 [[HeterogeneousScheduling]]의 robot/NPU module 분산과 구분하고 power·latency 절충은 workload별로 평가한다.
- [[lwn-weekly-edition-2026-12-17-1112856]]은 CC BY-SA 특집 5편 전문 번역·라이선스 미확인 단신 9개 독자 요약·해설 56개·원문 그림 URL 1개·보안 1,384행·공지 77개와 행사/RC 표를 보존한다. 자동 ingest의 NVIDIA EOL·Codex CLI 부재 뒤 exact-path/hash 수동 materialization으로 복구했다.

## 2026-W52: Calibrated Geometry와 Event-Bounded Native Robot Use
- [[NativeRUA]]는 semantic 2D pointing과 learned object-relative offset 사이의 metric 3D를 analytic geometry로 계산한다. [[CalibratedActionAnchoring]]은 correct correspondence·calibration·visibility·reachability 조건에서 layout·initial pose coupling을 줄이며 policy success를 무조건 보증하지 않는다.
- [[EventBoundedRobotExecution]]은 subgoal cell을 completion·contact·slip에서 끊고 fresh receipt를 state-version memory와 연결한다. Persistent static landmark와 stale moved-object estimate를 구분하며 recovery mask는 실패 evidence를 남기되 failed-action imitation을 억제한다.
- RoboDojo 51.3%, clean-trained RoboTwin randomized 55.6%, LIBERO 세 benchmark mean 84.4%는 저자 보고다. Shared CPT 뒤 benchmark별 weights이며 simulation reasoning 중 physics pause 조건이 있다. RTX 5090 mixed FP4/FP8 0.75s/call·SR 92.8% latency track을 main BF16 결과와 혼합하지 않는다. Physical dual-arm은 qualitative demonstration이며 차량·NPU·formal safety 실증은 없다.
- CC BY 4.0 본문 기술 중심 번역·선별 부록 C–F·핵심 수식 1–4·원문 표 12개·검증한 PNG/SVG asset 7개·참고문헌 10편과 실행한 교육 Python 두 block을 추가했다. Figure 1 PNG는 truncation으로 링크만 남겼다. NVIDIA EOL·Codex CLI 부재로 네 source를 exact-path/hash로 수동 materialize했으며 기존 corpus synthesis는 유지한다.

## 2026-12-10 LWN Weekly: Representation과 Execution Contract
- [[VarlinkSystemManagement]]와 [[APTRepositoryMigration]]은 API·format 정리가 transport·호환성 이상의 identity·authorization·migration 계약을 요구함을 보여 준다.
- [[ScatterlistReplacement]]는 CPU 물리 범위와 장치 DMA 주소를 분리하고, [[HierarchicalBandwidthServer]]는 CPU affinity와 group 예산 사이의 실행 보장을 명시한다. 단순한 표현은 lifecycle·admission·latency 검증을 대체하지 않는다.
- [[Publii]]는 local editing·static build·deployment를 분리한다. 공개 runtime 축소에도 credential·supply chain·source backup 책임이 남는다.
- [[lwn-weekly-edition-2026-12-10-1111140]]은 CC BY-SA 특집 5편 전체 번역·단신 독자 요약 8개·해설 40개·원문 그림 URL 3개·보안 1,204행·공지/patch 76개와 행사 표를 보존한다. 발행 당시 제안을 현재 병합·보안 보증으로 해석하지 않는다.

## 2026-W51: Action-Consistent Representation과 Training-Only World Supervision
- [[ReWAM]]는 아홉 representation을 공통 IDM/WM/WAM에서 독립 학습해 비교한다. [[WorldActionConsistency]]는 생성 latent를 frozen IDM으로 읽어 condition action과 대조하므로 decoder 의존은 줄지만 WM·IDM 오차가 함께 반영된다. Shared-IDM 및 ViT-B/token control을 통해 family 경향을 보강한다.
- [[ExecuteThenImagine]]은 world가 action을 참조하도록 dependency를 뒤집어 world loss가 action expert에 전달되게 하고, 추론은 action-only로 한다. ETI-cache의 A100 59ms·navhard 37.8과 IWE의 214ms·39.3을 합치지 않는다. [[OSWAM]]의 step reduction·[[EponaX]]의 trajectory refinement와 다른 축이다.
- NAVSIM pseudo-simulation·nuScenes/Bench2Drive open-loop·HUGSIM 436-scenario simulator closed-loop·1분 generated rollout은 다른 protocol이다. 실차·NPU·formal safety 재현은 없다. ReWAM의 best는 원문 비교표 범위이며 기존 EponaX의 더 높은 보고값을 무시해 최신 전 분야 최고로 확장하지 않는다.
- CC BY 4.0 본문 기술 번역·선별 부록 A–C·수식 1–8·표 28개·검증한 PNG/SVG asset 14개·핵심 참고문헌 9편·실행 검증한 교육 Python 두 block을 추가했다. NVIDIA EOL/Codex CLI 부재로 네 source를 exact-path/hash로 수동 materialize했고 기존 corpus synthesis는 유지했다.

## 2026-12-03 LWN Weekly: Control-Flow, State Precision, and Migration Contracts
- [[SyscallDispatchHardening]]과 [[KernelDriverBinding]]은 보안 표식·계측·진단 정책이 정상 실행·가상화 경로와 함께 검증되어야 함을 보여 준다. taint와 감염을 동일시하지 않으며 제안·revert·배포 상태를 구분한다.
- [[BPFStateSetVerification]]은 상태 집합·join으로 path explosion을 줄이되 관계 정밀도를 잃을 수 있다. [[DNF5Migration]]과 [[AgamaInstaller]]의 전환도 단순한 새 command/UI보다 역의존성·재현성·자원 요구·유지보수 완료 조건이 중요하다.
- [[lwn-weekly-edition-2026-12-03-1108400]]은 CC BY-SA 특집 6편 전체 번역·단신 16개 독자 요약·56개 각주·보안 2,012행·patch/release 130개를 보존한다. 암호 기사에서 전하는 ETH·ECDLP 등 강한 연구 주장은 원문 귀속이며 독립 검증·운영 권고로 채택하지 않는다.


## 2026-W50: VLM Capability에서 Numerical Action까지의 증거 사슬
- [[VLMVLACapabilityTransfer]]는 11,376 manipulation VQA·12 VLM과 다섯 backbone의 MV/MVS PI-v3 adaptation을 연결한다. [[ScaleVLA]]의 frozen feature 활용과 달리 전체 fine-tuning하며 layerwise feature가 50×14 absolute joint command를 condition한다.
- [[CapabilityActionTransferAnalysis]]는 measurement·association·intervention·outcome을 분리한다. Matched MV/MVS Pearson r=0.845/0.694, exact Spearman p=0.133/0.083은 작은 다섯-backbone cohort의 관계다. Action-head width를 바꾸면 4B/2B 순위가 뒤집혀 backbone score가 충분조건이 아님을 보여 준다.
- Q1/Q2 projector patching의 layer-28 q=0.2369/0.2383은 action 방향 projection이지 success gain이 아니다. Q2 channel overlap 15.05 대 random 14.92%의 작은 차이와 selected-pair bias를 보존한다. Robot simulation 결과를 vehicle closed-loop·NPU latency·formal safety로 확대하지 않는다.
- CC BY 4.0 기술 번역·선별 부록·수식 1–5·표 1–14·검증한 그림 15개와 교육 Python 두 block을 추가했다. NVIDIA EOL/Codex CLI 부재로 자동 ingest 대신 exact-path/hash source 네 개를 직접 materialize했다. 기존 corpus synthesis는 유지한다.


## 2026-11-19 LWN Weekly: Contracts, Fairness, and Sustainable Tooling
- [[CxxContracts]]와 [[Futex]] PING은 선언된 correctness와 실제 실행 정책을 구분해야 함을 보여 준다. 언어의 pre/postcondition은 검사·compiler 경험이, lock의 fairness는 throughput·cache·scheduler context의 trade-off가 뒤따른다. 발행 당시 제안을 최종 채택 상태로 해석하지 않는다.
- [[Buildroot]]의 25년은 embedded build의 작고 이해하기 쉬운 도구라는 가치와 review·CI·SBOM·LTS 재원을 연결한다. [[Zellij]]는 terminal 기능의 통합에도 session lifecycle·remote token·plugin 신뢰 경계가 남음을 보여 준다.
- [[lwn-weekly-edition-2026-11-19-1107147]]은 CC BY-SA 특집 4편 전체 번역과 라이선스 미확인 Julia/단신 13개 독자 요약을 분리한다. 41개 해설 각주·원문 그림 URL 4개·보안 966행·patch/release 56개를 보존하며 당시 보안·릴리스를 현재 권고로 오해하지 않는다.

## 2026-W49: Hierarchy-Wide Trajectory Refinement와 Benchmark–Vehicle 간극
- [[EponaX]]는 정면 detail·다섯 surround view의 compact geometry-aware token·semantically aligned route를 shared temporal backbone에 통합한다. Future RGB/depth/semantics는 training-only supervision이며 배포에서는 numeric trajectory만 생성한다. Language backbone 사용을 자유형 text-action reasoning과 동일시하지 않는다.
- [[RecurrentTrajectoryConditioning]]은 trajectory generation 중 block별 condition을 갱신한다. [[OSWAM]]의 step reduction과는 다른 interface 축이다. All-layer 대 last-layer는 NAVSIM 점수가 유사해도 R1 실차 intervention 9 대 76회로 차이가 났지만 traffic이 달라지는 single-lap 비교라는 한계를 유지한다.
- 약 240km에서 전체 intervention 64회와 safety-related subset 12회를 구분한다. Pooled safety 약 5회/100km를 모든 route에 적용하지 않으며 R1은 10.3회다. Dual RTX 5090 replica의 10Hz는 single-GPU/NPU latency나 formal safety 보증이 아니다. CC BY 4.0 본문 기술 번역·수식 1–14·원문 표 1–12·검증한 main figure 8개와 교육 Python 2개를 추가했다.

## 2026-11-12 LWN Weekly: Governance와 Runtime Trust Boundaries
- [[DisplayLink]]/[[Synaptics]] 사례와 [[Git]] LLM 정책 논의는 upstream 기여의 기술적 타당성 외에도 특허 위험·의사결정 절차·책임 경계가 필요함을 보여 준다.
- [[SecureHibernation]], [[UserNamespaceFileCapabilities]], [[DynamicLinkerHardening]]은 boot·ID mapping·ELF loading을 통과하는 권한과 신뢰를 end-to-end로 검증해야 한다는 공동 주제다.
- [[lwn-weekly-edition-2026-11-12-1105460]]은 허용된 특집 5편의 전체 번역과 단신 독자 요약을 구분한다. 57개 해설 각주·보안 870행·patch 79개의 발행 당시 데이터를 보존하며 미병합 제안이나 역사적 릴리스를 현재 확정 상태로 해석하지 않는다.

## 2026-W48: 설명과 Command Completion에서 Physical Goal Achievement로
- [[WorldLeague]]는 VLM/VLA/WAM을 60개 task의 여섯 capability dimension에서 비교하며 [[GoalPredicateEvaluation]]으로 partial progress와 모든 goal·constraint를 요구하는 success를 구분한다. QA 정답·completed command·DONE은 외부 outcome 검증을 대체하지 않는다.
- [[ScaleVLA]]의 representation scale, [[MotorMind]]의 runtime harness, [[Echo]]의 status signal을 실제 목표 달성 관점에서 연결한다. 같은 physical task라도 robot·native controller·context가 달라 backbone-only causal ranking으로 해석하지 않는다.
- Simulation closed-loop 결과이며 주로 single episode, task-equal weighting, 60/59 task 분모, seed sensitivity를 보존한다. Inference 중 world가 진행하는 observation-freshness 문제는 중요하지만 real-vehicle/NPU/formal safety 검증은 아니다. CC BY 4.0 본문 기술 번역·선별 부록·원문 표와 figure asset 10개, 실행 검증한 교육 toy 두 개를 추가했다.

## 2026-W47: Frontier VLM Representation의 Continuous Action Transfer
- [[ScaleVLA]]는 [[FrontierVLMFeatureTransfer]]로 frozen 552B VLM의 causal-encoder token을 scratch action DiT에 연결한다. Explicit CoT/decoder 없이 chunk당 feature를 한 번 읽고 네 flow step으로 numerical action을 만든다. [[GroundingPI]]의 precise perception과 [[ODEPolicy]]의 action dynamics와 다른 interface layer를 확장한다.
- LIBERO-PRO mean 45.1%와 scarce-demo Goal의 이득, 실물 charger ID 9/10·OOD 8/15를 보고하지만 Object-Env·hard dexterity는 여전히 어렵다. Full-data normalization·fixed update budget·one seed·작은 실물 표본 및 backbone family/hardware confound를 보존한다.
- 4×H200 RoboCasa median 215.8ms와 실물 384ms, successful-trial completion 114.4s를 구분한다. Controller rate는 feedback freshness가 아니며 vehicle closed-loop/NPU/formal safety 결과는 없다. CC BY 4.0 본문 기술 번역·표 1–9·그림 5개와 교육 toy 2개를 보존했다.

## 2026-W46: Action 값을 넘어 Physical-Time Action Dynamics로
- [[ODEPolicy]]는 [[ActionDynamicsPolicy]]로 desired command의 변화율을 학습하고 이전 command에서 적분한다. Short-path supervision과 contractive perturbation, seamless chunking, diversity head는 각각 학습 비용·drift·경계 consistency·multi-modality를 다룬다.
- [[OSWAM]]이 structured initialization으로 generation step을 줄인다면, 이 연구는 generation time과 physical time을 구분해 numerical action의 parameterization을 바꾼다. Language는 field condition이며 자유형 reasoning을 직접 actuator로 보내지 않는다.
- LIBERO/Plus·physical robot·model-based motion tracking 근거를 분리한다. 초기 epoch·random-init FM comparison·head-only latency를 최종 pretrained 성능이나 full-pipeline Hz로 확대하지 않는다. Continuous command는 formal safety가 아니며 차량 closed-loop/NPU 결과는 없다.
- 원문 non-exclusive license 때문에 전체 번역 대신 독자 한국어 해설·학습 자료와 original diagram을 보존한다. 교육 Python 2개는 실행했고 policy training/robot rollout은 재현하지 않았다.


## 2026-W45: Structured Initialization으로 Direct-Policy WAM을 One-Step으로
- [[OSWAM]]은 [[StructuredActionInitialization]]으로 Video DiT의 AIT action prior를 same-noise re-noising하고, 한 번의 Action DiT update로 numerical action chunk를 refine한다. SIT는 current-scene context를 보완하고 full-future teacher는 training-only AIT feature distillation을 제공한다.
- [[SimWAM]]의 video-rollout-free interface에서 남은 action 반복 비용을 줄이는 작업이다. NAVSIM PDMS 90.3을 유지하며 H20 410→136ms를 보고하지만 RoboTwin SR은 multi-step Fast-WAM보다 1.83 pp 낮다. AIT가 가장 큰 ablation gain을 제공하며 teacher·SIT가 추가 개선한다.
- NAVSIM non-reactive simulation, nuScenes open-loop, 제한된 PiPER 실물 task를 구분한다. Compiled RTX 5090의 40.81ms는 robot 설정이고 driving은 52.64ms이며 real vehicle closed-loop·NPU latency·formal safety를 입증하지 않는다. 원문 CC BY 4.0 attribution 아래 본문·핵심 표·수식과 선별 부록을 번역하고 그림 6개와 교육 예제 2개를 보존했다.

## 2026-10-22 LWN Weekly: Integrity, Lifetime, and Privilege Boundaries
- [[lwn-weekly-edition-2026-10-22-1100612]]은 Android vendor hook과 hash/Merkle-tree module integrity를 upstream 확장·ABI 유지·[[ReproducibleBuilds]]의 공동 경계로 연결한다.
- [[Rust]] self-reference·crate 경계와 [[XArray]] 재작성은 memory safety의 선언보다 lifetime·unsafe boundary·성능·기존 API 검증이 중요함을 보여 준다.
- [[NFSServer]]의 delegation·서명된 handle·netlink와 [[NoNewPrivileges]]의 service 기반 권한 분리는 각각 cache correctness 및 권한 부여의 운영 계약을 재설계한다.
- CC BY-SA 특집 8편은 전문 번역하고 Nix·단신은 독자 요약으로 분리했다. 59개 해설 각주와 보안 공지 773행 및 행사·patch 사실 데이터를 보존했으며 발행 당시 기록을 최신 권고로 해석하지 않는다.

## 2026-W44: Status-Guided Action Denoising과 Recovery의 실행 의미
- [[Echo]]는 [[StatusGuidedActionDenoising]]으로 SS(termination)와 FS(failure)를 continuous action chunk에 결합한다. Failure action은 imitation하지 않고 segment boundary와 recovery data로 signal을 학습하며, controlled attention과 asynchronous flow schedule로 cleaner status가 action update를 안내한다.
- Status readability와 action influence를 구분한다. Signal→action attention을 제거한 ablation은 status F1이 유지되어도 task score가 하락함을 보여 준다. [[MotorMind]]의 external harness나 [[MorphAct]]의 context parameter generation과 달리 policy-internal feedback interface를 바꾼다.
- 실물 0–10 task score와 episode-first Macro-F1, simulation ever-success SR과 frame-weighted accuracy를 구분한다. Simulation의 32.67→34.76% SR은 +2.09 pp이며 terminal-failure timing·차량 safety·NPU latency 검증은 아니다. 3초 outcome window는 emergency-stop deadline이 아니고 learned status는 independent safety fallback을 대체하지 않는다.
- 원문 CC BY 4.0 attribution 아래 본문·수식·핵심 표와 선별 부록을 한국어로 번역했고 10개 figure asset과 교육 예제를 보존했다.

## 2026-10-15 LWN Weekly: Maintainer Capacity와 System Boundaries
- [[lwn-weekly-edition-2026-10-15-1099247]]은 LLM 기반 patch/review와 [[GCC]] 개발 보조를 사람의 이해·책임·test coverage·검토 자원이라는 공동 과제로 연결한다.
- [[Rust]] project goals와 C object ownership, kernel CFI, out-of-tree tracing 및 swap 논의는 언어/toolchain 변화가 기존 lifecycle·ABI·실제 workload의 검증을 대체하지 않음을 보강한다.
- systemd와 [[KDE]] Linux의 system lifecycle은 boot·desktop 기능 외에도 복구·배포·유지보수 경계를 다룬다. 발행 당시 릴리스·보안 공지를 오늘의 최신 상태로 해석하지 않는다.
- 재배포 허용을 확인한 특집 9편은 전체 번역하고 나머지 단신은 독자 요약으로 분리했으며, 43개 항목·79개 기술 각주와 보안·행사·patch 사실 목록을 보존했다.

## 2026-W43: Context-Dependent Perception/Action Parameter Generation
- [[MorphAct]]는 [[ContextualParameterGeneration]]으로 observation마다 VLM과 action module의 low-rank effective weight를 생성하며, adapted perception이 action-side generator를 condition한다. [[LoRA]]는 update의 표현이고, generator와 생성된 factor는 서로 다른 parameter budget이다.
- [[GroundingPI]]의 perception pretraining, [[PerturBot]]의 data intervention과 달리 runtime effective-parameter interface를 바꾼다. closed-loop manipulation 개선을 보고하지만 local gradient conflict 진단은 universal optimization failure 증명이 아니며 Meta-World metric은 difficulty-group 평균이다.
- 추가 generator의 latency/memory 비용이 남고 실물 Sort Hardware의 최종 성공률도 22%다. vehicle closed-loop·NPU speedup·formal safety를 입증한 것으로 해석하지 않는다. raw는 라이선스에 맞춰 전면 번역 대신 독자적인 상세 한국어 기술 해설로 구성했다.

## 2026-W42: Precise Perceptual Foundation의 Action Transfer
- [[GroundingPI]]는 native point/box grounding을 갖춘 [[VisionLanguageModel]] foundation을 driving numerical waypoint와 robot flow-matching expert로 adapt한다. [[PreciseGroundingTransfer]]는 where-to-act perception을 먼저 학습해 희소 action demonstration의 부담을 줄이는 관점을 추가한다.
- Dense grounding과 OCR/Layout/GUI의 complementary supervision은 OOD manipulation과 limited-data transfer를 지원한다. 다만 OCR-only causality, gate/DeepStack의 architectural cause, integrated System-1/2 execution은 hypothesis이며 평균 grounding 우위는 모든 metric의 dominance가 아니다.
- nuScenes 결과는 open-loop recorded-trajectory error, robot 결과는 simulation task success다. [[PerturBot]]의 evidence-aware training, [[MotorMind]]의 measured-feedback harness와 결합해 생각할 수 있으나, 실제 차량/로봇 safety·metric calibration·observation freshness·end-to-end latency는 별도로 검증해야 한다.

## 2026-10-01 LWN Weekly: Language, Runtime, and Sustainable Systems
- [[PostgreSQL]]의 kernel 협업 경험은 durability와 실제 application 성능이 I/O·memory·scheduler의 상호작용과 회귀 검증에 달려 있음을 보여 준다.
- [[RustGPUNativeTarget]]의 heterogeneous runtime 구상과 [[CUndefinedBehavior]] 논의는 hardware/compiler가 제공하는 자유를 명시적 language contract와 검증 가능한 실행 의미에 연결해야 한다는 공통 주제를 갖는다. SDR의 deadline는 memory safety와 구분되는 실행 요구다.
- [[KDE]]의 enterprise QA·authentication·recovery와 [[Igalia]]의 upstream·협동조합 사례는 오픈소스의 기술적 품질에 자금·조직·지속 가능한 유지보수가 필요함을 보강한다.
- [[lwn-weekly-edition-2026-10-01-1096293]]은 CC BY-SA 특집 7편 전체 번역과 라이선스 미확인 단신 14개의 요약을 구분하며 공지·보안·patch 사실 목록을 보존한다. 발행 당시의 릴리스 현황을 오늘의 최신 현황으로 해석하지 않는다.

## 2026-W41: Runtime Harness와 Evidence-Aware VLA Training
- [[MotorMind]]는 frozen 범용 VLM의 subgoal·parameterized mid-level action을 deterministic Controller와 measured feedback에 연결한다. sequential execution 옆의 asynchronous Monitor·Memory, action-boundary cancellation, stale-result rejection, explicit outcome verification으로 zero-shot 조작을 지원하지만 instant safety stop이나 vehicle control 성능을 입증한 연구는 아니다.
- [[PerturBot]]은 successful demonstration의 visual·lexical·motor shortcut을 label-valid wrist perturbation·decision-relevant caption·recorded random/failed segment로 다룬다. 기존 π0.5 action loss와 inference graph를 유지하며 [[GroundFscore]]로 null-edit stability와 causal responsiveness를 함께 평가한다. relabeling은 기록되지 않은 recovery를 만들지 않으며 offline score는 safety certificate가 아니다.
- [[LatentInterfaceTraining]]의 representation intervention, PerturBot의 training-data intervention, MotorMind의 runtime intervention은 [[VisionActionShortcut]]과 action grounding의 서로 다른 layer를 다룬다. robotics 결과를 자율주행에 전이할 때는 numeric action contract, observation freshness, independent safety fallback, vehicle closed-loop 검증을 별도로 유지해야 한다.

## 2026-W40: Decision-Aligned World Model과 Real-World VLA RL
- **D-JEPA**는 latent world model의 global prediction quality와 실행 순간의 local candidate ranking을 분리한다. goal-relative descriptor와 ordinal rank를 set-wise로 보정해 action/trajectory 후보의 실제 outcome을 더 잘 반영하려 하며, RoboTwin·physical robot·7 focused driving scene에서 candidate selection 전이를 보인다. 다만 후보 생성기 coverage, task-local calibration, rare-event safety와 uncertainty는 reranker 바깥의 문제다.
- **VLA-Precision**은 real-world VLA post-training에서 human correction을 빠른 behavior-cloning signal과 proposal-versus-correction ranking signal로 쓰고, TD return·pessimistic relative advantage·frozen reference regularization으로 policy drift를 줄이려 한다. ACoB-Stream의 KV-context reuse와 action-expert-only synchronization은 closed-loop update freshness를 다루지만, task-specific robot reward·operator intervention·low-level safety constraint에 의존한다.
- 두 작업은 VLA/WAM 배포에서 더 큰 backbone만으로는 충분하지 않고, **candidate/action interface의 calibration**, **executed-outcome feedback**, **latency-aware state lifecycle**, **독립적인 safety fallback**이 함께 설계되어야 함을 보강한다.

## 2026-W39: Feasibility-Gated Safety와 World-Model Representation Distillation
- **ShieldVLA**는 VLM rubric으로 visual safety margin을 만들고 HJ reachability-inspired critic이 VLA update를 feasible reward optimization과 infeasible recovery optimization으로 나눈다. 이는 closed-loop navigation/manipulation에서 SR과 cumulative safety cost를 함께 다루는 explicit safety layer지만, critic/rubric의 learned score는 formal safety guarantee나 real-road rare-event evidence가 아니다.
- **THAW-VLA**는 heavy world model의 future rollout을 online control에서 제거하고 cached internal feature만 compact VLA student에 distill한다. base policy와 동일한 deployment graph로 physical/dynamics prior를 전달한다는 latency 장점이 있으나, representation alignment는 multi-agent planning·traffic-rule compliance·safety를 자동으로 보장하지 않는다.
- 두 작업은 VLA 배포에서 "더 많이 reason/generate"하는 것보다 safety/physical representation을 어떤 constrained interface로 action policy에 전달하고, deployment compute를 어떻게 제한하며, closed-loop 위험을 어떤 metric으로 검증하는지가 핵심임을 보강한다.

## 2026-W37/W38: Closed-Loop Driving Distillation and Robust Vision–Action Interfaces
- [[DriveZero]]는 autonomous driving에서 perception/action의 학습 regime을 분리한다. privileged structured-state [[ClosedLoopReinforcementLearning]] teacher가 mixed-agent world에서 행동을 만들고, multi-VFM representation을 쓰는 camera-only planner가 그 rollout을 distill한다. 이는 human-log imitation의 단일 미래·policy-induced state 공백을 보완하지만 simulator, reward, privileged perception gap이 안전성 상한을 정한다.
- [[LatentInterfaceTraining]]은 VLA/WAM의 direct visual conditioning을 terminal-pose reconstruction을 받는 latent bottleneck으로 바꿔 [[VisionActionShortcut]]을 줄이려 한다. LIBERO-Plus의 camera/noise/layout shift 개선은 공간 action grounding 신호지만 language shift 및 broader real-world reliability는 별도 검증이 필요하다.
- 두 작업의 공통점은 visual/language representation의 크기 자체보다, 어떤 representation이 어떤 constrained interface를 통해 executable trajectory/action으로 전달되고 interactive OOD rollout에서 검증되는지가 중요하다는 것이다.

## 2026-09-03 LWN Weekly: Runtime Governance, Kernel Change, and Suspend-Security Boundaries
- [[Python]] JIT 논의는 compiler 성능이 실제 지원 기능이 되려면 PEP 기반 ownership, debugger/profiler·extension 호환성, memory/warm-up/throughput 지표, 그리고 release-manager의 명시적 판단이 필요함을 보여 준다.
- Rust `rnull` block driver와 [[LinuxKernel|Linux kernel]] 7.3 merge window는 memory-safety language 도입과 기능 병합이 block-layer lifecycle, ABI, concurrency, distribution regression이라는 기존 운영 계약을 대체하지 않음을 보인다.
- [[Virtualization]]의 steal-time 기반 vCPU moderation은 host contention을 guest scheduling에 반영할 수 있지만, latency-sensitive workload에서는 관측·정책·fallback을 함께 설계해야 한다.
- LUKS suspend key regression과 security advisory 목록은 crypto correctness가 algorithm selection에 그치지 않고 power-state transition, 물리 접근, package update·reboot의 end-to-end 대응을 포함한다는 점을 보강한다.

## 2026-W36: Driving Foundation Model과 Behavior-Intent VLA Supervision
- **Qwen-Drive-1.0**은 shared vision-language representation에 외부 BEV perception head와 Planning Expert를 결합한다. 3D detection·semantic occupancy·BEV map은 inspectable geometry interface가 되고, cached VLM key/value는 numerical ego trajectory를 생성하는 condition이 된다. 따라서 VQA가 그럴듯한 설명을 만든다는 것만으로 action grounding을 주장하지 않고, open-loop ADE/RFS와 NAVSIM/AlpaSim의 collision·progress·comfort 관점을 분리해 검증한다.
- **Act with Intent (INDI)** 는 executed behavior를 본 training-only teacher VLM의 semantic intent를 student VLA의 intermediate latent에 증류한다. 목적과 execution progress를 공유 latent로 만들고 action·visual outcome·textual purpose grounding을 공동 학습하며, phase/cross-task intervention으로 latent의 policy 영향력을 시험한다.
- 두 작업은 VLA가 text를 직접 actuator command로 바꾸는 것보다, **shared representation 또는 latent intent가 어떤 constrained numerical action interface를 통해 실제 control에 전달되는가**가 핵심임을 보인다. 다만 simulator/finite tabletop success는 vehicle/robot safety guarantee가 아니므로 uncertainty, rule/constraint validation, timing watchdog, fallback/shield가 배포 boundary에 남는다.

## 2026-08-27 LWN Weekly: Copyleft Enforcement, AI License Design, and Post-Quantum Migration
- [[BambuLab|Bambu Lab]]과 [[SoftwareFreedomConservancy|Software Freedom Conservancy]]의 사례는 copyleft가 문구만으로 자동 집행되지 않으며, 권리자·사용자의 검증 및 조치가 필요함을 보여 준다.
- [[OpenMDW]] 논의는 모델·데이터·가중치·소프트웨어를 하나의 라이선스로 포괄하려는 시도가 [[OpenSourceDefinition|Open Source Definition]] 및 종료 조항과 충돌할 수 있음을 드러낸다.
- [[PostQuantumCryptography|Post-Quantum Cryptography (PQC)]]는 [[OpenSSL]] 설정, TLS hybrid 전환, [[OpenPGP]] 상호운용성까지 포함하는 운영 과제가 되었다.
- [[LinuxKernel72MergeWindow|Linux Kernel 7.2 Merge Window]], [[Remind]], [[Quickshell]] 및 주간 보안·배포판 요약은 기술 변화가 유지보수·신뢰 경계·도구 통합 비용과 분리될 수 없음을 보강한다.

## 2026-08-20 LWN Weekly: Governance, Trust Chains, and Kernel Operational Boundaries
- [[Debian]]의 LLM 사용 투표는 생성형 도구를 허용/금지하는 단순 선택이 아니라 출처, 라이선스, 검토 책임, 커뮤니티 합의를 배포판의 재현 가능한 작업 흐름에 어떻게 연결할지의 문제로 제시한다.
- Python `pathlib`와 [[BootstrappableBuilds]]는 서로 다른 계층에서 문자열/기존 binary에 암묵적으로 의존하는 경계를 줄인다. 전자는 API의 의미·이식성을, 후자는 compiler/toolchain의 build provenance를 명시한다.
- Fedora의 [[AFALG]] 제한, Arm page-table 확장, [[BPF]]의 stable-branch CI는 kernel 기능을 추가하는 것만으로 충분하지 않으며, attack surface, backport, architecture coverage, real workload regression을 함께 운영해야 한다는 공통 신호다.
- 이 호의 AMD memory-controller 연구와 distribution security advisory는 kernel 권한 획득 뒤에도 firmware·hardware trust boundary가 남는다는 점을 보여 주며, patch cadence와 least privilege를 결합한 대응이 필요하다.

## 2026-W35/W34: Selective World Imagination and Hierarchical VLA Adaptation
- **RISE**는 autonomous-driving World Action Model에서 future rollout을 모든 scene에 고정하지 않고, latent prefix의 risk와 **future planning gain**이 cost를 상회할 때만 계속하는 selective imagination을 제시한다. nuScenes open-loop와 NAVSIM closed-loop를 함께 평가하지만, generated counterfactual과 simulator score는 real-vehicle safety guarantee가 아니다.
- **EXIMO**는 VLM의 high-level language subgoal을 VLA의 closed-loop manipulation execution에 grounding하고, 그 rollout을 SFT로 standalone policy에 증류한 뒤 residual off-policy RL로 refinement한다. 이는 VLA가 language explanation을 직접 actuator로 쓰지 않고, bounded subgoal interface와 motor policy를 분리해야 함을 강조한다.
- 두 작업은 더 많은 prediction/reasoning 자체보다 **언제 계산하고 어떻게 executable action으로 연결할지**가 deployment latency·safety·data efficiency를 좌우한다는 공통점을 보인다. RISE는 driving trajectory planning의 adaptive compute, EXIMO는 robotics의 hierarchical language-to-action post-training을 다룬다.

## 2026-08-13 LWN Weekly: Programmable Execution, Isolation, and Failure-Path Engineering
- 공개 한국어 번역은 BPF 기반 `binfmt_misc` 실행 디스패치가 재배치 가능한 프로그램과 컨테이너의 로더 선택을 유연하게 만드는 한편, setuid·mount namespace·리소스 제한을 신뢰 경계로 유지해야 함을 정리한다.
- KVM planes와 BPF 형식 검증 기사는 정적 안전성, confidential-computing 격리, 런타임 watchdog 사이의 역할 분리를 보여 준다. 운영 환경에서는 메모리 안전성뿐 아니라 지연·패킷 손실·권한 상승 방지가 검증 대상이다.
- CrossPoint와 block-layer 오류 주입은 제약된 장치에서의 resource-budget 설계와 스토리지의 failure-path 테스트가 Linux 생태계에서 같은 운영 원칙(명시적 범위와 복구 가능성)으로 연결됨을 보여 준다.
- 비밀번호 만료 정책과 security advisory 목록은 주기적 일괄 교체보다 MFA·침해 대응·배포판별 신속한 패치 관리로 이동하는 보안 운영 신호를 보존한다.

## 2026-W33 Spatial Memory, City-Scale Navigation, and Calibration Trends
- [[SpatialMemoryAgent]]는 frozen [[VisionLanguageModel|VLM]]을 유지한 채, verifier 보상 기반의 절차적 메모리(`summary + transferable lesson + TRS`)를 생성하고 재사용해 [[RoboSpatial]], [[ERQA]], [[Omni3D]], [[SAT]], [[EmbSpatial]]에서 개선을 보인다.
- [[360CityArena]]는 photorealistic 360° video 기반 Akihabara 도시 벤치마크로 [[EnvironmentUnderstanding]], [[PathReasoning]], [[SpatialReasoning]]을 한 번에 진단해 city-scale embodied navigation의 병목을 드러낸다.
- [[360CityArena]]의 결과는 최신 [[LMM]]들이 human 수준과 큰 격차를 보이며, 특히 map navigation과 multi-step route reasoning이 여전히 취약하다는 점을 보여 준다.
- [[360CityArena]]는 602개의 360° video segment, 193 node, 305 edge pose graph, 175 human-authored task로 구성되어 localization, landmark search, map navigation, VLN, relational spatial reasoning, object count를 함께 측정한다.
- [[360CityArena]]의 image-goal/language-goal 비교와 난이도 스케일링은 visual grounding과 route reasoning의 상호작용을 정량해, 실무에서 metric 설계의 우선순위를 정리한다.
- [[SpatialMemoryAgent]]의 참고문헌 축은 세 갈래로 정리된다. [[SpatialVLM]]·[[SpatialRGPT]]·[[EmbSpatial-Bench]]는 공간 grounding을 학습된 표현과 벤치마크 관점에서 다루고, [[RAG]]·[[Mem0]]·[[MemP]]는 retrieval/memory의 기본 가정을, [[SpaceTools]]·[[S-Agent]]·[[SpatialEvo]]는 tool use와 self-evolution 대안을 보여 준다.
- 이 방법의 핵심은 단순 의미 유사도 검색이 아니라 실제 전이 성과를 반영한 신뢰도 보정이다.
- 배포 모드는 read-only로 구성되어 `training-free` 성격을 유지한다. 따라서 성능 향상은 재학습이 아니라 메모리 정책(필터링·점수화·쓰기 정책) 개선으로도 가능하다.
- 반대로 verifier 오판, reflection hallucination, reward credit assignment 불분해성, OOD에서의 embedding 한계는 운영 리스크이며, top-k 제어·trusted write·action safety shield가 필요하다.

## 2026-W33 Urban Navigation Reference Synthesis
- [[360CityArena]]는 [[SidewalkBench]], [[TOUCHDOWN]], [[StreetLearn]], [[Vid2Sim]], [[EmbodiedCity]], [[CityNav]], [[TagMap|Tag Map]], [[RT-2]], [[CARLA]]와의 비교 축에서 `city-scale photorealistic trajectory traversal`의 위치를 정한다.
- 이 레퍼런스는 realism(예: [[Vid2Sim]], [[Realistic Virtual World|Takenawa et al. (2025)]], [[EmbodiedCity]]), outdoor VLN lineage(예: [[TOUCHDOWN]], [[StreetLearn]]), map-text grounding(예: [[TagMap|Tag Map]]), VLA/AD action grounding(예: [[RT-2]])로 축을 분리해 [[360CityArena]]의 개선 지점을 좁힌다.
- 결과적으로 [[360CityArena]]는 AD 전체를 대체하는 도구가 아니라, 특히 [[AutonomousDrivingVLA]]에서 perception-grounding과 long-horizon route reasoning을 검증하는 stress test로 작동한다.

## 2026-W33 360CityArena learning-note synthesis
- [[360CityArena]] 학습 노트는 `observation-memory-action` 루프를 실무적으로 분해해 [[ObservationToActionLoop]] 설계의 최소 패턴을 제시한다.
- map prior 사용은 지도 정확도/좌표 변환/랜드마크 대응이 정합될 때만 유효하며, 정합 실패 시 오히려 오차를 키운다.
- image-goal 성능 이점은 고정되지 않고, task visibility 및 grounding 정합이 먼저 확보되어야만 안정적으로 유지된다.
- 배포 관점에서는 `place recognition confidence`, `heading uncertainty`, `stagnation/reroute detector`, `route-progress monitor`를 최소 탑재해야 긴 경로에서의 compounding error를 제어할 수 있다.
- 본 소스는 closed-loop safety score로 오해되는 한계를 명시해, [[360CityArena]]를 physical simulator와 구분해 사용하는 방향을 제안한다.

## 2026-09-02 VLAct: Representation-Centric Continued Pretraining for VLA
- [[VLAct]]는 [[VisionLanguageAction]]의 병목을 데이터 규모가 아니라 representation 보존과 alignment 문제로 재정의한다. pretrained [[VisionLanguageModel|VLM]]을 시작점으로 유지하면서 robot trajectory와 caption data를 병합 학습해 visual-language prior drift를 억제한다.
- 핵심 설계는 shallow-layer protection/caption mixing, [[OFT]]·[[PI]]·[[GR00T]] multi-head continuous action co-supervision, 그리고 partially unified action layout이다. 즉 shared gripper처럼 물리적으로 대응되는 semantics만 embodiment 간 정렬한다.
- [[LIBERO-Plus]], [[RoboTwin 2.0]], [[VLA-Arena]], [[DOMINO]], [[RoboCasa-GR1]], [[RoboDojo]]의 결과는 transfer와 sample efficiency 신호지만 real-world safety 보증은 아니다. 자율주행 전이에서는 vehicle action semantics와 closed-loop validation을 별도로 설계해야 한다.

## 2026-09-02 PonderPounce: pretrained MLLM을 episode context engine으로 쓰는 로봇 제어
- [[PonderPounce]]는 pretrained [[MultimodalModel|MLLM]]의 native causal context를 [[PersistentMemory|episode memory]]로 재사용한다. 느린 [[Ponder]]가 history를 누적하고 빠른 [[Pounce]]가 latest continuous cognition과 age를 받아 action chunk를 생성한다.
- [[RoboMME]]와 RoboCasa-DC에서 memory/demonstration conditioning 개선을 보였지만, 9B+3B serving cost, stale cognition, simulator-derived supervision cost가 핵심 제약이다. closed-loop 배포에는 freshness watchdog과 conservative fallback이 필요하다.
- 관련 reference map은 [[RoboTTT]], [[MEM]], [[MemoryVLA]], [[SeeTraceAct]], [[Latent Bridge]], [[Libra-VLA]], [[StreamVLA]], [[Running VLAs at Real-time Speed]]를 통해 memory substrate, action grounding, asynchronous serving의 trade-off를 정렬한다.

## 2026-09-02 VLAct 실행·참고 문헌 요약
- [VLAct 참고 문헌](sources/vlact-2608-27550-references.md)은 [[VLAct]]를 [[StarVLA]], [[StarVLA-Alpha]], [[pi0.5]], [[GR00T-N1]], [[ABot-M0]], [[Xiaomi-Robotics-1]], [[RoboDojo]], [[VLA-Arena]]와 연결한다.
- [VLAct 학습 노트](sources/vlact-2608-27550-learning.md)는 lower-layer freeze, caption auxiliary supervision, multi-head action co-training, active-dimension masking과 wrap-aware residual의 구현 포인트를 정리한다.
