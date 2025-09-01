# Batch ETL Pipeline — PySpark + Hive

⚡ **Goal:** Ingest **5M+ log records**, **clean & deduplicate**, aggregate daily/weekly metrics, and store into **Hive-style warehouse tables** for BI.

---

## 🛠️ Tools & Tech
- **PySpark** (batch ETL in local/cluster mode)
- **Hive-style tables** (parquet/ORC layout)
- **Parquet** for columnar analytics
- (Optional) **Airflow** / **Oozie** for scheduling
- (Optional) **Power BI / Tableau** for dashboards



## 🏗️ Pipeline Stages
1. **Ingest**: read raw logs (CSV/JSON) into Spark DataFrame  
2. **Clean**: drop missing keys, cast types  
3. **Deduplicate**: unique (user_id, event_time)  
4. **Transform**: add `date` and aggregate **DAUs**  
5. **Store**: write partitioned **parquet** tables (Hive-friendly)

---

## 🚀 Quickstart (Local)
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python etl_spark.py
Expected output

Prints top rows of daily DAUs

Writes parquet to warehouse/daily_metrics/

🧪 Sample Data Schema (data/logs.csv)

user_id — string

event_time — timestamp string (e.g., 2024-08-21 12:00:00)

event_type — enum (view, click, …)

📈 BI / Analytics (next steps)

Create star schema tables: fact_events, dim_date, dim_user

Visualize DAUs, WAUs, retention curves

Add incremental loads (partition by date)

Schedule with Airflow and push to S3/HDFS in prod

🔜 Roadmap

 Data quality checks (Great Expectations / Deequ)

 Late-arriving events handling (watermarking)

 Slowly changing dimensions (SCD2) for user attributes

 Unit + integration tests (pytest + chispa)

 CI with GitHub Actions (lint + small Spark job)
