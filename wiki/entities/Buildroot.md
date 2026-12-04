---
title: "Buildroot"
type: entity
tags: [embedded-linux, build-system, maintenance]
sources: [lwn-weekly-edition-2026-11-19-1107147]
last_updated: 2026-12-04
---

## Overview

Buildroot는 cross toolchain, Linux kernel, bootloader, root filesystem을 함께 구성하는 embedded Linux build 시스템이다. [[lwn-weekly-edition-2026-11-19-1107147]]의 Peter Korsgaard 회고는 2001년 uClibc·BusyBox 시험 도구에서 시작해 2009년 정기 릴리스·mailing-list review를 확립한 흐름을 설명한다.

## Engineering Significance

- 무작위 configuration build, QEMU runtime test와 CI는 package 조합의 회귀를 검증한다. Build 성공은 실제 보드의 기능·성능 검증과 다르다.
- License metadata·SBOM은 구성과 공급망 추적에 유용하지만 법률 검토·실제 구성 식별을 대신하지 않는다.
- 외부 tree customization과 작은 image라는 가치, 기업 후원 LTS-ng의 3년 지원은 기능과 유지보수 재원의 결합이다. 2026년 발표 당시 설명으로 기록한다.

## Connections

- [[ReproducibleBuilds]] — toolchain·입력·구성 추적과 build provenance.
- [[LinuxKernel]] — embedded system의 kernel 구성·검증.
- [[lwn-weekly-edition-2026-11-19-1107147]] — 25년 회고 전체 번역·해설.
