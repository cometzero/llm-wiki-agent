---
title: "Hierarchical Bandwidth Server"
type: concept
tags: [kernel, scheduling, realtime]
sources: [lwn-weekly-edition-2026-12-10-1111140]
last_updated: 2026-12-18
---

# Hierarchical Bandwidth Server

## Mechanism
Hierarchical constant bandwidth server는 cgroup 계층에 runtime과 period를 지정해 RT workload의 CPU 예산을 다루려는 제안이다. 평균 bandwidth는 네트워크 속도가 아니라 CPU execution-time share다.

## Configuration Boundary
CPU affinity는 실행 가능한 위치를 제한하고 admission feasibility에 영향을 준다. 이동 가능한 task에는 group-wide 보장이 자연스럽지만 per-CPU 설정과 고정 task가 섞이면 설명·검증이 복잡해진다. 일부 CPU에만 제한을 적용하는 실제 use case와 예측 가능한 보장 사이의 trade-off가 논쟁의 핵심이다. Bandwidth·우선순위·preemption latency는 구분하며 task별 deadline·latency 상한이 자동으로 보장되는 것은 아니다. 발행 당시 v7 토론이며 v8 피드백 반영을 예상한 상태다.

## Connections
[[LinuxKernel]] · [[LWN]]

## Source
[[lwn-weekly-edition-2026-12-10-1111140]]
