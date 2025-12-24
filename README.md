📊 Customer Churn Prediction – Machine Learning Project
🧠 Project Overview

Customer churn is a major business problem that directly impacts revenue.
This project aims to predict customer churn using machine learning techniques, allowing businesses to identify at-risk customers and take proactive retention actions.

The focus is not only on model performance, but also on interpretability and business relevance.

🎯 Business Problem

Customer churn occurs when clients stop using a service.
The goal of this project is to:

Predict whether a customer is likely to churn

Reduce unnecessary retention costs

Support data-driven business decisions

🗂️ Dataset

Source: Telco Customer Churn dataset

Target variable: Churn (Yes / No)

Features: Demographic data, service usage, contract type, billing information

⚙️ Methodology
1. Data Exploration & Cleaning

Missing value handling

Data type corrections

Exploratory data analysis (EDA)

2. Feature Engineering

Encoding categorical variables

Scaling numerical features

Preparing data for different ML models

3. Modeling

The following models were trained and evaluated:

Logistic Regression

XGBoost

CatBoost

4. Model Evaluation

ROC-AUC

Precision / Recall

Confusion Matrix

Cross-validation (when applicable)

Special attention was given to precision-recall trade-offs in a cost-sensitive business context.

🏆 Model Selection

Two models were identified as strong candidates based on cross-validation performance and business relevance:

🔹 Logistic Regression

Provides a strong balance between precision and recall

Reduces false positives, which helps control unnecessary retention costs

Highly interpretable, making it suitable for business stakeholders

Easy to deploy and explain in a real-world context

🔹 CatBoost

Achieves higher overall predictive power (ROC-AUC)

Handles categorical features efficiently

Captures non-linear relationships in customer behavior

Particularly effective for complex churn patterns

📌 Final Consideration

The final model choice depends on the business objective:

Logistic Regression is preferred when interpretability and cost control are priorities

CatBoost is a strong alternative when predictive performance is the main focus

Both models demonstrate solid performance and are suitable for deployment depending on operational constraints.