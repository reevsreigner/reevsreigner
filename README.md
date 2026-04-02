<h1 align="center">Krishna Kumar Jha</h1>
<p align="center">
  Data Engineering · GCP · Python · BigQuery · Analytics Pipelines
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/krishna-kumar-jha-018aa8173/">LinkedIn</a> ·
  <a href="mailto:jhakrishna132@gmail.com">Email</a>
</p>

---

### What I build

End-to-end data pipelines with a focus on reliability and traceability — clean schemas, 
documented lineage, and pipelines that fail loudly instead of silently.

Domain experience across telecom, network operations, and cloud-native analytics on GCP.

---

### Project 1 — NIST DARE RAN Anomaly Detection

**Question:** Can LTE RAN KPI signatures reveal silent cipher-state misconfigurations — 
without triggering a single network alarm?

Full GCP pipeline built around the [NIST DARE dataset](https://www.nist.gov/):

- **Ingestion & preprocessing** — Python pipeline producing 384 features across 7 UE 
  groups, ~1 GB Parquet at ~38× compression; 8-check DQ suite validated across all 
  1,982 files before upload
- **Cloud infra** — GCS bucket + four BigQuery datasets (`dare_bronze`, `dare_silver`, 
  `dare_gold`, `dare_reference`) in `asia-south2`; Bronze external table at 15.2M rows 
  at $0 storage cost
- **Silver layer** — 1,982-row per-run feature matrix, ~75 statistical features 
  (quantiles, means, std devs), native BigQuery table
- **Gold layer** — 5 domain KPIs derived from Silver: `harq_efficiency`, `bler_spread`, 
  `spectral_efficiency`, `pdcp_discard_rate`, `dl_ul_asymmetry` — dashboard-ready
- **Dashboard** — 8-page Streamlit app connected live to BigQuery, deployed on 
  Streamlit Cloud with a public URL; plain-English explanations of every telecom term
- **Key finding** — PDCP error counters identically zero across all 15.2M rows in both 
  cipher states (misconfiguration is genuinely silent); BLER 11% higher in cipher-on 
  with non-overlapping per-run distributions — implying linear separability detectable 
  purely from physical layer statistics

> Stack: Python · Pandas · PyArrow · GCS · BigQuery · SQL · Streamlit  
> Region: `asia-south2` (Delhi)

---

### Project 2 — Network Fault–KPI Correlation Pipeline

**Question:** Given raw telecom KPI signals (latency, throughput, signal strength), 
can we build a reliable fault prediction layer with full pipeline traceability?

End-to-end pipeline with structured layers and a live ML prediction dashboard:

- **Pipeline** — Four-stage architecture: `ingest.py` → `clean_transform.py` → 
  `load.py` → `train_model.py`
- **Transformation** — Business-rule fault labeling, 0.0→NaN cleaning for measurement 
  columns, derived `Throughput_per_Latency` feature, Parquet curated layer
- **Modeling** — Logistic Regression vs. Random Forest with `class_weight='balanced'`; 
  best model selected by recall on the fault class — class imbalance aware
- **Dashboard** — Streamlit + Plotly dashboard with live KPI trend charts and sidebar 
  fault risk predictor
- **Tests** — Pytest parametrized suite covering 6 boundary scenarios for the fault 
  labeling logic

> Stack: Python · Pandas · Scikit-learn · SQLite · Streamlit · Plotly · Pytest

---

### Stack

| Layer | Tools |
|---|---|
| Languages | Python, SQL |
| Cloud | GCP (BigQuery, GCS, Looker Studio), AWS (S3, basics) |
| Data | Pandas, NumPy, PyArrow, Scikit-learn, SQLite |
| Dev | Git, Pytest |
| Viz | Streamlit, Plotly |

---

### Currently

- ML training phase for DARE pipeline — Logistic Regression, Random Forest, 
  and Isolation Forest against the Silver feature matrix; SHAP feature importance pending
- Scoping a GCP project on NYC 311 Service Requests
- Preparing for **Google Cloud Professional Data Engineer** certification
