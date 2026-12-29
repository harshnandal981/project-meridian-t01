# Project Meridian

Scaffold for the phased Databricks data engineering project. Implementation is intentionally left for the corresponding project phases.

## Layout

- `src/notebooks/01_landing_simulator.py` — Phase 1 landing-file and drift/late-data simulator
- `src/pipeline/01_bronze.py` — Phase 1 Bronze streaming tables
- `src/pipeline/02_silver.py` — Phase 2 Silver cleaning, quarantine, and SCD2
- `src/pipeline/03_gold.py` — Phase 3 Gold star schema and anomaly metrics
- `src/sql/metric_views.sql` — Phase 3 Gold metric view
- `src/sql/gov_setup.sql` — Phase 4 governance setup
- `src/sql/dq_gate.sql` — Phase 5 data quality gate
- `databricks.yml` — Phase 5 Databricks bundle configuration
- `evidence/` — Phase evidence (do not store credentials)
