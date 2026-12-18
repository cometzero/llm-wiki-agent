---
title: "Scatterlist Replacement"
type: concept
tags: [kernel, dma, memory]
sources: [lwn-weekly-edition-2026-12-10-1111140]
last_updated: 2026-12-18
---

# Scatterlist Replacement

## Mechanism
Alistair Popple의 RFC는 dma-buf scatterlist를 CPU 측 `dma_shared_buf`의 `phys_vec` 물리 범위와 mapping 후 장치 측 `dma_addr_list`로 분리한다. `struct page`가 없는 device memory·P2PDMA를 표현하고 driver의 memory-management 내부 의존성을 줄이려 한다.

## Compatibility Boundary
`dma_addr_list_to_sgt()`의 변환 결과는 `page_link`가 0이므로 page 정보에 의존하는 기존 driver와 투명하게 호환되지 않는다. DMA 주소는 CPU pointer가 아니고, 표현 분리가 그 자체로 보안 격리나 buffer lifetime 보장을 제공하지 않는다. 커널 전체 제거는 장기 작업이며 기사는 RFC 단계다.

## Connections
[[DMAbuf]] · [[IOMMU]] · [[LinuxKernel]]

## Source
[[lwn-weekly-edition-2026-12-10-1111140]]
