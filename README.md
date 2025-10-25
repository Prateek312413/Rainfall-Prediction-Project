# Rainfall Prediction in Australia

A machine learning project to predict whether it will rain tomorrow in Australia based on today's weather.

## Project Overview

This project uses the "Rain in Australia" dataset from Kaggle to build a complete data science pipeline. The key steps include:
- **Data Cleaning:** Handled over 145,000 rows, imputing missing values for both numerical and categorical features.
- **Pre-processing:** Used `StandardScaler` to scale numerical features and `One-Hot-Encoding` for categorical features.
- **Class Imbalance:** Solved the imbalanced dataset (more "No Rain" days) using **SMOTE** (Synthetic Minority Over-sampling TEchnique).
- **Model Training:** Trained a **Random Forest Classifier** and used `GridSearchCV` to find the best hyperparameters.

## Final Model Performance
* **Accuracy:** [Enter your accuracy, e.g., 86%]
* **Key Finding:** The model is particularly good at predicting "No Rain" and performs reasonably well for "Rain," thanks to SMOTE.

## How to Run This Project
1.  Clone this repository.
2.  Download the dataset from [Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package) and place `weatherAUS.csv` in the folder.
3.  Install the required libraries:
    ```bash
    pip install -r requirements.txt
    ```
4.  Run the `Rainfall_Prediction.ipynb` notebook.