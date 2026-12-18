---
title: "DMA-buf"
type: concept
tags: [kernel, io, memory-sharing]
sources: [lwn-weekly-edition-2026-05-14-1071535, lwn-weekly-edition-2026-12-10-1111140]
last_updated: 2026-12-18
---

# DMA-buf

dma-buf는 Linux 커널의 버퍼 공유 메커니즘으로, 드라이버들이 메모리 버퍼를 복사 없이 공유할 수 있게 한다.

## io_uring 통합 (2026)

Pavel Begunkov가 Keith Busch의 2022년 작업을 확장하여 dma-buf를 `io_uring`에 등록해 설정 비용을 여러 I/O 작업에 분산시키는 패치 시리즈를 논의했다.

### 목표
- 네트워킹과 스토리지 서브시스템에서 dma-buf 일관된 사용
- IOMMU 사전 매핑(pre-mapping)으로 최대 8.8배 성능 향상

### 새로운 구조
- `io_dmabuf_token` — 드라이버와 io_uring 인터페이스
- `io_dmabuf_map` — I/O 요청 추적, iomap 서브시스템 활용

### 과제
- scatterlist 의존성
- IOMMU 슬롯 자원 고갈 가능성 (권한/capability 필요)
- 파일시스템 지원 방식 미정

## Scatterlist 전환 RFC (2026-12-10 기록)
[[ScatterlistReplacement]]는 CPU 물리 범위의 `dma_shared_buf`와 장치 측 `dma_addr_list`를 분리해 `struct page` 없는 device memory도 표현하려는 제안이다. 호환 변환의 `page_link`는 0이므로 page 정보에 의존하는 기존 driver의 수정이 필요하다. 이 RFC의 효과를 위 io_uring 사례의 성능 수치와 혼합하지 않으며, 주소 표현의 분리가 buffer 수명 관리·mapping 동기화나 보안 격리 자체를 보장하지는 않는다. [[lwn-weekly-edition-2026-12-10-1111140]]에 근거한다.

## Related Pages
- [[IOUring]]
- [[IOMMU]]
