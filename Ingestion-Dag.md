# 🟤 Ingestion DAG (Bronze Layer)

The **Ingestion DAG** is responsible for pulling flight data from the **FlightRadar API**, validating it, and storing it in **S3** as raw files (Bronze layer). It also logs metadata into Postgres for tracking ingestion history.

---

## ⚙️ Workflow

```mermaid
flowchart TD
    A1["Start (Scheduled 15-30 min)"] --> A2["Extract Flights from API"]
    A2 --> A3["Validate Extraction"]
    A3 --> A4["Store Raw JSON/CSV in S3 (Bronze)"]
    A4 --> A5["Log Metadata in Postgres"]
    A5 --> A6["End"]
```

---

## 🔑 Key Tasks

* **Extract Flights from API**
  Connects to FlightRadar API using Python package and fetches flight data.

* **Validate Extraction**
  Checks for API errors, schema mismatches, and malformed records.

* **Store to S3**
  Writes raw files in a timestamped directory for historical tracking.

* **Log Metadata**
  Inserts ingestion details (file path, timestamp, row count, status) into Postgres.

---

## 📂 Data Produced

* **S3 Bucket (Bronze)**

  ```
  s3://flight-data/bronze/YYYY/MM/DD/HH/flights.json
  ```
* **Postgres Metadata Table**

  * `process_run_log`
  * `ingestion_file_log `


