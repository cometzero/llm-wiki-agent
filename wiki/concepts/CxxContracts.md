---
title: "C++ Contracts"
type: concept
tags: [cpp, language-design, contracts, safety]
sources: [lwn-weekly-edition-2026-11-19-1107147]
last_updated: 2026-12-04
---

## Definition

C++ contracts는 함수의 precondition·postcondition을 signature에 명시하여 사용자·compiler·검증 도구에 기대 조건을 전달하려는 언어 기능이다. [[lwn-weekly-edition-2026-11-19-1107147]]은 C++26 초안에 대한 2026-10-23 ISO 승인 거부를 계약 검사 정책·구현 경험 논쟁과 연결한다.

## Important Boundaries

- 검사 정책, violation 처리, optimization 가정은 별도 문제다. 조건을 적었다는 사실만으로 실행 시 검사되거나 memory safety가 확보되지는 않는다.
- 함수 선언·정의·translation unit 사이 의미와 compiler 구현 경험이 필요하다. 제안된 문법과 최종 표준 채택을 구분한다.
- 외부 입력의 정상적인 오류 처리와 내부 programming-error 계약 위반은 서로 다른 설계 선택이다. API가 약속하는 의미를 명확히 해야 한다.

## Connections

- [[lwn-weekly-edition-2026-11-19-1107147]] — contracts 논쟁 전체 번역과 기술 각주.
- [[LinuxKernel]] — language/toolchain 보장은 runtime lifecycle 검증과 함께 평가해야 한다는 비교 맥락.
