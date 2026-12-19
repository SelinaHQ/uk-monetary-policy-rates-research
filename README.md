# UK Monetary Policy and Rates Research

Python notebook assessing the outlook for UK Bank Rate ahead of the February 2027 MPC meeting, and what it implies for a SONIA OIS position. Data cut-off: 13 December 2026.

## What it covers

1. **Inflation, energy and the labour market** – headline, core and services CPI, energy components, wage growth and vacancies per unemployed.
2. **Household inflation expectations** – 12-month-ahead forecast accuracy against a real-time CPI benchmark, with a HAC test.
3. **Bank Rate and inflation** – lagged regressions with Newey-West standard errors and Holm correction (correlations, not causal effects).
4. **Taylor Rules** – backward-looking (headline, core, services CPI) and forward-looking (household expectations), with an HP-filter output gap.
5. **Survey vs market** – MaPS Bank Rate expectations against OIS forward rates on the survey dates (21–23 October 2026).
6. **Policy view** – scenarios for the February 2027 MPC and a base case of 4.25%, then a hold.
7. **Rates trade** – receive-fixed SONIA OIS: par rates, DV01, carry and roll-down, and scenario P&L.

## Key results

| | |
|---|---|
| Taylor Rule range, 2026 Q3 | 4.03%–5.28% vs a Q3 average Bank Rate of 3.75% (now 4.00%) |
| MaPS vs OIS, November 2027 MPC | OIS 4.886% vs MaPS mean 4.153% (median 4.25%): gap of 73 bp |
| Base case | One more rise to 4.25% by February 2027, then a hold |
| DV01, £1m receive-fixed | 1Y £100, 2Y £195, 5Y £458 |
| 3-month carry + roll-down (static curve) | 1Y £1,430, 2Y £1,065, 5Y £551 |

The MaPS–OIS gap may partly reflect term and risk premia, so it is treated as a reason to examine the trade, not as proof that the market is mispriced.

![MaPS vs OIS](figures/maps_vs_ois.png)

![Policy rate benchmarks](figures/policy_rate_benchmarks.png)

## Data

| Source | Series |
|---|---|
| ONS | CPI (D7G7), core CPI (DKO8), services CPI (D7NN), motor fuels (D7IO), household energy (D7GT), regular pay growth (KAI9), unemployment (MGSC), vacancies (AP2Y), GDP (ABMI) |
| Bank of England | Bank Rate (IUDBEDR), Inflation Attitudes Survey, Market Participants Survey (November 2026), OIS forward and spot curves |

Raw files are in `data/raw`; cleaned series are written to `data/processed`.

## Run locally

Create a virtual environment, run `pip install -r requirements.txt`, open `uk_macro_research.ipynb` and run all cells from the project folder. Figures are saved to `figures/`.

## Main limitations

- Taylor Rule results depend on the assumed neutral rate and coefficients, and the forward-looking rule uses household expectations, which tend to run above inflation.
- The HP-filter output gap is unreliable at the end of the sample and differs from the Bank of England's estimate of excess supply. Historical gaps are ex-post estimates from a two-sided filter fitted to the full sample.
- OIS forwards include risk premia; swap pricing uses simplified annual payments and parallel curve shifts.
- The Bank of England projection is conditioned on the market curve, so it is not independent evidence.
