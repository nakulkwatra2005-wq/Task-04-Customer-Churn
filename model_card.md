# Model Card – Customer Churn Prediction

## 1. Model Overview
- Model Name: Logistic Regression
- Project: Customer Churn Prediction
- Model Type: Binary Classification
- Objective: Predict whether a customer may churn.

## 2. Dataset Information
- Dataset: practice-data.csv
- Total Records: 160
- Total Columns: 6
- Unique Customer IDs: 8
- Target Variable: churn
- 0 = No Churn
- 1 = Churn

## 3. Features Used
- tenure_months
- monthly_charge
- tickets
- contract

The customer_id column is excluded from model training.

## 4. Model Evaluation
- Accuracy: [Insert actual result]
- Precision: [Insert actual result]
- Recall: [Insert actual result]
- F1 Score: [Insert actual result]

## 5. Confusion Matrix
Refer to outputs/confusion_matrix.png.

## 6. Model Limitations
- Small dataset containing 160 records.
- Only 8 unique customer IDs with repeated observations.
- Synthetic practice data.
- Limited customer behaviour features.
- Performance may not generalise to real-world customers.

## 7. Intended Use
Educational customer churn analysis and demonstration of machine learning evaluation.

## 8. Out-of-Scope Use
The model should not be used for real customer decisions without further validation.

## 9. Validation
Four validation cases are documented in validation_results.csv.

## 10. Conclusion
The model demonstrates a basic machine learning approach to customer churn prediction. Further testing with larger and more representative datasets is necessary before practical deployment.