# Customer Churn Prediction

## Overview
This project focuses on predicting customer churn using machine learning techniques. The goal is to identify customers who are likely to stop using a service and provide insights to help improve retention strategies.

## Dataset
- Source: Kaggle (Telco Customer Churn Dataset)
- Records: 7,043 customers
- Target Variable: Churn (Yes / No)

## Approach
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Handling Class Imbalance using SMOTE
- Model Training (Logistic Regression, Random Forest, XGBoost)
- Model Evaluation using ROC-AUC, Precision, Recall, and F1-Score

## Results
The XGBoost model achieved the best performance with a high ROC-AUC score and strong recall, making it effective for identifying churn-prone customers.

## Business Insights
- Customers on month-to-month contracts are more likely to churn.
- Higher monthly charges increase churn probability.
- New customers are at higher risk of churn.

## Tools & Technologies
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn, Google Colab
