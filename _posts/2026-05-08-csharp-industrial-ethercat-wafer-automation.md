---
layout: post
title: "[C# Project] 반도체 웨이퍼 이송 및 챔버 자동화 제어 소프트웨어(EtherCAT System)"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/industrial-ethercat-wafer-automation-project/
---

# 1. 프로젝트 개요

- **프로젝트명**: Semiconductor Wafer Handling & Chamber EtherCAT Control System
- **개발 환경**: C#, .NET Framework, Windows Forms, Multi-threading
- **목표**: 반도체 클러스터 툴(Cluster Tool) 환경에서 로봇 암(Robot Arm)과 복수 챔버(Chamber) 간의 웨이퍼 반송 자동화 및 설비 상태 모니터링 시스템 구축

---

# 2. 시스템 아키텍처 및 매니저 계층 구조

설비 제어의 안정성을 위해 기능별로 독립된 매니저 클래스로 모듈화하였습니다.

```
┌──────────────────────────────────────────────────────────┐
│                   GUI Layer (Form1, MimicPanel)          │
├──────────────────────────────────────────────────────────┤
│                  AutoSequence (자동 반송 제어 엔진)        │
├─────────────┬─────────────┬──────────────┬───────────────┤
│ WaferManager│ChamberManager│RobotManager  │E10StateTracker│
├─────────────┼─────────────┼──────────────┼───────────────┤
│ IOManager   │MotionManager│AlarmManager  │LogManager     │
└─────────────┴─────────────┴──────────────┴───────────────┘
```

---

# 3. 핵심 모듈 및 기능

### 3.1 웨이퍼 & 챔버 공정 관리 (`WaferManager`, `ChamberManager`)
- **Wafer Lifecycle**: 로드포트(Load Port) 투입부터 각 챔버(Chamber 1~N) 가공 및 언로드까지의 개별 웨이퍼 상태(`Idle`, `Transferring`, `Processing`, `Completed`, `Failed`) 추적
- **Recipe Engine**: 공정별 타임 테이블, 가스 유량, 온도, 진공도 파라미터를 JSON/XML 기반으로 로드 및 실행

### 3.2 SEMI E10 표준 설비 상태 추적 (`E10StateTracker`)
반도체 표준 SEMI E10 가이드라인을 준수하는 6대 상태 머신 구현:
- `PR` (Productive Time, 양산 가동)
- `SBY` (Standby Time, 대기)
- `ENG` (Engineering Time, 엔지니어 평가)
- `UDT` (Unscheduled Downtime, 고장/알람 정지)
- `SDT` (Scheduled Downtime, 정기 PM)
- `NST` (Non-Scheduled Time, 미가동)

### 3.3 사용자 인증 및 역할 기반 권한 관리 (RBAC)
- `Operator`: 기본 운전(Start, Stop, Pause) 및 상태 모니터링
- `Engineer`: 레시피 수정, I/O 수동 조작, 모션 티칭
- `Admin`: 사용자 계정 관리 및 시스템 파라미터 셋업

---

# 4. WinForms Mimic Panel 실시간 대시보드

- **Mimic Panel**: 로봇의 좌표 및 챔버 내 웨이퍼 재치 여부를 실시간 그래픽 렌더링
- **Alarm Banner**: 이상 감지 시 즉시 경고 알림 팝업 및 자동 인터록(Interlock) 구동
- **Log Viewer**: 밀리초(ms) 단위 이벤트/에러 로그 수집 및 파일 저장

---

# 5. 프로젝트 성과 및 기술적 의의

- 반도체 양산 설비 수준의 자동화 제어 시퀀스를 C# 기반 객체 지향 구조로 완벽히 설계/구현
- 복잡한 비동기 멀티스레드 환경에서 Thread-Safe한 데이터 동기화 및 실시간 UI 렌더링 노하우 확보
