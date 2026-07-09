# Momentum Factor Optimization
# Finominal Quant Challenge – Junior Quantitative Role Assessment

---

# Project Overview

This project implements a **systematic monthly rebalanced momentum investment strategy** using historical stock prices and market capitalization data. The objective is to identify the optimal momentum lookback period that maximizes the **Annualized Sharpe Ratio** while strictly adhering to the portfolio construction rules provided in the assessment.

The strategy ranks stocks based on historical momentum, constructs a market-capitalization-weighted portfolio of the strongest-performing stocks, applies diversification constraints, and evaluates its historical performance through backtesting.

---

# Objective

The primary objective of this project is to:

- Construct a monthly rebalanced momentum portfolio.
- Hold exactly 10 stocks at every rebalance.
- Weight stocks according to market capitalization.
- Enforce a maximum position size of 20%.
- Test multiple momentum lookback periods.
- Identify the lookback period that produces the highest Annualized Sharpe Ratio.

---

# Dataset

Two historical datasets were provided:

## 1. Price Data

Contains historical daily closing prices for 30 stocks.

Used for:

- Daily Return Calculation
- Momentum Calculation
- Portfolio Performance

---

## 2. Market Capitalization Data

Contains historical daily market capitalization for the same 30 stocks.

Used for:

- Portfolio Weight Calculation
- Position Sizing
- 20% Weight Constraint

---

# Methodology

## Step 1 – Data Loading

The historical price and market capitalization datasets are imported into Pandas DataFrames.

---

## Step 2 – Data Cleaning

The datasets are prepared by:

- Converting dates into datetime format.
- Setting the date column as the DataFrame index.
- Converting stock columns into numeric values.
- Removing invalid or missing observations.

This ensures the datasets are suitable for time-series analysis.

---

## Step 3 – Daily Returns

Daily returns are calculated using:

\[
R_t=\frac{P_t}{P_{t-1}}-1
\]

These daily returns are used for evaluating portfolio performance throughout the backtest.

---

## Step 4 – Monthly Rebalance Dates

The portfolio is rebalanced on the **first trading day of every month**.

Historical data prior to 2006 is used only for computing the initial momentum values.

The backtest begins from the first trading day of 2006.

---

## Step 5 – Calculation Date

To eliminate look-ahead bias, all calculations are performed using information available **only on the trading day immediately preceding the rebalance date**.

This includes:

- Momentum
- Market Capitalization
- Portfolio Weights

---

## Step 6 – Momentum Signal

Momentum is calculated as:

\[
Momentum=\frac{P_t}{P_{t-L}}-1
\]

where **L** represents the momentum lookback period.

The following lookback periods are evaluated:

- 21 Trading Days
- 63 Trading Days
- 126 Trading Days
- 189 Trading Days
- 252 Trading Days

---

## Step 7 – Stock Ranking

Stocks are ranked in descending order according to their momentum scores.

Rank 1 represents the strongest momentum stock.

---

## Step 8 – Portfolio Construction

The strategy always maintains a portfolio containing exactly **10 stocks**.

### Buffer Rule

Existing holdings are retained if they remain within the **Top 12** momentum rankings.

Stocks ranked below 12 are removed and replaced by the highest-ranked stocks not already in the portfolio.

This reduces unnecessary portfolio turnover.

---

## Step 9 – Portfolio Weighting

The selected stocks are weighted according to their market capitalization:

\[
Weight_i=\frac{MarketCap_i}{\sum MarketCap}
\]

Larger companies therefore receive larger allocations.

---

## Step 10 – Maximum Position Constraint

A maximum position size of **20%** is enforced.

If any stock exceeds 20%, the excess allocation is redistributed proportionally among the remaining uncapped positions.

This process is repeated until:

- No position exceeds 20%.
- Portfolio weights sum to 100%.

---

## Step 11 – Historical Backtesting

The portfolio is simulated from the first trading day of 2006 until the final available trading day.

Between rebalance dates:

- Portfolio weights remain constant.
- Daily portfolio returns are computed.
- Portfolio performance is accumulated through time.

---

## Step 12 – Performance Evaluation

Each lookback period is evaluated using:

### Annualized Sharpe Ratio

\[
Sharpe=\frac{\mu}{\sigma}\times\sqrt{252}
\]

where

- μ = Mean Daily Portfolio Return
- σ = Standard Deviation of Daily Portfolio Returns

Risk-Free Rate = 0%

---

### Cumulative Return

Overall portfolio growth across the backtest period.

---

### CAGR

Compound Annual Growth Rate representing annualized portfolio growth.

---

## Step 13 – Optimization

The entire backtest is independently executed for each momentum lookback period:

- 21 Days
- 63 Days
- 126 Days
- 189 Days
- 252 Days

The optimal strategy is selected using the highest Annualized Sharpe Ratio.

---

# Output

The notebook produces:

- Optimal Momentum Lookback
- Annualized Sharpe Ratio
- Cumulative Return
- CAGR
- Equity Curve
- Results CSV

---

# Project Structure

```
Finominal_Quant_Challenge
│
├── data
│   ├── Test_price_data.csv
│   └── Test_mcap_data.csv
│
├── output
│   ├── final_results.csv
│   ├── best_strategy.csv
│   └── equity_curve.png
│
├── main.ipynb
├── README.md
└── requirements.txt
```

---

# Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib

---

# Key Concepts Demonstrated

- Time Series Analysis
- Quantitative Portfolio Construction
- Momentum Factor Investing
- Market Capitalization Weighting
- Portfolio Constraints
- Backtesting
- Performance Analytics
- Risk-Adjusted Performance Measurement
- Quantitative Research Workflow

---

# Assumptions

- Risk-Free Rate = 0%
- No transaction costs
- No slippage
- No taxes
- Fractional shares allowed
- Rebalancing occurs at the market close on the first trading day of each month.

---

# Future Improvements

The strategy can be extended by incorporating:

- Transaction Costs
- Slippage
- Sector Neutrality
- Volatility Filters
- Liquidity Constraints
- Dynamic Position Sizing
- Risk Parity Weighting
- Multi-Factor Signals
- Volatility Adjusted Momentum
- Walk-Forward Validation

---

# Conclusion

This project demonstrates the complete quantitative research workflow, beginning with raw financial data, generating momentum signals, constructing a constrained portfolio, performing historical backtesting, evaluating risk-adjusted performance, and selecting the optimal investment strategy through systematic optimization.

The implementation follows industry-standard quantitative research principles and provides a solid framework that can be extended into more advanced systematic trading strategies.