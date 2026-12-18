---
title: "Varlink System Management"
type: concept
tags: [linux, systemd, ipc]
sources: [lwn-weekly-edition-2026-12-10-1111140]
last_updated: 2026-12-18
---

# Varlink System Management

## Mechanism
varlink는 AF_UNIX의 JSON+NUL 요청/응답을 쓰는 단순한 IPC이며, systemd는 기존 D-Bus 기능을 유지하면서 새 관리 기능에 이를 활용하려 한다. 범용 HTTP bridge는 HTTP/2·3와 WebSocket 전송을 제공하지만 D-Bus의 전역 순서·broker semantics와 동일하지 않다.

## Operating Boundary
VM·cloud agent의 실행·mount·전원·설정과 SFTP 파일 접근, systemd-report telemetry를 공통 API로 연결한다. 원격 프로세스 식별·identity 전달·polkit 정책은 전송과 별도이며 기존 기능 이식과 authorization 일부는 발표 당시 진행 중이다. 네트워크 공개가 자동으로 안전한 관리 권한을 뜻하지 않는다.

## Connections
[[LinuxKernel]] · [[LWN]]

## Source
[[lwn-weekly-edition-2026-12-10-1111140]]
