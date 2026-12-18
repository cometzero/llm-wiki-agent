---
title: "LWN Weekly 2026-12-10 한국어 기술 리포트"
type: source
tags: [lwn, linux, kernel, systemd, security, distributions]
sources: [lwn-weekly-edition-2026-12-10-1111140]
last_updated: 2026-12-18
date: 2026-12-10
source_file: raw/lwn-weekly/lwn-weekly-edition-2026-12-10-1111140.md
source_hash: 2f3f21e4e3049183107d27ed27d436b79f653a7816a9760e145173448cc2e0c9
source_url: https://lwn.net/Articles/1111140/bigpage
article_id: "1111140"
---

## Summary
CC BY-SA 4.0 재배포 허용을 확인한 특집 5편을 전체 번역하고, 라이선스 미확인 단신·인용문은 독자 요약 8개로 분리했다. 해설 각주 40개, 원문 이미지 절대 URL 3개, 보안 공지 1,204행과 뉴스레터·회의록·patch/release 사실 항목 76개 및 행사·릴리스 표를 보존한다. 공통 주제는 시스템 API·DMA·scheduler·package manager·웹 출판에서 표현과 실행 계약을 분리하는 것이다.

## Key Claims
- [[VarlinkSystemManagement]]는 systemd 기능을 구조화된 IPC와 HTTP bridge로 노출한다. 원격 식별·polkit authorization·filesystem 접근은 단순한 전송 변경과 별개이며 발표 당시 미완성 경로도 있다.
- [[APTRepositoryMigration]]은 2027년 legacy 서명·hash·압축 형식 제거를 검토하는 전환이다. 기존 저장소의 호환성 점검과 공지·전환 기간이 중요하다. [[APT]] entity의 로봇 Action Expert PreTraining과 다른 의미의 Debian package manager다.
- [[ScatterlistReplacement]]는 [[DMAbuf]]에서 CPU 물리 범위와 device DMA 주소 목록을 분리한다. page 정보가 없는 호환 scatterlist는 모든 기존 driver에 투명하게 호환되지 않으며 RFC다.
- [[HierarchicalBandwidthServer]]는 cgroup 계층의 RT CPU 예산을 다룬다. CPU affinity와 admission feasibility, group-wide 보장과 per-CPU 설정이 얽히며 bandwidth 보장이 latency 상한을 뜻하지 않는다.
- [[Publii]]는 local editing·static build·deployment를 분리한다. 동적 공개 runtime을 줄이지만 배포 credential·supply chain·local source backup의 책임은 남는다.

## Key Quotes
추가 직접 인용은 하지 않았다. 기사별 원저자·날짜·canonical URL·CC BY-SA 4.0 및 번역·해설 변경 고지는 raw에 보존했다.

## Connections
- [[LinuxKernel]] / [[DMAbuf]] / [[IOMMU]] — driver가 소비하는 주소 표현과 memory lifecycle의 분리.
- [[Debian]] / [[APTRepositoryMigration]] — 보안 hardening과 repository 호환성의 전환 계약.
- [[VarlinkSystemManagement]] / [[HierarchicalBandwidthServer]] — 관리 API의 직관적 설정과 실제 실행 보장의 구분.
- [[LWN]] / [[Publii]] — 공개 기술 기록과 정적 출판 도구.

## Contradictions and Scope
2026-12-17 최신 유료 가능호는 제외했다. 발행 당시 proposal·release·보안 상태를 현재 확정 상태로 확대하지 않는다. 커널 단신 본문은 rc6을 12월 7일 발표로, RC 표는 12월 6일로 적고 있어 각각 보존하고 단일 날짜로 정규화하지 않았다. 기존 APT는 robotics 논문 entity이므로 Debian package manager와 합치지 않았다. 이전 dma-buf io_uring 사례의 성능 수치는 이번 RFC의 성능 측정으로 재사용하지 않는다.

## Materialization
Codex CLI가 없어 기사별 번역 fallback을 사용했다. 정상 ingest는 NVIDIA 모델 EOL HTTP 410, 단일 Codex 재시도는 CLI 부재로 실패했다. 원문 URL·그림·code block과 각주 참조 대응을 검증한 raw에서 exact nested source_file 및 최종 bytes SHA-256로 수동 materialize했다. 기존 corpus synthesis와 multi-source 페이지를 보존한다. PDF는 build-only 산출물이다.
