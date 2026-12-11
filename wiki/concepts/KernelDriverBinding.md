---
title: "Kernel Driver Binding and Taint"
type: concept
tags: [kernel, drivers, virtualization]
sources: [lwn-weekly-edition-2026-12-03-1108400]
last_updated: 2026-12-11
---

## Summary
Linux의 driver binding은 bus·device 식별을 통해 장치와 담당 driver를 연결한다. sysfs bind/unbind와 driver_override는 user space가 이를 바꾸는 경로이며 단순 개발 전용 기능으로 취급할 수 없다.

## Operational Contract
- 무작위 장치·driver 조합을 만드는 fuzzer의 무의미한 report를 구분하려 일괄 taint를 추가했으나 정상 VFIO device assignment도 기존 host driver 해제가 필요하다.
- SR-IOV와 confidential-computing 설정에도 rebinding이 쓰인다. IOMMU의 접근 격리와 driver 교체는 연관되지만 다른 역할이다.
- taint는 감염이나 자동 취약성 판정이 아니라 진단 이력이다. panic-on-taint 정책에서는 표시 하나가 실제 기능 퇴행을 만들 수 있다.
- 원문의 patch는 revert되었다. 정당한 대체 driver 교체와 nonsensical binding을 구분하는 인터페이스 과제가 남는다.

## Connections
- [[LinuxKernel]] / [[KernelHardening]] — 기능 계약·진단 정책과 보안의 균형.
- [[lwn-weekly-edition-2026-12-03-1108400]] — 발행 당시 토론과 revert 경과.
