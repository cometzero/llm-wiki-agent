---
title: "BPF State-Set Verification"
type: concept
tags: [bpf, verifier, static-analysis]
sources: [lwn-weekly-edition-2026-12-03-1108400]
last_updated: 2026-12-11
---

## Summary
[[BPF]] verifier의 제어 흐름 path explosion을 줄이기 위해 basic-block 진입점마다 추상 상태의 집합을 두는 제안이다. 각 상태가 이미 register 값 집합을 표현하는데 그 위에 상태 집합을 추가해 중복 경로를 더 잘 합친다.

## Mechanism and Trade-offs
- loop back-edge를 제외한 topological order로 선행 block을 먼저 분석한다. subset 상태는 이미 분석한 general state로 포함될 때 탐색을 끝낼 수 있다.
- join은 가능한 값 조합을 넓혀 메모리를 줄이지만 변수 간 correlation을 잃을 수 있다. 예제의 n-i=1 관계가 독립 범위로 바뀌면 실제로 안전한 배열 접근도 증명하지 못할 수 있다. 안전성을 느슨하게 허용하는 의미가 아니다.
- 상태 집합이 한도에 가까워질수록 더 적극적으로 병합한다. 분석 정밀도와 자원 사용의 trade-off다.
- [[BPFScalarEvolution]] 등으로 종료를 이해하지 못하는 loop에는 may_goto와 runtime bound를 사용하려 한다. 정적 분석 수렴과 실제 무한 실행 방지는 다른 요구다.
- self-test에서 분석 명령어 63%·memory 18%·검증 시간 27% 감소는 원문의 patch 작성자 결과다. 기존 모든 프로그램에 대한 호환성·성능 보증이나 이미 배포된 기능으로 해석하지 않는다.

## Connections
- [[BPF]] / [[LinuxKernel]] — 큰 Rust library 기반 프로그램을 받아들이려는 방향.
- [[lwn-weekly-edition-2026-12-03-1108400]] — 전체 기사·코드 예제·patch 토론.
