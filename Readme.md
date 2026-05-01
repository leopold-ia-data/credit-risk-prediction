End-to-End Credit Risk Prediction: Statistical Analysis, Machine Learning and Business Optimization
Project Overview
This project develops an end-to-end credit risk prediction system combining:

Exploratory Data Analysis (EDA)
Statistical modeling (Logistic Regression)
Machine Learning classification
Feature selection and multicollinearity reduction
Hyperparameter optimization
Business-driven threshold optimization
The objective is to predict loan approval outcomes while balancing predictive performance and business profitability.

Business Problem
Financial institutions must assess whether a borrower represents acceptable credit risk.

This project aims to support loan approval decisions using borrower financial, behavioral and credit profile variables.

Dataset
50,000 observations
20 variables
Target variable:
loan_status
1 = approved / favorable outcome
0 = rejected / unfavorable outcome
Features include:

Age
Occupation_status
Years_employed
Annual_income
Credit_score
Credit_history_years
Savings_assets
Current_debt
Defaults_on_file
Delinquencies_last_2yrs
Derogatory_marks
Product_type
Loan_intent
loan_amount
interest_rate
debt_to_income_ratio
loan_to_income_ratio
payment_to_income_ratio
loan_status'
Methodology
1 Exploratory Data Analysis
Performed:

Target distribution analysis
Univariate and bivariate analysis
Distribution diagnostics (skewness, kurtosis)
Outlier assessment
Correlation analysis
2 Statistical Inference
Applied:

Categorical variables
Chi-Square tests
Cramer's V
Numerical variables
Student t-tests
Eta squared
Cohen's d effect sizes
3 Feature Engineering and Selection
Techniques used:

VIF multicollinearity reduction
Manual expert-driven variable selection
Automated LASSO feature selection
Log transformation for skewed variables
4 Statistical Modeling
Logistic Regression used to interpret risk factors through:

Coefficients
Odds Ratios
Confidence intervals
Key drivers identified:

Credit score
Debt-to-income ratio
Credit history
Delinquencies
Derogatory marks
5 Machine Learning Models Compared
Models evaluated:

Logistic Regression
Decision Tree
Random Forest
Gradient Boosting
AdaBoost
Support Vector Machine
Evaluation metrics:

F1-score
Precision
Recall
ROC-AUC
Learning curves
Final Selected Model
Gradient Boosting was selected as final model.

Performance
F1 Score ≈ 0.93
ROC-AUC = 0.985
Strong predictive performance with good generalization.

Hyperparameter Optimization
RandomizedSearchCV used for tuning:

n_estimators
learning_rate
max_depth
subsample
Business Threshold Optimization
Beyond predictive performance, thresholds were optimized using a custom business score:

Revenue = True Positives × Gain − False Positives × Cost

This improves practical decision-making.

Key Findings
Credit score is the strongest predictor.
Debt burden strongly increases default risk.
Delinquencies and derogatory marks are major risk indicators.
Gradient Boosting delivers robust performance.
Threshold optimization improves business utility.
Tools and Libraries
Python libraries used:

pandas
numpy
seaborn
matplotlib
scikit-learn
statsmodels
scipy
Repository Structure
.
├── README.md
├── requirements.txt
├── data/
│   └── Loan_approval_data_2025.csv
├── notebooks/
│   └── credit_risk_analysis.ipynb
└── images/
    ├── roc_curve.png
    ├── correlation_heatmap.png
    └── learning_curve.png
Future Improvements
Possible extensions:

XGBoost / LightGBM
Explainability with SHAP
Class imbalance techniques
Model deployment with Streamlit or Django
Author
Léopold Adangnonsi

Applied Economics | Data Science | Statistical Modeling