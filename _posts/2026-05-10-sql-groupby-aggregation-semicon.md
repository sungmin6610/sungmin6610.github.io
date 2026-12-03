---
layout: post
title: "[SQL] GROUP BY와 집계 함수 및 HAVING 절을 활용한 설비/공정 통계 분석"
date: 2026-05-10
category: Semiconductor Data Management
permalink: /semiconductor/sql-groupby-aggregation/
tags: [SQL, Semiconductor, Aggregation]
toc: true
---

# 1. SQL 집계 함수(Aggregate Functions) 핵심 개념

집계 함수는 테이블 내 여러 행의 데이터를 그룹화하여 단일 요약 값을 산출합니다.

| 함수 | 설명 |
| :--- | :--- |
| `COUNT()` | 행의 개수 산출 (`NULL` 제외 또는 `*`로 전체 행 카운트) |
| `SUM()` | 숫자형 컬럼의 총합 계산 |
| `AVG()` | 숫자형 컬럼의 평균값 계산 |
| `MIN()` / `MAX()` | 컬럼의 최솟값 / 최댓값 산출 (날짜, 문자열도 가능) |

---

# 2. GROUP BY 그룹화 원리 (`반도체장비데이터관리_04 SQL_GROUP BY_semiconDB.sql`)

`GROUP BY` 절은 지정한 컬럼의 고유한 값별로 레코드를 묶어 부분 집계를 수행합니다.

```sql
USE semicon_equipDB;

-- 1. 장비별 총 사용 로그 건수 집계
SELECT equipment_id, COUNT(*) AS total_usage_count
FROM UsageLog
GROUP BY equipment_id;

-- 2. 사용자별 장비 사용 횟수 집계
SELECT user_id, COUNT(*) AS user_usage_count
FROM UsageLog
GROUP BY user_id;

-- 3. 장비별 최초 사용일과 최근 사용일 조회
SELECT equipment_id, 
       MIN(use_date) AS first_used, 
       MAX(use_date) AS last_used
FROM UsageLog
GROUP BY equipment_id;
```

---

# 3. WHERE 절 vs HAVING 절 필터링 메커니즘

- **`WHERE` 절**: 그룹화(GROUP BY)가 일어나기 **전**에 개별 행(Row)을 필터링합니다. (집계 함수 사용 불가)
- **`HAVING` 절**: 그룹화 및 집계가 완료된 **후**에 그룹 요약 결과를 필터링합니다. (집계 함수 조건식 사용)

```sql
-- [실습 1] 2023년 이후 사용 기록 중, 총 사용 횟수가 2회 이상인 장비만 추출
SELECT equipment_id, COUNT(*) AS usage_count
FROM UsageLog
WHERE use_date >= '2023-01-01'  -- 1. 개별 행 필터링
GROUP BY equipment_id           -- 2. 장비별 그룹화
HAVING COUNT(*) >= 2;           -- 3. 집계 결과 필터링
```

```sql
-- [실습 2] 유지보수 및 사용 이력이 가장 많은 상위 설비 추출
SELECT equipment_id, COUNT(*) AS log_count
FROM UsageLog
GROUP BY equipment_id
HAVING COUNT(*) >= 3
ORDER BY log_count DESC;
```
