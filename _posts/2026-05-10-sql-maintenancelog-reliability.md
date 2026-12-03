---
layout: post
title: "[SQL] 설비 유지보수 로그(MaintenanceLog) 설계 및 예방보전/고장 이력 데이터 분석"
date: 2026-05-10
category: Semiconductor Data Management
permalink: /semiconductor/sql-maintenancelog-reliability/
tags: [SQL, Semiconductor, Maintenance, PM/BM]
toc: true
---

# 1. 반도체 설비 유지보수 데이터 관리의 중요성

반도체 양산 라인은 24시간 연속 가동되므로, 비계획 가동 정지(Unscheduled Downtime)를 방지하기 위해 **정기 예방점검(PM: Preventive Maintenance)**과 **고장 조치(BM: Breakdown Maintenance)** 기록을 데이터베이스로 정밀하게 추적 관리해야 합니다.

---

# 2. 유지보수 테이블 스키마 설계 (`반도체장비데이터관리_08 MaintenanceLog 추가하기.sql`)

```sql
USE semicon_equipDB;

-- 유지보수 이력 로그 테이블 생성
CREATE TABLE MaintenanceLog (
    maint_id INT PRIMARY KEY,
    equipment_id INT NOT NULL,
    engineer_name VARCHAR(50) NOT NULL,
    maintenance_type VARCHAR(20) NOT NULL, -- '정기점검', '긴급수리', '부품교체'
    maintenance_date DATE NOT NULL,
    cost INT DEFAULT 0,
    description TEXT,
    FOREIGN KEY (equipment_id) REFERENCES Equipment(equipment_id)
);
```

---

# 3. 설비 신뢰성 및 유지보수 분석 쿼리 (`반도체장비데이터관리_08 MaintenanceLog+Equipment.sql`)

### 3.1 특정 유지보수 유형 필터링
```sql
-- 정기점검(PM) 이력에 대해 정비일자, 장비 모델명, 담당 엔지니어 조회
SELECT m.maintenance_date, 
       e.model_name, 
       m.engineer_name, 
       m.description
FROM MaintenanceLog AS m
JOIN Equipment AS e ON m.equipment_id = e.equipment_id
WHERE m.maintenance_type = '정기점검'
ORDER BY m.maintenance_date DESC;
```

---

### 3.2 엔지니어별 작업 부하(Workload) 및 정비 건수 집계
```sql
-- 엔지니어별 담당 유지보수 건수 및 2건 이상 수행한 엔지니어 추출
SELECT engineer_name, 
       COUNT(*) AS total_tasks,
       SUM(cost) AS total_maintenance_cost
FROM MaintenanceLog
GROUP BY engineer_name
HAVING COUNT(*) >= 2
ORDER BY total_tasks DESC;
```

---

### 3.3 장비별 최근 정비 일자 및 고장 취약 설비 추적
각 장비가 마지막으로 정비를 받은 시점을 추적하여 차기 예방점검 주기를 산출합니다.

```sql
-- 1. 장비 모델별 누적 정비 건수와 가장 최근 유지보수 일자(MAX) 조회
SELECT e.model_name, 
       COUNT(m.maint_id) AS total_repairs,
       MAX(m.maintenance_date) AS last_maintenance_date
FROM Equipment AS e
LEFT JOIN MaintenanceLog AS m ON e.equipment_id = m.equipment_id
GROUP BY e.model_name;

-- 2. 최근 6개월간 점검 이력이 없는 요주의 장비 검색
SELECT e.equipment_id, e.model_name, e.status
FROM Equipment AS e
LEFT JOIN MaintenanceLog AS m ON e.equipment_id = m.equipment_id
GROUP BY e.equipment_id, e.model_name, e.status
HAVING MAX(m.maintenance_date) < DATE_SUB(CURDATE(), INTERVAL 6 MONTH)
    OR MAX(m.maintenance_date) IS NULL;
```
