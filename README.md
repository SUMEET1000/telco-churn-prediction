# Telco Customer Churn Prediction

## Problem
Predict whether a telecom customer will cancel their subscription.

## Dataset
7043 customers, 20 features, binary target (Churn: Yes/No)
Source: IBM Telco Customer Churn Dataset

## Approach
- Exploratory Data Analysis to find patterns
- Preprocessing: encoding, scaling, train/test split
- Trained 4 models: Logistic Regression, Decision Tree, 
  Random Forest, XGBoost
- Improved best model using class weighting and threshold tuning
- Validated with 5-fold cross validation

## Results
| Model               | Recall | ROC-AUC |
|---------------------|--------|---------|
| Logistic Regression | 0.87   | 0.84    |
| Random Forest       | 0.49   | 0.82    |
| XGBoost             | 0.53   | 0.82    |
| Decision Tree       | 0.49   | 0.66    |

## Key Findings
- Top predictors: TotalCharges, tenure, MonthlyCharges
- Month-to-month contract = highest churn risk
- New customers churn most in first 5 months

## Tools
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn