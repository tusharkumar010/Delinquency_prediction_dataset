# Delinquency_prediction_dataset
Customer Credit Risk &amp; Delinquency Prediction  This project focuses on analyzing customer financial and behavioral data to predict credit delinquency risk using advanced data analytics and machine learning techniques. The goal is to help businesses proactively identify high-risk customers and improve decision-making in credit management.

🎯 Objective

To build a predictive model that identifies customers likely to default on payments by analyzing financial attributes, credit behavior, and repayment patterns.

📂 Dataset Overview

The dataset contains 500 customer records with 19 features, including:

Demographics: Age, Location
Financial Metrics: Income, Loan Balance, Debt-to-Income Ratio
Credit Behavior: Credit Score, Credit Utilization, Missed Payments
Account Details: Employment Status, Credit Card Type, Account Tenure
Repayment History: Month-wise payment behavior (On-time, Late, Missed)
🔍 Key Analysis Performed

✅ Data Cleaning & Missing Value Treatment (Median Imputation)

📊 Univariate & Bivariate Analysis

📈 Income & Credit Score segmentation analysis

🔗 Correlation heatmap to identify relationships

📉 Outlier detection using boxplots

🧠 Behavioral analysis of repayment patterns

🤖 Machine Learning Models

Logistic Regression
Decision Tree Classifier
Random Forest Classifier
XGBoost (with hyperparameter tuning)

📈 Model Performance
Logistic Regression: Accuracy ~84%

Random Forest: Accuracy ~84%

XGBoost (Tuned): Improved handling of class imbalance

⚠️ Note: Dataset is imbalanced, requiring techniques like scale_pos_weight for better prediction of delinquent customers.

🔑 Key Insights

Payment behavior (missed/late payments) is the strongest predictor of default

High credit utilization indicates financial stress

Income alone is a weak predictor of risk

Customers with high debt burden are more likely to default

💼 Business Impact

Enables early detection of high-risk customers

Helps reduce loan defaults and financial losses

Improves credit approval and limit assignment decisions

Supports data-driven risk segmentation strategies

🚀 Future Improvements

Apply advanced models (LightGBM, CatBoost)

Handle imbalance using SMOTE or resampling

Build real-time credit scoring system

Deploy model using Streamlit / Flask

📌 Conclusion

This project demonstrates how machine learning can transform credit risk analysis from a reactive process to a proactive strategy, enabling businesses to predict and prevent defaults effectively.
