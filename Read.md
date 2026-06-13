# Customer Churn Prediction using Machine Learning

## Project Overview

This project predicts whether a customer is likely to leave a telecom service using Machine Learning techniques.

The objective is to identify customer churn patterns and build predictive models that help improve customer retention strategies.

This project includes:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature encoding
* Handling imbalanced data using SMOTE
* Feature scaling
* Dimensionality reduction using PCA
* Model training and evaluation
* Hyperparameter tuning

---

# Dataset

Dataset Used:

**IBM Telco Customer Churn Dataset**

Target Variable:

* **Churn**

  * 0 → Customer Retained
  * 1 → Customer Churned

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Imbalanced-Learn (SMOTE)

---

# Workflow

### 1. Data Collection

* Load customer churn dataset

### 2. Data Cleaning

* Check duplicates
* Handle missing values

### 3. Exploratory Data Analysis

* Histograms for numerical features
* Churn distribution analysis
* Correlation heatmap

### 4. Feature Engineering

* Label Encoding
* Feature Scaling using StandardScaler

### 5. Handle Imbalanced Data

* Applied SMOTE oversampling

### 6. Model Training

Models implemented:

* Logistic Regression
* Logistic Regression with PCA
* Decision Tree
* Tuned Decision Tree (GridSearchCV)
* Random Forest
* Tuned Random Forest (GridSearchCV)

### 7. Model Evaluation

Evaluation Metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Cohen's Kappa Score

---

# Model Results

### Logistic Regression

Accuracy: **82%**

Classification Report:

```text
Precision    Recall    F1-score

Class 0      0.84      0.78      0.81
Class 1      0.80      0.86      0.83
```

Confusion Matrix:

```text
[[792 229]
 [151 898]]
```

---

# Best Model Selection

Models were compared using:

* Cohen's Kappa Score
* Classification Metrics

The final best-performing model was selected based on the highest Kappa score.

---

# Project Structure

```text
Customer-Churn-Prediction
│
├── Data
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── Notebook
│   └── Customer_Churn_Project.ipynb
│
├── Images
│
├── Models
│
├── README.md
│
└── requirements.txt
```

---

# Future Improvements

* Deploy using Streamlit / FastAPI
* Add Docker support
* Implement MLflow
* Add model monitoring
* Perform advanced hyperparameter tuning

---

# Author

Kala Nandhini S

