# econ5200-lab21-forecasting
# Forecasting CPI and Market Volatility

## Objective

I aimed to improve CPI forecasts, understand stock market volatility, and compare forecasting models over different time periods.

## Methodology

- I used U.S. CPI data (FRED CPIAUCNS) from 2000 to June 2026.
- I corrected the ADF decision rule to properly determine whether CPI was stationary.
- I removed the initial residuals before running the Ljung-Box test to avoid misleading results.
- I added seasonal components to the ARIMA model to capture monthly CPI patterns.
- I fitted a GARCH(1,1) model to daily S&P 500 returns from 2000 to 2024 and calculated the half-life of a volatility shock.
- I wrote an expanding-window backtest to compare seasonal naive, ARIMA, and SARIMA forecasts over eleven forecast origins.
- I saved the forecasting and evaluation functions in a reusable module, `forecast_evaluation.py`.

## Key Findings

- The repaired SARIMA model captured monthly CPI patterns better than the original ARIMA model. However, the Ljung-Box p-values were 0.0144 at lag 12 and 0.0183 at lag 24, indicating that residual autocorrelation remained.
- The GARCH model showed that the half-life of a volatility shock was 39.5 trading days, suggesting that volatility shocks can last for a long time.
- The mean MASE values were 1.6324 for seasonal naive, 0.6178 for ARIMA(2,1,1), and 0.4719 for SARIMA.
- I found that SARIMA had the lowest average forecast error, showing that including seasonality improved overall forecasting performance.
- I also learned that evaluating forecasts across multiple time periods provides a better understanding of model performance than evaluating a single year.
