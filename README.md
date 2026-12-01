# Credit Scoring Model Using Machine Learning

## 1. Project Overview
The Credit Scoring Model is a Machine Learning project that predicts the creditworthiness of customers using their financial information. It analyses customer details such as annual income, loan amount, credit score and payment history to predict the possibility of loan default.

## 2. Objective
The main objective of this project is to build a Machine Learning model that helps identify customers who may have a higher risk of failing to repay their loans.

## 3. Dataset Description
**Dataset Name:** `01_Credit_Scoring_Sample.csv`

The dataset contains 30 sample customer records with financial information.

Important features include:
- Age
- Annual Income
- Loan Amount
- Credit Score
- Late Payments in the Last Year
- Debt-to-Income Ratio
- Employment Years
- Existing Loans
- Default

The `Default` column is the target variable:
- 0 – No Default
- 1 – Default

## 4. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 5. Machine Learning Algorithms
The following algorithms are used:
1. Logistic Regression
2. Decision Tree
3. Random Forest

## 6. Project Workflow
1. Import the required Python libraries.
2. Load the credit scoring dataset.
3. Explore and understand the dataset.
4. Perform data preprocessing.
5. Create a new feature called Loan-to-Income Ratio.
6. Separate input features and target values.
7. Split the dataset into training and testing data.
8. Train the three Machine Learning models.
9. Evaluate and compare model performance.
10. Predict the credit risk of a new customer.

## 7. Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

## 8. Expected Output
The model predicts whether a customer is likely to default on a loan based on the financial information provided.

## 9. Conclusion
This project demonstrates how Machine Learning can be used to analyse financial data and predict customer credit risk. It provides practical knowledge of data preprocessing, feature engineering, classification and model evaluation.

## 10. Project Files
- `01_Credit_Scoring_Sample.csv` – Dataset
- `CODEALPHA_INTERNSHIP_TASK_1__CREDIT_SCORING_MODEL.ipynb` – Python implementation
- `Credit_Scoring_Model_Project_Explanation.docx` – Project documentation
- `README.m` – Project information
- `credit_scoring_model.pkl`
  
## 11. Disclaimer
This project is developed for educational purposes only. The predictions are based on a small sample dataset and should not be used as the sole basis for real financial or lending decisions.

## 12. Internship
**CodeAlpha Machine Learning Internship – Task 1**
