# FUTURE_ML_01: Sales & Demand Forecasting

## Project Overview
This project is an end-to-end Machine Learning pipeline for Sales and Demand Forecasting. It was created as a submission for an ML internship task. The goal is to predict future sales based on historical data using time-series forecasting techniques.

## Dataset
The project uses the public **Rossmann Store Sales** dataset. It contains daily sales data for multiple stores over several years.

## Key Features
* **Data Cleaning & EDA**: Handling dates, aggregating daily sales, and visualizing trends.
* **Feature Engineering**: Extracted date parts (Year, Month, Day), Lag features (previous day sales), and Rolling Means (7-day moving average).
* **Modeling**: Built and compared two models:
  * Linear Regression
  * ARIMA (AutoRegressive Integrated Moving Average)
* **Evaluation**: Evaluated models using MAE, RMSE, and MAPE.
* **Visualizations**: Matplotlib plots for Actual vs. Predicted sales and overall trends.
* **Business Insights**: Summary of peak demand, seasonality, and model performance.

## Files in this Repository
* `Sales_Demand_Forecasting.ipynb`: The main Jupyter Notebook containing all the code, comments, and visualizations.
* `requirements.txt`: List of Python packages needed to run the notebook.

## How to Run
1. Clone this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open `Sales_Demand_Forecasting.ipynb` in Jupyter Notebook or JupyterLab.
4. Run all cells to download the dataset and see the results!

**Author:** Jashwanth (ML Intern)
