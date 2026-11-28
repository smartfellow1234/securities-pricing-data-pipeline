# End-to-End Securities Pricing Data Pipeline

A bootcamp-guided data engineering project that demonstrates batch ingestion of US securities end-of-day (EOD) market data, cloud object storage, Snowflake transformations, and Power BI reporting.

> **Project context:** This implementation was completed as part of a paid Data Engineering Bootcamp using instructor-provided project materials. It is presented as a learning/portfolio project, not as an independently designed production system. Add the bootcamp name and instructor/course attribution here if the course permits public sharing.

## Business problem

The supplied project brief describes a fictional investment firm that needs timely EOD pricing and liquidity information for market reviews, sector analysis, ETF monitoring, and watchlist tracking. The project aims to reduce manual data collection and report preparation by automating ingestion and preparing data for analytics.

## Architecture

![Project architecture](docs/architecture.png)

**High-level flow:**

`Polygon.io API → Python extraction → Apache Airflow → AWS S3 → Snowflake → Power BI`

Slack is used for pipeline notifications. Airflow orchestrates the daily workflow; Docker provides the containerized runtime in the accompanying local Airflow environment.

## Technology stack

| Technology | Role in this project |
|---|---|
| Python | Calls the market-data API and writes extracted records to CSV |
| Polygon.io API | Source of US securities grouped daily market data |
| Apache Airflow | Schedules and orchestrates ingestion and warehouse tasks |
| Docker / Docker Compose | Runs the local Airflow environment (environment files are maintained separately) |
| AWS S3 | Stores daily CSV files before warehouse loading |
| Snowflake | Loads, validates, transforms, and stores pricing data |
| SQL | Implements loading, deduplication, MERGE, dimension/fact processing, and metrics |
| Slack | Receives pipeline notifications |
| Power BI | Presents market liquidity and equity performance reports |

## Project components

### 1. Historical load — `1_historical_load/`

- `extract_historical_data.py` requests grouped daily US stock data from Polygon.io for the date range configured in the script (17–24 October 2025).
- The script writes the returned records to a CSV file and adds source-file and ingestion-timestamp metadata.
- `init_snowflake_objects.sql` creates the warehouse, database, schemas, and core tables used by the project.
- `load_transform_historical_data.sql` loads and transforms historical records into the CORE, dimension, and fact structures.

The generated historical CSV is not committed to this repository. Run the extraction script with valid API access to generate it locally.

### 2. Daily ingestion — `2_daily_load/`

The Airflow DAG in `dags/get_securities_data.py` defines the daily workflow:

1. Download the latest available trading day's grouped data through the helper in `dags/lib/eod_data_downloader.py`.
2. Verify that the expected local CSV file exists.
3. Upload the CSV to the configured S3 bucket.
4. Execute the Snowflake SQL tasks in sequence: load to RAW, check the load, calculate pre-merge metrics, merge to CORE, update security/date dimensions, merge the daily fact table, and calculate post-merge metrics.
5. Send a Slack summary/notification through the helper in `dags/lib/slack_utils.py`.

The DAG source specifies a weekday schedule of `5 21 * * 1-5` (21:05 UTC, Monday–Friday), with retries configured for task failures. Actual execution depends on the Airflow, AWS, Snowflake, Polygon, and Slack configuration in your environment.

### 3. Reject-table scenario — `3_reject_table_scenario/`

Contains an additional version of the daily ingestion logic and SQL for creating and using a reject table. This scenario demonstrates a separate path for records that fail validation. Review the files in this folder alongside the daily-load implementation; it is an additional scenario, not a claim that every invalid-record case has been exhaustively tested.

### 4. Dashboarding — `4_dashboarding/`

Contains the Power BI report (`securities_market_insights.pbix`), the SQL used to prepare reporting views, and view metadata.

#### Market Liquidity Overview

![Market Liquidity Overview](docs/screenshots/market-liquidity-overview.jpg)

#### Equity Performance and Watchlist Insights

![Equity Performance and Watchlist Insights](docs/screenshots/equity-performance-watchlist.jpg)

Open the `.pbix` file using Power BI Desktop to explore the report. Dashboard screenshots are included for quick preview.

## Snowflake data layers

The supplied SQL uses these warehouse layers/objects:

| Layer | Purpose |
|---|---|
| RAW | Landing area for ingested source pricing records |
| CORE | Standardized and deduplicated EOD pricing records |
| DM_DIM | Security and date dimension tables |
| DM_FACT | Daily pricing fact table |
| SA | Subject-area/reporting views referenced by the project architecture and dashboard SQL |

## Repository structure

```text
.
├── 1_historical_load/
│   ├── extract_historical_data.py
│   ├── init_snowflake_objects.sql
│   └── load_transform_historical_data.sql
├── 2_daily_load/
│   ├── dags/
│   │   ├── get_securities_data.py
│   │   ├── lib/
│   │   └── sql/
│   ├── load_daily_eod_prices.sql
│   └── requirements.txt
├── 3_reject_table_scenario/
│   ├── eod_data_downloader.py
│   ├── get_securities_data.py
│   └── reject-table SQL files
├── 4_dashboarding/
│   ├── securities_market_insights.pbix
│   ├── sec_pricing_views.sql
│   └── securities_pricing_views_meta_data.csv
├── docs/
│   ├── architecture.png
│   └── screenshots/
└── README.md
```

## Configuration and prerequisites

The source files require configuration for the external services. Do not commit real credentials, API keys, passwords, webhook URLs, `.env` files, Airflow metadata databases, or execution logs.

At a minimum, the daily workflow expects:

- Polygon API access and an Airflow Variable named `POLYGON_API_KEY`.
- An Airflow Variable named `LOOKBACK_DAYS` (the DAG source provides a default of 10).
- An Airflow Variable named `S3_BUCKET`.
- An Airflow AWS connection named `aws_default` with permission to write to the target bucket.
- An Airflow Snowflake connection named `snowflake_default` with access to the required database, schemas, stages, warehouse, and tables.
- Slack configuration required by `dags/lib/slack_utils.py`.
- An Airflow environment with the provider packages listed in `2_daily_load/requirements.txt`.

The ZIP supplied for this repository did not include the local Docker Compose/configuration files from the development workspace. Add only the environment files you are authorized to share if you want the repository to contain a complete local deployment setup. Review the SQL stage and S3 object-key configuration together before attempting a fresh deployment.

## Running and validation

This repository contains implementation files and dashboard artifacts, but it is not a one-click deployment package. Execution requires the external accounts, credentials, Airflow connections/variables, Snowflake objects and S3 stage configuration described above.

Before describing the pipeline as fully operational, validate a fresh run in your own environment and capture evidence for the successful Airflow run, S3 object, Snowflake row counts, and refreshed Power BI report.

## Skills demonstrated

- REST API-based batch ingestion
- Python CSV generation and file handling
- Airflow DAGs, task dependencies, retries, TaskGroups, and XCom usage
- S3 object storage integration
- Snowflake `COPY INTO` and `MERGE` operations
- SQL-based data checks and reconciliation metrics
- Dimension and fact table loading
- Reject-table pattern for data-quality handling
- Power BI reporting

## Attribution

Bootcamp-guided implementation based on the course materials and project brief provided during training. Add the exact bootcamp/course name, instructor, and any required source links here. Retain the original attribution required by the course. Do not redistribute course PDFs, recordings, or other restricted materials without permission.
