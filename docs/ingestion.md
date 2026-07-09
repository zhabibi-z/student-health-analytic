# Data Ingestion

This document explains how to run the data ingestion script to load the student health data (from `data/student_health_data.csv`) into the database.

## Prerequisites

- PostgreSQL database running with the schema applied (see db/schema.sql)
- Python installed

## Running the Script

1. Ensure the database is running and schema is applied.
2. Run the script: `python scripts/load_batches.py`

## Verification

After running, verify the load: `SELECT COUNT(*) FROM students;` should return the number of rows in the source CSV.

## Notes

- The script loads records from `data/student_health_data.csv` into the `students` table (clearing it first to avoid duplicate keys).
- Connects to the local PostgreSQL database as user `postgres` (password `postgres`).
- Adjust connection details if needed.