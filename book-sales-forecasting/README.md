# Book-sales forecasting

**Two fictional titles · 416 weeks each · 32-week holdout**

Would a more complex model help a bookseller plan replenishment, or would repeating last year's weekly sales be good enough?

[Run the notebook](forecasting.ipynb) · [Download the metrics](outputs/metrics.csv)

## What the test showed

| Model | Steady paperback MAE | Illustrated gift book MAE |
| :--- | ---: | ---: |
| Seasonal naive (last year's sales) | 19.50 | 24.25 |
| Seasonal ARIMA | **18.94** | 24.21 |
| XGBoost | 19.38 | **24.06** |
| LSTM | 28.26 | 43.27 |
| ARIMA–LSTM blend | 21.57 | 25.73 |

MAE is average absolute error in units per week; lower is better. Seasonal ARIMA led on the paperback and XGBoost on the illustrated title, but their improvements over the simple baseline were only **0.56 and 0.19 units per week** respectively. The LSTM and blend did not beat the baseline on either title. On this evidence, I'd keep the baseline as the default and test over more dates before recommending a switch.

![Forecasts and synthetic actual sales plotted for both fictional book titles over the same 32-week holdout](outputs/holdout-forecasts.svg)

## How I compared the models

- Generated weekly sales for two fictional titles with seasonal demand, noise and occasional promotions. The random seed is fixed; nothing is downloaded.
- Reserved the final 32 weeks for testing. Used the preceding 32 weeks to select XGBoost's lag set and the blend weight. Used training AIC to select seasonal ARIMA and fixed the LSTM configuration.
- Forecast the entire test window from one date. XGBoost fed back predictions rather than taking actual sales from inside the window. Compared every model against the same outcomes and reported MAE and WAPE.

![Horizontal bar charts of forecast MAE by model for each fictional title](outputs/model-errors.svg)

## Reproduce it

With Python 3.12, run these commands from this directory. The notebook uses the CPU.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab forecasting.ipynb
```

Run all cells. The notebook recreates the two charts and metrics file in `outputs/`. Exact numeric results can vary slightly across platforms.

## Scope and next step

This is a public, synthetic-data adaptation of my Cambridge Career Accelerator project, not the original submission. No BookScan data, original project outputs, or course starter materials are included. It focuses on the weekly comparison. One holdout and two generated histories aren't enough to choose a model for a real catalogue; the next step is rolling tests across titles and forecast horizons, with separate checks for promotions and stockouts.

[Back to selected projects](../README.md)
