---
title: "High Memory Retirement"
type: concept
tags: [linux, memory-management, compatibility]
sources: [lwn-weekly-edition-2026-12-17-1112856]
last_updated: 2026-12-25
---

## Summary
32-bit [[LinuxKernel]]의 high memory는 kernel direct map 밖에 있는 물리 메모리를 임시 mapping으로 다루는 구조다. Arnd Bergmann의 시리즈는 high-memory page table을 제거하고 사용자/커널 주소 분할을 바꿔 high memory 의존 시스템을 줄이려 한다.

## Migration Contract
Arm VMSPLIT_2G_OPT의 PAGE_OFFSET 0x70000000은 vmalloc 여유를 두면서 2GB RAM을 direct map에 수용하되 user virtual address 공간을 줄인다. 단순히 물리 RAM 용량을 늘리는 변경이 아니다. DMA mask 오류·큰 주소 공간을 전제한 application에 regression 가능성이 있으며 발행 당시 linux-next 병합 전이었다. __GFP_HIGHMEM 사용 축소와 최종 제거는 다년간 계획이다.

## Connections
- [[LinuxKernel]] — architecture-independent code의 mapping 부담.
- [[lwn-weekly-edition-2026-12-17-1112856]] — Jonathan Corbet의 원문과 absolute SVG URL.
