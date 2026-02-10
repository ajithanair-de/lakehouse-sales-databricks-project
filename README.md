# lakehouse-sales-databricks-project
End-to-end Lakehouse Sales pipeline using Databricks and PySpark

**Project Overview**
This project demonstrates the design and implementation of a scalable Lakehouse Data Engineering pipeline using Databricks, PySpark, and Delta Lake.The pipeline follows Medallion Architecture (Bronze → Silver → Gold) and simulates production-style data engineering practices including incremental processing, data quality validation, and version-controlled development workflow.This project was built to gain hands-on exposure to modern data engineering tools and bridge analytics engineering expertise with lakehouse data platform implementation.

**Business Problem**
Modern retail and analytics-driven organizations require scalable data platforms to:
 1.Ingest raw transactional data from multiple sources
 2.Perform data quality validation before transformation
 3.Build curated datasets for reporting and analytics
 4.Support incremental data ingestion for performance optimization.
This project simulates building such a pipeline using modern lakehouse technologies.

**Architecture — Medallion Design Pattern**
Bronze Layer — Raw Data Ingestion
 1.Source sales transaction dataset ingested as-is
 2.Stored in Delta format
 3.Schema preserved for traceability

Silver Layer — Clean & Standardized Data
Data Quality Checks Implemented:
 1.Null Value Validation
 2.Duplicate Record Detection
 3.Schema Validation
 4.Standardized Column Formatting
Data is transformed into analytics-ready structured datasets.

Gold Layer — Business Aggregated Layer
 1.Revenue aggregation at product level
 2.Business-ready reporting datasets
 3.Optimized Delta storage

**Architecture Diagram**
<img width="950" height="550" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/da786b0d-51d7-477c-9037-bad06abe4d31" />

**Key Features Implemented**
✔ Medallion Architecture Implementation
✔ Incremental Data Load using Delta Lake
✔ Data Quality Validation Framework
✔ PySpark Transformations and Aggregations
✔ Delta Table Storage and Versioning
✔ Git-Based Development Workflow using Branching, Pull Requests, and Merge Strategy

**Data Quality Framework**
Null Validation, Duplicate Detection, Schema Validation

**Incremental Data Processing**
Append-based incremental ingestion, Delta table based storage, Simulation of production batch ingestion patterns

**Technology Stack**
Databricks Community Edition, PySpark, Delta Lake, GitHub Version Control

**Version Control & Development Workflow**
This project follows Git-based development practices:
 1.Feature development using separate branch,
 2.Pull Request creation for code integration.
 3.Merge into main branch after validation.
This simulates collaborative team-based development workflow used in production environments.

**Future Enhancements**
Data Quality Monitoring Dashboard, Workflow Orchestration using Databricks Jobs / Azure Data Factory, Streaming Pipeline Implementation, CI/CD Pipeline Automation using GitHub Actions or Azure DevOps

**Author Note**
This project was developed as part of hands-on upskilling in modern Data Engineering technologies focusing on Databricks Lakehouse architecture and PySpark based data processing.

