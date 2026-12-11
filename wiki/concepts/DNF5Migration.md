---
title: "DNF5 Migration"
type: concept
tags: [fedora, packages, build-system]
sources: [lwn-weekly-edition-2026-12-03-1108400]
last_updated: 2026-12-11
---

## Summary
[[Fedora]]의 DNF5 전환은 기본 command만 바꾸는 작업과 DNF4 stack 전체를 제거하는 작업이 다름을 보여 준다. DNF4 command·microdnf·libdnf v1·Python API·plugin·libmodulemd의 reverse dependency를 함께 처리해야 한다.

## Completion Criteria
- 오래된 script가 DNF4를 호출하면 DNF5와 transaction history·configuration 일관성 문제가 남는다.
- /usr/bin/repoquery를 dnf repoquery로 바꿀 수 있어도 script의 정확한 command/path 호환성은 별도다. release engineering·Python rebuild·release validation을 조사해야 한다.
- rpm-ostree의 bundled dependency는 system package 제거와 구분한다. bundle 내부 legacy code가 자동 사라지지는 않는다.
- 발행 당시 FESCo는 관련 infrastructure/application 문제를 제거 전에 추적·해결한다는 조건으로 승인했다. 승인과 port 완료·Fedora 46 배포 완료를 동일시하지 않는다.
- 원문 Fedora 39/2024년 조합은 불일치 가능성이 있어 검증된 연표로 채택하지 않는다.

## Connections
- [[FedoraChangeProcess]] / [[Fedora]] — 승인 절차와 검증 가능한 migration 완료 조건.
- [[lwn-weekly-edition-2026-12-03-1108400]] — 원문 및 독립 요약·각주.
