# 🏠 House Price Prediction

## 📌 Overview

This project focuses on predicting house prices using machine learning regression models.
It includes data preprocessing, correlation analysis, feature selection, and model evaluation to build an accurate prediction system.

------------------------------------------------------------------------------------------------------------------------------------------

## 🔧 Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib & Seaborn

---------------------------------------------------------------------------------------------------------------------------------------

## 📊 Exploratory Data Analysis

* Performed data cleaning and preprocessing
* Handled missing values
* Used correlation heatmap to understand relationships between features
---------------------------------------------------------------------------------------------------------------------------------------
### 🔥 Key Insights

* **sqft_living**, **bathrooms**, and **sqft_above** showed strong positive correlation with price
* **bedrooms** had moderate influence
* Features like **sqft_lot** and **condition** showed weak correlation

👉 This helped in selecting important features for regression models.

---------------------------------------------------------------------------------------------------------------------------------------

## 🤖 Models Used

* Linear Regression
* Random Forest Regressor
* Decision Tree Regressor
* K-Nearest Neighbors (KNN)

---------------------------------------------------------------------------------------------------------------------------------------

## 📁 Dataset

Housing dataset containing features like:

* sqft_living
* bedrooms
* bathrooms
* sqft_above
* condition and more

---------------------------------------------------------------------------------------------------------------------------------------

## 🧠 Key Learning

* Importance of feature selection using correlation
* Comparison of regression models
* Handling real-world data for prediction

---------------------------------------------------------------------------------------------------------------------------------------

### 📊 Model Performance ###

The following models were trained and evaluated on the dataset:

| Model             | MAE ↓   | MSE ↓          | R² Score ↑ |
| ----------------- | ------- | -------------- | ---------- |
| Random Forest     | 131,769 | 34,838,496,844 | 0.435      |
| Linear Regression | 139,817 | 36,919,987,823 | 0.401      |
| KNN               | 169,290 | 55,047,746,844 | 0.107      |
| Decision Tree     | 180,309 | 63,715,230,511 | -0.033     |

---------------------------------------------------------------------------------------------------------------------------------------

## 🏆 Best Model

Random Forest performed the best with:

* Lowest MAE and MSE
* Highest R² score
---------------------------------------------------------------------------------------------------------------------------------------
## 📌 Conclusion

Random Forest was selected as the final model due to its superior performance and ability to capture non-linear relationships in the data.

