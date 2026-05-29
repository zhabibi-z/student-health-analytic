# Architecture — Student Health Data Pipeline

## Overview

A batch ETL pipeline that loads student health survey CSV data into a normalised PostgreSQL dimensional schema for analytics and BI consumption.

## Data Flow

```
data/student_health_data.csv
        │
        ▼  scripts/load_batches.py
        │  - Reads credentials from env vars (never hardcoded)
        │  - Maps categorical strings → integer FK lookups
        │  - Batch-inserts with progress logging
        │
        ▼
PostgreSQL 15 (docker-compose)
  ├── students         (fact table)
  ├── dim_gender       (M / F)
  ├── dim_activity     (Low / Moderate / High)
  ├── dim_sleep        (Poor / Moderate / Good)
  ├── dim_mood         (Happy / Neutral / Stressed)
  └── dim_risk         (Low / Moderate / High)
```

## Schema Design

The schema follows a **star schema** pattern:

- **Fact table** (`students`): one row per student, foreign keys to all dimension tables plus numeric health measurements (heart rate, blood pressure, stress scores)
- **Dimension tables**: small, stable lookup tables for categorical attributes, allowing efficient GROUP BY queries in BI tools

## Security

- All database credentials are read from environment variables at runtime
- Docker Compose uses `env_file: .env` — no credentials in version control
- `.env` is gitignored; `config/.env.template` shows required variable names with placeholder values

## Running in CI

GitHub Actions spins up a real PostgreSQL 15 service container, applies the schema, and runs the loader to verify end-to-end correctness on every push.
