---
title: "Kernel Hardening"
type: concept
tags: [linux, kernel, security]
sources: [lwn-weekly-edition-2026-07-02-1079457, lwn-weekly-edition-2026-12-03-1108400]
last_updated: 2026-12-11
---

## Summary
[[KernelHardening]] in this LWN issue centers on allocation tokens and bootpatch-SLR, two approaches for making Linux kernel memory-corruption bugs harder to exploit. The theme connects memory safety, object typing, layout randomization, and deployment cost.

## Connections
- [[LinuxKernel]] — hardening changes are part of kernel security evolution.
- [[BPFKASAN]] — another kernel memory-safety and bug-detection mechanism in recent LWN coverage.
- [[lwn-weekly-edition-2026-07-02-1079457]] — source coverage.

## 2026-12: Entry and Diagnostic Boundaries
[[SyscallDispatchHardening]]은 indirect-call target 축소·noinstr·objtool·tail-call 보존을 결합한다. [[KernelDriverBinding]]은 taint 정책도 VFIO·SR-IOV 정상 동작과 panic 설정에 미치는 영향을 검증해야 함을 보여 준다.

출처: [[lwn-weekly-edition-2026-12-03-1108400]].

