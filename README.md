# ATF/USDT Historical Price Analysis

Historical OHLCV (Open, High, Low, Close, Volume) data collection and exploratory market analysis of the **ATF/USDT** liquidity pool on the TON network (STON.fi V2) using the GeckoTerminal API.

## Project Structure

    ATF-USDT-historical-price-analysis/
    ├── data/
    │   └── ATF_USDT_OHLCV.csv
    ├── notebooks/
    │   ├── 01_ATF_USDT_data_collection.ipynb
    │   └── 02_ATF_USDT_price_analysis.ipynb
    └── README.md

## Notebooks

### 01_ATF_USDT_data_collection.ipynb

This notebook collects historical OHLCV data from GeckoTerminal API.

Main activities:
- Connects to GeckoTerminal API
- Retrieves ATF/USDT daily OHLCV data
- Converts data into structured format
- Saves processed data into CSV format

### 02_ATF_USDT_price_analysis.ipynb

This notebook performs historical market analysis using the collected OHLCV dataset.

Analysis performed:
- Data cleaning and preparation
- Exploratory Data Analysis (EDA)
- Historical price trend analysis
- Trading volume analysis
- Daily return analysis
- 7-day rolling volatility analysis

## Key Findings

- The highest closing price was recorded on **25 August 2026** at approximately **$0.00304**.
- The lowest closing price was recorded on **21 November 2026** at approximately **$0.000115**.
- The highest trading volume occurred on **1 December 2026**, reaching approximately **$124,721.39**, with a closing price of approximately **$0.00025318**.
- The largest daily gain occurred on **25 August 2026**, with a return of approximately **71.33%**.
- The largest daily loss occurred on **1 December 2026**, with a return of approximately **-63.04%**.
- The highest 7-day rolling volatility was observed on **5 December 2026**, with a volatility value of **0.3991**, indicating significant short-term price fluctuations.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- GeckoTerminal API

## Disclaimer

This project is created for educational and analytical purposes only. It does not represent financial advice or a recommendation to buy or sell any cryptocurrency.
