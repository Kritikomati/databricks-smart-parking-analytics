# Smart Parking Analytics | Azure Databricks

## Project Overview

An end-to-end data engineering bootcamp project designed to process, transform and analyze smart parking data using Azure Databricks, PySpark and Delta Lake.

The project implements a Medallion Architecture (Bronze, Silver and Gold) to transform raw parking sensor events, parking sessions and parking lot information into analytics-ready datasets.

It demonstrates both batch and streaming data processing, incremental loading, historical data management and automated data pipelines.

## Business Objectives

- Monitor parking lot occupancy and utilization.
- Analyze revenue generated across parking locations.
- Calculate average parking session duration.
- Process incoming parking sensor events.
- Maintain historical changes to parking lot information.
- Develop reusable and scalable data processing pipelines.

## Technology Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Cloud data engineering platform |
| Azure Storage | Data storage |
| Apache Spark | Distributed data processing |
| PySpark | Data transformation and processing |
| Spark SQL | Data querying and analysis |
| Delta Lake | Transactional data storage |
| Databricks Auto Loader | Incremental file ingestion |
| Structured Streaming | Streaming data processing |
| Delta Live Tables (DLT) | Declarative data pipelines |
| Python | Data engineering development |

## Data Architecture

```mermaid
flowchart TD
    A[Source Data - CSV and JSON] --> B[Bronze Layer]
    B --> C[Silver Layer]
    C --> D[Gold Layer]
    D --> E[Business KPIs and Analytics]
    F[Incoming Sensor Events] --> G[Databricks Auto Loader]
    G --> H[Streaming Bronze Layer]
    H --> I[Streaming Silver Layer]
    I --> J[Real-Time Gold Aggregations]
```

## Implementation Details

### 1. Bronze Layer - Raw Data Ingestion

- Ingested parking events, parking sessions and parking lot datasets.
- Loaded raw source data into Delta tables.
- Established the foundation for downstream data transformations.

### 2. Silver Layer - Data Transformation

- Processed and transformed raw Bronze layer datasets.
- Applied data quality checks.
- Validated missing entry and exit timestamps.
- Prepared structured datasets for analytical processing.

### 3. Gold Layer - Business Analytics

Developed business-level aggregations to support parking operations and analytical reporting.

Key performance indicators include:

- Total revenue by parking lot.
- Parking occupancy and utilization.
- Average parking session duration.
- Total sensor events.
- Occupied and available parking events.
- Latest sensor event timestamp.

### 4. Incremental Data Processing

- Implemented incremental data loading using Delta Lake.
- Used MERGE operations to process incoming records.
- Demonstrated how existing datasets can be updated without rebuilding the entire pipeline.

### 5. Slowly Changing Dimensions - SCD Type 2

- Implemented historical tracking for parking lot information.
- Used Delta Lake MERGE operations as part of the SCD Type 2 workflow.
- Demonstrated the importance of preserving historical dimension changes.

### 6. Streaming with Databricks Auto Loader

- Implemented streaming ingestion for incoming parking sensor events.
- Used Spark Structured Streaming for continuous data processing.
- Processed multiple batches of JSON event data.

### 7. Real-Time Silver and Gold Processing

- Transformed streaming parking events into analytical datasets.
- Calculated occupied and available event counts.
- Generated parking lot-level streaming aggregations.
- Tracked the latest sensor event timestamp.

### 8. Delta Live Tables Pipeline

- Developed a declarative Bronze, Silver and Gold pipeline.
- Organized data transformations into dependent processing layers.
- Demonstrated automated pipeline development using Delta Live Tables.

## Repository Structure

```text
databricks-smart-parking-analytics/
|
|-- datasets/
|   |-- Parking event JSON files
|   |-- Parking lot CSV file
|   |-- Parking session CSV file
|
|-- notebooks/
|   |-- Bronze layer setup
|   |-- Silver layer transformation
|   |-- Gold layer KPIs
|   |-- Incremental load processing
|   |-- SCD Type 2
|   |-- Streaming Auto Loader
|   |-- Real-time Silver and Gold processing
|   |-- Delta Live Tables pipeline
|   |-- Source file reading
|
|-- documentation/
|   |-- Smart Parking Analytics project report
|
|-- README.md
```

## Source Datasets

| Dataset | Description |
|---|---|
| parking_events.json | Initial parking sensor events |
| parking_events_batch_02.json | Additional event batch |
| parking_events_batch_03.json | Additional event batch |
| parking_events_batch_04.json | Additional event batch |
| parking_lots.csv | Parking lot information |
| parking_sessions.csv | Parking session and payment information |

All source datasets are available in the [datasets](./datasets) directory.

## Execution Guide

1. Set up an Azure Databricks workspace.
2. Configure the required compute and storage resources.
3. Upload the source datasets to the configured storage location.
4. Import the Jupyter notebooks into Databricks.
5. Update environment-specific storage paths and configurations.
6. Execute the Bronze, Silver and Gold notebooks in sequence.
7. Run the incremental loading and SCD Type 2 notebooks.
8. Configure and execute the streaming and Delta Live Tables pipelines.

## Project Documentation

The detailed project report is available in the [documentation](./documentation) directory.

The implementation notebooks are available in the [notebooks](./notebooks) directory.

## Key Skills Demonstrated

- Azure Data Engineering
- ETL and ELT Development
- Medallion Architecture
- Batch and Streaming Data Processing
- Data Transformation and Validation
- Delta Lake MERGE Operations
- Incremental Data Loading
- Slowly Changing Dimensions
- Business KPI Development
- Data Pipeline Development
- Technical Documentation

## Key Learnings

This project provided hands-on experience in building cloud-based data engineering pipelines, transforming raw datasets into business-ready analytical information, managing incremental data changes and processing streaming events using Azure Databricks.

## Author

**Kriti Komati**

Azure Data Engineering Bootcamp Project

[GitHub Profile](https://github.com/Kritikomati)
