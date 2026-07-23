# Data Ingestion

This document explains how to run the data ingestion script to load the student-health data into the database.

## Prerequisites

- PostgreSQL database running with the schema applied (see db/schema.sql)
- Python installed

## Running the Script

1. Ensure the database is running and schema is applied.
2. Run the script: `python scripts/load_students.py`

## Verification

After running, check in DBeaver: `SELECT COUNT(*) FROM students;` should show 1000 rows.

## Notes

- The script loads student-health records from data/student_health_data.csv into the students table.
- Connects to localhost postgres database with user postgres, password postgres.
- Adjust connection details if needed.