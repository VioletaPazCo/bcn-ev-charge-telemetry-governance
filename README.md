# Endolla Barcelona — B2G Data Governance & Monitoring Dashboard

Live Demo: [https://b2g-governance-endolla-bcn.streamlit.app](https://b2g-governance-endolla-bcn.streamlit.app)

## Overview

Business-to-Government (B2G) data governance and monitoring infrastructure for **Endolla Barcelona**, the public electric vehicle (EV) charging network in Barcelona.

Built on Open Data BCN JSON feeds, the project audits telemetry and catalog integrity, detects operational anomalies (orphaned records, epoch timestamp faults, silent/desynchronized assets), and provides a bilingual (Spanish / English) Streamlit application to support municipal oversight and SLA monitoring.

## Internationalization & Localization (i18n)

The application supports Spanish and English for international stakeholders, public administrators, and technical auditors:

- Centralized Translation Engine: Driven by `translations.py` for dictionary-based text mapping and dynamic UI rendering.
- Language Toggle: Real-time state persistence across pages via the Streamlit sidebar.
- Localized Analytics: Dynamic labels across Plotly charts, Folium maps, and data tables.

## Data Architecture & Medallion Pipeline

The pipeline follows a Medallion architecture (Bronze -> Silver -> Gold) with a composite surrogate key (`station_port_sk = station_id + "_" + port_id`) to resolve identifier collisions across stations and enforce relational joins:

```text
[ Raw Telemetry Logs / Open Data BCN ]
                     |
                     v
[ 01_b2g_profiling_audit.ipynb ] -> Ingestion & Integrity Audit
                     |
                     v
[ 02_b2g_medallion_etl.ipynb ] -> Cleaning, Type Casting & Quarantine (Bronze -> Silver)
                     |
                     +-------> [ Quarantine Tables (.parquet) ] (Orphans, Epoch, Desynced)
                     |
                     v
      [ Gold Analytics / Parquet ] -> Master & metadata tables for reporting
                     |
                     v
      [ Streamlit Application ] -> Multipage B2G Dashboard
```

- **Bronze:** Raw JSON ingestion from Open Data BCN (`Location -> Station -> Port`) under `data/bronze/`.
- **Silver:** Type normalization, schema pruning, SCD Type 2 history, `target_is_available` derivation (`1` only when status is `AVAILABLE`), and core tables (`silver_dim_ports.parquet`, `silver_dim_ports_history.parquet`, `silver_fact_status.parquet`) under `data/silver/`.
- **Gold:** Analytical and governance outputs (`b2c_active_master_ports.parquet`, `stations_metadata.parquet`, `b2g_quarantine_orphans.parquet`, `b2g_quarantine_epoch.parquet`, `b2g_desynced_ghost_ports.parquet`, `b2g_orphaned_catalog_entities.parquet`) under `data/gold/`.

## Tech Stack

- Core & Storage: Python (`pandas`, `numpy`, `pyarrow` for `.parquet` artifacts).
- Visualization & Maps: `plotly`, `folium`, `streamlit-folium`.
- Web App: `streamlit`.

## Data Quality & Governance Audit Findings

Base audited volume: over 15,700 records, with 97.5% operating in a synchronized, healthy state.

| Layer / Category | Records | Locations | Stations | Ports | Share / Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| Active Network | 15,356 | 140 | 933 | 1,780 | Telemetry + catalog baseline |
| Quarantine: Orphans | 294 | 18 | 26 | 37 | 1.87% (`b2g_quarantine_orphans.parquet`) |
| Quarantine: Epoch Faults | 99 | 21 | 55 | 99 | 0.63%; `1970-12-31 23:00:00+00:00` (`b2g_quarantine_epoch.parquet`) |
| Quarantine: Silent Catalog | 16 | 7 | 10 | 16 | Catalog assets without telemetry (`b2g_desynced_ghost_ports.parquet`) |

### Orphan Telemetry Breakdown

- **Case A (unregistered port, valid station/location):** 4.76% — geolocatable.
- **Case B (unregistered station & port, valid location):** 72.79% — geolocatable.
- **Case C (missing location / unmapped coordinates):** 22.45% — non-geolocatable.

### Scope & Limitations

The current pipeline processes batch snapshots from Open Data BCN rather than a live streaming broker, so alert latency under continuous stress is not yet validated; the Medallion layout is prepared for future real-time scaling.

## Repository Structure

```text
.
├── .devcontainer/
├── assets/
├── data/
│   ├── bronze/
│   ├── silver/
│   └── gold/
├── notebooks/
│   ├── 01_b2g_profiling_audit.ipynb
│   └── 02_b2g_medallion_etl.ipynb
├── pages/
│   ├── b2g_governance.py
│   └── network_description.py
├── app.py
├── translations.py
├── requirements.txt
└── README.md
```

## How to Run Locally

### Requirements

- Python 3.10 or higher
- Dependencies listed in `requirements.txt`

### Terminal Commands

```bash
git clone https://github.com/VioletaPazCo/bcn-ev-charge-telemetry-governance.git
cd bcn-ev-charge-telemetry-governance
pip install -r requirements.txt
streamlit run app.py
```

## Author

Violeta Correa — Data Analyst & Analytics Engineer  
[https://www.linkedin.com/in/violeta-correa-data](https://www.linkedin.com/in/violeta-correa-data) | [https://github.com/VioletaPazCo](https://github.com/VioletaPazCo)
