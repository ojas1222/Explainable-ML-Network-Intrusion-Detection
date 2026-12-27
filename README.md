# Explainable Machine Learning-Based Network Intrusion Detection System

An Explainable Machine Learning-Based Network Intrusion Detection System using the NSL-KDD dataset. The project compares five ML algorithms for binary and multi-class attack classification, investigates the impact of class imbalance on minority attack detection, and uses SHAP to explain predictions and analyse model misclassifications. It also features a real-time simulated network-monitoring dashboard that processes network traffic records, detects potential intrusions, displays attack classifications, and provides insights into suspicious activity.

## Overview

This project uses the **NSL-KDD dataset** to develop and evaluate machine learning models for network intrusion detection. It focuses on comparing classification algorithms, improving minority attack detection, and understanding why models misclassify specific network records through Explainable AI.

Two classification tasks are explored:

- **Binary Classification:** Normal vs Attack.
- **Multi-Class Classification:** Normal, DoS, Probe, R2L, and U2R.

## Machine Learning Algorithms

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

## Key Features

- Comparative evaluation using accuracy, precision, recall, F1-score, and confusion matrices.
- Class imbalance analysis with weighting and oversampling techniques.
- SHAP-based explanations of individual predictions and model misclassifications.
- Simulated network-monitoring dashboard for traffic classification, attack detection, and intrusion alerts.

## Technology Stack

Python · Pandas · NumPy · Scikit-learn · XGBoost · Imbalanced-learn · SHAP · Matplotlib · Seaborn · Streamlit

## Dataset

**NSL-KDD**

Contains 41 network connection features and labelled normal and attack records.

[Dataset Source – University of New Brunswick](https://www.unb.ca/cic/datasets/nsl.html)