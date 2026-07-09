# Student Health Analytics — Data Pipeline

A PostgreSQL data-engineering project that models a student-health dataset as a
**star schema** and loads it from CSV. It defines a dimensional model — dimension
tables for gender, physical-activity level, sleep quality, mood, and health-risk
level, with a `students` fact table — and ingests records through a Python loader,
all runnable locally via Docker.

## Stack

- **PostgreSQL 15** (via Docker Compose)
- **Python** ingestion (`psycopg2`)
- Star-schema DDL (`db/schema.sql`)

## Data model

- **Dimensions:** `genders`, `physical_activity_levels`, `sleep_quality_levels`,
  `moods`, `health_risk_levels`.
- **Fact:** `students` — one row per student, with foreign keys to each dimension plus
  health measures (heart rate, systolic/diastolic blood pressure, biosensor and
  self-reported stress, study/project hours, and family size).

## Getting started

```bash
# 1. Start PostgreSQL
docker compose up -d

# 2. Apply the schema  (password: postgres)
psql -h localhost -U postgres -d postgres -f db/schema.sql

# 3. Load the data
pip install psycopg2-binary
python scripts/load_batches.py
```

See [`docs/ingestion.md`](docs/ingestion.md) for details.

## Structure

```
db/schema.sql            # star-schema DDL (dimensions + students fact)
scripts/load_batches.py  # CSV → PostgreSQL loader
docker-compose.yml       # PostgreSQL 15 service
data/                    # source CSVs
docs/ingestion.md        # ingestion guide
```

## Roadmap

- Populate the dimension tables from lookup data (the loader currently maps codes
  to IDs inline).
- Add an analytics/API layer (e.g. FastAPI) and BI dashboards over the fact table.

## Contributors

Zia Habibi, with coursework collaborators Eric and Sylvester Nimako.

## License

MIT — see [LICENSE](LICENSE).
