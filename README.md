# RetailFlow — End-to-End Data Engineering Lakehouse

An end-to-end Data Engineering portfolio project built with Databricks, PySpark, SQL, and Delta Lake, using the Brazilian Olist e-commerce public dataset.

RetailFlow demonstrates the development of a lakehouse pipeline following the Medallion Architecture, covering data ingestion, transformation, incremental processing, data quality monitoring, and workflow orchestration.

## Project Overview

The project processes historical e-commerce data from Olist, organizing raw datasets into structured data layers and creating analytical outputs.

The main objectives are to:

- Build a structured data pipeline using the Medallion Architecture.
- Implement data ingestion and transformation with PySpark.
- Apply data quality rules and isolate invalid records.
- Explore incremental data processing using Delta Lake MERGE.
- Monitor data quality metrics and pipeline integrity.
- Orchestrate the end-to-end workflow using Databricks Lakeflow Jobs.

## Architecture

RetailFlow follows the Medallion Architecture:

**Bronze → Silver → Gold**

- **Bronze:** Raw CSV ingestion into Delta tables, preserving source information and ingestion metadata.
- **Silver:** Data type conversion, validation, business rules, and separation of valid and invalid records.
- **Gold:** Analytical aggregations organized for business-oriented analysis.

Additional schemas support landing, quarantine, and monitoring operations.

## Technology Stack

- Databricks Free Edition
- Apache Spark
- PySpark
- SQL
- Delta Lake
- Unity Catalog
- Databricks Lakeflow Jobs
- Git and GitHub

## Data Quality and Validation

The Silver layer applies validation rules to the orders dataset, including:

- Required field validation.
- Duplicate order identification.
- Timestamp validation.
- Chronological consistency between order processing stages.
- Status-aware validation of delivery timestamps.

Invalid records are stored separately in the Quarantine layer, together with their validation reasons.

### Validation Results

| Metric | Result |
|---|---:|
| Total processed records | 99,441 |
| Valid records | 98,036 |
| Quarantined records | 1,405 |
| Validity rate | 98.59% |
| Quarantine rate | 1.41% |
| Duplicate order IDs in Silver | 0 |

## Incremental Processing

A separate incremental processing experiment was developed using Delta Lake MERGE.

The historical Olist dataset was divided into three simulated ingestion batches:

| Batch | Records |
|---|---:|
| Initial batch | 45,430 |
| Incremental batch 1 | 41,187 |
| Incremental batch 2 | 12,824 |
| **Total** | **99,441** |

The experiment includes batch identification, ingestion timestamps, duplicate prevention, and an idempotency validation.

The batches simulate incremental arrival from a historical dataset; they do not represent a live production source.

## Monitoring

The monitoring layer stores data quality metrics and validation results in Delta tables.

Implemented checks include:

- Record counts across pipeline layers.
- Data quality rates.
- Duplicate order IDs.
- Null checks on required fields.
- Pipeline integrity between Silver and Quarantine.
- Incremental batch distribution and validation.

The pipeline integrity check confirmed that all 99,441 processed records were accounted for across Silver and Quarantine.

## Workflow Orchestration

The main pipeline is orchestrated using Databricks Lakeflow Jobs.

Execution order:

1. `bronze_ingestion`
2. `silver_transformation`
3. `gold_analytics`
4. `data_quality_monitoring`

Each task depends on the successful completion of the previous task, creating an organized end-to-end execution workflow.

The incremental processing notebook is maintained as a separate experiment and is not part of the recurring four-task workflow.

## Project Evidence

Screenshots documenting the project structure, Unity Catalog organization, pipeline dashboard, and successful workflow execution will be available in the `screenshots/` directory.

## Development Environment and Scope

This project was developed using Databricks Free Edition and the public Olist dataset.

It is a portfolio and learning project. The incremental batches are simulated from historical data, and the pipeline has not been deployed as a production workload on AWS, Azure, or Google Cloud.

## Data Source

**Olist Brazilian E-Commerce Public Dataset**

A public dataset containing anonymized e-commerce information, including orders, customers, payments, products, sellers, and reviews.


