# AI-Driven Energy Demand Prediction for Nagpur Substations (2024–2025)

![Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Framework](https://img.shields.io/badge/Framework-Prophet%20%7C%20TensorFlow-orange)

## Overview

This project implements an **Hourly Electricity Demand Forecasting System** for three major substations in Nagpur, India: **Ambazari**, **Khapri**, and **Indorama**.

The system utilizes a **Hybrid Machine Learning Architecture** (Prophet + GRU/LSTM) to predict short-term and medium-term energy demand. By combining historical hourly load data with daily weather metrics, the model captures both linear seasonal trends and complex, non-linear fluctuations caused by environmental factors.

This repository contains the full pipeline: data ingestion, preprocessing, feature engineering, visualization, and model training.

---

## Dataset Information

The analysis is based on data spanning **September 13, 2024, to September 12, 2025**.

### 1. Substation Load Data
Three CSV files (`Ambazari.csv`, `Khapri.csv`, `Indorama.csv`) containing hourly measurements.

| Column | Description |
| :--- | :--- |
| **timestamp** | Hourly timestamp (Timezone: Asia/Kolkata +05:30) |
| **regional_MW** | Total Regional Grid Load (MW) |
| **estimated_load_MW** | **Target Variable:** Load at specific substation (MW) |
| **substation** | Name of the substation (Ambazari, Khapri, Indorama) |
| **voltage_kV** | Voltage level of the substation |
| **lat, lon** | Geospatial coordinates |
| **capacity_MW_est** | Estimated maximum capacity |

### 2. Meteorological Data
One CSV file (`nagpurweather.csv`) containing daily weather metrics for Nagpur.

| Column | Description |
| :--- | :--- |
| **date** | Date of observation (00:00 timestamp) |
| **tavg** | Average Temperature (°C) |
| **tmin / tmax** | Minimum / Maximum Temperature (°C) |
| **prcp** | Precipitation (mm) |
| **wspd** | Wind Speed (km/h) |
| **pres** | Atmospheric Pressure (hPa) |

---

## Preprocessing Pipeline

All data processing logic is encapsulated in `code_file.ipynb`. Key steps include:

1.  **Data Ingestion & Merging:** Reading individual substation files and merging them with weather data based on date indices.
2.  **Imputation:** Forward-filling daily weather data to match hourly load resolution.
3.  **Feature Engineering:**
    * **Cyclic Time Features:** Converting `Hour`, `Month`, `Weekday` into Sine/Cosine components to preserve temporal continuity.
    * **Lag Features:** Creating rolling windows and lag steps for temporal context.
4.  **Scaling:** Normalizing numerical features using `MinMaxScaler` for Neural Network stability.
5.  **Splitting:** Strict chronological Train/Test split to prevent data leakage.

---

## Model Architecture

The project explores multiple forecasting approaches, culminating in a Hybrid Ensemble:

1.  **Baseline Models:**
    * Linear Regression (for trend estimation)
    * Random Forest & XGBoost (for feature importance analysis)
2.  **Primary Hybrid Model (Prophet + Deep Learning):**
    * **Component A (Prophet):** Models the linear trend, daily/weekly seasonality, and holiday effects.
    * **Component B (GRU/LSTM):** A Residual Corrector trained to predict the *error* of the Prophet model, capturing complex non-linear spikes.

---

## Evaluation Metrics

Model performance is evaluated using the following metrics:

* **RMSE (Root Mean Square Error):** Penalizes large errors (critical for grid safety).
* **MAE (Mean Absolute Error):** Measures average magnitude of errors.
* **MAPE (Mean Absolute Percentage Error):** Provides accuracy in percentage terms (useful for comparing substations of different sizes).
* **R² Score:** Goodness of fit.

---

## Project Structure

```text
Energy-Demand-Prediction/
│
├── data/
│   ├── Ambazari.csv          # Substation 1 Data
│   ├── Khapri.csv            # Substation 2 Data
│   ├── Indorama.csv          # Substation 3 Data
│   └── nagpurweather.csv     # Weather Data
│
├── code_file.ipynb           # Main Jupyter Notebook (Preprocessing + Training)
├── README.md                 # Project Documentation
├── requirements.txt          # Python Dependencies
