# 📈 Stock Price Prediction using Machine Learning

An end-to-end Machine Learning project that predicts future stock closing prices using historical market data and technical indicators. The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, regression model comparison, and an investment decision support system that generates **Buy**, **Sell**, or **Hold** recommendations.

---

## 🚀 Project Overview

Financial markets generate large volumes of time-series data that can be analyzed to identify patterns and forecast future price movements. This project leverages Machine Learning algorithms and technical analysis indicators to predict the next day's stock closing price.

The complete workflow covers data collection, preprocessing, feature engineering, model training, evaluation, visualization, and investment recommendation generation.

---

## 🎯 Objectives

- Predict the next day's stock closing price.
- Perform comprehensive Exploratory Data Analysis (EDA).
- Generate technical indicators for improved forecasting.
- Compare multiple Machine Learning regression models.
- Evaluate models using standard regression metrics.
- Provide Buy, Sell, or Hold investment recommendations.

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost, LightGBM, CatBoost |
| Technical Analysis | TA Library |
| Development | Jupyter Notebook |

---

## 📂 Dataset

**Source:** Yahoo Finance Historical Stock Market Data

### Features

- Date
- Open
- High
- Low
- Close
- Adjusted Close
- Volume

---

# 📊 Project Workflow

## 1️⃣ Data Collection

- Imported historical stock price data
- Loaded dataset into Pandas
- Verified dataset structure

---

## 2️⃣ Data Preprocessing

- Missing value handling
- Duplicate removal
- Date formatting
- Data sorting
- Data cleaning

---

## 3️⃣ Exploratory Data Analysis (EDA)

The notebook includes detailed visual analysis such as:

- Stock Closing Price Trend
- Trading Volume Analysis
- Daily Return Distribution
- Correlation Heatmap
- Moving Average Analysis
- Rolling Statistics
- RSI Analysis
- MACD Analysis
- Bollinger Bands
- Volatility Analysis

---

## 4️⃣ Feature Engineering

### Trend Indicators

- SMA (10,20,50)
- EMA (10,20)

### Momentum Indicators

- RSI
- MACD
- MACD Signal
- MACD Histogram

### Volatility Indicators

- Bollinger Upper Band
- Bollinger Lower Band
- Bollinger Middle Band

### Statistical Features

- Daily Return
- Rolling Mean
- Rolling Standard Deviation
- Volatility

### Lag Features

- Lag 1
- Lag 2
- Lag 3
- Lag 5
- Lag 10

### Date Features

- Year
- Month
- Quarter
- Weekday

---

## 🎯 Target Variable

The model predicts:

> **Next Day Closing Price**

---

# 🤖 Machine Learning Models

The following regression algorithms were implemented and compared:

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor
- LightGBM Regressor
- CatBoost Regressor

---

# 📏 Evaluation Metrics

Performance was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- R² Score

---

# 📈 Visualizations

The project includes:

- Closing Price Trend
- Trading Volume
- Correlation Heatmap
- Moving Average Charts
- RSI Indicator
- MACD Indicator
- Bollinger Bands
- Actual vs Predicted Prices
- Residual Analysis
- Feature Importance

---

# 💡 Investment Decision Support

The prediction model generates a simple investment recommendation:

| Recommendation | Condition |
|---------------|-----------|
| 📈 Buy | Predicted Price > Current Price |
| 📉 Sell | Predicted Price < Current Price |
| ➖ Hold | Predicted Price ≈ Current Price |

---

# 📁 Repository Structure

```text
stock-price-prediction-ml/
│
├── data/
│   └── yahoo_data.xlsx
│
├── notebooks/
│   └── Stock_Price_Prediction.ipynb
│
├── images/
│   ├── stock_price_trend.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   └── actual_vs_predicted.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/stock-price-prediction-ml.git
```

Navigate to the project folder:

```bash
cd stock-price-prediction-ml
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

# 📌 Future Enhancements

- Deep Learning (LSTM & GRU)
- Transformer-based Forecasting
- Hyperparameter Tuning
- Real-time Stock Prediction
- Streamlit Dashboard
- Portfolio Optimization
- News Sentiment Analysis
- Risk Analysis Dashboard
- Model Deployment using Flask/FastAPI

---

# 📚 Key Learning Outcomes

- Financial Time Series Analysis
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Technical Indicator Analysis
- Machine Learning Regression
- Model Evaluation
- Data Visualization
- Investment Decision Support

---

# 👨‍💻 Author

**Dhruv Bhatia**

**Post Graduate Diploma in Data Science**

**Skills:** Python • SQL • Machine Learning • Data Analysis • Power BI • Stock Market Analytics

---

## ⭐ If you found this project useful, consider giving it a star!
