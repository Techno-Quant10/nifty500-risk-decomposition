# Nifty500 Risk Decomposition

A quantitative research project that decomposes total equity risk into **systematic** and **idiosyncratic** components across the Nifty500 universe and its constituent sectors using the Capital Asset Pricing Model (CAPM).

---

## Overview

This project estimates the extent to which the risk of each stock is driven by overall market movements versus company-specific factors. The analysis is performed across the Nifty500 universe and aggregated at the sector level to compare risk characteristics across industries.

---

## Methodology

For each stock, daily returns are regressed against the Nifty500 benchmark using a CAPM framework:

$$
R_i = \alpha + \beta R_m + \epsilon
$$

Where:

- **Systematic Risk** = Risk explained by market movements
- **Idiosyncratic Risk** = Company-specific (unsystematic) risk captured by the regression residuals

The project computes these measures for every stock and summarizes the results by sector.

---

## Features

- Historical data collection for the Nifty500 universe
- CAPM regression for individual stocks
- Systematic and idiosyncratic risk decomposition
- Stock-level and sector-level analysis
- Summary statistics and visualizations
- Exportable results for further research

---

## Charts

![Systematic and unsystematic risk by stock](figures/02_systematic_vs_unsystematic_risk.png)

![Average beta by sector](figures/06_sector_beta.png)

---

## Portfolio Extension

The `portfolio_extension/` folder applies the same risk split to portfolio construction, using daily returns from October 2025 to October 2026:

- Sector-level beta and systematic against idiosyncratic risk, with the SENSEX as the market proxy
- How idiosyncratic risk falls as more stocks are added
- Markowitz efficient frontiers for a 4-stock portfolio and for 493 Nifty 500 stocks (Ledoit-Wolf covariance, 5.5% risk-free rate)

![Diversification effect](portfolio_extension/figures/04_diversification_effect.png)

![Efficient frontier, 4 stocks against the Nifty 500](portfolio_extension/figures/05_efficient_frontier_4_stocks_vs_nifty500.png)

The frontiers are fitted to one year of past returns, so the returns and Sharpe ratios they show are descriptive and should not be read as forecasts.

---

## Technologies

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- yFinance

---

## Repository Structure

```
nifty500-risk-decomposition/
|-- Nifty500_Risk_Decomposition.ipynb
|-- figures/                   charts from the notebook
|-- portfolio_extension/       workbooks, interactive 3D frontier (HTML) and charts
|-- requirements.txt
|-- LICENSE
+-- README.md
```

`portfolio_extension/` has two workbooks. `NIFTY500_MPT_results.xlsx` holds the results. `NIFTY500_MPT.xlsx` is the full version, which adds the daily prices from October 2025 to October 2026 and the correlation and covariance tables.

The prices come from Yahoo Finance and stay subject to its terms. The MIT License covers the code, not the data. Prices for the main notebook are not included, because it downloads them.

---

## How to Run

1. Install the packages: `pip install -r requirements.txt`.
2. Download the list of Nifty 500 stocks (`ind_nifty500list.csv`) from the [NSE website](https://www.nseindia.com/static/products-services/indices-nifty500-index) and save it next to the notebook. The notebook adds the `.NS` ending that Yahoo Finance needs.
3. Open the notebook and run the cells in order. Prices are downloaded from Yahoo Finance.

The results will differ slightly from those shown here, because NSE updates the list and new prices are added every day.

---

## Applications

This project can be used for:

- Equity research
- Portfolio construction
- Risk management
- Sector comparison
- Quantitative investment research

---

## Disclaimer

This project is intended for educational and research purposes only and should not be considered investment advice.

---

**Author:** Navon Isaac Shapurkar
