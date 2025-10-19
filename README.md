# 📈 Retail Revenue Forecasting (Python + Prophet)

![Forecast Preview](https://github.com/mervemineseker/Retail-Revenue-Forecasting-Python-Prophet-/blob/main/retail_forecast.png)

## 📋 Project Overview
Time series model using **Facebook Prophet** to forecast retail daily sales for the next 90 days.  
Includes data prep, model training, forecast visualization, and exportable results.

---

## 🎯 Objectives
- Prepare daily sales time series (date → `ds`, sales → `y`)
- Train Prophet with weekly & yearly seasonality
- Generate **90-day forecast** with uncertainty intervals
- Export plots and forecast table (CSV)

---

## 🧩 Dataset
Custom retail dataset with:
- `data` (date), `venda` (sales), `estoque` (stock), `preco` (price)

Renamed for Prophet:
- `ds` = date, `y` = sales

---

## ⚙️ Tech Stack
- **Python 3**, **pandas**, **matplotlib**
- **prophet** (Facebook/Meta Prophet)

---

## 🔑 Key Steps
1. **Data prep:** convert date, clean, aggregate to daily, rename to `ds`, `y`
2. **Modeling:** Prophet with weekly & yearly seasonality (additive)
3. **Forecast:** 90-day future dataframe, predict with intervals
4. **Outputs:** charts (`.png`) + forecast table (`.csv`)

---

## 📊 Results
- Files generated:
  - `retail_forecast.png` – overall forecast (history + future)
  - `retail_forecast_components.png` – components (trend, weekly, yearly)
  - `retail_forecast_90d.csv` – `ds, yhat, yhat_lower, yhat_upper`

---

## 🖼️ Visuals
![Forecast] (https://github.com/mervemineseker/Retail-Revenue-Forecasting-Python-Prophet-/blob/main/retail_forecast.png)
![Components] (https://github.com/mervemineseker/Retail-Revenue-Forecasting-Python-Prophet-/blob/main/retail_forecast_components.png)

---

## 🧠 Insights
- Clear **weekly effect** observed; **yearly seasonality** captures broader cycles.
- Forecast provides **yhat** (point) with **lower/upper** intervals for risk-aware planning.
- Baseline model can be extended with **regressors** (e.g., `estoque`, `preco`) for driver-based forecasts.

---

## 📁 Repository Structure
