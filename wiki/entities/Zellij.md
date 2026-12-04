---
title: "Zellij"
type: entity
tags: [terminal, developer-tools, session, security]
sources: [lwn-weekly-edition-2026-11-19-1107147]
last_updated: 2026-12-04
---

## Overview

Zellij는 pane·tab·session과 plugin을 결합하는 terminal workspace 도구다. [[lwn-weekly-edition-2026-11-19-1107147]]은 tmux/screen 계열 도구와 비교하며 단축키·layout·session 재접속과 웹 공유 기능을 검토한다.

## Operational Boundaries

- Session lifecycle와 terminal 화면을 구분한다. SSH·editor·shell 설정 및 기존 workflow와의 호환성은 별도 확인 대상이다.
- 웹 공유의 인증 token과 full-access/read-only 모드를 분리하고, token 노출·폐기 및 network 접근 범위를 관리해야 한다.
- Plugin은 편의 기능인 동시에 실행·권한·신뢰 경계를 만든다. 설치만으로 모든 plugin을 동일하게 신뢰해서는 안 된다.
- 이 페이지는 2026년 기사 기능을 기록하며 현재 버전의 설정·보안 권고를 대신하지 않는다.

## Connections

- [[lwn-weekly-edition-2026-11-19-1107147]] — 전체 리뷰 번역, 원문 그림 URL 3개와 해설.
- [[LinuxKernel]] — process·terminal·network 실행 환경.
