# Customer Churn Prediction Model

## Overview

This project focuses on predicting customer churn using machine learning techniques. The goal is to identify customers who are likely to stop using a service, allowing businesses to take proactive retention measures.

The project includes:

* Data preprocessing and cleaning
* Exploratory data analysis (EDA)
* Handling class imbalance using SMOTE
* Training and evaluating multiple machine learning models
* Model comparison and performance visualization
* Saving trained models for future deployment

---

## Features

* Automated preprocessing pipeline
* Missing value handling and feature encoding
* Feature scaling using `StandardScaler`
* SMOTE implementation for balancing classes
* Multiple classification models for comparison
* Performance metrics including Accuracy, F1-Score, ROC-AUC, and Confusion Matrix
* Visualization of model performance
* Model export using Pickle

---

## Technologies Used

* **Python 3.8+**
* **Pandas** – Data manipulation
* **NumPy** – Numerical operations
* **Matplotlib & Seaborn** – Data visualization
* **Scikit-learn** – Machine learning algorithms and evaluation
* **Imbalanced-learn (SMOTE)** – Handling imbalanced datasets
* **XGBoost** – Gradient boosting model
* **Pickle** – Model serialization

---

## Machine Learning Workflow

### 1. Data Preprocessing

* Checked and handled missing values
* Converted `TotalCharges` to numeric format
* Encoded categorical variables using Label Encoding / One-Hot Encoding
* Scaled numerical features using `StandardScaler`

### 2. Train-Test Split

* Dataset split into training and testing sets using stratified sampling
* Maintained class distribution consistency

### 3. Handling Imbalanced Data

* Applied **SMOTE (Synthetic Minority Oversampling Technique)** to balance churn and non-churn classes

### 4. Models Implemented

* Logistic Regression
* Random Forest Classifier
* XGBoost Classifier

### 5. Model Evaluation

The models were evaluated using:

* Accuracy Score
* F1-Score
* Classification Report
* Confusion Matrix
* ROC Curve and AUC Score

---

## Project Structure

```bash
Customer-Churn-Prediction/
│
├── customer_churn.ipynb      # Main notebook
├── README.md                 # Project documentation
├── models/                   # Saved trained models
├── visualizations/           # Generated plots and charts
└── requirements.txt          # Required dependencies
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Bhavith-0/customer-churn-prediction.git
cd Customer-Churn-Prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Launch the Jupyter Notebook:

```bash
jupyter notebook customer_churn.ipynb
```

Run all cells sequentially to:

* preprocess the dataset
* train the models
* evaluate performance
* generate visualizations
* save trained models

---

## Output

The project generates:

* Trained machine learning models (`.pkl` files)
* Accuracy and F1-score comparisons
* Confusion matrices
* ROC curves
* Feature importance graphs

---

## Learning Outcomes

Through this project, the following concepts were implemented and understood:

* End-to-end machine learning workflow
* Customer churn prediction techniques
* Data preprocessing strategies
* Handling imbalanced datasets using SMOTE
* Model evaluation and comparison
* Machine learning model deployment preparation

---




