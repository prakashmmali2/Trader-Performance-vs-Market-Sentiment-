# 📊 Trader Performance vs Market Sentiment  
### Fear & Greed Impact Analysis on Hyperliquid Traders

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Computing-blue?logo=numpy)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikit-learn)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green?logo=plotly)
![License](https://img.shields.io/badge/License-MIT-success)

---

## 📌 Project Overview

This project analyzes how **Bitcoin market sentiment (Fear & Greed Index)** impacts trader performance on the Hyperliquid exchange.

The analysis focuses on:

- 📈 Profitability (PnL)
- 🎯 Win Rate
- 💰 Trading Volume
- ⚖️ Risk Exposure
- 🤖 Predictive Modeling

The objective is to generate **data-driven trading insights** and evaluate whether sentiment regimes influence trader outcomes.

---

## 📂 Datasets Used

### 1️⃣ Bitcoin Fear & Greed Index
- `timestamp`
- `value`
- `classification`
- `date`

Daily sentiment classifications:
- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

---

### 2️⃣ Hyperliquid Historical Trader Data
Key Columns:
- `Account`
- `Execution Price`
- `Size USD`
- `Side`
- `Timestamp IST`
- `Closed PnL`
- `Fee`
- `Trade ID`

---

# 🛠 Methodology

---

## 🔹 Step 1: Data Cleaning

- Removed duplicate trades
- Parsed timestamps (`%d-%m-%Y %H:%M`)
- Converted to daily frequency
- Merged trader dataset with sentiment dataset on date
- Dropped missing sentiment rows

---

## 🔹 Step 2: Feature Engineering

Daily trader-level metrics created:

| Feature | Description |
|----------|-------------|
| `daily_pnl` | Total PnL per day |
| `trade_count` | Number of trades per day |
| `avg_trade_size_usd` | Average trade size |
| `total_volume_usd` | Total traded volume |
| `win_rate` | % profitable trades |
| `long_short_ratio` | Buy vs Sell ratio |
| `pnl_volatility` | Standard deviation of PnL |
| `sentiment_encoded` | Encoded sentiment regime |

---

# 📊 Exploratory Analysis

---

## 1️⃣ Fear vs Greed Profitability

### Findings:

- 📈 Average PnL is higher during Fear regimes
- 📊 Volatility is highest during Extreme Fear
- 🎯 Win rate slightly increases during Greed

### Interpretation:

Fear regimes create larger price swings → higher opportunity but higher risk.

---

## 2️⃣ Volume Segmentation

Traders segmented into:
- High Volume Traders
- Low Volume Traders

### Findings:

- High-volume traders outperform consistently
- Performance gap widens during Fear periods
- Low-volume traders show weaker regime sensitivity

---

## 3️⃣ Risk Analysis

PnL Standard Deviation:

- Highest during Fear
- Lower during Greed

This confirms:
- Fear = High Risk, High Reward
- Greed = Lower Volatility Environment

---

# 🤖 Machine Learning Models

---

## 🎯 Classification Model

Goal: Predict if daily PnL is profitable (1/0)

Model: Random Forest Classifier

Results:
- Accuracy ≈ 70%

Most Important Features:
1. `total_volume_usd`
2. `avg_trade_size_usd`
3. `trade_count`
4. `sentiment_encoded`

Conclusion:
Behavioral features outperform sentiment as predictors.

---

## 📈 Regression Model

Goal: Predict daily PnL

Model: Random Forest Regressor

Performance:
- MAE ≈ 4,921 USD

Interpretation:
Moderate predictive ability due to financial market randomness.

---

# 💡 Strategy Recommendations

---

## ✅ Strategy 1: Volatility Allocation

During Fear regimes:
- Increase allocation to high-volume traders
- Apply strict risk limits

---

## ✅ Strategy 2: Greed Regime Adjustment

During Greed:
- Reduce trade frequency
- Lower average position size
- Focus on consistency


# ▶️ Installation & Execution

### Install Dependencies

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run Notebook

Open:

```
trader_sentiment_analysis.ipynb
```

Run all cells sequentially.

---

# 📌 Key Takeaways

- Trader profitability increases during Fear regimes
- Volume & trade frequency drive performance
- Sentiment influences risk exposure
- Behavioral features outperform sentiment in prediction
- Predictive modeling shows moderate but meaningful signal

---

# 🚀 Future Enhancements

- Add leverage-based segmentation
- Incorporate BTC price volatility
- Time-series modeling with lag features
- Cross-validation improvements
- Deploy Streamlit dashboard

---

# ⭐ Conclusion

This project demonstrates:

- Data preprocessing & feature engineering
- Regime-based financial analysis
- Risk modeling
- Machine learning application
- Strategy derivation from quantitative insights
