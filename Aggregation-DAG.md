# 🟡 Aggregation DAG (Gold Layer)

The **Aggregation DAG** generates **business-ready datasets** for BI dashboards and analytics. It runs on a daily or hourly schedule, depending on reporting needs.

---

## ⚙️ Workflow

```mermaid
flowchart TD
    C1["Start (Daily/Hourly)"] --> C2["Check Silver Freshness"]
    C2 --> C3["Aggregate Daily Flights"]
    C3 --> C4["Aggregate Airline Speed"]
    C4 --> C5["Top Routes & Busiest Airports"]
    C5 --> C6["Data Quality Checks"]
    C6 --> C7["Update Metadata"]
    C7 --> C8["End"]
```

---

## 🔑 Key Tasks

* **Check Silver Freshness**
  Verifies that latest data is available before running aggregations.

* **Aggregate Daily Flights**
  Computes daily counts of flights per airline.

* **Aggregate Airline Speed**
  Calculates average/min/max speed per airline.

* **Top Routes & Busiest Airports**
  Identifies busiest airport pairs and top airlines by volume.

* **Quality Checks**
  Ensures aggregate counts match underlying records.

* **Metadata Logging**
  Logs aggregation details into Postgres.

---

## 📂 Data Produced

* **Postgres Gold Tables**

  * `daily_flights`
  * `airline_speed_stats`
  * `top_routes`

* **Ready for BI Tools**

  * PowerBI
  * Tableau
  * Apache Superset

---

✅ Now your wiki will have:

* `Home.md` (overview)
* `Ingestion-DAG.md`
* `Processing-DAG.md`
* `Aggregation-DAG.md`
