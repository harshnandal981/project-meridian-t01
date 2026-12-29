# Project Meridian

Initial scaffold for the Meridian Databricks Asset Bundle and lakehouse workflow. Notebook and resource files document intended responsibilities; pipeline logic, job dependencies, and workspace-specific settings remain to be configured.

## Layout

- `databricks.yml` — bundle name, catalog/schema variables, and development/production targets.
- `resources/` — Unity Catalog schema/volume, pipeline, and end-to-end job resource definitions.
- `src/gov/` — governance notebook for tags, entitlements, row- and column-level security, grants, and audit.
- `src/landing/` — parameterized landing and data-quality scenarios.
- `src/bronze/`, `src/silver/`, and `src/gold/` — medallion pipeline notebooks.
- `src/metrics/` — metric-view definition and reconciliation notebook.
- `src/vdp/` — Lakeflow Designer hourly-demand preparation.
- `src/ops/` — gold data-quality gate.
- `evidence/` — phase screenshots and credential-free Power BI exports.

Earlier phase-oriented placeholder files under `src/notebooks/`, `src/pipeline/`, and `src/sql/` are retained.

## Next configuration

Set `catalog_name` and `schema_name` for the deployment target, then complete the resource definitions and notebook implementations for the target Databricks workspace.
