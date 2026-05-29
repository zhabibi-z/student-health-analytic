# Student Health Data Pipeline

A PostgreSQL data pipeline that ingests student health survey data, loads it into a normalised dimensional schema, and prepares it for analytics and BI reporting.

## Stack

| Layer | Technology |
|---|---|
| Database | PostgreSQL 15 |
| ETL | Python 3.11, psycopg2 |
| Containerisation | Docker Compose |
| CI | GitHub Actions |

## Quick start

```bash
# 1. Copy and fill environment variables
cp config/.env.template .env

# 2. Start PostgreSQL
docker compose up -d

# 3. Apply schema
psql -h localhost -U $POSTGRES_USER -d $POSTGRES_DB -f db/schema.sql

# 4. Install dependencies
pip install -r requirements.txt

# 5. Load data
python scripts/load_batches.py
```

## Directory structure

```
.
├── config/
│   └── .env.template       # Environment variable reference (copy → .env)
├── data/
│   └── student_health_data.csv
├── db/
│   ├── schema.sql          # Dimension + fact table definitions
│   └── docs/               # Schema documentation
├── docs/
│   └── ARCHITECTURE.md     # System design and data flow
├── scripts/
│   └── load_batches.py     # CSV → PostgreSQL loader
├── docker-compose.yml      # PostgreSQL service
└── requirements.txt
```

## Environment variables

| Variable | Description |
|---|---|
| `POSTGRES_HOST` | Database host (default: `localhost`) |
| `POSTGRES_DB` | Database name |
| `POSTGRES_USER` | Database user |
| `POSTGRES_PASSWORD` | Database password — **never hardcode or commit** |

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for system design details.
