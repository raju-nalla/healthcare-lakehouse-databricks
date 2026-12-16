# Healthcare Lakehouse on Azure & Databricks

End-to-end healthcare data engineering project built with Azure Data Factory (ADF), ADLS Gen2, Azure Databricks, PySpark, and Delta Lake using a Medallion architecture (`landing` -> `bronze` -> `silver` -> `gold`).

## Architecture
- **Landing & Bronze (`abfss://healthcare-lakehouse@<storage_account>.dfs.core.windows.net/bronze/`)**: Raw clinical/healthcare files ingested with audit metadata (`_ingested_at`, `_source_file`).
- **Silver (`.../silver/`)**: Cleansed, deduplicated, type-cast, and standardized clinical entities in Delta format.
- **Gold (`.../gold/`)**: Aggregated patient cohorts, utilization metrics, and analytics/ML-ready tables.

## Repository Structure
- `adf/` — Azure Data Factory pipeline, dataset, and linked service definitions (browser Git synced).
- `databricks/` — PySpark notebooks/scripts for Bronze, Silver, and Gold transformations.
