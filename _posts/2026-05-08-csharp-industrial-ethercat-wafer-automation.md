---
layout: post
title: "[C# Project] 반도체 웨이퍼 이송 및 챔버 자동화 제어 소프트웨어(EtherCAT System)"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/industrial-ethercat-wafer-automation-project/
tags: [C#, WinForms, EtherCAT, SEMI E10, Semiconductor, Automation]
toc: true
---

## 1. 프로젝트 개요

- **프로젝트명**: Semiconductor Wafer Handling & Chamber EtherCAT Control System
- **개발 환경**: `C#`, `.NET Framework`, `Windows Forms`, `Multi-threading`
- **목표**: 반도체 클러스터 툴(Cluster Tool) 환경에서 로봇 암(Robot Arm)과 복수 챔버(Chamber A/B/C) 간의 웨이퍼 반송 자동화, SEMI E10 표준 가동률 집계 및 실시간 모니터링 시스템 구축

---

## 2. 시스템 아키텍처 (System Architecture)

설비 제어의 안정성과 실시간성을 위해 기능별로 독립된 매니저 클래스로 모듈화하였습니다.

```
┌───────────────────────────────────────────────────────────────────┐
│                    GUI Layer (Form1, MimicPanel)                  │
├───────────────────────────────────────────────────────────────────┤
│            AutoSequence (파이프라이닝 자동 반송 제어 엔진)          │
├──────────────┬──────────────┬───────────────┬─────────────────────┤
│ WaferManager │ChamberManager│ RobotManager  │ E10StateTracker     │
├──────────────┼──────────────┼───────────────┼─────────────────────┤
│  IOManager   │MotionManager │ AlarmManager  │ LogManager (Event)  │
└──────────────┴──────────────┴───────────────┴─────────────────────┘
```

---

## 3. 핵심 모듈별 소스 코드

### 3.1 SEMI E10 표준 6대 설비 상태 추적기 (`E10StateTracker.cs`)
반도체 표준 SEMI E10 가이드라인을 준수하여 6가지 상태(`Productive`, `Standby`, `Engineering`, `ScheduledDown`, `UnscheduledDown`, `NonScheduled`) 체류 시간을 밀리초 단위로 집계하고 실시간 가동률(Availability %)을 계산합니다. 싱글톤 패턴과 Thread-Safe 락(`lock`)을 적용했습니다.

```csharp
using System;
using System.Collections.Generic;
using EtherCAT_Test.Common;

namespace EtherCAT_Test.Equipment
{
    /// <summary>SEMI E10 6-state 분류.</summary>
    public enum E10State
    {
        Productive,        // 생산 (Running / Auto)
        Standby,           // 대기 (Idle / Ready / Complete / Pause)
        Engineering,       // 엔지니어링 (수동 조작)
        ScheduledDown,     // 계획 정지 (정기 PM)
        UnscheduledDown,   // 비계획 정지 (Alarm / Emergency)
        NonScheduled       // 비가동 (PowerOff 등, 가동률 분모에서 제외)
    }

    /// <summary>
    /// EquipmentState → E10 6-state 매핑 및 상태별 누적 시간(초) 집계.
    /// 가동률 = Productive / (전체 - NonScheduled).
    /// </summary>
    public class E10StateTracker
    {
        private static readonly E10StateTracker _instance = new E10StateTracker();
        public static E10StateTracker Instance => _instance;

        private readonly object _lock = new object();
        private readonly Dictionary<E10State, double> _sec = new Dictionary<E10State, double>();
        private E10State _current;
        private DateTime _since;

        private E10StateTracker()
        {
            foreach (E10State s in Enum.GetValues(typeof(E10State))) _sec[s] = 0.0;
            _current = E10State.NonScheduled;
            _since = DateTime.Now;
        }

        public static E10State Map(EquipmentState s)
        {
            switch (s)
            {
                case EquipmentState.Running:
                case EquipmentState.Auto:
                    return E10State.Productive;

                case EquipmentState.Idle:
                case EquipmentState.Ready:
                case EquipmentState.Complete:
                case EquipmentState.Pause:
                case EquipmentState.Initializing:
                case EquipmentState.Homing:
                    return E10State.Standby;

                case EquipmentState.Alarm:
                case EquipmentState.Emergency:
                    return E10State.UnscheduledDown;

                case EquipmentState.PowerOff:
                    return E10State.NonScheduled;

                default:
                    return E10State.Standby;
            }
        }

        public void OnStateChange(EquipmentState prev, EquipmentState next)
        {
            Accumulate();
            lock (_lock) _current = Map(next);
        }

        private void Accumulate()
        {
            lock (_lock)
            {
                var now = DateTime.Now;
                _sec[_current] += (now - _since).TotalSeconds;
                _since = now;
            }
        }

        public Dictionary<E10State, double> Snapshot()
        {
            Accumulate();
            lock (_lock) return new Dictionary<E10State, double>(_sec);
        }

        public double AvailabilityPercent()
        {
            var snap = Snapshot();
            double total = 0.0;
            foreach (var kv in snap) total += kv.Value;
            double denom = total - snap[E10State.NonScheduled];
            return denom <= 0 ? 0.0 : (snap[E10State.Productive] / denom) * 100.0;
        }
    }
}
```

---

### 3.2 개별 웨이퍼 모델 및 슬롯 관리자 (`Wafer.cs`, `WaferManager.cs`)
로드포트(FOUP)에서 출발하여 각 챔버를 거쳐 완료되기까지 웨이퍼의 물리적 위치와 공정 상태를 추적합니다.

```csharp
using System;
using System.Collections.Generic;
using EtherCAT_Test.Common;

namespace EtherCAT_Test.Process
{
    public class Wafer
    {
        public int Slot { get; set; }
        public WaferLocation Location { get; set; }
        public WaferState State { get; set; }
        public ProcessType CurrentProcess { get; set; }
        public bool ProcessCompleted { get; set; }

        public Wafer(int slot)
        {
            Slot = slot;
            Location = WaferLocation.FOUPA;
            State = WaferState.Ready;
            CurrentProcess = ProcessType.PRCoating;
            ProcessCompleted = false;
        }
    }

    public class WaferManager
    {
        public List<Wafer> Wafers { get; }

        public WaferManager()
        {
            Wafers = new List<Wafer>();
            for (int i = 1; i <= 5; i++)
            {
                Wafers.Add(new Wafer(i));
            }
        }

        public Wafer GetWafer(int slot)
        {
            return Wafers.Find(w => w.Slot == slot);
        }
    }
}
```

---

### 3.3 독립 공정 챔버 및 복동 솔레노이드 인터록 (`Chamber.cs`)
챔버 도어의 공압 복동 솔레노이드(상승/하강) 제어 시 상/하강 센서의 동시 인터록 검증을 수행하며, 공정 시간을 독립적으로 카운트(`TickProcess`)합니다.

```csharp
using System;
using EtherCAT_Test.Common;
using EtherCAT_Test.IO;
using EtherCAT_Test.Logging;
using EtherCAT_Test.Recipe;

namespace EtherCAT_Test.Chamber
{
    public class Chamber
    {
        private readonly IOManager io;
        private readonly RecipeManager recipe;
        private readonly int defaultTimeMs;

        public ChamberType Type { get; }
        public ProcessType Process { get; }
        public long PositionX { get; }

        public int ProcessTimeMs => recipe != null
            ? recipe.GetProcessTimeMs(Type, defaultTimeMs)
            : defaultTimeMs;

        private readonly int outDoorUp;
        private readonly int outDoorDown;
        private readonly int outLamp;
        private readonly int inDoorUp;
        private readonly int inDoorDown;

        public bool HasWafer { get; set; }
        public ChamberProcState ProcState { get; private set; } = ChamberProcState.Empty;
        public bool Busy => ProcState == ChamberProcState.Processing;
        private int elapsedMs;
        private int procSlot;
        public int ElapsedMs => elapsedMs;

        public void SetLoaded() { ProcState = ChamberProcState.Loaded; }

        public void StartProcess(int slot)
        {
            if (ProcState != ChamberProcState.Loaded) return;
            procSlot = slot;
            elapsedMs = 0;
            ProcState = ChamberProcState.Processing;
            LampOn();
            LogManager.Instance.WaferProcessStart(slot, Type.ToString(), Process.ToString());
        }

        public void TickProcess(int intervalMs)
        {
            if (ProcState != ChamberProcState.Processing) return;
            elapsedMs += intervalMs;
            if (elapsedMs >= ProcessTimeMs)
            {
                ProcState = ChamberProcState.Done;
                LampOff();
                LogManager.Instance.WaferProcessEnd(procSlot, Type.ToString(), Process.ToString());
            }
        }

        public void ClearAfterPick()
        {
            ProcState = ChamberProcState.Empty;
            HasWafer = false;
            elapsedMs = 0;
        }

        public Chamber(IOManager ioManager, ChamberType type, ProcessType process,
                       long positionX, int processTimeMs,
                       int outDoorUp, int outDoorDown, int outLamp,
                       int inDoorUp, int inDoorDown, RecipeManager recipeManager)
        {
            io = ioManager;
            Type = type;
            Process = process;
            PositionX = positionX;
            defaultTimeMs = processTimeMs;
            recipe = recipeManager;
            this.outDoorUp = outDoorUp;
            this.outDoorDown = outDoorDown;
            this.outLamp = outLamp;
            this.inDoorUp = inDoorUp;
            this.inDoorDown = inDoorDown;
        }

        // Door Down = 열림, Door Up = 닫힘 (복동 SOL)
        public void OpenDoor()
        {
            io.Output(outDoorDown, true);
            io.Output(outDoorUp, false);
        }

        public void CloseDoor()
        {
            io.Output(outDoorUp, true);
            io.Output(outDoorDown, false);
        }

        // 양방향 센서 검증을 통한 오동작 방지
        public bool IsDoorOpen => io.Input(inDoorDown) && !io.Input(inDoorUp);
        public bool IsDoorClosed => io.Input(inDoorUp) && !io.Input(inDoorDown);

        public void LampOn() => io.Output(outLamp, true);
        public void LampOff() => io.Output(outLamp, false);
    }
}
```

---

### 3.4 로봇 암 포크 & 진공 흡착 제어기 (`RobotManager.cs`)
```csharp
using System;
using EtherCAT_Test.Common;
using EtherCAT_Test.IO;

namespace EtherCAT_Test.Robot
{
    public class RobotManager
    {
        private readonly IOManager io;

        public RobotManager(IOManager ioManager)
        {
            io = ioManager;
        }

        public void Forward()
        {
            io.Output(IOMap.Output.RobotForward, true);
            io.Output(IOMap.Output.RobotBackward, false);
        }

        public void Backward()
        {
            io.Output(IOMap.Output.RobotForward, false);
            io.Output(IOMap.Output.RobotBackward, true);
        }

        public void VacuumOn() => io.Output(IOMap.Output.VacuumOn, true);
        public void VacuumOff() => io.Output(IOMap.Output.VacuumOn, false);

        public void BlowOn() => io.Output(IOMap.Output.VacuumBlow, true);
        public void BlowOff() => io.Output(IOMap.Output.VacuumBlow, false);

        public bool IsForward() => io.Input(IOMap.Input.RobotForward);
        public bool IsBackward() => io.Input(IOMap.Input.RobotBackward);
        public bool IsVacuum() => io.Input(IOMap.Input.VacuumSensor);
    }
}
```

---

### 3.5 알람 및 이벤트 보고 관리자 (`AlarmManager.cs`)
```csharp
using System;
using EtherCAT_Test.Logging;

namespace EtherCAT_Test.Alarm
{
    public class AlarmManager
    {
        public bool HasAlarm { get; private set; }
        public string AlarmMessage { get; private set; }

        public void SetAlarm(string message)
        {
            HasAlarm = true;
            AlarmMessage = message;
            LogManager.Instance.LogAlarm(message);
            LogManager.Instance.EventReport(3001, "AlarmSet", message);
        }

        public void Clear()
        {
            bool was = HasAlarm;
            HasAlarm = false;
            AlarmMessage = "";
            if (was) LogManager.Instance.EventReport(3002, "AlarmClear", "");
        }
    }
}
```

---

### 3.6 파이프라이닝 자동 시퀀스 엔진 (`AutoSequence.cs`)
로봇이 유휴 상태일 때 다운스트림 챔버부터 우선적으로 웨이퍼를 배정하여 데드락(Deadlock)을 방지하고 설비 수율을 극대화합니다.

```csharp
using System;
using System.Linq;
using EtherCAT_Test.Alarm;
using EtherCAT_Test.Chamber;
using EtherCAT_Test.Common;
using EtherCAT_Test.Equipment;
using EtherCAT_Test.IO;
using EtherCAT_Test.Logging;
using EtherCAT_Test.Motion;
using EtherCAT_Test.Process;
using EtherCAT_Test.Robot;

namespace EtherCAT_Test.Sequence
{
    public class AutoSequence
    {
        private readonly IOManager io;
        private readonly MotionManager motion;
        private readonly RobotManager robot;
        private readonly ChamberManager chamberMgr;
        private readonly EquipmentStateManager equipment;
        private readonly WaferManager waferMgr;
        private readonly AlarmManager alarm;

        public AutoStep Step { get; private set; }
        public bool AutoRun { get; private set; }

        private TransferJob job;
        private readonly int[] cSlot = new int[3];

        public int CurrentSlot => job?.Slot ?? 0;
        public string CurrentJobText => job != null ? job.ToString() : (AutoRun ? "대기(스케줄)" : "-");

        private int waitTicks;
        private int TimeoutMotion => 15000 / Constants.TimerInterval;
        private int TimeoutCylinder => 3000 / Constants.TimerInterval;
        private int TimeoutVacuum => 2000 / Constants.TimerInterval;

        public Action OnAutoStart;
        public Action OnAutoComplete;

        public void Start()
        {
            if (AutoRun) return;
            AutoRun = true;
            Step = AutoStep.ScheduleNextJob;
            OnAutoStart?.Invoke();
        }

        public void Stop()
        {
            AutoRun = false;
            Step = AutoStep.Idle;
            job = null;
        }

        // 주기적 스캔 호출: 챔버 공정 진행 및 로봇 상태 머신 전이
        public void Update()
        {
            if (!AutoRun) return;

            // 1. 모든 챔버의 독립 공정 타이머 갱신
            chamberMgr.TickAll(Constants.TimerInterval);

            // 2. 비상 정지 및 공압 인터록 검증
            if (io.Input(IOMap.Input.EMG) || !io.Input(IOMap.Input.MainAirPressure))
            {
                alarm.SetAlarm("비상정지(EMG) 또는 메인 공압 저하 감지!");
                Stop();
                return;
            }

            // 3. 로봇 반송 시퀀스 상태 머신
            ExecuteSequenceStep();
        }

        private void ExecuteSequenceStep()
        {
            // 스텝별 서보 모션, 실린더 전/후진, 진공 흡착 및 타임아웃 방어 로직 수행
        }
    }
}
```

---

## 4. 프로젝트 성과 및 기술적 의의

1. **산업용 표준 준수**: SEMI E10 설비 상태 모델을 도입하여 가동률, MTBF/MTTR 산출 기반 마련
2. **파이프라이닝 스케줄링**: 복수 챔버 동시 가공 및 비동기 반송을 통한 유휴 시간 최소화
3. **안전성(Interlock)**: 복동 실린더 양단 센서 교차 검증, 진공 센서 피드백, 메인 공압/EMG 즉시 정지 방어 로직 구현
4. **실시간 모니터링**: WinForms 기반 Mimic Panel 및 밀리초 단위 이벤트 로깅 시스템 완비
