# Smart Grocery Expiry Predictor 🥦🥛

A Machine Learning project that predicts the **remaining shelf life of grocery items** based on factors such as food type, quantity, and storage conditions.
The goal of this project is to demonstrate how machine learning can help **reduce food waste and improve grocery management**.

## 📌 Project Overview

Food waste is a significant global issue. Many groceries are discarded because people are unsure about their actual freshness. Traditional expiry labels provide rough estimates and do not consider real storage conditions.

This project builds a **machine learning model** that predicts the **remaining days until expiry** for grocery items using features such as:
* Food category
* Quantity purchased
* Storage conditions
* Purchase time information
The system uses **Linear Regression** as the primary model and compares it with **K-Nearest Neighbors (KNN)**.

## 🎯 Objectives

* Analyze factors that influence grocery spoilage
* Perform **data preprocessing and exploratory data analysis (EDA)**
* Train a **Linear Regression model** for prediction
* Compare performance with **KNN regression**
* Evaluate model performance using regression metrics

## 📊 Dataset

**Source:** Kaggle – Food Expiry Dataset

### Dataset Specifications

| Attribute       | Description         |
| --------------- | ------------------- |
| Rows            | 500 records         |
| Columns         | 15 features         |
| Target Variable | `days_until_expiry` |

### Features

* purchase_month
* purchase_day_of_week
* quantity
* item_beverage
* item_dairy
* item_fruit
* item_grain
* item_meat
* item_snack
* item_vegetable
* storage_freezer
* storage_fridge
* storage_pantry

Target Variable:

* **days_until_expiry** – Remaining shelf life of the grocery item

## ⚙️ Technologies Used

* Python 🐍
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## 🔎 Exploratory Data Analysis (EDA)

The following visualizations were created to understand the dataset:

* Correlation Heatmap
* Distribution of Days Until Expiry
* Quantity vs Days Until Expiry
* Storage Condition vs Shelf Life
These visualizations help identify relationships between features and the target variable.


## 🤖 Machine Learning Models

### 1. Linear Regression

Used as the main model to predict remaining shelf life.

### 2. K-Nearest Neighbors (KNN)

Used for comparison with Linear Regression.

Parameter used:
n_neighbors = 5

## 📈 Model Evaluation

The models were evaluated using regression metrics:
* **MSE** – Mean Squared Error
* **MAE** – Mean Absolute Error
* **RMSE** – Root Mean Squared Error
* **R² Score** – Measures model fit
Lower error values and higher R² indicate better model performance.

## 📊 Results

The model predictions were visualized using:

* **Actual vs Predicted Shelf Life Plot**
* **Model Comparison Graph (Linear Regression vs KNN)**

These results show that the model can reasonably estimate the remaining shelf life of grocery items.

## 📂 Project Structure

Smart-Grocery-Expiry-Predictor/
│
├── dataset/
│   └── food_expiry_tracker.csv
│
├── notebooks/
│   └── Smart_Grocery_Expiry_Predictor.ipynb
│
├── model/
│   └── expiry_predictor_model.pkl
│
├── images/
│   └── graphs_and_visualizations
│
└── README.md

🔮 Future Improvements
Include additional features such as temperature and humidity
Use larger datasets
Try advanced models like:
Random Forest
XGBoost
Neural Networks

📌 Conclusion
This project demonstrates how machine learning can be applied to everyday problems like food waste. By predicting the remaining shelf life of groceries, users can make better decisions and reduce unnecessary waste.

