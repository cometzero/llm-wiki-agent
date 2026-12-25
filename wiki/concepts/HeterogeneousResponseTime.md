---
title: "Heterogeneous CPU Response Time"
type: concept
tags: [linux, scheduling, power-management, latency]
sources: [lwn-weekly-edition-2026-12-17-1112856]
last_updated: 2026-12-25
---

## Summary
[[LinuxKernel]]에서 latency-sensitive task의 응답 시간은 runnable task 선택뿐 아니라 CPU capacity·frequency·migration에 달려 있다. 낮은 capacity에 맞춘 normalized utilization의 moving average가 workload 증가를 늦게 반영하면 작은 CPU에 작업이 오래 남는다.

## Policy and Limits
Qais Yousef 시리즈는 future utilization 추정·misfit 검출·frequency ramp-up을 바꾸고 장기 utilization과 비교해 변화한 task만 빠르게 가속하려 한다. 전역 rampup_multiplier의 기사상 기본값은 4이며 값 자체가 CPU frequency 배수를 뜻하지 않는다. Task별 설정과 QoS interface는 후속 계획이며 전력·latency 절충은 workload 검증 대상이다. 기존 [[HeterogeneousScheduling]]은 robotics accelerator module 분할로 다른 계층의 개념이다.

## Connections
- [[LinuxKernel]] — CPU capacity·frequency 정책.
- [[HeterogeneousScheduling]] — 이종 장치 분산과 CPU task 배치의 차이.
- [[lwn-weekly-edition-2026-12-17-1112856]] — Jonathan Corbet의 응답성 기사.
