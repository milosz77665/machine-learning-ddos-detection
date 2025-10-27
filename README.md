# **Detecting DDoS Attacks Using Machine Learning**

This repository presents the implementation of three machine learning models for detecting **Distributed Denial of Service (DDoS)** attacks:

* **Random Forest**
* **K-Nearest Neighbors (KNN)**
* **Logistic Regression**

All models were trained to identify DDoS attacks based on network traffic data.
The dataset used in this project is available on Kaggle:
[DDoS Evaluation Dataset (CIC-DDoS2019)](https://www.kaggle.com/datasets/aymenabb/ddos-evaluation-dataset-cic-ddos2019)

---

## **Project Overview**

The project consists of the following steps:

### 1. **Preparation**

   Loading the data and configuring the Pandas environment.
### 2. **Basic Dataset Analysis**

   Exploring the dataset structure, understanding the meaning of columns, label distribution, and basic statistics.
### 3. **Data Cleaning**

   Handling missing values, duplicates, irrelevant features, outliers, and other data inconsistencies.
### 4. **Data Analysis**

   Identifying important patterns and relationships in the data.
### 5. **Feature Extraction**

   Removing highly correlated features that could lead to overfitting.
### 6. **Model Training**

   Splitting the data and training the Random Forest, KNN, and Logistic Regression models.
### 7. **Model Evaluation**

   Assessing performance using metrics such as accuracy, precision, recall, F1-score, confusion matrix, ROC AUC score and cross validation.
### 8. **Model Comparison**

   Comparing results to determine the best-performing model.

## **Results**
Below are the **confusion matrices** obtained for each of the evaluated machine learning models.

### **Confusion Matrices**

| **Random Forest** |
|:------------------:|
| ![Random Forest Confusion Matrix](images/random-forest-conf-matrix.png) |

| **K-Nearest Neighbors (KNN)** |
|:------------------------------:|
| ![KNN Confusion Matrix](images/knn-conf-matrix.png) |

| **Logistic Regression** |
|:------------------------:|
| ![Logistic Regression Confusion Matrix](images/logistic-regression-conf-matrix.png) |
