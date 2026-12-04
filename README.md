# Credit Card Default Prediction Using Repayment Behaviour Feature Engineering and Cost-Sensitive Machine Learning

## Project Overview
This research project investigates the prediction of credit card payment defaults using machine learning techniques. It focuses on repayment behaviour feature engineering and cost-sensitive learning to improve the identification of customers who may default on their payments.

## Research Objectives
- Analyse customer financial information and repayment behaviour.
- Develop additional repayment behaviour features.
- Evaluate machine learning models for credit card default prediction.
- Investigate class imbalance and cost-sensitive learning strategies.
- Compare model performance using appropriate evaluation metrics.

## Dataset
The study uses the **Default of Credit Card Clients** dataset from the UCI Machine Learning Repository.

- Records: 30,000
- Original columns: 25
- Target variable: `DEFAULT`
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

## Feature Engineering
Two repayment behaviour features were developed:

- `DELAY_COUNT`: Counts the number of repayment periods with positive delay codes.
- `MAX_DELAY_SEVERITY`: Represents the maximum positive repayment delay code.

## Methodology
1. Data cleaning and exploratory data analysis.
2. Repayment behaviour feature engineering.
3. Stratified train-test splitting.
4. Feature scaling and categorical encoding.
5. Machine learning model evaluation.
6. Investigation of class imbalance and cost-sensitive learning.

## Machine Learning Models
The planned experimental comparison includes:
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC

## Repository Contents
- `Credit_Card_Default_Prediction.ipynb` — Research notebook.
- `Research_Paper.pdf` — IEEE conference-style research paper.

## Research Status
The initial data analysis and preprocessing stages have been completed. Further model experiments and evaluation are part of the ongoing research.

## Author
**Abdullah Farrukh**

Bachelor of Science in Artificial Intelligence  
University of Management and Technology (UMT), Lahore, Pakistan
