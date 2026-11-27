# 📈 Cryptocurrency Price Prediction with XGBoost

**🐍 Python 3.8+** &nbsp;|&nbsp; **⚡ XGBoost Regressor** &nbsp;|&nbsp; **📓 Jupyter Notebook** &nbsp;|&nbsp; **✅ Status: Completed**


An end-to-end machine learning project that analyzes historical market trends and forecasts the prices of major cryptocurrencies—including **Bitcoin (BTC)**, **Dogecoin (DOGE)**, and other digital assets—using **Extreme Gradient Boosting (XGBoost)**.

---

## 🎯 Project Highlights
* **Multi-Asset Analysis:** Covers historical price behavior and volatility across multiple leading cryptocurrencies.
* **Gradient Boosted Modeling:** Leverages XGBoost Regressor to capture non-linear market patterns and temporal price dynamics.
* **Visual Insights:** Includes time-series trend plots, feature relationships, and actual-vs-predicted price comparisons.

## 🔄 Machine Learning Workflow
1. **Data Preprocessing:** Handling missing values, formatting timestamps, and structuring historical OHLCV (Open, High, Low, Close, Volume) data.
2. **Exploratory Data Analysis (EDA):** Visualizing long-term price movements, volatility spikes, and market correlations.
3. **Feature Engineering:** Creating lag features, rolling statistics, and time-based indicators to strengthen predictive power.
4. **Model Training & Evaluation:** Splitting historical data chronologically, training the XGBoost model, and evaluating forecast accuracy using standard regression metrics (**RMSE**, **MAE**, and **R²**).

## 📂 Repository Structure
```text
Bitcoin-dogecoin-etc_price_prediction_XGBoost/
├── dataset/                                              # Historical cryptocurrency price datasets
├── Bitcoin,dogecoin,etc_price_prediction_XGBoost.ipynb   # Main notebook (EDA, training, & evaluation)
└── README.md                                             # Project documentation
```

## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning:** XGBoost, Scikit-Learn
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd Bitcoin-dogecoin-etc_price_prediction_XGBoost
   ```

2. **Install dependencies**
   ```bash
   pip install xgboost pandas numpy scikit-learn matplotlib seaborn jupyter
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook "Bitcoin,dogecoin,etc_price_prediction_XGBoost.ipynb"
   ```

## ⚠️ Disclaimer
This project is built for **educational and portfolio purposes only**. Cryptocurrency markets are highly volatile, and model predictions should not be taken as financial or investment advice.
