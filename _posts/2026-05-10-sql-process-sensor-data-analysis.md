---
layout: post
title: "[SQL] 반도체 제조 공정 센서(Sensor) 시계열 데이터 모델링 및 이상 탐지(FDC) 분석"
date: 2026-05-10
category: Semiconductor Data Management
permalink: /semiconductor/sql-process-sensor-data/
tags: [SQL, Semiconductor, FDC, Sensor Data]
toc: true
---

# 1. 반도체 공정 센서 데이터(Process Sensor DB) 개요

반도체 웨이퍼 가공 공정(CVD 증착, 식각, 세정, 검사)에서는 미세한 챔버 환경 변화가 칩의 수율(Yield)을 결정합니다. 공정 중 초/밀리초 단위로 수집되는 센서 시계열 데이터와 Lot, 장비 이력을 통합 관계형 모델로 구축하여 분석합니다.

---

# 2. 공정 센서 DB 아키텍처 (`공정데이터실습_01_Process Sensor Data Load.sql`)

```
ProcessStep (공정 스텝: 증착, 식각, 세정, 검사)
Lot (생산 단위: 로트 ID, 품목, 웨이퍼 수량 25매, 상태)
Equipment (장비 마스터: CVD-B200, ETCH-A100, CLEAN-D300, INSPECT-E500)
RunHistory (실제 공정 실행 이력: 착공 시각, 완료 시각, 런 상태)
Sensor (센서 정의: 온도, 챔버 압력, RF 파워, 정상 최소치/최대치)
SensorData (시계열 센서 측정값 로그)
```

### 2.1 스키마 DDL
```sql
CREATE DATABASE IF NOT EXISTS ProcessSensorDB;
USE ProcessSensorDB;

-- 1. 공정 스텝 마스터
CREATE TABLE ProcessStep (
    step_id INT PRIMARY KEY,
    step_name VARCHAR(50) NOT NULL,
    process_group VARCHAR(50) NOT NULL
);

-- 2. 생산 로트 (Lot)
CREATE TABLE Lot (
    lot_id VARCHAR(10) PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    wafer_qty INT NOT NULL,
    lot_status VARCHAR(20) NOT NULL
);

-- 3. 장비 마스터
CREATE TABLE Equipment (
    equipment_id INT PRIMARY KEY,
    model_name VARCHAR(50) NOT NULL,
    equipment_type VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL
);

-- 4. 공정 실행 런 이력 (RunHistory)
CREATE TABLE RunHistory (
    run_id INT PRIMARY KEY,
    lot_id VARCHAR(10) NOT NULL,
    equipment_id INT NOT NULL,
    step_id INT NOT NULL,
    start_time DATETIME NOT NULL,
    end_time DATETIME NOT NULL,
    run_status VARCHAR(20) NOT NULL,
    FOREIGN KEY (lot_id) REFERENCES Lot(lot_id),
    FOREIGN KEY (equipment_id) REFERENCES Equipment(equipment_id),
    FOREIGN KEY (step_id) REFERENCES ProcessStep(step_id)
);

-- 5. 센서 마스터 (정상 허용 범위 정의)
CREATE TABLE Sensor (
    sensor_id INT PRIMARY KEY,
    equipment_id INT NOT NULL,
    sensor_name VARCHAR(50) NOT NULL,
    unit VARCHAR(20) NOT NULL,
    normal_min DECIMAL(10,2) NOT NULL,
    normal_max DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (equipment_id) REFERENCES Equipment(equipment_id)
);

-- 6. 센서 시계열 측정값 (SensorData)
CREATE TABLE SensorData (
    data_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    run_id INT NOT NULL,
    sensor_id INT NOT NULL,
    measure_time DATETIME NOT NULL,
    sensor_value DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (run_id) REFERENCES RunHistory(run_id),
    FOREIGN KEY (sensor_id) REFERENCES Sensor(sensor_id)
);
```

---

# 3. 공정 센서 데이터 분석 및 이상 탐지(FDC) 쿼리

### 3.1 공정별 가동 런타임(Runtime) 및 진행 상태 집계
```sql
-- 각 Lot 및 스텝별 공정 소요 시간(분) 계산
SELECT r.run_id,
       l.lot_id,
       l.product_name,
       p.step_name,
       e.model_name,
       TIMESTAMPDIFF(MINUTE, r.start_time, r.end_time) AS duration_minutes,
       r.run_status
FROM RunHistory AS r
JOIN Lot AS l ON r.lot_id = l.lot_id
JOIN ProcessStep AS p ON r.step_id = p.step_id
JOIN Equipment AS e ON r.equipment_id = e.equipment_id;
```

---

### 3.2 이상 센서 감지 (FDC: Fault Detection and Classification)
센서의 실측값이 기준 정상 범위(`normal_min` 미만 또는 `normal_max` 초과)를 벗어난 이상(Anomaly) 이벤트를 탐지합니다.

```sql
-- 정상 범위를 벗어난 이상 센서 측정치 및 해당 Lot/장비 추적
SELECT sd.measure_time,
       l.lot_id,
       e.model_name AS equipment_model,
       s.sensor_name,
       sd.sensor_value AS measured_val,
       s.normal_min,
       s.normal_max,
       s.unit,
       CASE 
           WHEN sd.sensor_value > s.normal_max THEN 'HIGH_ALARM'
           WHEN sd.sensor_value < s.normal_min THEN 'LOW_ALARM'
       END AS alarm_type
FROM SensorData AS sd
JOIN Sensor AS s ON sd.sensor_id = s.sensor_id
JOIN RunHistory AS r ON sd.run_id = r.run_id
JOIN Equipment AS e ON r.equipment_id = e.equipment_id
JOIN Lot AS l ON r.lot_id = l.lot_id
WHERE sd.sensor_value < s.normal_min 
   OR sd.sensor_value > s.normal_max
ORDER BY sd.measure_time DESC;
```

---

### 3.3 챔버 센서별 평균, 최소/최대 통계치 요약
```sql
-- 런(Run) 단위 센서 측정값 통계 분석
SELECT r.run_id,
       l.lot_id,
       s.sensor_name,
       ROUND(AVG(sd.sensor_value), 2) AS avg_value,
       MIN(sd.sensor_value) AS min_value,
       MAX(sd.sensor_value) AS max_value,
       s.unit
FROM SensorData AS sd
JOIN Sensor AS s ON sd.sensor_id = s.sensor_id
JOIN RunHistory AS r ON sd.run_id = r.run_id
JOIN Lot AS l ON r.lot_id = l.lot_id
GROUP BY r.run_id, l.lot_id, s.sensor_name, s.unit;
```
