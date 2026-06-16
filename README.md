# Customer Churn Prediction using Machine Learning

## Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. Acquiring new customers is often more expensive than retaining existing ones. The objective of this project is to predict whether a customer is likely to leave the service based on their demographic information, account details, and service usage patterns.

This project uses Machine Learning techniques to identify customers who are at risk of churning so that businesses can take proactive retention measures.

---

## Problem Statement

To build a machine learning model that can predict customer churn using historical telecom customer data and identify the key factors influencing customer attrition.

---

## Dataset

Dataset Used: Telco Customer Churn Dataset

- Total Customers: 7043
- Features: 20
- Target Variable: Churn

Target Variable:
- 0 = Customer Stays
- 1 = Customer Churns

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Google Colab

---

## Exploratory Data Analysis (EDA)

The following analyses were performed:

- Churn distribution analysis
- Contract type vs Churn
- Monthly Charges vs Churn
- Tenure vs Churn
- Customer demographics analysis

### Key Findings

- Customers with month-to-month contracts showed higher churn rates.
- Customers with higher monthly charges were more likely to churn.
- Customers with lower tenure were more likely to leave the service.
- Contract type had a significant impact on customer retention.

---

## Data Preprocessing

The following preprocessing steps were performed:

- Removed customerID column
- Converted TotalCharges to numeric format
- Handled missing values
- Encoded categorical variables using Label Encoding
- Split data into training and testing datasets

Train-Test Split:
- Training Data: 80%
- Testing Data: 20%

---

## Machine Learning Model

### Random Forest Classifier

Reasons for selecting Random Forest:

- Handles both numerical and categorical data effectively
- Reduces overfitting compared to a single decision tree
- Provides feature importance analysis
- Delivers strong predictive performance

---

## Model Performance

### Accuracy

**79.56%**

### Classification Report

| Metric | Class 0 (Stay) | Class 1 (Churn) |
|----------|----------|----------|
| Precision | 0.83 | 0.66 |
| Recall | 0.91 | 0.47 |
| F1-Score | 0.87 | 0.55 |

### ROC-AUC Score

**0.837**

The ROC-AUC score indicates that the model has a strong ability to distinguish between customers who are likely to churn and those who are likely to stay.

---

## Confusion Matrix

| Actual / Predicted | Stay | Churn |
|-------------------|------|--------|
| Stay | 945 | 91 |
| Churn | 197 | 176 |

---

## Feature Importance

Top factors affecting customer churn:

1. TotalCharges
2. MonthlyCharges
3. Tenure
4. Contract
5. PaymentMethod
6. OnlineSecurity
7. TechSupport
8. Gender
9. OnlineBackup
10. InternetService

---

## Conclusion

This project successfully developed a Customer Churn Prediction model using a Random Forest Classifier. The model achieved an accuracy of 79.56% and a ROC-AUC score of 0.837, demonstrating good predictive performance.

Feature importance analysis revealed that Total Charges, Monthly Charges, Tenure, and Contract Type were the most influential factors affecting customer churn.

The model can help telecom companies identify customers who are at risk of leaving and take proactive retention measures to improve customer satisfaction and reduce revenue loss.

---

## Business Recommendations

- Provide retention offers to customers with high monthly charges.
- Encourage customers to switch from month-to-month contracts to long-term contracts.
- Focus customer engagement strategies on users with low tenure.
- Promote additional services such as Online Security and Tech Support.
- Use churn prediction models as part of customer retention programs.

---

## Author

**Vaishnavi Niwalkar**

B.Tech Computer Science Engineering (Data Science)

Machine Learning | Data Science | AI Enthusiast
