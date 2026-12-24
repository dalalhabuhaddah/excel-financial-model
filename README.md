# Company financial model in Excel

An Excel model that shows four years of results for any of 430 companies in the S&P 500, then forecasts the next two years under a strong, base or weak case. A second sheet studies costs in the utilities sector.

Udacity Nanodegree project, 2024. Workbook: [nyse_financial_model.xlsx](nyse_financial_model.xlsx)

![Forecast sheet for the company ALB, base case](images/forecast-sheet.png)

## How to use it

1. Download the workbook and open it in Excel.
2. On the **Forecast** sheet, pick a company in cell B2.
3. Pick a scenario in cell B18. The forecast updates by itself.

## How it works

| Sheet | What it does | Main formulas |
| --- | --- | --- |
| Forecast | Four years of history, two years of forecast, three scenarios | `OFFSET` with `MATCH`, `STDEV` |
| Income statement | Income statement for the selected company | `INDEX` with a two-condition `MATCH` |
| Utilities COGS | Quartiles, mean, spread and range for 24 utilities | `QUARTILE.EXC`, `STDEV.P` |
| Dataset | 1,710 company-year records | Calculated profit and margins |

The base case uses the company's average growth and margins. The strong and weak cases move one standard deviation up or down, except for the weak gross margin, which is 3 percentage points below the base case.

## Finding: utilities costs

The median cost of goods sold at 24 utilities fell 5.6% between Year 2 and Year 4, from $6.59bn to $6.22bn. The average fell only 2.2%, partly because costs at the largest company went up.

![Cost of goods sold at utilities](images/utilities-cost.png)

## Limits

- Four years is a short history, so the forecast is a teaching example and not investment advice.
- Seven companies have fewer than four years of data (AVGO, CSRA, HPE, MYL, OMC, QRVO and WRK), so the model shows `#N/A` for them.
- One unusual year has a big effect. ALB's revenue jumped 49% in Year 4, which pushes its base-case growth up to 15.5%.

## Data

The course dataset is a selection from the [New York Stock Exchange dataset](https://www.kaggle.com/datasets/dgawlik/nyse) on Kaggle, which takes its figures from company annual reports filed with the US SEC.
