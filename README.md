# E-commerce & Financial Analytics – Data Engineering Project

**Course:** Data Engineering · School of AI & Data Management · Badr University in Assiut · Fall 2026

An automated pipeline that ingests **Online Retail II** (Excel in a ZIP) and **Frankfurter exchange rates** (JSON API), moves them through a **bronze → silver → gold** Parquet lake with data-quality checks and a quarantine folder, loads a **PostgreSQL star schema**, and answers business questions with SQL and charts.

## Business problem
A UK online gift shop sells worldwide. Management wants to know how much it sells, where, and which products matter – with revenue in **GBP, EUR and USD** using the historical exchange rate of each sale date.

## Architecture
```
Sources → Ingestion → Bronze (raw + checksums) → Silver (clean Parquet) → Quality checks (quarantine)
        → Gold (revenue GBP/EUR/USD) → PostgreSQL star schema → SQL analytics & charts
        (all controlled by a Python DAG: logs, idempotent load, watermark-based incremental load)
```

| Layer | Content |
|---|---|
| Bronze | Untouched `.xlsx` / `.json` copies + `manifest.json` with SHA-256 checksums |
| Silver | Cleaned, typed Parquet; exact duplicates sent to quarantine |
| Quarantine | Rows failing quality rules (9 rules, *hard* = excluded from Gold, *soft* = flagged only) |
| Gold | Sales joined with the exchange rate of the sale date (`merge_asof`, last known rate on weekends/holidays) |
| Warehouse | `fact_sales` (grain: one invoice line) + `dim_date`, `dim_product`, `dim_country` |

## Repository structure
```
Data-Engineering-Project/
├── Data_Engineering_Project.ipynb   # full runnable pipeline (Google Colab)
├── README.md
├── requirements.txt
├── .gitignore
├── sql/
│   ├── schema.sql                   # star schema DDL
│   └── analytics_queries.sql        # business questions Q1–Q7
├── scripts/
│   └── make_samples.py              # builds data/sample from the real data
└── data/
    ├── README.md                    # sources, licences
    └── sample/
        ├── retail_sample.csv
        └── exchange_rates_sample.json
```

## How to run

### Google Colab (recommended)
1. Open https://colab.research.google.com → **File → Upload notebook** → `Data_Engineering_Project.ipynb`.
2. **Runtime → Run all.**
3. PostgreSQL: with `DB_MODE = "auto"` the notebook uses your external PostgreSQL if Colab Secrets `PG_HOST, PG_PORT, PG_DATABASE, PG_USER, PG_PASSWORD` (optional `PG_SSLMODE`) are set; otherwise it installs a real PostgreSQL server inside the Colab session.
4. If a download is blocked, upload `online_retail_II.xlsx` and the rates JSON to `/content`.

### Locally
```bash
pip install -r requirements.txt
jupyter notebook Data_Engineering_Project.ipynb
```
Set the `PG_*` environment variables to point to a PostgreSQL server (credentials are never stored in the notebook). To create the tables by hand: `psql -f sql/schema.sql`, then run `sql/analytics_queries.sql`.

## Key design points
* **Idempotent:** stable `sales_key` hash + `INSERT … ON CONFLICT DO NOTHING`; re-running inserts 0 duplicates.
* **Incremental:** watermark = latest loaded `invoice_datetime`, saved only after the DB transaction commits.
* **Validated:** Section 13 runs 4 test runs and compares expected values (from Parquet) with actual values (from PostgreSQL).

## Limitations
Source is historical, so incremental loading is demonstrated with a simulated cutoff on real rows; weekend sales use the previous working day's rate (flagged `rate_is_fallback`); the Colab-local PostgreSQL and watermark disappear when the session ends.

## Data sources and licences
* Online Retail II – UCI ML Repository – CC BY 4.0 – https://archive.ics.uci.edu/dataset/502/online+retail+ii
* Frankfurter exchange rates – https://frankfurter.dev

## Authors
_Add your name(s), student ID(s) and instructor here._
