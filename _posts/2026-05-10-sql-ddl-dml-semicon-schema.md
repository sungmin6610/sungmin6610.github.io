---
layout: post
title: "[SQL] 반도체 장비 DB 스키마 설계 및 DDL/DML 데이터 조작과 정규화 리팩토링"
date: 2026-05-10
category: Semiconductor Data Management
permalink: /semiconductor/sql-ddl-dml-schema/
tags: [SQL, Semiconductor, Database, DDL/DML]
toc: true
---

# 1. 반도체 장비 데이터베이스(SemiconDB) 개요

반도체 팹(FAB) 환경에서는 수많은 고가 제조 장비(CVD, Etcher, Track 등)의 상태와 사용 엔지니어, 작업 이력을 안정적으로 추적하기 위해 관계형 데이터베이스(RDBMS)를 기반으로 데이터 무결성을 유지해야 합니다.

---

# 2. 데이터 정의어(DDL) 및 초기 스키마 설계 (`semicon_equipDB_load.sql`)

### 2.1 테이블 구조
- **EquipmentUser (사용자/엔지니어)**: 사용자 식별자(PK), 이름, 부서, 연락처
- **Equipment (장비)**: 장비 식별자(PK), 모델명, 설치일자, 가동상태(`active`/`inactive`)
- **UsageLog (장비 사용 로그)**: 로그 식별자(PK), 외래키(FK: `user_id`, `equipment_id`), 사용일자, 이슈 리포트

```sql
CREATE DATABASE IF NOT EXISTS semicon_equipDB;
USE semicon_equipDB;

DROP TABLE IF EXISTS UsageLog;
DROP TABLE IF EXISTS EquipmentUser;
DROP TABLE IF EXISTS Equipment;

-- 1. 장비 사용자 테이블
CREATE TABLE EquipmentUser (
    user_id INT PRIMARY KEY,
    name VARCHAR(20) NOT NULL,
    department VARCHAR(20),
    contact VARCHAR(50)
);

-- 2. 장비 마스터 테이블
CREATE TABLE Equipment (
    equipment_id INT PRIMARY KEY,
    model_name VARCHAR(50) NOT NULL,
    install_date DATE,
    status VARCHAR(20) DEFAULT 'active'
);

-- 3. 장비 사용 기록 테이블 (외래키 제약조건 설정)
CREATE TABLE UsageLog (
    log_id INT PRIMARY KEY,
    user_id INT,
    equipment_id INT,
    use_date DATE NOT NULL,
    issue_report TEXT,
    FOREIGN KEY (user_id) REFERENCES EquipmentUser(user_id) ON DELETE CASCADE,
    FOREIGN KEY (equipment_id) REFERENCES Equipment(equipment_id) ON DELETE CASCADE
);
```

---

# 3. 데이터 조작어(DML) 실습 (`반도체장비데이터관리_07 SQL_DML_semiconDB.sql`)

`INSERT`, `UPDATE`, `DELETE` 구문을 통해 장비 상태 변경 및 로그 데이터를 안전하게 조작합니다.

```sql
-- 1. 신규 장비 등록 (INSERT)
INSERT INTO Equipment (equipment_id, model_name, install_date, status)
VALUES (106, 'CMP-P600', '2024-01-15', 'active');

-- 2. 장비 상태 갱신 (UPDATE)
-- 점검이 필요한 장비의 상태를 'maintenance'로 변경
UPDATE Equipment
SET status = 'maintenance'
WHERE equipment_id = 102;

-- 3. 특정 날짜 이전의 미사용 로그 정리 (DELETE)
DELETE FROM UsageLog
WHERE use_date < '2022-01-01' AND issue_report IS NULL;
```

---

# 4. 스키마 정규화 및 리팩토링 (`반도체장비데이터관리_08_2 Department 생성.sql`)

기존 `EquipmentUser`에 문자열로 저장되던 부서명(`department`)의 데이터 중복과 이상 현상(Anomaly)을 해결하기 위해, 제3정규형(3NF) 수준으로 `Department` 테이블을 분리하고 외래키를 연결했습니다.

```sql
-- 1. Department 부서 테이블 생성
CREATE TABLE Department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL UNIQUE,
    manager_name VARCHAR(50),
    office_location VARCHAR(50)
);

-- 부서 마스터 데이터 삽입
INSERT INTO Department VALUES 
(1, '제조팀', '김부장', 'A동 2층'),
(2, '품질팀', '이과장', 'B동 1층'),
(3, '연구팀', '박차장', 'A동 1층'),
(4, '개발팀', '최팀장', '연구동 3층'),
(5, '생산기술팀', '송팀장', '연구동 3층');

-- 2. EquipmentUser에 dept_id 추가 및 데이터 마이그레이션
ALTER TABLE EquipmentUser ADD dept_id INT;

-- 기존 부서명을 기준으로 dept_id 일괄 매핑
UPDATE EquipmentUser eu
JOIN Department d ON eu.department = d.dept_name
SET eu.dept_id = d.dept_id;

-- 3. 제약조건 추가 및 기존 컬럼 제거
ALTER TABLE EquipmentUser MODIFY dept_id INT NOT NULL;

ALTER TABLE EquipmentUser
ADD CONSTRAINT fk_employee_department
FOREIGN KEY (dept_id) REFERENCES Department(dept_id);

ALTER TABLE EquipmentUser DROP COLUMN department;
```
