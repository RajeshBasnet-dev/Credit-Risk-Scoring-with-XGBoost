# Credit Risk Scoring & Financial Analytics Platform

An end-to-end Machine Learning application that predicts borrower credit risk, generates explainable risk scores, and provides financial analytics for lending decisions. The platform combines advanced data preprocessing, class imbalance handling, model optimization, and explainable AI to help financial institutions identify high-risk borrowers and reduce default exposure.

## Overview

Credit risk assessment is a critical challenge for banks, fintech companies, and lending institutions. Traditional rule-based approaches often fail to capture complex relationships within borrower data.

This project uses Machine Learning and Explainable AI (XAI) techniques to estimate the probability of loan default and generate transparent risk insights that support data-driven lending decisions.

## Key Features

### Risk Prediction Engine

* Predicts probability of serious delinquency within the next two years.
* Generates borrower risk scores from historical financial behavior.
* Supports real-time inference on new applicant data.

### Financial Analytics Dashboard

* Risk distribution analysis.
* Default rate monitoring.
* Borrower segmentation.
* Feature impact visualization.
* Portfolio-level risk assessment.

### Machine Learning Pipeline

* Automated data cleaning and preprocessing.
* Feature engineering for enhanced predictive performance.
* Class imbalance handling using SMOTE.
* Multiple model benchmarking and comparison.
* Hyperparameter optimization for improved accuracy.

### Explainable AI

* SHAP-based model interpretability.
* Individual borrower explanations.
* Feature importance analysis.
* Transparent risk assessment suitable for financial decision-making.

## Dataset

**Source:** Kaggle – Give Me Some Credit

Dataset contains approximately 150,000 historical borrower records with financial and behavioral attributes used to predict credit default risk.

### Target Variable

**SeriousDlqin2yrs**

* 0 = No serious delinquency
* 1 = Serious delinquency (90+ days past due)

### Data Challenges Addressed

* Missing values
* Outliers
* Highly imbalanced target classes
* Sentinel error values in delinquency features
* Feature scaling and normalization

## Technology Stack

### Machine Learning

* Python
* Scikit-Learn
* XGBoost
* Imbalanced-Learn (SMOTE)

### Data Analysis

* Pandas
* NumPy

### Visualization

* Matplotlib
* Seaborn
* SHAP

### Model Persistence

* Joblib

## Machine Learning Workflow

### 1. Exploratory Data Analysis (EDA)

* Class distribution analysis
* Missing value inspection
* Correlation analysis
* Feature distribution visualization
* Risk trend analysis

### 2. Data Preprocessing

* Missing value imputation
* Outlier treatment
* Data normalization
* Sentinel-value correction
* Feature scaling

### 3. Feature Engineering

Created additional predictive features including:

* TotalLatePayments
* IncomePerDependent
* UtilizationToDebt

### 4. Class Imbalance Handling

Implemented SMOTE to generate synthetic minority samples and improve model learning on default cases.

### 5. Model Training & Evaluation

Models compared:

* Logistic Regression
* Random Forest
* XGBoost

Evaluation metrics:

* ROC-AUC
* Precision
* Recall
* F1 Score
* Cross-Validation Stability

### 6. Hyperparameter Optimization

* RandomizedSearchCV
* 5-Fold Cross Validation
* AUC-based model selection

### 7. Explainability

Generated:

* SHAP Summary Plot
* SHAP Feature Importance Plot
* SHAP Waterfall Plot
* Individual Borrower Explanations

## Model Outputs

For each borrower, the system provides:

### Default Probability

Estimated likelihood of future credit default.

### Credit Risk Score

Normalized risk score ranging from 0–100.

### Risk Category

* Low Risk
* Medium Risk
* High Risk

### Key Risk Drivers

Top features influencing the prediction.

## Business Applications

### Banking

* Loan approval decisions
* Risk-based pricing
* Portfolio monitoring

### FinTech

* Digital lending platforms
* Automated underwriting
* Customer risk segmentation

### Insurance

* Financial behavior assessment
* Customer profiling

### Credit Analytics

* Portfolio stress testing
* Credit exposure monitoring
* Risk reporting

## Project Structure

```text
.
├── notebook.ipynb
├── credit_model.pkl
├── scaler.pkl
├── feature_names.pkl
├── cs-training.csv
├── cs-test.csv
├── sampleEntry.csv
├── Data_Dictionary.xls
├── requirements.txt
└── README.md
```

## Installation

```bash
git clone https://github.com/yourusername/credit-risk-scoring-platform.git

cd credit-risk-scoring-platform

python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate

pip install -r requirements.txt
```

## Running the Project

```bash
jupyter notebook notebook.ipynb
```

Execute all cells to:

1. Train the model
2. Evaluate performance
3. Generate SHAP explanations
4. Save model artifacts
5. Create prediction outputs

## Saved Artifacts

| File              | Description               |
| ----------------- | ------------------------- |
| credit_model.pkl  | Trained XGBoost model     |
| scaler.pkl        | Fitted feature scaler     |
| feature_names.pkl | Ordered training features |

## Future Improvements

* Streamlit dashboard deployment
* REST API integration
* Real-time credit scoring service
* Model monitoring and drift detection
* Alternative credit data integration
* Ensemble model stacking
* Automated retraining pipeline
* Cloud deployment (AWS/Azure/GCP)

## Learning Outcomes

This project demonstrates practical experience in:

* Financial Risk Analytics
* Credit Risk Modeling
* Machine Learning Pipelines
* Feature Engineering
* Model Optimization
* Explainable AI (XAI)
* Financial Data Analysis
* End-to-End ML Deployment Preparation

## License

MIT License
