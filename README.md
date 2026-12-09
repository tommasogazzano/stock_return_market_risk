# Stock Returns & Market Risk Analysis

## Overview

This project investigates the relationship between stock returns and market risk using Python and financial data analysis techniques.

The analysis focuses on five major US technology companies:

- Apple (AAPL)
- Microsoft (MSFT)
- NVIDIA (NVDA)
- Amazon (AMZN)
- Alphabet (GOOGL)

The S&P 500 ETF (SPY) is used as a proxy for the overall stock market, while the US 3-Month Treasury Constant Maturity Rate (DGS3MO) is used as a proxy for the risk-free rate.

## Objectives

The main objectives of this project are to:

- Calculate and analyze monthly stock returns.
- Examine the relationships between individual stocks and the broader market.
- Investigate correlations and return distributions.
- Estimate market sensitivity through linear regression analysis.
- Apply the Capital Asset Pricing Model (CAPM) to estimate stock Betas.
- Analyze the Security Market Line (SML) and the relationship between expected returns and systematic risk.

## Methodology

The project follows a structured quantitative approach:

1. **Data Collection:** Retrieve historical adjusted stock prices and risk-free rate data.
2. **Data Processing:** Calculate monthly stock returns and excess returns.
3. **Exploratory Data Analysis:** Analyze descriptive statistics, return distributions and correlations.
4. **Regression Analysis:** Investigate the relationship between individual stock returns and market returns.
5. **CAPM and Beta Estimation:** Estimate systematic risk and analyze the Security Market Line.
6. **Model Evaluation:** Assess the results and interpret the financial implications.

## Data

- **Frequency:** Monthly
- **Period:** November 2021 – November 2026
- **Stock and market data:** Yahoo Finance
- **Risk-free rate:** Federal Reserve Economic Data (FRED)

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- yfinance
- Jupyter Notebook
- Scikit-learn (if required in the model evaluation stage)

## Project Structure

```text
stock_return_market_risk/
├── data/                   # Raw and processed datasets
├── notebooks/              # Step-by-step analysis
├── results/
│   ├── figures/            # Charts and visualizations
│   └── tables/             # Analytical results
├── src/                    # Reusable Python functions
├── README.md
├── requirements.txt
└── .gitignore
```

## Expected Outcomes

The project aims to provide a quantitative assessment of the relationship between stock returns and market risk, identifying differences in systematic risk across the selected companies.

The final results will combine statistical evidence, financial interpretation and visual analysis to support a deeper understanding of equity risk and return.