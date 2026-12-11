---
title: "Agama Installer"
type: entity
tags: [opensuse, installer, automation]
sources: [lwn-weekly-edition-2026-12-03-1108400]
last_updated: 2026-12-11
---

## Summary
[[OpenSUSE]]의 Agama는 YaST의 installation 역할을 대체하는 installer다. [[lwn-weekly-edition-2026-12-03-1108400]]는 Tumbleweed 전환 계획과 interactive UI의 세밀한 선택·자동 profile·낮은 RAM 지원을 둘러싼 논의를 기록한다.

## Design and Operational Boundaries
- manual installation에서 curated pattern을 제공하는 것과 개별 package 목록을 선택하는 것은 제어 수준이 다르다. JSON profile은 복잡한 partition/package 구성을 지원하지만 schema 학습 부담이 있다.
- Agama installation, Myrlyn package GUI, Cockpit system administration은 역할이 나뉜다. YaST 유지보수 중단·Ruby 변화·누적 technical debt가 전환의 배경이다.
- openQA coverage는 모든 hardware 보증이 아니다. 추가 LVM 지원을 모든 RAID 조합 지원으로 확대하지 않는다.
- 2GB 환경의 GUI 설치 문제와 text/remote browser 우회책을 구분한다. remote UI는 browser 비용을 다른 host로 옮겨도 target service 메모리를 없애지 않으며 원문은 2GB 우회 성공을 확인하지 않았다.
- 2026년 말 전환 계획은 발행 당시 기대이며 실제 전환 완료로 취급하지 않는다.

## Connections
- [[OpenSUSE]] / [[SUSE]] — 배포판과 installer 생태계.
- [[lwn-weekly-edition-2026-12-03-1108400]] — 원문 기사·배경 해설.
