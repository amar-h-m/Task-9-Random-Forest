# Credit Card Fraud Detection using Random Forest

# Project Overview
This project implements a machine learning system to detect fraudulent credit card transactions using the Kaggle Credit Card Fraud dataset. The dataset is highly imbalanced, so the main focus is on precision, recall, and F1-score rather than accuracy.

The objective is to compare a baseline model with an ensemble model and demonstrate how handling imbalanced data improves fraud detection.

# Dataset
The dataset contains credit card transactions made by European cardholders.
It includes 284,807 transactions, out of which only 492 are fraud cases.
Target variable:
Class 0: Normal transaction
Class 1: Fraud transaction
This makes fraud detection a challenging classification problem due to extreme class imbalance.

# Tools and Libraries
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Imbalanced-learn
- Joblib

# Models Used
- Logistic Regression
Used as a baseline model to understand initial performance on imbalanced data.

- Random Forest
An ensemble learning model that combines multiple decision trees to improve classification performance.

- Random Forest with SMOTE
SMOTE (Synthetic Minority Over-sampling Technique) is applied to balance the dataset and improve fraud recall.

# Results Summary
- Logistic Regression
Lower recall for fraud cases and misses a significant number of fraud transactions.

- Random Forest
Significant improvement in fraud detection with high precision and recall.

- Random Forest with SMOTE
Better balance between precision and recall with fewer missed fraud cases but slightly more false positives.

# Feature Importance
Random Forest provides feature importance scores that indicate which features contribute most to fraud detection. This helps in understanding important transaction patterns.

# Saved Model
The final trained model is saved using Joblib and can be reused for future predictions without retraining.

# File:
fraud_rf_model.pkl

# Conclusion
This project demonstrates how ensemble learning and data balancing techniques can improve performance on imbalanced datasets. Random Forest with SMOTE provides the best trade-off between detecting fraudulent transactions and minimizing false alarms, making it suitable for real-world financial applications.

## Credit card fraud detection using Random Forest for Task 9 of the AI & ML Internship at Elevate Labs. Dataset not included due to GitHub’s 125 MB file size limit.
