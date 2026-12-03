---
layout: post
title: "[Game] Canvas 기반 벽돌깨기(Brick Breaker) 게임 개발 및 물리 충돌 로직 구현"
date: 2026-05-09
category: Game Development Study
permalink: /game/brick-breaker/
tags: [JavaScript, HTML5 Canvas, Game Dev, Web Audio API]
toc: true
---

HTML5 Canvas와 순수 JavaScript(Vanilla JS)를 활용하여 물리 충돌, 다중 아이템, 파티클 이펙트 및 레이저 미사일 시스템을 탑재한 아케이드 벽돌깨기 게임입니다.

> 🕹️ **[👉 브라우저에서 직접 플레이하기](/games/brick-breaker/)** · 💻 **[GitHub 소스코드 보기](https://github.com/sungmin6610/sungmin6610.github.io/tree/master/games/brick-breaker)**

![Brick Breaker 게임 플레이 화면](/assets/images/projects/brick_breaker_ui.png)

---

## 1. 게임 개요 및 핵심 기능

- **기술 스택**: `HTML5 Canvas`, `JavaScript (ES6+)`, `CSS3`
- **조작 방식**: 키보드 좌/우 방향키(`←`, `→`) 또는 `A`, `D` / 스페이스바(`Space`)로 레이저 발사
- **핵심 특징**:
  - **정밀 물리 충돌 판정**: 패들 타격 위치에 따른 공의 반사각 동적 계산 ($dx = 8 \times \text{hitOffset}$)
  - **다양한 파워업 아이템**:
    - 📏 **패들 확장 (10초)**: 패들 가로 크기 2배(200px) 증가
    - 🔴 **멀티볼 (Multi-ball)**: 3개의 공으로 분열
    - 🔫 **레이저 캐논 (Laser)**: 벽돌을 관통 파괴하는 미사일 발사 기능 활성화
  - **화려한 시각/음향 효과**: 벽돌 파괴 시 파편 파티클 FX, Web Audio API를 활용한 신디사이저 사운드

---

## 2. 핵심 물리 충돌 및 반사각 알고리즘

### 2.1 패들 타격 위치 기반 반사각 조절
공이 패들의 중심에 맞으면 수직에 가깝게 튕겨 나가고, 가장자리에 맞을수록 예리한 각도로 튕겨 나가도록 구현하여 플레이어의 컨트롤 손맛을 극대화했습니다.

```javascript
// 패들과 공의 충돌 검사
if (
    ball.y + ball.radius >= paddleY &&
    ball.y - ball.radius <= paddleY + paddleHeight &&
    ball.x >= paddleX &&
    ball.x <= paddleX + paddleWidth
) {
    // 패들 중심(-1.0 ~ +1.0) 기준 상대 위치 계산
    let hitOffset = (ball.x - (paddleX + paddleWidth / 2)) / (paddleWidth / 2);
    hitOffset = Math.max(-1, Math.min(1, hitOffset)); // -1 ~ 1 사이로 클램핑

    // 반사 각도 및 속도 벡터 재계산
    ball.dx = hitOffset * 6.5;
    ball.dy = -Math.abs(ball.dy); // 무조건 위쪽으로 반사

    // 일정한 전체 속력 유지 (피타고라스 정규화)
    let currentSpeed = Math.sqrt(ball.dx * ball.dx + ball.dy * ball.dy);
    ball.dx = (ball.dx / currentSpeed) * baseSpeed;
    ball.dy = (ball.dy / currentSpeed) * baseSpeed;

    playSound('paddle');
}
```

---

## 3. 벽돌 충돌 및 아이템 드롭 시스템

벽돌과의 충돌 시 4방향 충돌 면을 판별하여 입사각에 맞게 반사시키고, 확률적으로 파워업 아이템을 생성합니다.

```javascript
// 벽돌 파괴 및 아이템 스폰
if (brick.status === 1) {
    if (
        ball.x + ball.radius > brick.x &&
        ball.x - ball.radius < brick.x + brickWidth &&
        ball.y + ball.radius > brick.y &&
        ball.y - ball.radius < brick.y + brickHeight
    ) {
        brick.status = 0; // 벽돌 파괴
        score += 10;
        spawnParticles(brick.x + brickWidth / 2, brick.y + brickHeight / 2, brick.color);
        playSound('brick');

        // 30% 확률로 파워업 아이템 드롭
        if (Math.random() < 0.3) {
            spawnItem(brick.x + brickWidth / 2, brick.y + brickHeight / 2);
        }
    }
}
```

---

## 4. Web Audio API 신디사이저 사운드

외부 mp3 파일 없이 브라우저 내장 오디오 오실레이터(Oscillator)로 레트로 8비트 사운드를 동적 합성합니다.

```javascript
function playSound(type) {
    if (!audioCtx) return;
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);

    if (type === 'brick') {
        osc.frequency.setValueAtTime(440, audioCtx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(880, audioCtx.currentTime + 0.1);
        gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
        gain.gain.linearRampToValueAtTime(0.01, audioCtx.currentTime + 0.1);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.1);
    }
}
```
