# Forecasting book sales for stock planning

**Erhan Karadag · Time-series forecasting · UK book retail**

How far ahead can a publisher forecast sales, and is it better to model demand by week or by month? I tested both approaches on two titles with different sales patterns: *The Alchemist* and *The Very Hungry Caterpillar*.

[**Explore the notebook**](Book_Sales_Forecasting_Erhan_Karadag.ipynb) · [**Read the report (PDF)**](Book_Sales_Forecasting_Report.pdf)

## The result

**Weekly seasonal Auto ARIMA was the strongest standalone model on both titles.** It gave the lowest weekly percentage error, even though the models missed the scale of a large Christmas peak.

| Title | Best standalone weekly model | Weekly test MAPE |
| :--- | :--- | ---: |
| *The Alchemist* | Seasonal Auto ARIMA | 22.9% |
| *The Very Hungry Caterpillar* | Seasonal Auto ARIMA | 17.8% |

Weekly forecasts had lower percentage error in **three of four** weekly-versus-monthly comparisons. An equal-weight ARIMA–LSTM blend reduced absolute error for *The Alchemist*, but not percentage error. I’d start with weekly Auto ARIMA for these titles and test it over more forecast dates before using it to set stock levels.

## How I tested it

1. **Prepared the sales histories.** Combined four workbook tabs, kept ISBNs as text, and rebuilt a regular weekly series for each title.
2. **Checked seasonality and compared models.** Used decomposition and autocorrelation diagnostics, then tested seasonal Auto ARIMA, XGBoost, a tuned LSTM, and two hybrids: modelling ARIMA residuals and blending forecasts.
3. **Evaluated on later data.** Held out the final 32 weeks and separately tested XGBoost and Auto ARIMA on the final eight monthly totals. I used MAE and MAPE to distinguish absolute and percentage errors.

## What the results don’t establish

The comparison covers two titles and one holdout per frequency. Some all-zero weeks may reflect gaps in reporting, and weekly and monthly forecasts predict different totals. I explored additional blend weights on the weekly holdout, so those results aren’t independently validated.

**Data and provenance:** Nielsen BookScan workbooks were supplied through the Cambridge Data Science with Machine Learning & AI Career Accelerator. The notebook shows the saved analysis and figures; the source workbooks aren’t in this repository. The [separate synthetic-data demo](forecasting.ipynb) runs without them.

[Back to selected projects](../README.md)
