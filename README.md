# Divvy Bike-Share Demand, 2014–2026 — BUS 32120 Final Project, Group 1

**Chloe Gao · Mesue Jin · Liam Pang**

This final project extends our midterm. The midterm analysis (data acquisition, cleaning, feature engineering and EDA) is carried over unchanged; the final adds SQL analysis, two models, and the in-class presentation.

## What is new for the final

| Part | Where | Status |
|---|---|---|
| SQL queries (10+, with joins, window functions, group by, subqueries) | `divvy_sql.ipynb` | to do |
| Two models (linear and logistic) with metrics | `divvy_final.ipynb`, section marked **[FINAL]** | to do |
| Presentation deck (PDF) | `presentation/` | to do |

Everything from the midterm lives in `divvy_final.ipynb` sections 1–7. Sections added for the final are labelled **[FINAL]** in their headings.

## Files

| File | Contents |
|---|---|
| `divvy_final.ipynb` | Main polished notebook: introduction, data, cleaning, features, EDA, models, conclusions |
| `divvy_sql.ipynb` | All SQL queries, run with SQLite, each commented with what, how and why |
| `data/processed/` | Cached API and S3 pulls so the notebooks run in about a minute |

## Data

No manual downloads; the notebook pulls everything itself.

| Source | Role | How |
|---|---|---|
| Chicago Data Portal, Divvy Trips (Socrata API) | main dataset, 2014–2019 | `requests` with `$group` aggregation and `$limit`/`$offset` paging |
| Divvy monthly trip files (S3 bucket) | supplementary, 2020–2026 | bucket listing parsed, each monthly zip downloaded in a loop |
| Open-Meteo archive API | daily weather | `requests`, no key |
| Divvy GBFS `station_information` | station capacity and location | `requests` |

The summer-2025 trip detail (~110 MB) is too large for GitHub, so a fresh clone rebuilds it from S3 on first run (about 5 minutes). Everything else is cached in `data/processed/`.

## Environment

Python 3.11+, with `pandas`, `numpy`, `requests`, `pyarrow`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyter`. SQLite ships with Python.
