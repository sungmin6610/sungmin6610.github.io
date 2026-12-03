---
layout: post
title: "C# Programming Study: 전체 기록"
date: 2026-05-08
permalink: /csharp-hub/
tags: [C#, Study Hub]
---

## 💻 C# 프로그래밍 학습 로드맵
이 페이지는 C# 언어 기초부터 객체 지향 프로그래밍(OOP), 윈도우 폼(WinForms) GUI, 그리고 산업용 자동화 제어 소프트웨어 프로젝트까지의 학습과 실습 기록을 모아둔 통합 허브 페이지입니다.

---

### 1. C# 기초 문법 및 제어 흐름
* [[C#] 기초 문법, 자료형 변환 및 제어 흐름(조건문/반복문) 정리]({% post_url 2026-05-08-csharp-basics-and-control-flow %})
  - 기본 자료형과 형변환(Casting, `int.Parse`, `unchecked`)
  - 조건문(`if-else`, `switch-case`) 및 중첩 조건문
  - 반복문(`for`, `while`, `break`, `continue`)과 콘솔 애니메이션(달팽이 이동 실습)

---

### 2. 객체 지향 프로그래밍 (OOP) 기초
* [[C#] 객체 지향 프로그래밍(OOP) 기초: 클래스, 메서드, 생성자 및 접근제한자]({% post_url 2026-05-08-csharp-oop-classes-methods %})
  - 클래스와 인스턴스화, 메서드 오버로딩(Method Overloading)
  - 5가지 접근 제한자(`public`, `private`, `protected`, `internal` 등)
  - 캡슐화 실습: `Box` 클래스 유효성 검사 및 Getter/Setter

---

### 3. 객체 지향 프로그래밍 (OOP) 심화
* [[C#] OOP 심화: 값 복사와 참조 복사, 재귀/메모화, 상속과 다형성(Polymorphism)]({% post_url 2026-05-08-csharp-advanced-oop-inheritance %})
  - 값 타입(Value Type) vs 참조 타입(Reference Type) 메모리 동작 원리
  - 재귀 알고리즘과 `Dictionary`를 활용한 피보나치 수열 메모이제이션(Memoization)
  - 클래스 상속(Inheritance), 생성자 체이닝(`base`), 다형성(Polymorphism)
  - 메서드 하이딩(`new`)과 가상 메서드 오버라이딩(`virtual`/`override`)

---

### 4. 데스크톱 GUI 프로그래밍 (Windows Forms)
* [[C#] Windows Forms GUI 프로그래밍 및 이벤트 기반 아키텍처]({% post_url 2026-05-08-csharp-winforms-gui %})
  - WinForms 생명주기 및 이벤트 기반(Event-Driven) 아키텍처
  - `MessageBox` 대화상자 제어 및 재시도 루프
  - 커스텀 폼 상속(`CustomForm : Form`) 및 모달(`ShowDialog`) / 모달리스(`Show`) 활용

---

### 5. 실습 & 응용 프로젝트 (Projects)
* [[C# Project] 객체 지향 설계를 적용한 매장 및 재고 관리 시스템(LM Stock System)]({% post_url 2026-05-08-csharp-oop-stock-management-project %})
  - 공통 베이스 클래스(`Person`) 기반 직원(`Employee`) 및 고객(`Customer`) 상속 모델링
  - 상품(`Product`) 및 협력사(`Partner_Company`) 재고 출납/구매/환불 도메인 캡슐화

* [[C# Project] 반도체 웨이퍼 이송 및 챔버 자동화 제어 소프트웨어(EtherCAT System)]({% post_url 2026-05-08-csharp-industrial-ethercat-wafer-automation %})
  - 반도체 장비 자동화 아키텍처 (`WaferManager`, `ChamberManager`, `RobotManager`, `AutoSequence`)
  - SEMI E10 표준 6대 설비 상태 추적 엔진 (`E10StateTracker`)
  - WinForms Mimic Panel 실시간 웨이퍼 반송 모니터링, 알람 배너 및 역할 기반 권한 관리(RBAC)

