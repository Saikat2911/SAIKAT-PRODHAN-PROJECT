# Loan Risk Assessment Using Decision Tree Classification

## Project Overview

This project focuses on developing a Machine Learning classification model using the **Decision Tree Classifier** to predict the financial risk category of loan applicants.

The model analyses different financial and employment-related attributes of applicants, including credit score, debt-to-income ratio, annual income, missed payments, and employment history, to classify them into three risk categories:

- **Low Risk**
- **Medium Risk**
- **High Risk**

The primary objective is to demonstrate how machine learning techniques can support financial institutions in evaluating loan applicants and making more informed credit-risk assessment decisions.

## Project Objectives

1. To analyse financial and employment-related information of loan applicants.
2. To perform exploratory data analysis (EDA) to understand the dataset.
3. To identify relevant features associated with loan risk classification.
4. To preprocess the dataset and handle missing values.
5. To develop a Decision Tree Classification model using Scikit-learn.
6. To evaluate the model using accuracy, precision, recall, and F1-score.
7. To predict the risk categories of new loan applicants.

## Dataset Description

The project uses a dataset containing **2,000 loan applicant records** and seven original columns.

| Feature | Description |
|---|---|
| applicant_id | Unique identification number of the applicant |
| credit_score | Applicant's credit score |
| debt_to_income_pct | Debt-to-income percentage |
| annual_income_lakh | Applicant's annual income in lakhs |
| missed_payments | Number of missed payments |
| employment_years | Total years of employment |
| risk_category | Target variable representing financial risk |

### Target Variable

The target variable is `risk_category`, which contains three classifications:

- High
- Medium
- Low

### Initial Risk Category Distribution

- High Risk: 928 applicants
- Medium Risk: 747 applicants
- Low Risk: 325 applicants

## Technologies and Libraries Used

The project was developed using Python and the following libraries:

- **Python:** Primary programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualisation.
- **Seaborn:** Statistical visualisation and correlation heatmaps.
- **Scikit-learn:** Machine learning model development, data splitting, preprocessing, and evaluation.
- **Jupyter Notebook / Google Colab:** Development environment.

## Project Workflow

### 1. Data Loading

Imported the Excel dataset into a Pandas DataFrame and examined the initial records to understand its structure.

### 2. Exploratory Data Analysis (EDA)

Performed initial data exploration using:

- `head()` to inspect the first five records.
- `info()` to understand data types and missing values.
- `describe()` to obtain statistical summaries.
- `value_counts()` to examine the distribution of risk categories.

Created visualisations to understand the distribution of risk categories and relationships between numerical variables.

### 3. Data Preprocessing

Prepared the dataset for machine learning:

- Identified missing values.
- Removed incomplete records using `dropna()`.
- Converted categorical variables into numerical representations using Label Encoding.
- Encoded the target variable into numerical classes.

The dataset was reduced from 2,000 to 1,792 records after removing missing values.

### 4. Train-Test Splitting

Divided the processed dataset into two subsets:

- Training Data: 80%
- Testing Data: 20%

Used `train_test_split()` with `random_state=42` and stratified sampling to maintain the target class distribution.

### 5. Model Development

Implemented a Decision Tree Classifier using Scikit-learn.

The model was trained on the training dataset to learn classification patterns and predict the financial risk categories of applicants.

### 6. Model Evaluation

Evaluated the model using the following performance metrics:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report

These metrics were used to assess the model's classification performance across all three risk categories.

### 7. Prediction and Visualisation

The project also includes:

- Comparison of actual and predicted risk categories.
- A probability visualisation showing predicted risk probabilities across different credit scores, while keeping other features at their median values.
- A function to create sample applicant records and generate risk predictions.
- Class probability outputs for individual applicant predictions.

## Model Performance

The Decision Tree Classifier achieved the following results on the test dataset:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 99% |
| Weighted Precision | 99% |
| Weighted Recall | 99% |
| Weighted F1-Score | 99% |

### Classification Performance

| Risk Category | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| High | 1.00 | 0.99 | 0.99 |
| Low | 0.98 | 1.00 | 0.99 |
| Medium | 0.99 | 1.00 | 1.00 |

*Note: These are the results recorded in the current notebook. They should not be interpreted as proof of real-world predictive accuracy without further validation.*

## Business Application

This project demonstrates a potential application of Machine Learning in the financial services and banking sector.

A loan risk classification system can help financial institutions:

- Identify applicants who may have a higher probability of credit repayment problems.
- Organise applicants into different financial risk categories.
- Support preliminary credit-risk assessment.
- Improve the efficiency of loan application screening.
- Provide additional analytical support for lending decisions.

The model is intended as an educational prototype and should not be used independently for actual loan approval or rejection.

## Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Handling missing values.
- Categorical data encoding.
