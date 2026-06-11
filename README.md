# Credit Risk Modeling using Machine Learning

## Overview

This project focuses on predicting customer credit risk using Machine Learning techniques. Credit risk modeling helps banks and financial institutions determine whether a loan applicant is likely to repay a loan or default.

The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and feature importance analysis.

---

## Business Problem

Financial institutions face significant losses due to loan defaults.

The objective of this project is to build a classification model that predicts whether a customer belongs to:

- Good Credit Risk
- Bad Credit Risk

This helps lenders make informed decisions and reduce financial risk.

---

## Dataset

**Dataset:** German Credit Risk Dataset

### Features

- Age
- Sex
- Job
- Housing
- Saving Accounts
- Checking Account
- Credit Amount
- Duration
- Purpose

### Target Variable

- Risk
  - Good
  - Bad

---

## Project Workflow

### 1. Data Collection

- Imported German Credit Dataset
- Loaded dataset using Pandas

### 2. Data Cleaning

- Checked missing values
- Handled missing data
- Verified data types

### 3. Exploratory Data Analysis

- Risk Distribution
- Age Distribution
- Credit Amount Distribution

### 4. Feature Engineering

- Label Encoding for categorical features
- Feature selection

### 5. Model Building

Implemented:

#### Logistic Regression

Used as baseline classification model.

**Accuracy:** 70.5%

#### Random Forest Classifier

Used ensemble learning technique for better performance.

**Accuracy:** 74.5%

---

## Model Performance

| Model | Accuracy |
| --------- | --------- |
| Logistic Regression | 70.5% |
| Random Forest | 74.5% |

### Best Performing Model

🏆 Random Forest Classifier

Accuracy Achieved: **74.5%**

---

## Visualizations

### Risk Distribution

![Risk Distribution](reports/risk_distribution.png)

---

### Confusion Matrix

![Confusion Matrix](reports/confusion_matrix.png)

---

### Feature Importance

![Feature Importance](reports/feature_importance.png)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib
- Jupyter Notebook
- Git
- GitHub

---

## Machine Learning Pipeline

```text
Data Collection
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Feature Engineering
      ↓
Train-Test Split
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Feature Importance Analysis
      ↓
Model Saving
```

---

## Project Structure

```text
Credit-Risk-Modeling/
│
├── data/
│   └── german_credit_data.csv
│
├── notebooks/
│   └── credit_risk.ipynb
│
├── models/
│   └── credit_risk_model.pkl
│
├── reports/
│   ├── risk_distribution.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Key Insights

- Credit Amount and Duration significantly influence credit risk.
- Random Forest performed better than Logistic Regression.
- Ensemble learning improved prediction accuracy.
- Feature importance analysis helped identify major risk factors.

---

## Future Improvements

- Hyperparameter Tuning
- GridSearchCV
- XGBoost
- SHAP Explainability
- Streamlit Dashboard
- Cloud Deployment

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/Srijoshn27/Credit-Risk-Modeling.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Open Notebook

```bash
jupyter notebook
```

---

## Learning Outcomes

This project helped in understanding:

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Classification Algorithms
- Model Evaluation
- Random Forest Classifier
- Feature Importance Analysis
- End-to-End Machine Learning Workflow

---

## Author

### SriJoshna Bangari

B.Tech Computer Science & Engineering

Interested in:

- Data Science
- Machine Learning
- Artificial Intelligence
- Software Development

---

⭐ If you found this project useful, consider giving it a star.
