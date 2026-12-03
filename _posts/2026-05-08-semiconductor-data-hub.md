---
layout: post
title: "Semiconductor Equipment Data Management: 전체 기록"
date: 2026-05-08
permalink: /semiconductor-hub/
tags: [Semiconductor, SQL, Study Hub]
---

## 🏭 반도체 장비 데이터 관리 및 SQL 분석 로드맵
이 페이지는 반도체 제조 장비(Etch, CVD, Clean, Inspection) 마스터 데이터, 엔지니어 사용 이력, 설비 유지보수(PM/BM) 로그 및 공정 센서 시계열 데이터를 관리하기 위한 SQL 데이터베이스 설계와 분석 기록을 모아둔 통합 허브 페이지입니다.

---

### 1. 스키마 설계 및 데이터 조작 (DDL & DML)
* [[SQL] 반도체 장비 DB 스키마 설계 및 DDL/DML 데이터 조작과 정규화 리팩토링]({% post_url 2026-05-10-sql-ddl-dml-semicon-schema %})
  - 기본키(PK), 외래키(FK), `NOT NULL`, `CHECK` 무결성 제약조건
  - 장비(`Equipment`), 사용자(`EquipmentUser`), 사용 로그(`UsageLog`) 테이블 정의 DDL
  - 데이터 조작어(`INSERT`, `UPDATE`, `DELETE`)를 통한 장비 상태 관리
  - 부서(`Department`) 테이블 분리 및 제3정규형(3NF) 스키마 리팩토링

---

### 2. 데이터 집계 및 통계 요약 (GROUP BY & Aggregation)
* [[SQL] GROUP BY와 집계 함수 및 HAVING 절을 활용한 설비/공정 통계 분석]({% post_url 2026-05-10-sql-groupby-aggregation-semicon %})
  - 5대 집계 함수(`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`)
  - `GROUP BY` 절을 활용한 장비별/사용자별 가동 건수 집계
  - `WHERE` (행 사전 필터링) vs `HAVING` (그룹 사후 필터링) 동작 메커니즘 분석
  - 다빈도 사용 설비 및 활성 엔지니어 추출 쿼리

---

### 3. 관계형 조인 및 유휴 설비 분석 (JOIN Queries)
* [[SQL] INNER JOIN과 LEFT OUTER JOIN을 활용한 반도체 장비-엔지니어-로그 관계형 데이터 분석]({% post_url 2026-05-10-sql-joins-semicon-equipment %})
  - `INNER JOIN`: 실제 사용 이력이 존재하는 유효 가동 데이터 매칭
  - `LEFT OUTER JOIN`: 미가동/유휴(Idle) 장비 및 미사용 사용자 식별 (`IS NULL` 패턴)
  - 엔지니어 + 장비 마스터 + 사용 로그 3개 테이블 다중 조인(3-Way JOIN) 및 복합 통계

---

### 4. 설비 유지보수 및 신뢰성 지표 관리 (Maintenance & Reliability)
* [[SQL] 설비 유지보수 로그(MaintenanceLog) 설계 및 예방보전/고장 이력 데이터 분석]({% post_url 2026-05-10-sql-maintenancelog-reliability %})
  - 정기 예방점검(PM: Preventive Maintenance) 및 긴급 고장수리(BM) 로그 테이블 설계
  - 엔지니어별 유지보수 처리 건수 및 워크로드(Workload) 분석
  - 장비 모델별 고장 빈도 집계 및 최근 정비 일자(`MAX(maintenance_date)`) 추적

---

### 5. 공정 센서 시계열 데이터 및 이상 탐지 (Sensor Data & FDC)
* [[SQL] 반도체 제조 공정 센서(Sensor) 시계열 데이터 모델링 및 이상 탐지(FDC) 분석]({% post_url 2026-05-10-sql-process-sensor-data-analysis %})
  - 4대 공정(CVD, Etch, Clean, Inspection) 및 Lot-RunHistory-Sensor 관계형 아키텍처
  - 챔버 압력, 온도, RF 파워 등 초/분 단위 시계열 데이터 적재
  - 정상 허용 범위(`normal_min`, `normal_max`) 이탈 센서 이상 탐지(FDC: Fault Detection and Classification) 쿼리
