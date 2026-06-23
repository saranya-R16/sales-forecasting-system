# SALES FORECASTING SYSTEM

## Project Overview

The Sales Forecasting System is a machine learning and time-series forecasting project developed using the Rossmann Store Sales dataset from Kaggle. The objective of this project is to predict future sales trends and support business decision-making related to inventory management, demand planning, and promotional strategies.

The project evaluates multiple forecasting approaches, including ARIMA, Prophet, and Long Short-Term Memory (LSTM) neural networks, and visualizes forecasting results through an interactive Power BI dashboard.

---

## Objectives

- Analyze historical retail sales data.
- Identify sales trends and seasonal patterns.
- Develop forecasting models using statistical and deep learning techniques.
- Compare model performance using standard evaluation metrics.
- Generate future sales forecasts.
- Create an interactive Power BI dashboard for business users.

---

## Dataset

**Dataset Name:** Rossmann Store Sales

**Source:** Kaggle

### Features Used

- Store
- Date
- Sales
- Customers
- Promo
- Open
- CompetitionDistance
- StoreType

---

## Project Structure

```text
sales-forecasting-system/
│
├── data/
│   ├── raw/
│   │   └── rossmann-store-sales/
│   │       ├── train.csv
│   │       └── store.csv
│   │
│   └── processed/
│       ├── cleaned_sales_data.csv
│       └── forecast_output.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Forecasting.ipynb
│   └── 03_PowerBI_Preparation.ipynb
│
├── models/
│   └── lstm_model.h5
│
├── dashboard/
│   └── Sales_Forecasting_Dashboard.pbix
│
├── reports/
│   └── Deliverable_Report.docx
│
└── README.md
```


## Data Preprocessing

The following preprocessing steps were performed:

* Converted Date column to datetime format.
* Handled missing values.
* Removed closed-store records.
* Aggregated daily sales into weekly sales.
* Performed time-series transformation.
* Scaled data using MinMaxScaler.
* Created sequences for LSTM model training.

---

## Exploratory Data Analysis

Exploratory Data Analysis was conducted to understand historical sales behavior.

### Key Findings

* Strong weekly seasonality observed.
* Promotional campaigns increased sales.
* Certain stores consistently generated higher revenue.
* Sales exhibited recurring trends and fluctuations.

### Visualizations

* Sales Trend Analysis
* Seasonal Decomposition (STL)
* Sales Distribution
* Weekly Sales Patterns

---

## Time Series Decomposition

Seasonal Trend decomposition using Loess (STL) was applied.

### Components

* Trend
* Seasonality
* Residuals

### Stationarity Test

* **ADF Statistic:** -3.9019
* **p-value:** 0.0020

Since the p-value is less than 0.05, the time series was considered stationary and suitable for forecasting.

---

## Forecasting Models

### 1. ARIMA

ARIMA was implemented as a baseline statistical forecasting model.

### 2. Prophet

Prophet was used to capture trend and seasonality.

### 3. LSTM (Best Performing Model)

Long Short-Term Memory networks were implemented for deep learning-based forecasting.

### LSTM Architecture

<pre class="overflow-visible! px-0!" data-start="3104" data-end="3180"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>LSTM Layer (64 Units)</span><br/><span>↓</span><br/><span>Dropout Layer (0.2)</span><br/><span>↓</span><br/><span>Dense Output Layer</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

### Model Summary

<pre class="overflow-visible! px-0!" data-start="3201" data-end="3422"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Layer (type)          Output Shape      Parameters</span><br/><br/><span>LSTM                  (None, 64)        16,896</span><br/><span>Dropout               (None, 64)        0</span><br/><span>Dense                 (None, 1)         65</span><br/><br/><span>Total Parameters: 16,961</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

---

## Model Evaluation

The following metrics were used:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* Mean Absolute Percentage Error (MAPE)

### LSTM Performance

| Metric | Value                       |
| ------ | --------------------------- |
| MAE    | 6,412,084.32                |
| MAPE   | 14.09%                      |
| RMSE   | Generated During Evaluation |

The LSTM model achieved the best forecasting performance among the evaluated approaches.

---

## Forecast Generation

Future sales forecasts were generated using the trained LSTM model.

### Forecast Output

The generated forecast includes:

* Date
* Predicted Sales
* Lower Bound
* Upper Bound

### Exported File

<pre class="overflow-visible! px-0!" data-start="4044" data-end="4090"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>data/processed/forecast_output.csv</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

---

## Power BI Dashboard

An interactive Power BI dashboard was created to visualize forecasting results.

### Dashboard Features

* Total Forecasted Sales
* Average Forecasted Sales
* Forecast Trend Visualization
* Forecast Confidence Bounds
* Model Performance Overview
* Business Insights

---

## Business Recommendations

### Inventory Planning

Increase inventory levels before forecasted demand peaks.

### Promotion Strategy

Schedule marketing campaigns during historically high-performing periods.

### Demand Monitoring

Monitor stores with volatile sales behavior.

### Performance Tracking

Continuously track:

* MAE
* RMSE
* MAPE
* Forecast Accuracy

---

## Limitations

* Limited feature set.
* External factors such as weather and economic indicators were not included.
* Model performance may vary with changing business conditions.

---

## Future Improvements

* Hyperparameter tuning of LSTM.
* Ensemble forecasting techniques.
* Automated retraining pipeline.
* Real-time forecasting deployment.
* Cloud-based implementation.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Statsmodels
* Scikit-learn
* TensorFlow / Keras
* Prophet
* Power BI
* Jupyter Notebook

---

## Conclusion

This project successfully developed a Sales Forecasting System capable of predicting future retail sales using historical Rossmann Store Sales data. Multiple forecasting approaches were evaluated, including ARIMA, Prophet, and LSTM. Among these models, the LSTM network demonstrated the strongest forecasting performance by effectively capturing temporal sales patterns and seasonal trends.

The generated forecasts provide valuable insights for inventory planning, demand management, and promotional decision-making. The Power BI dashboard further enhances business usability by presenting forecast results through interactive visualizations.

Overall, the project demonstrates how machine learning and time-series forecasting techniques can support data-driven decision-making and improve operational efficiency in the retail industry.

---

**Author:** Saranya R
**Project:** Sales Forecasting System
**Dataset:** Rossmann Store Sales (Kaggle)
**Tools:** Python, Pandas, ARIMA, Prophet, LSTM, Power BI
**Year:** 2026
