# Financial Ratio Analysis

Python project that calculates key financial ratios from quarterly financial statements, visualizes the trends, and uses linear regression to predict the next quarter's net profit margin.

> **Note:** The data in this project is synthetic and was generated for demonstration purposes. It does not belong to a real company. All figures are in thousands of USD.

## What it does

- **Liquidity ratios:** current ratio and quick ratio (ability to cover short-term obligations)
- **Profitability ratios:** net profit margin, return on assets (ROA), return on equity (ROE)
- **Leverage ratio:** debt to equity
- **Visualizations:** trends for each ratio across 20 quarters (2020-Q1 to 2024-Q4)
- **Prediction:** linear regression forecasting net profit margin for the next quarter

## Charts

![Liquidity ratios](images/liquidity_ratios.png)
![Net profit margin](images/net_profit_margin.png)
![Debt to equity](images/debt_to_equity.png)

## Project structure

```
Financial-Ratio-Analysis/
├── data/
│   ├── balance_sheet.csv
│   └── income_statement.csv
├── images/
├── Financial_Ratio_Analysis.ipynb
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Financial_Ratio_Analysis.ipynb
```

## Limitations

- The data is synthetic and covers only 20 quarters.
- The linear model uses time as its only feature and ignores seasonality (Q4 is consistently the strongest quarter), so its test R-squared is negative. It is a demonstration, not a reliable forecast.
- Possible improvements: quarter-of-year features, a seasonal time series model, and more data.

## Tools

Python, pandas, NumPy, Matplotlib, scikit-learn
