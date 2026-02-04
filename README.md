# Fraud Detection Using Machine Learning

##  Project Overview
This project focuses on detecting fraudulent financial transactions using machine learning techniques.  
A Random Forest classifier was trained on a large-scale, highly imbalanced dataset containing over **6.3 million transactions** to identify fraud with high precision and recall.

---

##  Dataset Description
- Total records: 6,362,620
- Target variable: 'isFraud'
  - 0 → Non-Fraud
  - 1 → Fraud
- Key features:
  - Transaction amount
  - Account balances (origin & destination)
  - Transaction type
  - Transaction time step

---

##  Key Challenges
- Extreme class imbalance (fraud ≈ 0.13%)
- High risk of misleading accuracy
- Need for business-aligned evaluation metrics

---

##  Exploratory Data Analysis
- Fraud transactions occur almost exclusively in **TRANSFER** and **CASH_OUT** transaction types
- Balance-related features show strong patterns in fraudulent behavior

---

##  Feature Engineering
- Removed non-informative identifier columns (`nameOrig`, `nameDest`)
- One-hot encoded categorical transaction types
- Preserved class imbalance using stratified train-test split

---

##  Model Used
- **Random Forest Classifier**
- Chosen for robustness, ability to capture non-linear patterns, and effectiveness on imbalanced data

---

##  Model Evaluation
Evaluation was done using metrics suitable for imbalanced datasets:

- **Precision (Fraud)**: 98%
- **Recall (Fraud)**: 78%
