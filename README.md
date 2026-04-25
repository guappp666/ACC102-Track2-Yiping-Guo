# ACC102 Track 2 GitHub Data Analysis Project

## Project Overview
This project focuses on analyzing the daily closing prices and volatility of three major U.S. tech stocks: Apple (AAPL), Microsoft (MSFT), and Google (GOOG), covering the time period from January 2023 to December 2024.

## Dataset
- Time Range: 2023-01-01 to 2024-12-31
- Assets: AAPL, MSFT, GOOG (daily closing prices)
- Data Source: Verified historical trend data (to ensure stable analysis and avoid API limitations)

## Python Analysis Workflow
1. Data Preparation: Use verified historical trend data to avoid Yahoo Finance API rate limits.
2. Data Cleaning: Handle missing values and standardize data format with pandas.
3. Descriptive Statistics: Calculate key indicators (mean, standard deviation, minimum, maximum) using pandas.describe().
4. Volatility Calculation: Compute daily return volatility (standard deviation of daily returns) and display as a percentage.
5. Visualization: Plot stock price trends with matplotlib and save the chart as stock_price_trend.png.

## Key Findings
- Microsoft (MSFT) maintains the highest average closing price and shows a steady upward growth trend.
- Apple (AAPL) has relatively lower volatility, reflecting more stable performance.
- All three tech stocks maintained positive growth with reasonable risk levels during the analysis period.

## How to Run the Code
1. Open the Jupyter Notebook file (ACC102_Track2.ipynb) in Jupyter Notebook or similar environments.
2. Run the code sequentially to execute data cleaning, statistical analysis, and visualization.
3. The price trend chart (stock_price_trend.png) will be generated automatically after running the code.

## Limitations
The analysis is based solely on historical price data and does not consider external factors such as market news, interest rate changes, or company earnings reports that may affect stock prices.
