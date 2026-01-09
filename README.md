# Income distribution construction (India)
This repo contains two data workflows for constructing an income distribution for India using two separate data sources.

## 1. Income distribution from CMIE Household data
`cmie/cmie_incomes.ipynb` constructs an empirical household income distribution directly from CMIE microdata. `cmie_delhi_incomes.ipynb` does the same, but it only uses data from Delhi.

To do so, I took the following steps:
- Loaded CMIE data from a csv file.
- Converted the income into annual income.
- Computed sorted income quantiles/percentiles.
- Constructed the inverse CDF using Piecewise Cubic Hermite Interpolating Polynomial (`scipy.interpolate.PchipInterpolator`).
- Compared the implied percentile values to WID benchmarks to observe the difference between survey based estimates (CMIE) and fiscal estimates (WID). The data confirms the known limitation of survey data in capturing high-income households.

The quantile function has been uploaded as `income_quantile.csv`, giving each quantile its corresponding income level.

## 2. Income distribution via consumption mapping
`wb/incomes.ipynb` constructs an income distribution indirectly by mapping World Bank consumption percentiles into income space using PLFS-based calibration.

I constructed the distribution using the following steps:
- Loaded the World Bank PIP consumption percentiles for India (2022).
- Converted daily PPP consumption into annual nominal INR.
- Used PLFS data to estimate a log-linear relationship between income and consumption.
- Applied this mapping to transform consumption percentiles from WB PIP into income percentiles.
- Calibrated the distribution using known percentile values from WID.

## Assumptions and limitations
- **Income-consumption mapping:** The consumption to income conversion in `wb/incomes.ipynb` relies on a log-linear relationship estimated from PLFS data.

- **Survey inconsistencies:** CMIE, PLFS, WB PIP, and WID differ in sampling frames, reference periods, and income/consumption definitions. As a result, the constructed distributions should be interpreted as *calibrated approximations,* not ground truth.

- **No causal interpretation:** The resulting distributions are intended for use in distributional analysis, calibration exercises, or simulation models, rather than direct causal, welfare or policy evaluation.

## Data access and licensing
The data used for `cmie/cmie_incomes.ipynb` is proprietary and is owned by Centre for Monitoring Indian Economy. As such, this repository is structured to comply strictly with the Terms of Use for CMIE Consumer Pyramids Household Surveydx Service (Version 20 February 2020).

Raw household-level microdata has not been published in this repo. However, `income_quantile.csv` has been included as it falls under non-commercial research use (clause 6.12).

Source Attribution:
Source: https://consumerpyramidsdx.cmie.com, Centre for Monitoring Indian Economy, 2021.

Dataset: Consumer Pyramids Household Survey (CPHS).