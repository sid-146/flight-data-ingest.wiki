# ⚪ Processing DAG (Silver Layer)

The **Processing DAG** transforms raw flight data into **cleaned and enriched records**. It is triggered when new files land in S3, using an **S3 sensor**. Processing is handled by a **Spark job**.

---

## ⚙️ Workflow

```mermaid
flowchart TD
    B1["S3KeySensor: Wait for new file"] --> B2["Trigger Spark Job"]
    B2 --> B3["Read Raw Data"]
    B3 --> B4["Clean Data"]
    B4 --> B5["Enrich with Airport & Airline Metadata"]
    B5 --> B6["Write to Postgres flights_clean"]
    B6 --> B7["Quality Checks"]
    B7 --> B8["Update Metadata"]
```

---

## 🔑 Key Tasks

* **S3KeySensor**
  Waits for new raw files before triggering processing.

* **Spark Job**
  Reads raw data, applies transformations, and enriches with airport and airline lookup tables.

* **Clean Data**
  Removes duplicates, nulls, and invalid records.

* **Write to Postgres (Silver)**
  Saves cleaned data into `flights_clean` table.

* **Quality Checks**
  Ensures row counts, uniqueness, and referential integrity.

* **Metadata Logging**
  Stores job status and metrics into `processing_log`.

---

## 📂 Data Produced

* **Postgres Silver Tables**

  * `flights_clean`
  * `airports` (reference)
  * `airlines` (reference)
