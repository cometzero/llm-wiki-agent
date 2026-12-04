---
title: "Futex"
type: concept
tags: [linux, concurrency, scheduling, locking]
sources: [lwn-weekly-edition-2026-11-19-1107147]
last_updated: 2026-12-04
---

## Definition

Futex는 사용자 공간에서 경합 없는 lock fast path를 처리하고 필요한 경우 kernel이 대기·깨우기를 지원하도록 하는 동기화 기반이다. [[lwn-weekly-edition-2026-11-19-1107147]]은 기존 PI futex와 PING 제안의 fairness·throughput trade-off를 다룬다.

## PING Proposal

- 깨어난 waiter보다 이미 실행 중인 thread가 lock을 먼저 획득하게 하는 lock stealing은 scheduler 지연과 cold-cache 비용을 줄일 수 있다.
- 가로채기로 밀린 waiter에게 다음 인계를 보장하려는 제한이 필요하다. 단순히 항상 불공정한 lock으로 바꾸는 제안이 아니다.
- Proxy execution은 우선순위 숫자뿐 아니라 donor의 scheduling context·CPU affinity 제약을 반영하여 priority inversion을 다루려 한다.
- 여러 contender의 동시 spin, lock 구현 변경과 기존 PI 개선 계획의 관계가 남아 있다. 발행 당시 제안이며 upstream 채택이나 모든 workload의 성능 향상을 보증하지 않는다.

## Connections

- [[LinuxKernel]] — scheduling, atomics, sleep/wakeup lifecycle.
- [[lwn-weekly-edition-2026-11-19-1107147]] — futex PING 전체 번역 및 proxy execution 해설.
