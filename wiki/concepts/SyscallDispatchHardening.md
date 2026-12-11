---
title: "Syscall Dispatch Hardening"
type: concept
tags: [kernel, security, control-flow]
sources: [lwn-weekly-edition-2026-12-03-1108400]
last_updated: 2026-12-11
---

## Summary
시스템 호출 번호를 구현 함수로 연결하는 Linux kernel dispatch 경로에서 간접 분기와 계측의 공격 표면을 줄이는 접근이다. [[lwn-weekly-edition-2026-12-03-1108400]]의 Peter Zijlstra 패치는 x86의 -fno-jump-tables 적용을 통일하고 syscall 구현을 유효한 간접 호출 대상에서 제외하려 한다.

## Mechanism and Limits
- jump table 대신 직접 분기 경로를 만들면 retpoline 필요성과 CFI/IBT 간접 호출 target 수를 줄일 수 있다. 크기·성능·구성 일관성을 함께 보아야 한다.
- dispatcher를 noinstr로 보호하되 실제 syscall 구현의 계측은 허용한다. objtool은 허용 경계를 build-time에 검사하며 runtime CFI와 역할이 다르다.
- instrumentation_weak()는 종료 표식을 없애 tail-call 최적화를 유지한다. 기존 begin/end와 달리 중첩되지 않아 주의가 필요하다.
- __noendbr는 dispatcher 등 함수의 간접 호출 자격을 무조건 제외한다. 함수 자체의 직접 실행을 금지하는 것이 아니다.
- 발행 당시 linux-next 미포함 제안이며 최종 병합·성능 보증으로 확대하지 않는다.

## Connections
- [[KernelHardening]] / [[LinuxKernel]] — memory-corruption 이후 악용 가능한 control-flow 경로 축소.
- [[lwn-weekly-edition-2026-12-03-1108400]] — 원문 번역·해설 및 patch 링크.
