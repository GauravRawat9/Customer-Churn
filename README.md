# Customer-Churn-Prediction
🚀 Project Overview

This project focuses on predicting customer churn using advanced machine learning techniques on the Kaggle Playground Series S6E3 dataset.

The goal is to build a high-performance classification model that predicts whether a customer will churn, using both traditional ensemble methods and gradient boosting techniques.

📂 Dataset

Source: Kaggle Playground Series S6E3

Target Variable: Churn (Binary Classification)

Evaluation Metric: ROC-AUC

🔎 Exploratory Data Analysis

Checked missing values

Analyzed class imbalance

Reviewed statistical summaries

Examined categorical vs numerical feature distributions

🧠 Feature Engineering

Significant feature engineering was applied to enhance predictive power:

Tenure Intelligence

tenure_group (bucketed tenure)

early_risk flag (≤ 6 months)

mid_tenure flag (6–24 months)

loyalty_score (log-transformed tenure)

new_customer flag

Spending Intelligence

avg_monthly_spend

Derived behavioral spending patterns

Contract Intelligence

is_long_contract flag

Service Intelligence

num_services (count of active services)

These engineered features significantly improved model generalization.

🌲 Model 1: Random Forest

500 estimators

Max depth = 10

Min samples split = 10

Class weight = balanced

Stratified train-validation split

Evaluation:

Training Accuracy

Validation Accuracy

Classification Report

ROC-AUC Score

Feature importance visualization included.

🚀 Model 2: CatBoost (Advanced)

CatBoost was used due to its superior handling of categorical features.

Configuration:

5000 iterations

Learning rate = 0.03

Depth = 6–7

L2 regularization = 7

Bayesian bootstrap

GPU enabled training

Early stopping (400 rounds)

5-Fold Stratified Cross Validation

Advanced Techniques:

Out-of-Fold (OOF) predictions

Cross-validated ROC-AUC

Full dataset final model training

ROC Curve comparison (CV vs Final Model)

📈 Model Performance

Strong ROC-AUC performance

Minimal CV vs Full Train AUC gap

Stable probability distribution

Well-calibrated churn predictions

📦 Submission

Generated probability-based submission

Ensured feature alignment

Exported submission.csv for Kaggle evaluation

🛠 Tech Stack

Python

Pandas / NumPy

Scikit-Learn

CatBoost (GPU)

Matplotlib

Stratified K-Fold Cross Validation

🎯 Key Learnings

Importance of feature engineering in churn modeling

Handling categorical variables efficiently

Preventing data leakage

Managing class imbalance

Cross-validation stability vs full training performance gap

GPU-accelerated gradient boosting for performance optimization

📌 Future Improvements

Hyperparameter tuning with Optuna

SHAP explainability analysis

Probability calibration

Ensemble stacking

Threshold optimization for business use-case
