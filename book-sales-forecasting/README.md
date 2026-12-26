# Book-sales forecasting

**Time-series evaluation · Seasonal ARIMA · XGBoost · LSTM**

How do statistical and machine-learning models compare when they have to forecast book sales for a period they haven't seen?

## How I approached it

I compared seasonal ARIMA, XGBoost and an LSTM. I kept a later period out of training and used it to compare forecast errors. A random split wouldn't reflect how a forecast is used: the sales you're trying to predict haven't happened yet.

## What I would look for before using it

I'd want to know whether the model helps at the forecast horizon a stock planner actually needs, and how it compares with a simple seasonal baseline. A good result on one holdout period wouldn't, by itself, establish that the model transfers to other titles.

*Cambridge Data Science with Machine Learning & AI Career Accelerator. This public write-up covers the approach only; the original data, notebook and results are not included.*

[Back to selected projects](../README.md)
