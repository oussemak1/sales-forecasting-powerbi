# Sales Forecasting with Machine Learning + Power BI

Forecast of the next 6 months of sales for a retail store, with 3 models compared and the result shown in a Power BI dashboard.

![Dashboard](dashboard.png)

## Problem
How much will the store sell in the coming months? A reliable forecast helps plan stock, staff and budget.

## Data
[Superstore Sales Dataset](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting) (public sample data, Kaggle): orders from 2015 to 2018, grouped into 48 months.
Data check: no duplicates, no missing or invalid sales; 11 missing postal codes were not used.

## Exploration
- Upward trend: sales grow each year.
- Strong seasonality: lowest in January–February, highest in September, November and December.

## Method
- Train on 2015–2017 (36 months), test on 2018 (12 months the models never saw).
- Error measured with MAPE (mean absolute percentage error): lower is better.

| Model | MAPE on 2018 |
| --- | --- |
| Seasonal naive (same month last year) | 24.9% |
| Best SARIMA, (1,0,0)(0,1,1,12) | 24.0% |
| **Prophet** | **17.2%** |

Prophet was the most accurate model. The best SARIMA was only slightly better than the naive baseline, because 4 years of monthly data is a small sample. Prophet tends to underestimate peak months such as November.

## Forecast (January–June 2019)
Prophet was retrained on all 48 months.

| Month | Forecast | Low | High |
| --- | --- | --- | --- |
| Jan 2019 | 42,548 | 32,780 | 51,664 |
| Feb 2019 | 33,310 | 23,410 | 42,585 |
| Mar 2019 | 80,305 | 71,275 | 89,474 |
| Apr 2019 | 49,969 | 41,322 | 60,139 |
| May 2019 | 52,137 | 42,986 | 60,988 |
| Jun 2019 | 59,742 | 50,118 | 68,625 |

Note: Prophet's interval looks narrow compared with its 17% test error, so the real values may fall outside it.

## Files
- `sales_forecasting.ipynb`: data cleaning, exploration, models and forecast (Python)
- `previsions.csv`: actual sales and forecast, used by Power BI
- `prevision_ventes.pbix`: Power BI dashboard
- `dashboard.png`: dashboard screenshot

## Tools
Python (pandas, statsmodels, Prophet, scikit-learn, matplotlib), Google Colab, Power BI
