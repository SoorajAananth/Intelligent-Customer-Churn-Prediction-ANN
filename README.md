# Intelligent-Customer-Churn-Prediction-ANN

1. Project Overview

This project focuses on developing an Artificial Neural Network (ANN)-based system to predict customer churn in the banking sector. It analyzes customer information and predicts whether a customer is likely to leave the bank using deep learning techniques.
The project also explores feature importance analysis and model optimization to improve prediction performance.

2. Dataset

Dataset: Bank Customer Churn Dataset (Churn_Modelling.csv)
Source: Kaggle – Churn Modelling Dataset
  Total Records: 10,000
  Total Features: 14
  Target Variable: Exited
  0 – Customer stayed
  1 – Customer exited

3. Technologies and Tools

Programming Language: Python
Data Manipulation: Pandas, NumPy
Data Visualization: Matplotlib, Seaborn
Machine Learning: Scikit-learn
Deep Learning: TensorFlow, Keras
Development Environment: Google Colab

4. Project Workflow

Dataset loading and inspection
Data cleaning and preprocessing
Exploratory Data Analysis (EDA)
Categorical feature encoding
Feature scaling using StandardScaler
Training and testing dataset splitting (80:20)
Artificial Neural Network development
Model training and evaluation
Feature importance analysis using SelectKBest
Model optimization using Early Stopping
Model saving, loading, and customer churn prediction

5. Model Performance

Model
Test Accuracy
Initial ANN
85.10%
Optimized ANN
85.60%
The optimized ANN achieved a test accuracy of 85.60%, representing a 0.50 percentage-point improvement over the initial model.

6. Model Optimization

Early Stopping was implemented to monitor validation loss during training. Training was stopped when the validation loss stopped improving, and the best-performing model weights were restored.
SelectKBest with the ANOVA F-test was also used to analyze the importance of individual input features.

7. Project Structure

Intelligent-Customer-Churn-Prediction-ANN/
│
├── Intelligent_Customer_Churn_Prediction.ipynb
├── README.md
└── Churn_Modelling.csv
Note: The dataset file can be downloaded separately from the Kaggle source.

8. How to Run the Project

Clone or download this repository.

Open the .ipynb notebook using Google Colab or Jupyter Notebook.

Download the dataset from the Kaggle link provided above.

Upload the dataset to your working environment.

Execute the notebook cells sequentially to reproduce the preprocessing, training, evaluation, and prediction workflow.
