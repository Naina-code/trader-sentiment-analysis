# Trader Performance vs Market Sentiment
### Primetrade.ai — Data Science Intern Assignment

---

## Overview
This project analyzes how Bitcoin Fear/Greed sentiment relates to trader behavior and PnL on the Hyperliquid exchange.

## Repository Structure
```
├── trader_sentiment_analysis.ipynb   ← Main notebook (run this)
├── fear_greed_index.csv              ← Bitcoin Fear/Greed Index dataset
├── compressed_data_csv.gz            ← Hyperliquid trader data (compressed)
├── charts/                           ← All output charts (auto-created)s
└── README.md                         ← This file
```

## Setup & How to Run

### Requirements
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

### Run the Notebook
```bash
jupyter notebook trader_sentiment_analysis.ipynb
```
Or open it in VS Code / JupyterLab and run all cells top-to-bottom.

The notebook creates a `charts/` folder automatically and saves all 8 charts there.

---

## Methodology

### Data Preparation
- Loaded ~2,644 rows of daily Fear/Greed data and ~211,000 Hyperliquid trade rows
- Parsed timestamps from IST format (`dd-mm-yyyy HH:MM`), aligned both datasets on date
- Engineered daily per-trader metrics: PnL, win rate, trade frequency, long/short ratio, position size
- Simplified 5-class sentiment into 2 buckets: **Fear** (Extreme Fear + Fear) vs **Greed** (Neutral + Greed + Extreme Greed)

### Analysis
- Compared PnL and win rates across Fear vs Greed days using Mann-Whitney U test
- Measured behavioral shifts: trade frequency, position size, long/short bias
- Segmented traders into 3 independent axes:
  - High Size vs Low Size (by median avg position size)
  - Frequent vs Infrequent (by median trades/day)
  - Consistent Winners vs Inconsistent (win rate ≥ 55% AND total PnL > 0)

---

## Key Insights

1. **Sentiment correlates with aggregate profitability** — higher Fear/Greed index values show a measurable correlation with better aggregate daily PnL. Extreme Fear days see the worst outcomes overall.

2. **Long bias follows sentiment** — traders go more long on Greed days and shift toward shorts/flat on Fear days. The long ratio increases progressively from Extreme Fear to Extreme Greed.

3. **Consistent winners are resilient; inconsistent traders amplify losses on Fear days** — Consistent winners maintain positive PnL across both regimes, while Inconsistent traders lose disproportionately on Fear days, suggesting emotional/reactive trading.

---

## Strategy Recommendations

### Strategy 1: Fear Days → Reduce Size, Lean Short
During Fear days, reduce position sizes by ~30–40% and prefer short setups. High-size traders are hurt the most on Fear days. Avoid opening large long positions until sentiment recovers to at least Neutral.

### Strategy 2: Greed Days → Only Scale Up if Your Win Rate Justifies It
Consistent winners (trailing win rate ≥ 55%) can safely scale up on Greed days. Inconsistent traders who chase euphoria tend to over-trade. Rule: if your 30-day win rate is below 50%, stay at base position size even on Greed days.

---

## Bonus
- **Predictive Model**: Gradient Boosting classifier to predict next-day aggregate PnL direction (Positive/Negative) using sentiment index, lagged PnL, and trade volume features.
- **Trader Clustering**: KMeans (k=4) to identify behavioral archetypes: Smart Scalper, High-Risk Player, Hyperactive Trader, Casual Trader.
