---
layout: post
title: "[Project] Applied Materials Centris Sym3 Etch 장비 데이터 시뮬레이터 및 실시간 HMI 대시보드"
date: 2026-05-11
category: Semiconductor Data Management
permalink: /projects/centris-sym3-etch/
---

# ⚡ Applied Materials Centris® Sym3® Etch Chamber Simulator

> **반도체 첨단 공정(GAA / 3D NAND) 고종횡비 식각 장비 데이터 시뮬레이터 & HMI 대시보드**  
> 개발자: 반도체 장비소프트웨어과 송성민  
> 기술 스택: `JavaScript (ES6+)`, `HTML5 Canvas & SVG`, `Chart.js`, `CSS3 (Industrial Cyberpunk HMI)`, `Web Audio API`

🕹️ **[👉 Centris Sym3 Etch 실시간 시뮬레이터 브라우저에서 바로 실행하기](/Centris_Sym3_Etch/)**

---

# 📸 HMI 실시간 대시보드 화면

![Centris Sym3 Etch Simulator HMI Dashboard](/assets/images/projects/centris_sym3_etch_ui.png)

---

# 1. 프로젝트 기획 및 개발 배경

- **대상 장비**: Applied Materials Centris® Sym3® Etch (Conductor / Silicon Etch Chamber)
- **공정 역할**: FinFET, GAA(Gate-All-Around), 3D NAND Channel Hole 등 나노 단위 고종횡비(High Aspect Ratio) 구조 형성을 위한 유도결합 플라즈마(ICP) 이방성 식각 공정
- **개발 목적**:
  - 실제 반도체 양산 팹의 핵심 공정 변수(RF Source/Bias Power, Chamber Pressure, $\text{Cl}_2$/$\text{HBr}$/$\text{Ar}$/$\text{O}_2$ 가스 유량) 변화에 따른 물리적 식각 거동을 $100\text{Hz}$ 수준으로 실시간 시뮬레이션
  - EPD(Endpoint Detection) 분광 신호 급감 및 이상 시나리오(Fault Injection)를 모사하고, 설비 시계열 로그를 CSV로 저장하여 데이터 분석(FDC/EDA) 파이프라인과 연계

---

# 2. 사전 설계 문서 체계 (7대 설계 명세서)

본 프로젝트는 바이브코딩(Vibe Coding) 방법론에 기반하여 철저한 사전 설계 문서(7종)를 수립한 후 구현되었습니다.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      사전 설계 문서 체계 (7대 문서)                     │
├────────────────────────────────┬────────────────────────────────────────┤
│ [문서 1] 장비 기획서           │ AMAT Centris Sym3 하드웨어 및 5대 기능 │
│ [문서 2] 입출력 데이터 정의서  │ 5대 입력 제어변수 vs 5대 출력 품질지표 │
│ [문서 3] 정상/이상 시나리오    │ NORMAL, WARNING, FAULT, COMPLETE 전이  │
│ [문서 4] UI 화면 설계서        │ 4구역 HMI 레이아웃 및 챔버 미믹 구조   │
│ [문서 5] 기능 명세서           │ Start/Stop, Fault Injection, Save CSV  │
│ [문서 6] 데이터 로그 설계서    │ 시계열 로그 컬럼 규격 및 판정 기준     │
│ [문서 7] 물리 모델 및 프롬프트 │ 가우시안 노이즈 결합 물리 반응 수식   │
└────────────────────────────────┴────────────────────────────────────────┘
```

---

# 3. 입출력 데이터 규격 및 물리 연산 모델

### 3.1 공정 입출력 파라미터 규격

| 구분 | 파라미터명 | 단위 | 정상 범위 | 기본 설정값 | UI 컨트롤 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Input** | RF Source Power | $\text{W}$ | $800 \sim 1000$ | $900$ | 슬라이더 & 수치 입력 |
| **Input** | RF Bias Power | $\text{W}$ | $100 \sim 200$ | $150$ | 슬라이더 & 수치 입력 |
| **Input** | Chamber Pressure | $\text{mTorr}$ | $10 \sim 30$ | $20.0$ | 슬라이더 & 수치 입력 |
| **Input** | $\text{Cl}_2$ Gas Flow | $\text{sccm}$ | $80 \sim 150$ | $120$ | 슬라이더 & 수치 입력 |
| **Input** | $\text{HBr}$ Gas Flow | $\text{sccm}$ | $60 \sim 120$ | $90$ | 슬라이더 & 수치 입력 |
| **Output** | Etch Rate | $\text{nm/min}$ | 목표 $\pm 5\%$ | 실시간 계산 | 결과 카드 |
| **Output** | Etch Depth | $\text{nm}$ | $0 \sim 110$ | 실시간 적분 | 실시간 트렌드 차트 |
| **Output** | Uniformity | $\%$ | $\ge 95\%$ | 실시간 계산 | 게이지 차트 |
| **Output** | OES Intensity | $\text{a.u.}$ | EPD 급감 감지 | $1000 \to 100$ | 실시간 선형 차트 |
| **Output** | Selectivity | $\text{ratio}$ | $\ge 20$ | 실시간 계산 | 품질 판정 카드 (OK/NG) |

---

### 3.2 물리 연산 수식 (Physics Engine Formula)

실제 플라즈마 화학 반응과 물리적 스퍼터링 특성을 반영한 수식 엔진:

1. **식각 속도 (Etch Rate)**:
   $$\text{Etch Rate} (\text{nm/min}) = (\text{RF}_{\text{Source}} \times 0.4) + (\text{RF}_{\text{Bias}} \times 0.2) - (\text{Pressure} \times 0.5) + \mathcal{N}(0, \sigma^2)$$

2. **식각 균일도 (Uniformity)**:
   $$\text{Uniformity} (\%) = 100 - |\text{Pressure} - 20| \times 0.5 - |\text{Cl}_2 - 120| \times 0.05 + \mathcal{N}(0, \sigma^2)$$

3. **누적 식각 깊이 (Etch Depth)**:
   $$\text{Etch Depth}(t) = \text{Etch Depth}(t - \Delta t) + \left(\frac{\text{Etch Rate}}{60}\right) \times \Delta t$$

4. **광학 발광 분광 EPD (OES Intensity)**:
   - 박막 두께 $85\text{nm}$ 도달 전: $\approx 1000\,\text{a.u.}$ 안정적 유지
   - 하부 계면 노출(Endpoint): $100\,\text{a.u.}$ 부근으로 지수함수적 급감 ($\Delta \text{OES} \downarrow$) $\to$ 장비 자동 정지 및 `COMPLETE` 상태 전환

---

# 4. HMI 시스템 아키텍처 및 핵심 구현 코드

### 4.1 4단계 공정 레시피 시퀀스 (`RECIPE_STEPS`)
실제 양산 식각 장비의 표준 시퀀스를 4개 스텝으로 분할하여 레시피 테이블과 연동합니다.

```javascript
let RECIPE_STEPS = [
  { stepNum: 1, name: "Strike",     duration: 5,  rfSource: 300, rfBias: 50,  pressure: 30.0, cl2: 0,   hbr: 0,  ar: 50 },
  { stepNum: 2, name: "Break-thru", duration: 10, rfSource: 600, rfBias: 100, pressure: 25.0, cl2: 80,  hbr: 40, ar: 0  },
  { stepNum: 3, name: "Main Etch",  duration: 70, rfSource: 900, rfBias: 150, pressure: 20.0, cl2: 120, hbr: 90, ar: 0  },
  { stepNum: 4, name: "Over-Etch",  duration: 15, rfSource: 850, rfBias: 140, pressure: 22.0, cl2: 100, hbr: 80, ar: 0  }
];
```

---

### 4.2 물리 연산 및 이상 상태 판정 로직 (`app.js`)
```javascript
function calculatePhysics(inputs, dt) {
  // 가우시안 노이즈 생성
  const noise = (Math.random() - 0.5) * 0.8;
  
  // 1. Etch Rate 계산
  let etchRate = (inputs.rfSource * 0.4) + (inputs.rfBias * 0.2) - (inputs.pressure * 0.5) + noise;
  etchRate = Math.max(0, etchRate);

  // 2. Uniformity 계산
  let uniformity = 100.0 - Math.abs(inputs.pressure - 20.0) * 0.5 - Math.abs(inputs.cl2 - 120.0) * 0.05;
  uniformity = Math.max(0, Math.min(100, uniformity + noise * 0.2));

  // 3. 누적 식각 깊이 적분
  currentDepth += (etchRate / 60.0) * dt;

  // 4. OES EPD 신호 판정
  let oesIntensity = 1000.0 + noise * 15.0;
  if (currentDepth >= THIN_FILM_LIMIT) {
    // 박막 계면 도달 시 OES 급감
    const progress = (currentDepth - THIN_FILM_LIMIT) / (TARGET_DEPTH - THIN_FILM_LIMIT);
    oesIntensity = 1000.0 - Math.min(900.0, progress * 900.0) + noise * 5.0;
  }

  // 5. 실시간 상태 머신 판정 (NORMAL / WARNING / FAULT / COMPLETE)
  let status = "NORMAL";
  let result = "OK";

  if (isFaultInjected || uniformity < 90.0) {
    status = "FAULT";
    result = "NG";
  } else if (inputs.cl2 < 100 || uniformity < 95.0) {
    status = "WARNING";
    result = "OK";
  }

  if (currentDepth >= TARGET_DEPTH) {
    status = "COMPLETE";
  }

  return { etchRate, uniformity, currentDepth, oesIntensity, status, result };
}
```

---

### 4.3 SVG 챔버 미믹 & 플라즈마 애니메이션
- **가스 라인 밸브**: $\text{Cl}_2, \text{HBr}, \text{Ar}, \text{O}_2$ 가스 주입 유무에 따라 실시간 SVG 컬러 및 스트로크 펄스 구동
- **RF Source 코일 & ESC Bias**: RF 전력 인가에 따른 플라즈마 글로우(Plasma Glow) 강도 실시간 바인딩
- **터보 펌프(Turbo Pump)**: 챔버 배기 밸브 회전 애니메이션 연동

---

# 5. 프로젝트 성과 및 기술적 의의

1. **완벽한 사전 설계 기반 개발**: 7종의 엔지니어링 설계 문서를 바탕으로 기획부터 물리 엔진, HMI UI까지 체계적 완성
2. **$100\text{Hz}$ 고속 실시간 시뮬레이션**: $10,000$ 포인트 대용량 시계열 데이터를 지연 없이 렌더링하고 `equipment_log.csv`로 저장
3. **EPD 및 Fault Injection 검증**: 반도체 식각 공정의 핵심인 분광 종점 검출과 비정상 가스 저하 시나리오를 소프트웨어로 정밀 재현
4. **반도체 양산 HMI 표준 UI**: AMAT Centris 스타일의 Dark-Cyberpunk 디자인 사상과 SPC 실시간 차트 완비
