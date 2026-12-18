---
title: "Publii"
type: entity
tags: [cms, static-site, publishing]
sources: [lwn-weekly-edition-2026-12-10-1111140]
last_updated: 2026-12-18
---

# Publii

## Role
Publii는 desktop editing UI와 static-site generation을 결합한다. Electron 기반 GPLv3 application이며 local source를 편집하고 preview·build한 뒤 웹 호스팅으로 배포한다. Article은 WordPress 중심의 무거운 동적 CMS와 다른 선택지로 소개한다.

## Lifecycle Boundary
저장·build·배포가 다른 단계이므로 전체 preview와 deployment 확인이 필요하다. 공개 서버의 동적 runtime은 줄지만 theme/plugin·dependency·배포 credential 위험까지 없어지지는 않는다. Published HTML만이 아니라 local database와 image source를 백업해야 복구·재생성이 가능하다. 기사 screenshot은 download하지 않고 원문 URL로 유지했다.

## Connections
[[LWN]]

## Source
[[lwn-weekly-edition-2026-12-10-1111140]]
