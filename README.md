# Task-4

Logistic Regression – Breast Cancer Classification

📌 Project Overview

This project demonstrates the implementation of Logistic Regression, a supervised machine learning algorithm used for binary classification. The model is trained on the Breast Cancer Wisconsin Dataset to classify tumors as Malignant or Benign.

The project covers the complete machine learning workflow, including data loading, preprocessing, feature scaling, model training, evaluation, threshold tuning, and interpretation of the Sigmoid function.

🎯 Objectives

Import and preprocess the dataset
Split the dataset into training and testing sets
Standardize numerical features using StandardScaler
Train a Logistic Regression model
Evaluate model performance using:
Confusion Matrix
Precision
Recall
ROC-AUC Score
Plot the ROC Curve
Perform threshold tuning
Explain the Sigmoid Function

🛠️ Technologies Used

Python 3
Pandas
NumPy
Matplotlib
Scikit-learn
Jupyter Notebook
📂 Dataset

This project uses the Breast Cancer Wisconsin Dataset, which is built into Scikit-learn.

from sklearn.datasets import load_breast_cancer

No separate CSV file is required.

📁 Project Structure
Logistic-Regression-Breast-Cancer/
│
├── Logistic_Regression_Breast_Cancer_Classification.ipynb
├── README.md
├── requirements.txt
└── .gitignore

The model is evaluated using the following metrics:

✅ Confusion Matrix
✅ Precision
✅ Recall
✅ ROC-AUC Score

A ROC Curve is also plotted to visualize the classifier's performance.

🔄 Threshold Tuning

Instead of using the default classification threshold of 0.5, the notebook demonstrates how changing the threshold (for example, 0.4) affects:

Precision
Recall
Confusion Matrix

This helps balance false positives and false negatives according to application requirements.

📈 Sigmoid Function

The Logistic Regression model uses the Sigmoid Function to convert the linear output into a probability between 0 and 1.

[
\sigma(z)=\frac{1}{1+e^{-z}}
]
Probability close to 1 → Positive class
Probability close to 0 → Negative class
Default decision threshold = 0.5

📚 Learning Outcomes

After completing this project, i will understand:

Binary Classification
Logistic Regression
Feature Scaling
Train-Test Split
Confusion Matrix
Precision and Recall
ROC Curve and ROC-AUC
Threshold Tuning
Sigmoid Function
