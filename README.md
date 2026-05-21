# Retail Sales Data Lakehouse Pipeline

## Overview
An end-to-end Data Engineering ETL pipeline that processes 500,000+ rows of raw retail sales data. Built utilizing **PySpark** and **Delta Lake**, this project implements the **Medallion Architecture (Bronze, Silver, Gold)** to ingest, clean, and transform messy transactional data into a highly optimized, business-ready format.

## Tech Stack
* **Data Processing & ETL:** Apache Spark (PySpark)
* **Data Lakehouse Storage:** Delta Lake
* **Data Manipulation (Mock Data Generation):** Pandas, NumPy
* **Final Output Format:** Parquet (Columnar storage for fast querying)

## Architecture & Data Flow

This pipeline strictly follows the Databricks Medallion Architecture:

1. **Raw Data Generation:** A Python script generates 500k rows of simulated retail data, deliberately injecting anomalies (duplicates, negative quantities, missing keys) to test pipeline resilience.
2. **Bronze Layer (Ingestion):** Raw CSV data is ingested and saved immediately as a Delta table. This serves as an immutable, historical archive.
3. **Silver Layer (Cleansing & Quality):** 
    * Deduplication of transactional records.
    * Anomaly filtering (e.g., removing negative quantities and zero-dollar sales).
    * Schema enforcement and dropping missing dimensional keys (`store_id`).
4. **Gold Layer (Business Logic):** 
    * Calculated `profit` per transaction.
    * Calculated `net_profit_margin` percentage.
    * Exported the final refined dataset to **Parquet** format for downstream BI/Analytics consumption.

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/tarun-kandpal-05/retail-sales-data-lake.git