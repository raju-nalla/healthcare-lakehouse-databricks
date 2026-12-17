# Healthcare Lakehouse Data Engineering Project (Azure & Databricks)

An end-to-end **Medallion Architecture** data engineering pipeline built with **Azure Data Factory (ADF)**, **Azure Data Lake Storage Gen2 (ADLS Gen2)**, **Azure Databricks (PySpark & Delta Lake)**, and **Unity Catalog** using synthetic **Synthea** healthcare datasets (`patients`, `encounters`, and `conditions`).

## Architecture Overview

```text
Synthea CSV Files (patients, encounters, conditions)
        │
        ▼
ADLS Gen2 (sthealthcare1 / healthcare-lakehouse / landing/)
        │
        ▼  [Azure Data Factory: pl_ingest_healthcare_landing]
           • Dynamic Array Parameter + ForEach Loop (@item())
           • Parameterized Datasets (ds_adls_landing_csv → ds_adls_bronze_*)
        │
        ▼
ADLS Gen2 (healthcare-lakehouse / bronze/)
        │
        ▼  [Azure Databricks: 01_bronze_to_silver]
           • Unity Catalog External Location + Managed Identity Access Connector
           • Schema enforcement, type casting, null filtering, deduplication
        │
        ▼
ADLS Gen2 (healthcare-lakehouse / silver/)  [Delta Lake]
  ├── silver/patients
  ├── silver/encounters
  └── silver/conditions
        │
        ▼  [Azure Databricks: 02_silver_to_gold]
           • Clinical & Financial Aggregations
           • 30-Day Readmission Cohort (PySpark Window `lead()`)
           • Automated Data Quality Assertions
        │
        ▼
ADLS Gen2 (healthcare-lakehouse / gold/)    [Delta Lake]
  ├── gold/patient_clinical_summary
  └── gold/readmission_cohort
