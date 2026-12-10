# Retail Demand Forecasting with Statistical Validation

Forecast daily Rossmann store sales and study how promotions, holidays, seasonality, and store attributes relate to forecast accuracy. This repository is being initialized as a reproducible portfolio project.

## Business problem

Retailers need store-level demand forecasts to plan inventory, staffing, and promotions. The project will compare a simple seasonal benchmark with machine learning approaches using chronological validation, then inspect how forecast errors vary across store types and promotion conditions.

## Dataset

The data comes from the [Kaggle Rossmann Store Sales competition](https://www.kaggle.com/competitions/rossmann-store-sales/data). Obtain the competition files through Kaggle and place the original CSVs here:

```text
data/raw/train.csv
data/raw/test.csv
data/raw/store.csv
data/raw/sample_submission.csv
```

Do not commit Kaggle credentials or data files. `data/raw/` and `data/processed/` are ignored by Git. No data is downloaded automatically.

## Objectives

- Explore daily sales, customers, store coverage, promotions, and holidays.
- Build calendar, store, promotion, lag, and rolling features.
- Compare seasonal-naive and machine learning forecasts under chronological validation.
- Evaluate RMSPE, residuals, feature importance, feature-group ablations, store types, and promotion conditions.

## Technology stack

Python, pandas, NumPy, SQLite/SQLAlchemy, scikit-learn, XGBoost, statsmodels, Matplotlib, Seaborn, Jupyter, and pytest.

## Repository structure

```text
data/       Local raw and processed data (not tracked)
notebooks/  Six staged analysis notebooks
src/        Reusable loading, database, feature, model, metric, and plotting code
scripts/    Data validation and SQLite setup commands
reports/    Generated figures and results (not tracked)
tests/      Focused unit tests
```

## Setup

The project targets CPython 3.13.14 (recorded in `.python-version`). Create a virtual environment from the repository root:

```powershell
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, use `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` for the current terminal, then activate again. In Command Prompt use `.venv\Scripts\activate.bat`; on macOS/Linux use `python3 -m venv .venv` and `source .venv/bin/activate`.

## Validate data

With dependencies installed and the four files in `data/raw/`, run:

```powershell
python -m scripts.validate_data
pytest
```

To build the local SQLite database from the original CSVs:

```powershell
python -m scripts.setup_database
```

The generated database is stored under ignored `data/processed/`.

## Planned methodology

The primary evaluation will use a chronological split, with validation dates and eligible store/date population held consistent across models. A seasonal-naive benchmark will be established before machine learning comparisons. Forecast horizon and information availability must be specified before lag-based features are used.

Lag and rolling utilities sort by store and date, use prior observations only, and exclude the target date from rolling values. They are suitable for one-step rolling-origin use when the prior actual is known. Multi-day fixed-origin validation needs recursive predictions or another feature-generation design; validation and test actual sales cannot be fed into future features. Preprocessing fit decisions will be restricted to training data. Closed-store rows and zero-sales actuals will be described explicitly in each evaluation.

## Evaluation metric

Competition-style RMSPE is `sqrt(mean(((actual - predicted) / actual) ** 2))`, excluding rows where actual sales are zero. If every actual is zero, the metric is undefined and the implementation returns `NaN`. Non-finite inputs are rejected. The metric convention will be kept consistent across the evaluation population.

## Current status

**Implemented:** project paths, CSV loading and schema checks, date parsing, store joins, basic integrity checks, SQLite loading helpers, calendar/promotion/store/history feature foundations, RMSPE, plotting helpers, validation/database scripts, six notebook outlines, and starter unit tests.

**Not yet performed:** exploratory notebook analysis, forecasting experiments, model training, feature importance, ablation, residual or subgroup results. No performance claims or charts have been generated.
