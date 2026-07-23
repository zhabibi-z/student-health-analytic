# data-analytic-project

A backend data pipeline that loads a student-health dataset into a PostgreSQL **star schema**
(dimension tables + a `students` fact table) for analytics. PostgreSQL runs via Docker Compose;
a small Python script ingests the CSV.

**Contributors:** Eric · Sylvester Nimako

## Stack

- **PostgreSQL** — star schema (dimension + fact tables), see [`db/schema.sql`](db/schema.sql)
- **Docker Compose** — [`docker-compose.yml`](docker-compose.yml) runs the database
- **Python** — [`scripts/load_students.py`](scripts/load_students.py) (psycopg2) ingests the CSV

> Scope note: FastAPI endpoints and BI dashboards are **planned, not yet implemented**. This
> repository currently covers the database schema and the ingestion layer.

## Layout

```
├── db/schema.sql               # dimension tables + students fact table
├── docker-compose.yml          # PostgreSQL service
├── scripts/load_students.py    # loads data/student_health_data.csv into the students table
├── data/student_health_data.csv
├── docs/ingestion.md
└── requirements.txt
```

## Getting started

```bash
pip install -r requirements.txt

docker compose up -d                              # start PostgreSQL (localhost:5432)
psql -h localhost -U postgres -f db/schema.sql    # apply the schema (or run it in DBeaver)
python scripts/load_students.py                    # ingest data/student_health_data.csv
```

See [`docs/ingestion.md`](docs/ingestion.md) for details. The ingest script connects to
`localhost` with user/password `postgres`/`postgres` (adjust in the script if your setup differs).
