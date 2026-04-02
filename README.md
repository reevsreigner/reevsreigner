<h1 align="center">Krishna Kumar Jha</h1>
<p align="center">
  Data Engineering · GCP · Python · BigQuery · Analytics Pipelines
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/krishna-kumar-jha-018aa8173/">LinkedIn</a> ·
  <a href="mailto:jhakrishna132@gmail.com">Email</a>
</p>

---

### What I'm building

Data engineer in transition — coming from systems monitoring and automation, now building end-to-end cloud pipelines on GCP.

I care about data that's actually trustworthy: clean schemas, documented lineage, pipelines that fail loudly instead of silently.

---

### Project 1 — NIST DARE RAN Anomaly Detection

**Question:** Can LTE RAN KPI signatures reveal silent cipher-state misconfigurations — without triggering a single network alarm?

Built a full GCP pipeline around the [NIST DARE dataset](https://www.nist.gov/):

- **Ingestion & preprocessing** — Python pipeline producing 384 features across 7 UE groups, ~1 GB Parquet at ~38× compression, with an 8-check DQ suite
- **Cloud infra** — GCS bucket + BigQuery (`dare_bronze`, `dare_silver`, `dare_gold`, `dare_reference`), external table at 15.2M rows
- **Key finding** — PDCP error counters are identically zero across cipher states (confirming silent misconfiguration); BLER ~11% higher in cipher-on with non-overlapping per-run distributions

> Stack: Python · Pandas · PyArrow · GCS · BigQuery · Looker Studio · SQL  
> Region: `asia-south2` (Delhi)

---

### Project 2 — Network Fault–KPI Correlation Pipeline

**Question:** Given raw telecom KPI signals (latency, throughput, signal strength), can we build a reliable fault prediction layer with full pipeline traceability?

End-to-end local pipeline with structured layers and a live ML prediction dashboard:

- **Pipeline** — Four-stage architecture: `ingest.py` → `clean_transform.py` → `load.py` → `train_model.py`
- **Transformation** — Business-rule fault labeling, 0.0→NaN cleaning for measurement columns, derived `Throughput_per_Latency` feature, Parquet curated layer
- **Modeling** — Logistic Regression vs. Random Forest with `class_weight='balanced'`; best model selected by recall on the fault class (not accuracy — class imbalance aware)
- **Dashboard** — Streamlit + Plotly dashboard with live KPI trend charts and sidebar fault risk predictor using the saved model
- **Tests** — Pytest parametrized suite covering 6 boundary scenarios for the fault labeling logic

> Stack: Python · Pandas · Scikit-learn · SQLite · Streamlit · Plotly · Pytest

---

### Stack

| Layer | Tools |
|---|---|
| Languages | Python, SQL |
| Cloud | GCP (BigQuery, GCS, Looker Studio), AWS (S3, basics) |
| Data | Pandas, NumPy, PyArrow, Scikit-learn, SQLite |
| Dev | Git, Pytest |
| Viz | Streamlit, Plotly, Looker Studio |

---

### Currently

- Completing Silver/Gold aggregation layer for the DARE pipeline
- Scoping a second GCP project on NYC 311 Service Requests
- Preparing for **Google Cloud Professional Data Engineer** certification
