# Book-sales demand forecasting

**Erhan Karadag · Time series · Publishing and retail analytics**

Can historical sales tell a publisher how much stock to plan for over the next eight months? I compared forecasting models for *The Alchemist* and *The Very Hungry Caterpillar*, two titles with different sales patterns.

[Open the notebook](Book_Sales_Forecasting_Erhan_Karadag.ipynb) · [Read the report (PDF)](Book_Sales_Forecasting_Report.pdf)

## What the analysis showed

- **Seasonal Auto ARIMA was the strongest standalone weekly model on both titles.** It had the lowest weekly MAPE, at 22.9% for *The Alchemist* and 17.8% for *The Very Hungry Caterpillar*.
- **A hybrid helped on one measure, not across the board.** The equal-weight ARIMA–LSTM blend improved weekly MAE for *The Alchemist*, but not MAPE. The blend weights explored after seeing the holdout errors were exploratory, not independently validated.
- **Weekly forecasts had lower MAPE in three of four weekly-versus-monthly comparisons.** Aggregation changes what is being forecast, so this is not proof that weekly forecasts are universally better.

## How I tested it

I prepared weekly sales histories, examined annual seasonality, autocorrelation and stationarity, and held out the final **32 weeks** for the weekly evaluation. The notebook compares seasonal Auto ARIMA, XGBoost with expanding-window tuning, a Keras LSTM, and both sequential and parallel hybrids. It also tests Auto ARIMA and XGBoost on the final **eight monthly totals**.

The original work relied on Nielsen BookScan workbooks supplied through the Cambridge Data Science with Machine Learning & AI Career Accelerator. The notebook retains the saved analysis and figures, but the source workbooks are not distributed here. To try the workflow without those workbooks, use the separate [synthetic-data demo](forecasting.ipynb).

[Back to selected projects](../README.md)
