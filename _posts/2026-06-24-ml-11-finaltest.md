---
layout: post
title: "[ML] 머신러닝 분류 모델 학습·검증 및 실시간 추론 파이프라인 템플릿"
date: 2026-06-24
category: Python Programming Study
permalink: /ml/11-finaltest/
tags: [Python, Machine Learning, Scikit-learn, RandomForest, Pipeline]
toc: true
---

불균형 데이터셋 환경에서 **Feature 선정 → 표준화 스케일링 → Stratified 분할 → RandomForest 학습 및 평가 → 모델/스케일러 직렬화(`joblib`) → 실시간 추론 함수**까지 일관된 흐름으로 재사용할 수 있도록 구성한 분류 모델 파이프라인 템플릿입니다.

## 1. 파이프라인 구성 단계

1. **데이터 로드 및 핵심 Feature 선정**: 전체 컬럼 중 예측력이 높은 핵심 Feature를 선택하고 타깃 레이블을 분리합니다.
2. **전처리 및 계층적 분할 (`Stratified Split`)**: `StandardScaler`로 피처 스케일을 정규화하고, 클래스 비율 불균형으로 인한 평가 왜곡을 줄이기 위해 `stratify=y` 옵션을 적용합니다.
3. **불균형 대응 학습 및 검증**: `RandomForestClassifier(class_weight='balanced')`로 소수 클래스 재현율과 `macro avg F1-score`를 개선하고, `classification_report`로 검증 성능을 확인합니다.
4. **아티팩트 저장 및 추론 함수화**: 학습된 모델(`best_model.pkl`)과 스케일러(`scaler.pkl`)를 함께 저장하여, 추론 시 학습 때와 동일한 변환 기준(`scaler.transform`, 절대 `fit_transform` 재호출 금지)을 보장합니다.

## 2. 학습·검증 및 추론 코드 템플릿

```python
import joblib
import numpy as np
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

# =================================================================
# [1단계] 데이터 로드 및 핵심 Feature 선택
# =================================================================
train_df = pd.read_csv("./data/train.csv")

# 도메인/EDA 결과에 따라 실제 컬럼명으로 교체하여 사용
selected_features = ["feature_1", "feature_2", "feature_3", "feature_4", "feature_5"]
target_column = "target"

X = train_df[selected_features]
y = train_df[target_column]

# 학습/검증 분할을 먼저 수행하여 데이터 누수(Data Leakage) 방지
X_train, X_val, y_train, y_val = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# Train 세트 기준으로만 fit 수행 후 Validation에 transform 적용
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_val_scaled = scaler.transform(X_val)

# =================================================================
# [2단계] 모델 학습, 검증 및 아티팩트 저장
# =================================================================
model = RandomForestClassifier(
    n_estimators=100,
    max_depth=10,
    class_weight="balanced",
    random_state=42,
)
model.fit(X_train_scaled, y_train)

val_preds = model.predict(X_val_scaled)
print("[Validation Classification Report]")
print(classification_report(y_val, val_preds))

joblib.dump(model, "best_model.pkl")
joblib.dump(scaler, "scaler.pkl")


# =================================================================
# [3단계] 신규 테스트 데이터 실시간 추론 함수
# =================================================================
def run_realtime_inference(test_data_path: str):
    """저장된 스케일러와 모델을 로드해 신규 테스트 데이터의 예측값을 반환합니다."""
    loaded_scaler = joblib.load("scaler.pkl")
    loaded_model = joblib.load("best_model.pkl")

    test_df = pd.read_csv(test_data_path)
    X_test = test_df[selected_features]
    X_test_scaled = loaded_scaler.transform(X_test)

    predictions = loaded_model.predict(X_test_scaled)
    print(f"예측 완료 ({test_data_path}): 총 {len(predictions)}건")
    return predictions
```

## 3. 실무 적용 시 핵심 체크포인트

- **데이터 누수(Data Leakage) 방지**: 전체 데이터에 `fit_transform()`을 먼저 적용하면 검증 세트의 평균/표준편차 정보가 학습에 섞이므로, 반드시 `train_test_split` 이후 학습 세트(`X_train`)에서만 `fit`을 수행해야 합니다.
- **스케일러 동기화**: 추론 환경에서도 학습 당시 저장한 `scaler.pkl`의 `transform()`만 호출해야 피처 분포 일관성이 유지됩니다.
