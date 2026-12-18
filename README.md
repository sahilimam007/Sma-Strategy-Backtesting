# SMA Strategy Optimization & Backtesting






## Overview

A Python-based quantitative backtesting engine designed to evaluate Simple Moving Average (SMA) crossover trading strategies using historical financial market data.

The project explores systematic trading, parameter sensitivity, portfolio performance and risk-adjusted returns through a modular and scalable backtesting framework.

## Key Features

- Historical market data extraction using Yahoo Finance.
- Dynamic generation of 15 unique SMA parameter combinations.
- Long-only trading strategy with automated position and signal generation.
- Lagged position-based return calculations to mitigate look-ahead bias.
- Compounded returns and portfolio equity curve generation.
- Buy & Hold benchmark comparison.
- Consolidated strategy performance evaluation.
- Equity curve and drawdown visualization.
- Modular architecture with 11 reusable Python functions.

## Strategy Methodology

The trading strategy uses two Simple Moving Averages with different lookback periods.

- **Long position:** Short-term SMA exceeds long-term SMA.
- **Cash position:** Short-term SMA is less than or equal to long-term SMA.

Trading positions are shifted by one period before calculating strategy returns to avoid using the current closing-price signal to capture returns that have already occurred.

### Parameter Space

The current implementation evaluates the following SMA periods:

`5, 10, 20, 50, 100, 200`

These generate 15 unique short-term and long-term SMA combinations dynamically, subject to the short period being smaller than the long period.

## Performance Metrics

| Metric                | Purpose                                    |
| --------------------- | ------------------------------------------ |
| Total Return          | Overall portfolio profitability            |
| CAGR                  | Annualized compounded growth               |
| Annualized Volatility | Variability of portfolio returns           |
| Sharpe Ratio          | Risk-adjusted performance                  |
| Maximum Drawdown      | Largest peak-to-trough portfolio decline   |
| Final Equity          | Portfolio value at the end of the backtest |

## Backtesting Pipeline

1. Download historical market data.
2. Clean and preprocess closing prices.
3. Calculate daily asset returns.
4. Generate valid SMA parameter combinations.
5. Generate trading positions and signals.
6. Calculate lagged strategy returns.
7. Construct cumulative returns and equity curves.
8. Evaluate performance and compare against Buy & Hold.

## Current Backtest Configuration

| Parameter             | Value                              |
| --------------------- | ---------------------------------- |
| Asset                 | Tata Consultancy Services (TCS.NS) |
| Data Frequency        | Daily                              |
| Historical Period     | Maximum available history          |
| Initial Capital       | INR 100,000                        |
| Annual Risk-Free Rate | 6%                                 |
| Annualization Factor  | 252 trading days                   |
| Strategy Type         | Long-only                          |

## Technology Stack

- **Python** — Core implementation
- **Pandas** — Financial time-series processing
- **NumPy** — Numerical computations
- **Matplotlib** — Financial visualization
- **yfinance** — Historical market data retrieval

## Installation

Clone the repository:

```bash
git clone https://github.com/sahilimam007/Sma-Strategy-Backtesting.git
cd Sma-Strategy-Backtesting
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Open `Sma_backtester.ipynb` in VS Code with the Python and Jupyter extensions installed. Select your Python kernel and run all cells.

## Current Limitations

The current implementation assumes frictionless trading and simplified execution. Transaction costs, slippage, liquidity constraints and interest earned on uninvested capital are not currently modeled.

Historical performance is evaluated on the available dataset without formal out-of-sample validation. Backtest results should not be interpreted as evidence of future profitability.

## Development Roadmap

- [x] Historical data extraction and preprocessing
- [x] SMA crossover strategy implementation
- [x] Financial performance metric calculations
- [x] Modular strategy generation
- [x] Dynamic parameter combination evaluation
- [x] Benchmark performance comparison
- [ ] Strategy ranking and comparison
- [ ] Transaction cost and slippage modeling
- [ ] Systematic parameter optimization
- [ ] Multi-asset backtesting
- [ ] In-sample and out-of-sample validation
- [ ] Walk-forward analysis
- [ ] Automated unit testing
- [ ] Portfolio-level backtesting

## Project Objectives

This project is an ongoing exploration of quantitative finance and financial software engineering, with particular emphasis on:

- Systematic trading research
- Financial mathematics and statistics
- Numerical computing
- Risk management
- Modular software architecture
- Reproducible quantitative analysis

## Author

**Sahil Imam**

B.Tech — Electronics and Communication Engineering
Birla Institute of Technology, Mesra

Interests: Quantitative Development, Algorithmic Trading, Financial Engineering and Computational Finance.

## Disclaimer

This project is intended for educational and research purposes only. It does not constitute investment advice.
