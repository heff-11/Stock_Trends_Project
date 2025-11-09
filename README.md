# AAPL vs MSFT Stock Analysis (2005–2017)

## Overview
This project analyzes the historical stock performance of Apple (AAPL) and Microsoft (MSFT) over the period 2005–2017. Using daily stock price data, we compute returns, cumulative growth, and rolling metrics to compare the risk and return profiles of both companies.

## Purpose
The analysis aims to:
- Compare cumulative and short-term performance of AAPL vs MSFT.
- Visualize volatility, rolling mean, Sharpe ratio, and correlation.
- Identify trends and key periods of risk-adjusted performance.

## Data
- Daily stock price data for Apple (AAPL) and Microsoft (MSFT) from 2005–2017.
- Sources: [[Dow Jones Stock Index Historical Stock Data]](https://www.kaggle.com/datasets/szrlee/stock-time-series-20050101-to-20171231?resource=download)

## Methodology
1. Load and preprocess stock price data.
2. Calculate daily returns, cumulative quarterly and yearly growth.
3. Compute rolling metrics:
   - 20-day rolling mean
   - 20-day rolling volatility
   - 20-day rolling Sharpe ratio
   - 20-day rolling correlation between AAPL and MSFT
4. Visualize trends through line plots for prices, cumulative growth, and rolling metrics.

## Key Findings
- **Cumulative Growth:** Apple (AAPL) significantly outperformed Microsoft (MSFT) over 2005–2017.
- **Volatility & Risk-Adjusted Returns:** Apple shows higher short-term volatility and higher rolling Sharpe ratios, indicating larger swings but better risk-adjusted returns during growth periods.
- **Correlation:** The 20-day rolling correlation shows that both stocks generally move together, though correlation fluctuates, providing periods of potential diversification.
- **Notable Events:** Major market events like the 2008 financial crisis and Apple's growth surge around 2010–2015 are clearly visible in both cumulative growth and rolling metrics.

## Project Structure

```text
project_folder/
│
├─ data/         # CSVs for AAPL and MSFT
├─ notebooks/    # Jupyter notebooks with analysis
├─ visuals/      # Saved plots for cumulative growth, rolling metrics, etc.
└─ README.md     # Project overview and summary

```

## Key Findings

### Total Percent Change (2005–2017)
- **Microsoft (MSFT):** 214.37%  
- **Apple (AAPL):** 1788.73%  

Apple significantly outperformed Microsoft in cumulative returns over this period.

### Cumulative Growth
- **Quarterly cumulative growth:** Apple’s cumulative index reached ~18 by 2018, whereas Microsoft reached ~3, demonstrating Apple’s superior compounding returns.
- **Yearly cumulative growth:** Both stocks experienced high volatility; Apple had stronger positive peaks but also deep negative years, particularly during 2008 and 2016.

### Rolling Metrics (20-Day Window)
- **Rolling mean:** Daily returns fluctuate sharply; Apple shows more extreme short-term returns than Microsoft.
- **Rolling volatility:** Both stocks spike during major events like the 2008–2009 financial crisis, with Apple’s volatility generally slightly higher.
- **Rolling Sharpe ratio:** Highlights periods of stronger risk-adjusted returns, with Apple outperforming Microsoft during most of the period.
- **Rolling correlation:** Predominantly positive (0.0–0.8), showing the stocks generally move together, but occasional dips near zero or negative reveal times of more independent behavior.

### Daily Closing Prices
- Apple experienced dramatic growth starting around 2010, while Microsoft’s growth was steadier and more moderate. These trends provide context for interpreting risk and return metrics.

## Interpretation & Insights

- Over 2005–2017, **Apple (AAPL)** achieved stronger cumulative growth than **Microsoft (MSFT)**.
- Rolling mean, volatility, Sharpe ratio, and correlation plots highlight trends in daily returns, risk-adjusted performance, and co-movement between the stocks.
- Cumulative growth plots (quarterly and yearly) visualize long-term performance beyond daily noise.
- Total percent change confirms that Apple significantly outperformed Microsoft over this timeframe.
- The rolling correlation indicates that while the stocks often move together, their co-movement is dynamic, suggesting periods where diversification benefits exist.

## Usage

1. Place the stock CSV files (`AAPL.csv`, `MSFT.csv`) in the `data/` folder.
2. Open the Jupyter notebook in `notebooks/` to reproduce the analysis and plots.
3. Generated plots are saved in the `visuals/` folder for reference or reporting.

## Dependencies

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- jupyter