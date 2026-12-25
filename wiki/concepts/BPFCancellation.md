---
title: "BPF Cancellation"
type: concept
tags: [bpf, kernel, resource-lifecycle]
sources: [lwn-weekly-edition-2026-12-17-1112856]
last_updated: 2026-12-25
---

## Summary
[[BPF]] cancellation은 verifier가 resource release용 landing pad와 cancel_exit/cancel_goto를 삽입해 비정상 종료 경로를 통합하는 메커니즘이다. 취소는 임의의 부작용을 되돌리는 transaction rollback이 아니라 추적된 보유 자원을 정리하고 종료하는 경로다.

## Execution Contract
언어 수준 unwind_exit/unwind_goto와 kernel cancellation은 의미가 다르다. 정리 경로도 verifier 검사 대상이며 hidden stack slot은 기존 프로그램의 계산된 stack usage와 별도로 관리된다. struct_ops cancelled()는 caller가 기대하는 오류 반환 의미를 전달할 수 있다. 기사에서 설명한 CAP_PERFMON 제한과 speculative-execution hardening 부재를 보편적인 무위험 보증으로 해석하지 않는다. 기사에 따르면 12월 2일 maintainer tree에 병합됐으며 배포 kernel별 지원은 별도다.

## Connections
- [[BPF]] / [[BPFStateSetVerification]] — 정적 상태 분석과 runtime cleanup을 구분.
- [[lwn-weekly-edition-2026-12-17-1112856]] — Daroc Alden의 cancellation 보도.
