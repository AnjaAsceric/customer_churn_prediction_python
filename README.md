# Customer Churn Prediction In Python

## Project Overview

This project investigates customer churn in the telecommunications industry using machine learning and statistical analysis. The objective is to predict customer churn, compare classification models and identify factors associated with customer retention.

Completed as a group project for Machine Learning 1 (BIA-5302), Humber Polytechnic, April 2026.

## Dataset

IBM Telco Customer Churn Dataset

- Original dataset: 7,043 customer records
- Cleaned dataset: 7,032 customer records
- Original columns: 21
- Target variable: Churn (binary classification)
- Churn rate: 26.58%

The dataset includes customer demographics, service subscriptions, contract types, tenure, payment methods and monthly charges.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methodology

- Exploratory data analysis (EDA)
- Data cleaning and validation
- Missing value handling
- Categorical variable encoding
- Feature scaling using StandardScaler
- Stratified 80/20 train-test split
- Classification model development
- Hyperparameter selection
- Model performance evaluation
- Class imbalance analysis

## Machine Learning Models

Three classification algorithms were implemented and compared:

- Logistic Regression
- K-Nearest Neighbours (KNN)
- Decision Tree

## Model Performance

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 79.53% | 63.44% | 54.28% | 58.50% |
| KNN (k=19) | 78.61% | 60.34% | 56.95% | 58.60% |
| Decision Tree | 72.07% | 47.56% | 49.47% | 48.49% |

Logistic Regression was selected as the preferred model due to its accuracy, interpretability and competitive F1-score.

KNN achieved slightly higher recall and F1-score, while the unconstrained Decision Tree demonstrated weaker generalisation.

Due to class imbalance, accuracy alone was not considered sufficient for evaluating model performance.

## Exploratory Data Analysis

### Churn Rate by Contract Type

![Churn by Contract Type](Charts/chart_churn_by_contract_type.webp)

Customers with month-to-month contracts demonstrated substantially higher churn rates than customers with longer-term contracts.

### Churn Rate by Internet Service Type

![Churn by Internet Service](Charts/chart_churn_by_internet_service.webp)

Fibre-optic internet customers demonstrated higher observed churn rates than customers using DSL or no internet service.

### Customer Churn Distribution

![Customer Churn Distribution](Charts/chart_churn_distribution.webp)

The distribution illustrates the class imbalance present in the dataset.

## Key Findings

- Month-to-month contracts were associated with a 42.7% churn rate.
- One-year contracts had an 11.3% churn rate.
- Two-year contracts had a 2.8% churn rate.
- Customer tenure, contract type and monthly charges were important factors associated with churn.
- Class imbalance significantly affected minority-class prediction performance.

## Business Recommendations

- Prioritise retention efforts for customers with shorter tenure.
- Explore incentives for longer-term contracts.
- Investigate customer satisfaction among fibre-optic subscribers.
- Monitor pricing and service characteristics associated with higher churn.

## Limitations and Future Improvements

- Address class imbalance through SMOTE or class weighting.
- Explore classification threshold optimisation.
- Use cross-validation for hyperparameter selection rather than selecting KNN parameters on the test set.
- Compare ensemble models, including Random Forest and XGBoost.
- Investigate probability calibration.

This repository preserves the original academic implementation and results.

## Running the Project

Install the required Python libraries:

    pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Place telco.csv in the same directory as the notebook and execute the notebook cells sequentially.

## Contributors

Anja Asceric
Asaad Razeq
Daniel Roach
Divya Navinchandra Patel
Jagjot Singh

## Academic Information

Humber Polytechnic  
Ontario College Graduate Certificate in Data Analytics  
BIA-5302 — Machine Learning 1  
April 2026

