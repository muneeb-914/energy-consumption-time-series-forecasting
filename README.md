# Energy Consumption Time Series Forecasting

## Project Overview

This project forecasts short-term household energy consumption using historical time-series data.

Three forecasting approaches were compared:
- ARIMA
- Prophet
- XGBoost

The project includes:
- Time series preprocessing
- Feature engineering
- Model evaluation
- Forecast visualization

---

## Dataset

Dataset Used:
Household Power Consumption Dataset

Main Feature:
- Global Active Power

---

## Objectives

- Parse and preprocess time-series data
- Resample energy consumption data
- Engineer temporal features
- Train forecasting models
- Compare model performance using MAE and RMSE
- Visualize actual vs forecasted energy usage

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Prophet
- XGBoost
- Scikit-learn

---

## Models Used

### ARIMA
Classical statistical forecasting model for time-series analysis.

### Prophet
Facebook Prophet model for trend and seasonality forecasting.

### XGBoost
Machine learning regression model using engineered time features.

---

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## Key Insights

- Time-based patterns strongly influence energy consumption.
- Feature engineering improves machine learning forecasting performance.
- Different forecasting models produce different prediction behaviors.
- Visual comparison helps evaluate forecast quality.

---

## Project Structure

```text
energy-consumption-time-series-forecasting/
│
├── data/
├── images/
├── notebook/
├── README.md
├── requirements.txt
```

---

## Results

The forecasting models successfully captured short-term energy usage patterns and produced meaningful predictions for household energy consumption.

---

## Author

Muneeb Ur Rehman