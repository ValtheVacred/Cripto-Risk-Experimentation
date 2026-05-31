# Cripto-Risk-Experimentation

A data science project for analyzing and experimenting with cryptocurrency risk assessment using technical analysis and machine learning approaches.

## Overview

This repository contains analysis and experimentation related to cryptocurrency market risk, with a focus on Bitcoin (BTC) historical data. The project includes feature engineering, technical indicators, and trend analysis.

## Data

### AddedFeatureData.csv

Historical cryptocurrency market data with engineered features including:

- **Price Data**: Open, High, Low, Close (OHLC)
- **Volume**: Trading volume metrics
- **Technical Indicators**:
  - `hloc_avg`: High-Low-Open-Close average
  - `log_return`: Logarithmic returns
  - `ols_slope*`: Ordinary Least Squares slope calculations at different periods (350, 128, 14 days)
  
- **Risk Metrics**:
  - `gain3w`: 3-week gains
  - `loss3w`: 3-week losses
  - `price_trend`: Price trend indicator
  - `volatility`: Market volatility measurements

**Time Period**: August 2017 - December 2018

## Project Structure

```
Cripto-Risk-Experimentation/
├── README.md
├── AddedFeatureData.csv
└── [additional files]
```

## Features

The dataset includes computed features for:
- Trend analysis using OLS regression slopes
- Volatility assessment
- Short-term gain/loss tracking
- Log-based returns calculation

## Getting Started

1. Clone the repository
2. Load `AddedFeatureData.csv` into your preferred analysis tool (Python, R, etc.)
3. Explore the relationships between technical indicators and price movements
4. Develop and test risk models

## Tools & Libraries

Recommended tools for analysis:
- **Python**: pandas, numpy, scikit-learn, matplotlib
- **Jupyter Notebooks** for exploratory data analysis

## Contributing

Contributions are welcome! Feel free to:
- Add new features or technical indicators
- Improve existing analysis
- Share findings and insights

## License

This project is open source. See LICENSE file for details (if applicable).

## Notes

- Data spans a volatile period in cryptocurrency markets
- Features are engineered for machine learning applications
- Results should be validated across different market conditions
