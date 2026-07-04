# Trader Performance vs Market Sentiment Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance on Hyperliquid.

Using Python, Pandas, and Seaborn, the analysis investigates whether market sentiment influences profitability, trading activity, leverage behavior, and trader performance.

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Dataset

- Bitcoin Fear & Greed Index
- Hyperliquid Historical Trader Data

---

## Project Workflow

- Data Cleaning
- Data Preparation
- Feature Engineering
- Exploratory Data Analysis
- Trader Segmentation
- Business Insights
- Strategy Recommendations

---

## Key Findings

- Extreme Greed delivered the highest average profitability.
- Fear periods resulted in larger average trade sizes.
- Long positions dominated across all market conditions.
- Frequent traders generated higher cumulative profits but not necessarily better win rates.
- Profitability was concentrated among a small number of trader accounts.

---

## Recommendations

- Reduce leverage during Fear periods.
- Increase participation selectively during Greed periods.
- Monitor trading frequency to avoid overtrading.

---

## Repository Structure

```
data/
notebook.ipynb
README.md
requirements.txt
```

## Methodology

The analysis began with cleaning and validating the two datasets before converting timestamps into daily dates for alignment. After merging the Fear & Greed Index with Hyperliquid trading data, additional features such as win indicators, trade types, and trader-level summaries were created. Exploratory Data Analysis was then performed using summary statistics and visualizations to evaluate profitability, trading behavior, and trader segmentation across different market sentiment conditions.

## Key Insights

- Extreme Greed generated the highest average profitability and win rate.
- Fear periods showed the largest average trade sizes, indicating greater risk-taking.
- Long positions dominated trading activity across all market conditions.
- Frequent traders earned higher cumulative profits but did not consistently achieve higher win rates.
- A relatively small number of trader accounts contributed a large share of total realized profits.

## Strategy Recommendations

- Reduce leverage during Fear periods to minimize downside risk.
- Increase trading activity selectively during Extreme Greed while maintaining disciplined risk management.
- Monitor trading frequency to avoid overtrading, as higher activity alone does not guarantee improved profitability.