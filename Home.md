# ✈️ Flight Data Pipeline with Airflow, Spark, and Postgres

Welcome to the **Flight Data Pipeline** project!
This project demonstrates how to build an **end-to-end data engineering pipeline** using **Apache Airflow**, **Spark**, **Postgres**, and **S3**. It ingests live flight data from the **FlightRadar API**, processes and enriches it, and then delivers analytics-ready aggregated tables for reporting.

---

## 🚀 Features

- **Modular Data Pipeline with Airflow**

  - DAGs designed using the **Bronze, Silver, and Gold** architecture approach.
  - Sensors and cross-DAG triggers for orchestration.

- **Flight Data Ingestion**

  - Uses the `flightradar` Python package to extract live flight data.
  - Raw data stored in **S3** (Bronze layer).

- **Data Processing & Enrichment**

  - Spark job for cleaning and enriching flight data (e.g., mapping airline codes, airport metadata).
  - Loads processed data into **Postgres** (Silver layer).

- **Aggregations & Analytics**

  - Airflow DAG computes daily and hourly aggregations.
  - Gold layer tables created for **BI dashboards** and reporting.

- **Database Design**

  - Separate schemas for raw, processed, and aggregated data.
  - Metadata logging for audit and monitoring.

- **Scalable & Extensible**

  - Easily extend pipeline to other data sources.
  - Add custom transformations or more aggregation tables.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["FlightRadar API"] --> B["Airflow Ingestion DAG (Bronze)"]
    B --> C["Raw Data in S3"]
    C --> D["Airflow Processing DAG (Silver)"]
    D --> E["Spark Transformation & Enrichment"]
    E --> F["Postgres Cleaned Tables"]
    F --> G["Airflow Aggregation DAG (Gold)"]
    G --> H["Postgres Aggregated Tables"]
    H --> I["BI Dashboards / Reports"]
```

---

## ⚙️ Workflow Breakdown

### 1. **Ingestion DAG (Bronze Layer)**

- **Trigger:** Runs every 15–30 minutes.
- **Tasks:**

  - Extract flight data via FlightRadar API.
  - Validate JSON/CSV structure.
  - Store data in **S3 (Bronze)**.
  - Log metadata into Postgres ingestion logs.

### 2. **Processing DAG (Silver Layer)**

- **Trigger:** Activated by **S3 Sensor** detecting new raw file.
- **Tasks:**

  - Trigger Spark job for processing.
  - Clean data (remove nulls, duplicates).
  - Enrich with airport and airline metadata.
  - Write results to **Postgres flights_clean** table.
  - Run **quality checks** and update metadata.

### 3. **Aggregation DAG (Gold Layer)**

- **Trigger:** Scheduled daily/hourly.
- **Tasks:**

  - Verify Silver layer freshness.
  - Aggregate flight stats (e.g., total flights per airline, busiest routes).
  - Build Gold tables for reporting:

    - `daily_flights`
    - `top_routes`
    - `airline_speed_stats`

  - Run validations and update metadata.

---

## 📂 Database Schema Overview

- **Bronze Layer (Raw)**

  - Stored in S3 as JSON/CSV.

- **Silver Layer (Cleaned Postgres)**

  - `flights_clean` – cleaned flight-level data.
  - `airports` – reference data.
  - `airlines` – reference data.

- **Gold Layer (Aggregated Postgres)**

  - `daily_flights` – flights per airline/day.
  - `top_routes` – busiest routes and connections.
  - `airline_speed_stats` – average/min/max speed per airline.

- **Metadata Tables**

  - `ingestion_log` – API call details, timestamps, status.
  - `processing_log` – Spark job runs, quality check results.

---

## 🔑 Key Concepts Demonstrated

- **Airflow DAG Orchestration**: Scheduled DAGs, cross-DAG dependencies, and sensors.
- **Data Lake & Warehouse Architecture**: Bronze → Silver → Gold layers.
- **Data Quality**: Validation at ingestion, transformation, and aggregation.
- **Scalability**: Spark-based transformations for handling large datasets.
- **Extensibility**: Easily extendable to other APIs or real-time streaming.

---

## 📊 Example Use Cases

- Track **daily flight volumes** by airline.
- Identify **busiest airport pairs** in a given region.
- Compute **average speed and altitude trends** for different airlines.
- Feed aggregated data into **BI dashboards** (PowerBI, Tableau, Superset).

---

## 📌 Next Steps

- [ ] Add more reference data sources (e.g., weather data for delays).
- [ ] Implement streaming ingestion with Kafka.
- [ ] Deploy with Kubernetes + Airflow Helm chart.
- [ ] Enhance monitoring with Airflow SLA & alerts.

---

✨ This project is a **practical, hands-on demonstration of modern data engineering practices** using Airflow and data lakehouse principles.
