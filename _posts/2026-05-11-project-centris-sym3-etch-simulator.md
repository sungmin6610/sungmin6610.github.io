---
layout: post
title: "[Project] Applied Materials Centris Sym3 Etch 장비 데이터 시뮬레이터 및 실시간 HMI 대시보드"
date: 2026-05-11
category: Semiconductor Data Management
permalink: /projects/centris-sym3-etch/
tags: [Semiconductor, Etch, HMI, JavaScript, Chart.js, SVG, Simulation]
toc: true
---

> **반도체 첨단 공정(FinFET / GAA / 3D NAND) 고종횡비 식각 장비 데이터 시뮬레이터 & HMI 대시보드**  
> **개발자**: 반도체 장비소프트웨어과 하이테크 송성민  
> **기술 스택**: `JavaScript (ES6+)`, `HTML5 Canvas & SVG`, `Chart.js`, `CSS3 (Industrial Cyberpunk HMI)`, `Web Audio API`

🕹️ **[👉 Centris Sym3 Etch 실시간 시뮬레이터 브라우저에서 바로 실행하기](/Centris_Sym3_Etch/)** · 💻 **[GitHub 소스코드 보기](https://github.com/sungmin6610/sungmin6610.github.io/tree/master/Centris_Sym3_Etch)**

---

## 📸 HMI 실시간 대시보드 화면

![Centris Sym3 Etch Simulator HMI Dashboard](/assets/images/projects/centris_sym3_etch_ui.png)

---

## 1. 프로젝트 기획 및 개발 배경

- **대상 장비**: Applied Materials Centris® Sym3® Etch (Conductor / Silicon Etch Chamber)
- **공정 역할**: FinFET, GAA(Gate-All-Around), 3D NAND Channel Hole 등 나노미터급 고종횡비(High Aspect Ratio, HAR) 구조 형성을 위한 유도결합 플라즈마(ICP) 이방성 식각 공정
- **개발 목적**:
  - 실제 반도체 양산 팹의 **핵심 공정 변수**(RF Source/Bias Power, Chamber Pressure, Cl₂/HBr/Ar/O₂ Gas Flow) 변화에 따른 물리적 식각 거동을 100Hz(10ms) 주기로 실시간 시뮬레이션
  - EPD(Endpoint Detection) 분광 신호 급감 및 이상 주입(Fault Injection) 시나리오를 모사하고, 공정 시계열 데이터를 `equipment_log.csv`로 자동 저장하여 데이터 분석(FDC/SPC/EDA) 파이프라인과 연계

---

## 2. 핵심 공정 변수 (Key Process Parameters) 상세 분석

반도체 건식 식각(Dry Etch) 공정의 품질과 수율을 결정짓는 핵심 제어 변수(Input)와 공정 결과 지표(Output)의 물리적 상관관계를 정의했습니다.

### 2.1 입력 제어 변수 (Input Control Parameters)

1. **RF Source Power (800 ~ 1000 W, 기본값: 900 W)**
   - **물리적 역할**: 상부 유도결합 코일(ICP)에 인가되어 공정 가스를 이온화하고 고밀도 플라즈마(Plasma Density) 및 화학적 라디칼(Radical)을 생성합니다.
   - **공정 영향**: Source Power가 증가할수록 반응성 라디칼 밀도가 높아져 **식각 속도(Etch Rate)가 선형적으로 증가**합니다.

2. **RF Bias Power (100 ~ 200 W, 기본값: 150 W)**
   - **물리적 역할**: 정전척(ESC/하부 전극)에 고주파 전압을 인가하여 플라즈마 시스(Sheath) 전위차를 형성하고, 양이온을 웨이퍼 표면으로 수직 가속합니다.
   - **공정 영향**: Bias Power가 증가할수록 이온 충격 에너지(Ion Bombardment Energy)가 강화되어 **이방성(Anisotropic) 수직 프로파일 형성**과 물리적 스퍼터링 속도가 향상됩니다.

3. **Chamber Pressure (10 ~ 30 mTorr, 기본값: 20.0 mTorr)**
   - **물리적 역할**: 공정 챔버 내부의 진공 압력을 조절하여 가스 분자의 평균 자유 행로(Mean Free Path, MFP)와 체류 시간(Residence Time)을 제어합니다.
   - **공정 영향**: 압력이 낮을수록 이온 산란이 줄어 수직성이 좋아지며, 기준 압력(20 mTorr)에서 벗어날수록 플라즈마 밀도 불균일로 인해 **웨이퍼 면내 식각 균일도(Uniformity)가 저하**됩니다.

4. **공정 반응 가스 유량 (Gas Flow)**
   - **Cl₂ Flow (80 ~ 150 sccm, 기본값: 120 sccm)**: 실리콘(Si) 및 폴리실리콘을 염화실리콘($\text{SiCl}_4$) 기체로 반응시켜 제거하는 주 식각 가스입니다. 유량이 부족하면 식각 정체 및 표면 거칠기(Roughness)가 발생합니다.
   - **HBr Flow (60 ~ 120 sccm, 기본값: 90 sccm)**: 식각 부산물로 브롬화물($\text{SiBr}_x$)을 형성하여 패턴 측벽에 얇은 보호막(Passivation Layer)을 증착, 측면 언더컷(Undercut)을 방지하고 높은 수직성을 확보합니다.
   - **Ar Flow (0 ~ 50 sccm, 기본값: 50 sccm in Strike)**: 비활성 가스로서 초기 플라즈마 방전 점화(Strike)를 돕고 물리적 충돌을 보조합니다.
   - **O₂ Flow (0 ~ 10 sccm)**: 측벽 산화 보호막을 강화하여 하부 산화막/마스크 대비 식각 선택비(Selectivity)를 향상시킵니다.

5. **Electrode / Wafer Temperature (40 ~ 80 ℃, 기본값: 65.0 ℃)**
   - **물리적 역할**: 정전척(ESC) 내부 헬륨(He) 백사이드 쿨링을 통해 웨이퍼 온도를 정밀 제어합니다.
   - **공정 영향**: 온도가 낮을수록 측벽 보호막이 안정적으로 유지되어 선택비와 이방성이 개선됩니다.

---

### 2.2 출력 품질 변수 (Output Quality Parameters)

| 출력 지표 | 단위 | 관리 기준 (Spec) | 물리적 의미 및 판정 로직 |
| :--- | :--- | :--- | :--- |
| **Etch Rate** | nm/min | 목표치 ± 5% | 1분당 깎여나가는 박막의 두께 (RF Source/Bias에 비례, Pressure에 반비례) |
| **Uniformity** | % | 95% 이상 (NORMAL) | 300mm 웨이퍼 전체 영역에서 식각 깊이의 균일성 (90~95%: WARNING, <90%: FAULT) |
| **Etch Depth** | nm | 목표 110.0 nm | 식각 시작 후 누적된 깊이 적분치 ($\sum \text{Etch Rate}/60 \times \Delta t$) |
| **OES Intensity** | a.u. | EPD 급감 (1000→100) | 광학 발광 분광 분석으로 반응 부산물 파장 강도를 감지하여 식각 종점 자동 판단 |
| **Selectivity** | ratio | 20 : 1 이상 (OK) | 목표 대상막(Si) 식각 속도 대비 하부 마스크막(SiO₂/SiN) 식각 속도 비율 |

---

## 3. 사전 설계 문서 체계 (7대 설계 명세서 요약)

본 프로젝트는 기획 단계부터 7종의 엔지니어링 설계 문서를 완벽히 수립한 후 개발되었습니다.

> 📄 **[📥 Centris Sym3 Etch 사전 설계 문서(PDF) 다운로드 및 열람](/assets/docs/Centris_Sym3_Etch_Design_Doc.pdf)**

- **[문서 1] 장비 기획서**: Applied Materials Centris Sym3 장비 사양 정의 및 5대 핵심 기능(파라미터 제어, 공정 시퀀스, 실시간 트렌드 차트, 품질 판정, CSV 로깅) 확립
- **[문서 2] 입출력 데이터 정의서**: 5대 입력 제어변수 및 5대 출력 품질지표 데이터 타입, 단위, UI 컨트롤(슬라이더/게이지/차트) 매핑
- **[문서 3] 정상/이상 시나리오 설계서**: 4대 공정 상태 전이 모델 (`NORMAL` ➔ `WARNING` ➔ `FAULT` ➔ `COMPLETE`)
- **[문서 4] UI 화면 설계서**: 최상단 글로벌 스테이터스 바, 좌측 SVG 챔버 미믹, 중앙 4스텝 레시피 테이블, 우측 실시간 SPC 트렌드 뷰, 하단 이벤트/알람 로거 5개 영역 HMI 레이아웃
- **[문서 5] 기능 명세서**: Start, Pause, Stop, Abort, Fault Injection, Save CSV, Reset 버튼 인터랙션 정의
- **[문서 6] 데이터 로그 설계서**: `equipment_log.csv` 10개 필드 스펙 및 이상치 판정 기준표 작성
- **[문서 7] 물리 모델 프롬프트**: 가우시안 노이즈($\mathcal{N}(0, \sigma^2)$) 결합 식각 물리 수식 도출

---

## 4. 물리 연산 엔진 수식 (Physics Engine Formula)

$$100\text{Hz}$$ 주기로 구동되는 시뮬레이터 내부 물리 계산 수식:

1. **식각 속도 (Etch Rate)**:
   $$\text{Etch Rate} (\text{nm/min}) = (\text{RF}_{\text{Source}} \times 0.4) + (\text{RF}_{\text{Bias}} \times 0.2) - (\text{Pressure} \times 0.5) + \text{Noise}$$

2. **식각 균일도 (Uniformity)**:
   $$\text{Uniformity} (\%) = 100 - |\text{Pressure} - 20| \times 0.5 - |\text{Cl}_2 - 120| \times 0.05 + \text{Noise}$$

3. **누적 식각 깊이 (Etch Depth)**:
   $$\text{Etch Depth}(t) = \text{Etch Depth}(t - \Delta t) + \left(\frac{\text{Etch Rate}}{60}\right) \times \Delta t$$

4. **광학 발광 분광 EPD (OES Intensity)**:
   - 박막 잔여 두께 도달 전: $\approx 1000\,\text{a.u.}$ 안정적 유지
   - 하부 계면 도달 시: $1000 \to 100\,\text{a.u.}$ 급감 감지 $\to$ 공정 완료(`COMPLETE`) 및 타이머 자동 정지

---

## 5. 4단계 공정 레시피 시퀀스 (Recipe Sequence)

```javascript
let RECIPE_STEPS = [
  { stepNum: 1, name: "Strike",     duration: 5,  rfSource: 300, rfBias: 50,  pressure: 30.0, cl2: 0,   hbr: 0,  ar: 50 },
  { stepNum: 2, name: "Break-thru", duration: 10, rfSource: 600, rfBias: 100, pressure: 25.0, cl2: 80,  hbr: 40, ar: 0  },
  { stepNum: 3, name: "Main Etch",  duration: 70, rfSource: 900, rfBias: 150, pressure: 20.0, cl2: 120, hbr: 90, ar: 0  },
  { stepNum: 4, name: "Over-Etch",  duration: 15, rfSource: 850, rfBias: 140, pressure: 22.0, cl2: 100, hbr: 80, ar: 0  }
];
```

1. **Step 1. Strike (5초)**: Ar 가스를 주입하고 낮은 RF 전력으로 플라즈마 방전을 안정적으로 점화
2. **Step 2. Break-through (10초)**: 웨이퍼 표면의 자연 산화막(Native Oxide)을 제거하여 균일한 본 식각 준비
3. **Step 3. Main Etch (70초)**: Cl₂/HBr 주 가스와 900W Source Power로 고속 고이방성 메인 식각 수행
4. **Step 4. Over-Etch (15초)**: 하부 막질 손상을 방지하면서 잔여물을 완벽히 제거하고 EPD 종점 검출

---

## 6. 프로젝트 성과 및 기술적 의의

1. **체계적인 사전 엔지니어링 설계**: 7종의 설계 문서를 수립하여 기획부터 물리 엔진, HMI UI까지 빈틈없는 개발 프로세스 확립
2. **$100\text{Hz}$ 초정밀 실시간 시뮬레이션**: $10,000$ 포인트 대용량 시계열 데이터를 렌더링하고 `equipment_log.csv`로 다운로드 가능
3. **EPD 종점 검출 & Fault Injection 재현**: 가스 유량 부족, RF 반사파 급증에 따른 상태 전이 및 알람 인터록 검증
4. **반도체 양산 HMI 표준 디자인**: AMAT Centris 스타일의 Dark Cyberpunk UI 사상과 Chart.js 실시간 듀얼 트렌드 차트 완비
