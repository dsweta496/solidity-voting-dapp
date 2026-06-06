# Housing Price Prediction Using Regression Analysis

## Overview

This project applies regression-based machine learning techniques to predict housing prices using the Boston Housing Dataset. The workflow covers the complete predictive analytics pipeline, including data preprocessing, feature scaling, model training, cross-validation, regularization, and performance evaluation.

The objective is to identify factors influencing property values and build predictive models capable of estimating housing prices from socioeconomic and housing-related features.

---

## Dataset

The project uses the Boston Housing Dataset containing demographic, economic, and housing-related attributes such as:

* Crime Rate (CRIM)
* Residential Land Zoning (ZN)
* Number of Rooms (RM)
* Property Tax Rate (TAX)
* Pupil-Teacher Ratio (PTRATIO)
* Lower Status Population Percentage (LSTAT)
* Median House Value (MEDV)

Target Variable:

* **MEDV** – Median value of owner-occupied homes

---

## Methodology

### Data Preprocessing

* Removed missing values
* Separated feature and target variables
* Applied StandardScaler for feature normalization
* Performed train-test splitting for model evaluation

### Regression Modeling

* Implemented Linear Regression using Scikit-learn
* Generated housing price predictions on unseen data
* Evaluated predictive performance using RMSE

### Model Validation

* Applied K-Fold Cross Validation to assess model stability
* Compared performance across multiple validation folds

### Regularization

* Implemented Ridge Regression to reduce model complexity
* Explored the impact of L2 regularization on regression coefficients
* Improved model robustness against overfitting

### Statistical Analysis

* Used StatsModels for regression summary analysis
* Examined feature significance and model statistics

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* StatsModels
* Matplotlib

---

## Evaluation Metrics

* Root Mean Squared Error (RMSE)
* Mean Absolute Error (MAE)
* Cross Validation Score

---

## Key Learning Outcomes

* Data preprocessing and feature scaling
* Predictive analytics using regression models
* Model validation through cross-validation
* Regularization using Ridge Regression
* Performance evaluation and statistical interpretation

---

## Repository Structure

```text
Housing-Price-Prediction-Regression/
│
├── Housing_Price_Prediction.ipynb
├── README.md
└── dataset/
```
