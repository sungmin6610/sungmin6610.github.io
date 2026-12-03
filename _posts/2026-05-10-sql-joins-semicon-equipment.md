---
layout: post
title: "[SQL] INNER JOIN과 LEFT OUTER JOIN을 활용한 반도체 장비-엔지니어-로그 관계형 데이터 분석"
date: 2026-05-10
category: Semiconductor Data Management
permalink: /semiconductor/sql-joins-equipment/
tags: [SQL, Semiconductor, JOIN]
toc: true
---

# 1. 관계형 조인(Relational Join)의 필요성

정규화된 RDBMS에서는 데이터가 여러 테이블(`Equipment`, `EquipmentUser`, `UsageLog`)로 분할되어 저장됩니다. 실제 반도체 공정 리포트를 작성할 때는 외래키(FK) 관계를 통해 테이블들을 결합(JOIN)하여 가독성 있는 정보를 추출해야 합니다.

---

# 2. INNER JOIN vs LEFT OUTER JOIN 비교 (`반도체장비데이터관리_07 SQL_INNER JOIN과 LEFT JOIN_semiconDB.sql`)

### 2.1 INNER JOIN: 사용 이력이 존재하는 데이터 매칭
양쪽 테이블 모두에 공통 키 값이 존재하는 행만 결과셋에 포함됩니다.

```sql
USE semicon_equipDB;

-- 1. 장비 사용 기록이 있는 사용자 이름과 사용 로그 번호 조회
SELECT u.name, l.log_id, l.use_date
FROM EquipmentUser AS u
INNER JOIN UsageLog AS l ON u.user_id = l.user_id;

-- 2. 실제 가동된 장비의 모델명과 로그 정보 매칭
SELECT e.model_name, l.log_id, l.use_date
FROM Equipment AS e
INNER JOIN UsageLog AS l ON e.equipment_id = l.equipment_id;
```

---

### 2.2 LEFT OUTER JOIN: 유휴(Idle) 설비 및 미사용 엔지니어 식별
좌측(기준) 테이블의 모든 데이터를 보존하고, 우측 테이블에 매칭되는 이력이 없으면 `NULL`을 채워 반환합니다.

```sql
-- 1. 모든 장비의 사용 이력 조회 (한 번도 사용되지 않은 장비 포함)
SELECT e.equipment_id, e.model_name, l.log_id, l.use_date
FROM Equipment AS e
LEFT JOIN UsageLog AS l ON e.equipment_id = l.equipment_id;

-- 2. [핵심 실무 쿼리] 단 한 번도 사용되지 않은 유휴(Idle) 장비만 추출
SELECT e.equipment_id, e.model_name, e.status
FROM Equipment AS e
LEFT JOIN UsageLog AS l ON e.equipment_id = l.equipment_id
WHERE l.log_id IS NULL;
```

---

# 3. 다중 테이블 조인 (3-Way JOIN) 및 복합 집계

사용자, 장비 마스터, 사용 로그 3개 테이블을 결합하여 엔지니어별 어떤 장비를 가동했는지 종합 리포트를 산출합니다.

```sql
-- 1. 엔지니어 이름, 사용 장비 모델명, 사용 일자 통합 조회
SELECT eu.name AS engineer_name, 
       e.model_name AS equipment_model, 
       u.use_date, 
       u.issue_report
FROM UsageLog AS u
INNER JOIN EquipmentUser AS eu ON u.user_id = eu.user_id
INNER JOIN Equipment AS e ON u.equipment_id = e.equipment_id;

-- 2. 장비 모델별 실가동 엔지니어 수 및 총 가동 횟수 집계
SELECT e.model_name, 
       COUNT(DISTINCT u.user_id) AS unique_engineers,
       COUNT(u.log_id) AS total_runs
FROM Equipment AS e
LEFT JOIN UsageLog AS u ON e.equipment_id = u.equipment_id
GROUP BY e.model_name;
```
