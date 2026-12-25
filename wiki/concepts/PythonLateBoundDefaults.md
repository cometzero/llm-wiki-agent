---
title: "Python Late-Bound Defaults"
type: concept
tags: [python, language-design, runtime]
sources: [lwn-weekly-edition-2026-12-17-1112856]
last_updated: 2026-12-25
---

## Summary
[[Python]]의 일반 default는 함수 정의 시 계산되어 재사용된다. PEP 671은 인자가 생략된 호출에서 default expression을 계산하는 late-bound 문법을 제안하며, 다른 인자에 의존하거나 새 mutable object가 필요한 경우를 직접 표현하려 한다.

## Boundaries
기존 early-bound의 유효한 사용·호환성을 보존한다. =>와 ??= 표기 논의, 좌→우 평가 및 implementation 자유도, sentinel와 type-hint 문제는 서로 다른 설계 축이다. 기사 시점에는 Steering Council 의견과 core-developer sponsorship 등 절차가 남아 있으며 정식 Python 지원 기능으로 안내하지 않는다. 원문 code block은 설명용이며 제안 문법이므로 현재 interpreter에서 실행 가능하다고 주장하지 않는다.

## Connections
- [[Python]] — 기존 호출 의미와의 호환성.
- [[lwn-weekly-edition-2026-12-17-1112856]] — Jake Edge의 PEP 재논의 기사.
