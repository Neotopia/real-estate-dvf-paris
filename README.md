# Paris Real Estate Analysis (DVF) — dbt + BigQuery

![dbt CI](https://github.com/Neotopia/real-estate-dvf-paris/actions/workflows/dbt-ci.yml/badge.svg)

Price trends on the Paris housing market from the official French open data
**DVF** (*Demandes de Valeurs Foncières*): every property sale registered by
the tax authority. Scope: Paris and the petite couronne (departments 75, 92,
93, 94), last 5 completed years.

Built to practise an EL + T pipeline on a real, large public dataset.

## Stack

```
geo-DVF CSVs → Python (extract + load, no cleaning) → BigQuery raw → dbt → marts
```

Python only loads the raw files; all cleaning, tests and business logic live in
dbt, so the logic can change without re-downloading anything.

```mermaid
flowchart LR
    SRC[geo-DVF<br>data.gouv.fr] --> PY[download_and_load.py] --> RAW[(BigQuery raw)]
    RAW --> STG[staging<br>clean · filter · dedupe]
    STG --> INT[intermediate<br>zone · surface bucket · period]
    INT --> M[6 marts]
```

## What it answers

| Mart | Question |
|------|----------|
| `mart_price_per_m2_by_commune` | What is the average and median price per m² in each commune? |
| `mart_price_evolution_by_year` | How have prices moved year over year, per department? |
| `mart_paris_vs_petite_couronne` | How does Paris compare with its inner suburbs? |
| `mart_top_communes_by_price` | Which communes are the most expensive, and the most active? |
| `mart_price_by_surface_bucket` | How does price per m² change from studios to large flats? |
| `mart_seasonality_by_month` | Are there seasonal patterns in volume and price? |

Tests cover not-null keys, accepted values, uniqueness of each mart's grain
(`dbt_utils`), source freshness, and two regression tests on the price filter
and deduplication.

## Run it

Requires a Google Cloud project (BigQuery Sandbox works) and `gcloud`.

```bash
# Extract + load
pip install -r scripts/requirements.txt
gcloud auth application-default login
cp .env.example .env                       # set BQ_PROJECT_ID
python scripts/download_and_load.py

# Transform + test
pip install -r dbt/requirements.txt
cp dbt/profiles.yml.example ~/.dbt/profiles.yml   # set your project
cd dbt && dbt deps && dbt build
```

Builds go to `dev_*` schemas by default; use `--target prod` for the real ones.
Downloaded files stay in `data/`, which is git-ignored.

## Data source

[geo-DVF](https://files.data.gouv.fr/geo-dvf/latest/csv/), published by
Etalab / DGFiP under the Licence Ouverte (Etalab), updated about twice a year.
