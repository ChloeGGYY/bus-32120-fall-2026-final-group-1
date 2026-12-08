# Divvy Bike-Share Demand, 2014–2026 — BUS 32120 Final Project, Group 1

**Chloe Gao · Mesue Jin · Liam Pang**

This final project extends our midterm. The midterm analysis (data acquisition, cleaning, feature engineering and EDA) is carried over unchanged; the final adds SQL analysis, two models, and the in-class presentation.

## What is new for the final

| Part | Where | Status |
|---|---|---|
| Three new outside datasets: CTA 'L' stations, CTA daily station entries, hourly weather | `divvy_final.ipynb` section 7 | done |
| SQL: 15 commented queries (5 joins, 5 window functions, group by / having, non-correlated and correlated subqueries, verification checks) | `divvy_sql.ipynb`; queries 7–10 also run in `divvy_final.ipynb` section 8 | done |
| Model 1: linear regression forecasting daily rides from weather | `divvy_final.ipynb` section 9 | done |
| Station types from k-means clustering | `divvy_final.ipynb` section 10 | done |
| Model 2: logistic regression predicting which station runs dry in the next hour | `divvy_final.ipynb` section 11 | done |
| Updated introduction, hypotheses and conclusions | `divvy_final.ipynb` sections 1 and 12 | done |
| Presentation deck (PDF) | [`presentation/Divvy_final_presentation.pdf`](presentation/Divvy_final_presentation.pdf) | done |

Sections 1–6 of `divvy_final.ipynb` are the midterm analysis. Everything added for the final is labelled **[FINAL]**, including two small corrections to midterm code (a third rider type the midterm dropped, and one chart that used pandas' built-in plotting).

## Files

| File | Contents |
|---|---|
| `divvy_final.ipynb` | Main polished notebook: introduction, data, cleaning, features, EDA, SQL, models, conclusions |
| `divvy_sql.ipynb` | All SQL queries, run with `sqlite3`, each with what / how / why and a summary of its output |
| `presentation/Divvy_final_presentation.pdf` | Slides for the 6-minute in-class presentation (slides 18–20 are an appendix for questions) |
| `presentation/figs/` | Chart images used in the slides |
| `data/processed/` | Cached API and S3 pulls so the notebooks run in under a minute |

## How to run

1. Run `divvy_final.ipynb` top to bottom. On a fresh clone it rebuilds the one cache too large for GitHub (summer-2025 trip detail, about 5 minutes of downloads from S3); every other source loads from `data/processed/`.
2. Then run `divvy_sql.ipynb`, which reads the same caches into an in-memory SQLite database.

## Data

No manual downloads; the notebook pulls everything itself.

| Source | Role | How |
|---|---|---|
| Chicago Data Portal, Divvy Trips (Socrata API) | main dataset, 2014–2019 | `requests` with `$group` aggregation and `$limit`/`$offset` paging |
| Divvy monthly trip files (S3 bucket) | supplementary, 2020–2026 | bucket listing parsed, each monthly zip downloaded in a loop |
| Open-Meteo archive API | daily weather | `requests`, no key |
| Divvy GBFS `station_information` | station capacity and location | `requests` |
| CTA 'L' stops and daily station entries (Chicago Data Portal) | transit access and demand | `requests`, with retries |
| Open-Meteo hourly weather | weather for the hourly station model | `requests`, no key |

The summer-2025 trip detail (~110 MB) is too large for GitHub, so a fresh clone rebuilds it from S3 on first run (about 5 minutes). Everything else is cached in `data/processed/`.

## Environment

Python 3.11+, with `pandas`, `numpy`, `requests`, `pyarrow`, `matplotlib`, `seaborn`, `scikit-learn`, `statsmodels`, `jupyter` (all included in Anaconda). SQLite ships with Python; the distance query needs SQLite 3.35 or later for its math functions.
