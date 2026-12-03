---
layout: post
title: "Game Development Study: 전체 기록"
date: 2026-05-09
permalink: /game-hub/
tags: [Game Dev, JavaScript, Study Hub]
---

## 🕹️ 인터랙티브 게임 개발 로드맵
이 페이지는 HTML5 Canvas, JavaScript 기반 2D 아케이드 게임 엔진 개발 및 Python 오픈 API 연동 게임의 제작과 물리/충돌 로직 연구 기록을 모아둔 통합 허브 페이지입니다.

---

### 1. HTML5 Canvas & JavaScript 2D 웹 게임
* [[Game] Canvas 기반 벽돌깨기(Brick Breaker) 게임 개발 및 물리 충돌 로직 구현]({% post_url 2026-05-09-game-brick-breaker %})
  - [👉 벽돌깨기 브라우저에서 바로 플레이하기](/games/brick-breaker/)
  - 패들 타격 위치에 따른 정밀 반사각 및 벡터 물리 연산
  - 패들 확장, 멀티볼(Multi-ball), 관통 레이저 캐논 및 파티클 FX 시스템

* [[Game] 2D 스네이크(Snake) 게임 개발: 그리드 렌더링, 아이템 확률 및 반응형 컨트롤]({% post_url 2026-05-09-game-snake-game %})
  - [👉 스네이크 게임 브라우저에서 바로 플레이하기](/games/snake-game/)
  - 20x20 타일 좌표계 기반 이동 및 큐(Queue) 꼬리 추적 알고리즘
  - 가중치 기반 아이템 확률(일반/황금 사과, 뚱뚱이 물약) 및 모바일 가상 D-Pad 지원

---

### 2. Python 기반 게임 & API 연동
* [Python 오픈 API를 활용한 끝말잇기 게임 만들기]({% post_url 2026-05-07-korean-word-game %})
  - 국립국어원 우리말샘 Open API 연동 및 JSON 응답 파싱
  - 환경변수 기반 인증키 관리 및 콘솔 끝말잇기 응답 구현

---

### 3. 게임 개발 핵심 기술 스택
- **Graphics & Rendering**: `HTML5 Canvas 2D Context`, `requestAnimationFrame` 60fps 렌더링 루프
- **Physics & Mathematics**: 벡터 연산, AABB 바운딩 박스 충돌 판정, 탄성 충돌 반사각 계산
- **Audio & FX**: `Web Audio API` (Oscillator / GainNode 8비트 사운드 합성), 파티클 이펙트 시스템
