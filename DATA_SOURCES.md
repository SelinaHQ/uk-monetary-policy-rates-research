# Data Sources and Attribution

This project uses publicly available data from
the following official sources.

## 1. Office for National Statistics (ONS)

Data used:
- Consumer Price Index (CPI)
- GDP
- Labour market statistics

Source:
https://www.ons.gov.uk/

## 2. Bank of England

Data used:
- Bank Rate
- Monetary Policy Statistics
- Market Participants Survey (MaPS)
- Inflation Attitudes Survey
- SONIA OIS Yield Curves
- GLC Yield Curves

Source:
https://www.bankofengland.co.uk/

## Data Availability and Redistribution

Original datasets are retained locally where
redistribution permissions have not been confirmed.

Datasets not included in this repository are
identified here, together with their official
sources and access information.

Processed datasets and research outputs are
included subject to the applicable source
licences and redistribution conditions.

### Bank of England workbooks kept locally

Paths below are relative to `data/raw/`. The analysis uses the December 2026 snapshot. The Bank updates its files, so a later download may not reproduce the original vintage.

| Local path | Data and download page |
|---|---|
| `ois_daily/` | [Historical daily sterling OIS curves](https://www.bankofengland.co.uk/statistics/yield-curves) for 2009–2015, 2016–2024 and 2025 onwards. See `ois_files` in the notebook for the workbook and sheet names. |
| `ois_latest/OIS daily data current month.xlsx` | [Current-month sterling OIS curves](https://www.bankofengland.co.uk/statistics/yield-curves) for December 2026, including the 10 December spot curve. |
| `long-run.xlsx` | [Inflation Attitudes Survey](https://www.bankofengland.co.uk/statistics/research-datasets), long-run summary results and data, sheet `LONG-RUN`. |
| `market-participants-survey.xlsx` | [November 2026 Market Participants Survey](https://www.bankofengland.co.uk/markets/market-intelligence/survey-results/2026/market-participants-survey-results-november-2026), sheets `Q1a`, `Q1ci`, `Q1cii` and `Q1ciii`. |

The cutoff limits observation dates. Historical revisions and publication lags still matter when interpreting the results.

## Reproducibility

The Jupyter Notebook contains the data processing,
statistical analysis, modelling and visualisation
steps used in this research.  
