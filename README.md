# Customer Churn Prediction using Machine Learning

## Project Overview
This project predicts whether a telecom customer is likely to leave the service using Machine Learning.

The project uses the IBM Telco Customer Churn dataset and Logistic Regression for classification.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Features Used
- Tenure
- TotalCharges
- MonthlyCharges
- Contract
- InternetService
- PhoneService
- PaymentMethod

## Machine Learning Workflow
1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Categorical Encoding using OneHotEncoder
6. Train-Test Split
7. Model Training using Logistic Regression
8. Model Evaluation
9. Confusion Matrix Visualization

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 81.05% |
| Precision | 66.77% |
| Recall | 56.57% |
| F1 Score | 61.25% |

## Key Findings
- Month-to-month contract customers show a higher churn tendency in the model.
- Two-year contract customers show a lower churn tendency.
- Fiber optic internet customers show a positive association with churn predictions.
- The model correctly identified 211 customers who actually churned.

## Conclusion
The Logistic Regression model achieved 81.05% accuracy.

This project demonstrates how Machine Learning can be used to identify customers who may be likely to leave a telecom service.

## Author
Dhanu Kumar Ojha
