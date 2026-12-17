# Synthetic Financial Dataset

All records are fictional and generated for the Nordlicht Components GmbH portfolio case.

## Files
- `Actuals.csv`: actual financial values
- `Budget.csv`: approved budget values
- `Forecast.csv`: forecast values
- `CostCenters.csv`: cost center master data
- `BusinessUnits.csv`: business unit master data
- `Accounts.csv`: account master data and reporting signs
- `Calendar.csv`: monthly calendar dimension

## Grain
Each fact table contains one row per month, cost center, business unit and account.

## Amount convention
All source amounts are stored as positive magnitudes. `Accounts.csv` provides `ReportingSign`:
- Revenue: +1
- Expenses: -1

Apply the reporting sign in the semantic model to calculate signed P&L values.

## Period
January 2025 through December 2026 (24 monthly periods).

## Important
The data is synthetic and must not be interpreted as actual company performance.
