---
layout: post
title: "[Game] 2D 스네이크(Snake) 게임 개발: 그리드 렌더링, 아이템 확률 및 반응형 컨트롤"
date: 2026-05-09
category: Game Development Study
permalink: /game/snake-game/
tags: [JavaScript, HTML5 Canvas, Game Dev, Web Audio API]
toc: true
---

HTML5 Canvas 기반으로 부드러운 그리드 렌더링, 3가지 특수 아이템 스폰 확률 시스템, 반응형 모바일 터치 패드 및 Web Audio API 사운드를 구현한 클래식 스네이크 게임입니다.

> 🕹️ **[👉 브라우저에서 직접 플레이하기](/games/snake-game/)** · 💻 **[GitHub 소스코드 보기](https://github.com/sungmin6610/sungmin6610.github.io/tree/master/games/snake-game)**

![Snake Game 플레이 화면](/assets/images/projects/snake_game_ui.png)

---

## 1. 게임 개요 및 핵심 기능

- **기술 스택**: `HTML5 Canvas`, `JavaScript (ES6+)`, `CSS3`
- **조작 방식**: 키보드 방향키(`↑`, `↓`, `←`, `→`), `W`, `A`, `S`, `D` / 모바일 가상 D-Pad 터치 버튼
- **핵심 특징**:
  - **그리드 기반 충돌 및 이동 엔진**: $20 \times 20$ 픽셀 타일 기반의 정밀한 좌표 제어 및 자가 충돌(Self-Collision) 판정
  - **가중치 기반 아이템 시스템**:
    - 🍎 **일반 사과 (70%)**: 점수 +1, 몸길이 +1
    - ⭐ **황금 사과 (20%)**: 점수 +3, 몸길이 +1 (고득점)
    - 🧪 **뚱뚱이 물약 (10%)**: 점수 +1, 몸길이 +2 (패널티 아이템)
  - **모바일 반응형 지원**: 모바일 화면 핀치줌 방지 및 가상 D-Pad 터치 조작 탑재
  - **파티클 FX & 사운드**: 아이템 획득 시 테마별 파티클 폭죽 효과 및 Web Audio 신스음 출력

---

## 2. 그리드 좌표계 및 꼬리 추적 알고리즘

뱀의 머리가 이동할 때마다 새로운 좌표를 `trail` 배열에 `push`하고, 현재 목표 길이(`tail`)를 초과하는 오래된 꼬리 좌표를 `shift`하여 부드러운 이동을 구현합니다.

```javascript
// 뱀 이동 및 꼬리 추적
snakeX += velocityX;
snakeY += velocityY;

// 벽 충돌 검사 (벽에 닿으면 게임 오버)
if (snakeX < 0 || snakeX >= tileCount || snakeY < 0 || snakeY >= tileCount) {
    gameOver();
    return;
}

// 꼬리 추적 배열 관리
trail.push({ x: snakeX, y: snakeY });
while (trail.length > tail) {
    trail.shift();
}

// 자가 충돌 검사 (머리가 자기 몸통과 닿았는지 확인)
for (let i = 0; i < trail.length - 1; i++) {
    if (trail[i].x === snakeX && trail[i].y === snakeY) {
        gameOver();
        return;
    }
}
```

---

## 3. 가중치 기반 아이템 스폰 시스템

아이템 생성 시 0~1 사이의 난수를 추출하여 정의된 확률에 따라 아이템의 종류와 색상을 동적으로 결정합니다.

```javascript
function spawnFood() {
    let valid = false;
    while (!valid) {
        foodX = Math.floor(Math.random() * tileCount);
        foodY = Math.floor(Math.random() * tileCount);

        // 뱀 몸통 위에 스폰되지 않도록 유효성 검사
        valid = !trail.some(segment => segment.x === foodX && segment.y === foodY);
    }

    // 아이템 종류 확률 결정
    const rand = Math.random();
    if (rand < 0.70) {
        foodType = 'normal';   // 70% 일반 사과
        foodColor = '#ff4757';
    } else if (rand < 0.90) {
        foodType = 'golden';   // 20% 황금 사과
        foodColor = '#f1c40f';
    } else {
        foodType = 'potion';   // 10% 뚱뚱이 물약 (패널티)
        foodColor = '#9b59b6';
    }
}
```

---

## 4. 아이템 획득 인터랙션

```javascript
// 머리가 음식 위치와 일치하는 경우
if (snakeX === foodX && snakeY === foodY) {
    if (foodType === 'normal') {
        score += 1;
        tail += 1;
        playSound('eat_normal');
    } else if (foodType === 'golden') {
        score += 3;
        tail += 1;
        playSound('eat_golden');
    } else if (foodType === 'potion') {
        score += 1;
        tail += 2; // 패널티: 몸길이가 2칸 증가
        playSound('eat_potion');
    }

    spawnParticles(foodX * gridSize + gridSize / 2, foodY * gridSize + gridSize / 2, foodColor);
    spawnFood();
}
```
