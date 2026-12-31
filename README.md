# ⚡ Building Energy Consumption Prediction

A Machine Learning regression project that predicts building electricity consumption (in kWh) based on environmental and operational factors using **Multiple Linear Regression**.

## 📌 Overview
Accurate energy forecasting helps power grids and smart buildings optimize electricity usage and reduce waste. This project trains a regression model on real-world sensor and building data from Kaggle to estimate total energy load.

## 📊 Features Used
- **Temperature (°C):** Ambient outdoor temperature
- **Humidity (%):** Relative humidity level
- **Square Footage:** Total building area
- **Occupancy:** Number of people inside the building
- **Renewable Energy:** Energy contribution from renewable sources
- **Target (`EnergyConsumption`):** Total electrical energy consumed (kWh)

## 🛠️ Tech Stack
- **Language:** Python 3
- **Data Manipulation:** Pandas
- **Machine Learning:** Scikit-Learn (`LinearRegression`, `train_test_split`, `r2_score`, `mean_absolute_error`)
- **Visualization:** Matplotlib
- **Environment:** Google Colab

## 🚀 How to Run
1. Open the `energyconservation.ipynb` notebook directly in **Google Colab** using the badge at the top of the file.
2. Upload the `Energy_consumption.csv` dataset from [Kaggle](https://kaggle.com).
3. Run all cells sequentially to train the model, print accuracy metrics, and generate the **Actual vs. Predicted** regression plot.
