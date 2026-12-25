---
title: "BPF"
type: concept
tags: [linux, bpf, verifier]
sources: [lwn-weekly-edition-2026-05-21-1072730, lwn-weekly-edition-2026-12-03-1108400, lwn-weekly-edition-2026-12-17-1112856]
last_updated: 2026-12-25
---

## Summary

BPF는 커널이 프로그램을 받아들일 때 verifier로 안전성을 분석하는 실행 기반이다. 이 페이지는 [[lwn-weekly-edition-2026-05-21-1072730]]의 용어 연결에서 시작했고, 2026-12-03호의 [[BPFStateSetVerification]] 분석으로 상태 정밀도·경로 폭증·실행 시간 제한의 맥락을 보완했다.

## Connections

- [[lwn-weekly-edition-2026-05-21-1072730]] — 해당 주간 번역에서 언급된 출처.

## Expanded Context: State Precision
BPF는 커널이 load 시 verifier로 안전성을 분석하는 프로그램 실행 기반이다. [[BPFStateSetVerification]]은 basic-block 상태 집합으로 path explosion을 줄이면서 join의 precision·memory trade-off와 runtime loop bound를 구분한다. 기존 [[BPFScalarEvolution]]의 loop 분석 맥락을 보완한다.

출처: [[lwn-weekly-edition-2026-12-03-1108400]].

## Expanded Context: Cancellation and Cleanup
[[BPFCancellation]]은 verifier가 추적된 자원을 해제하는 landing pad를 삽입하고 kernel cancellation과 언어 exception unwinding을 구분한다. [[lwn-weekly-edition-2026-12-17-1112856]]의 maintainer-tree 병합 보도는 모든 배포 커널 지원을 뜻하지 않으며 기존 state-precision·runtime-loop 분석을 대체하지 않는다.

