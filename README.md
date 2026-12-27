# Customer Churn Prediction – Task 04

## Project Overview
This project focuses on documenting machine learning model limitations and developing targeted customer retention recommendations using a fictional customer churn dataset.

## Objectives
- Analyse customer churn patterns.
- Train a Logistic Regression classification model.
- Evaluate performance using a confusion matrix.
- Document model limitations.
- Propose targeted customer retention experiments.
- Perform validation testing.

## Dataset
The practice dataset contains 160 records and 6 columns.

Features:
- tenure_months
- monthly_charge
- tickets
- contract

Target:
- churn (0 = No Churn, 1 = Churn)

The customer_id column is preserved as an identifier and excluded from model training.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Structure
- data/: Original practice dataset
- notebooks/: Analysis notebook
- outputs/: Model results and visualisations
- reports/: Model Card and Retention Memo

## Model Evaluation
The model is evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Validation
Four validation cases are used to check dataset integrity, prediction outputs, confusion matrix and model pipeline.

## Limitations
- Small synthetic dataset.
- Only 8 unique customer IDs.
- Repeated customer identifiers.
- Limited customer behaviour features.
- Results are not representative of real-world performance.

## Retention Recommendations
The project proposes personalised retention offers, improved customer support, contract upgrade incentives and customer onboarding experiments.

## Disclaimer
This is an educational project using fictional practice data. It is not intended for real-world customer decisions or production deployment.