**📦 Smart Grocery Expiry Predictor 🥦🥛**

A machine learning project that predicts the remaining shelf life of grocery items using factors like food type, quantity, and storage conditions. The goal is to help reduce food waste and improve grocery management.

📌 Project Overview: 
Food waste often occurs because people are unsure how long groceries remain fresh.
This project uses machine learning to estimate the days until expiry of grocery items based on purchase details and storage conditions.

🎯 Objectives: 
Analyze factors affecting food spoilage
Perform data preprocessing and EDA
Train a Linear Regression model
Compare performance with KNN
Evaluate models using regression metrics

📊 Dataset: 
Source: Kaggle – Food Expiry Dataset
Rows: 500
Features: 15
Target: days_until_expiry

Key features include:
Purchase month & day
Quantity purchased
Food category indicators
Storage conditions (freezer, fridge, pantry)

⚙️ Technologies Used: 
Python
Pandas & NumPy
Matplotlib & Seaborn
Scikit-learn
Google Colab

🔎 Exploratory Data Analysis
EDA was performed using visualizations such as:
Correlation heatmap
Distribution of expiry days
Quantity vs expiry scatter plot
Storage condition vs shelf life
These help identify patterns between features and expiry time.

🤖 Models Used: 
Linear Regression: Primary model for predicting remaining shelf life.
K-Nearest Neighbors (KNN): Used for comparison.
Parameter used: n_neighbors = 5[For K-nn].

📈 Evaluation Metrics: 
Model performance was evaluated using:
MSE – Mean Squared Error
MAE – Mean Absolute Error
RMSE – Root Mean Squared Error
R² Score

📊 Results: 
Results were visualized using:
Actual vs Predicted Shelf Life plot
Model comparison graph (Linear Regression vs KNN)
The model shows reasonable prediction accuracy for estimating grocery expiry time.

🔮 Future Improvements: 
Include temperature and humidity data
Use larger datasets
Try advanced models like Random Forest or XGBoost

📌 Conclusion: 
This project demonstrates how machine learning can help predict food expiry and reduce household food waste.
