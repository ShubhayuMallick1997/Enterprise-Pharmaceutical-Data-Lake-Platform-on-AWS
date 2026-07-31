---

# Enterprise Data Engineering Architecture

## Pharmaceutical Data Lake Platform

### (Sanofi Pharmaceuticals - End-to-End Data Engineering Architecture)

---

# 1. Business Problem

Sanofi has data coming from many different systems.

* SAP ERP
* SQL Server Databases
* Oracle Databases
* Laboratory Machines
* Manufacturing Plants
* Clinical Trial Systems
* CRM
* Hospital Partners
* External APIs
* IoT Sensors
* CSV uploads from Vendors

Every system stores data differently.

The objective is

> Build one centralized Data Lake where every department can consume trusted data.

---

# 2. High Level Architecture

```text
                External Sources
                       |
        ---------------------------------
        |         |         |           |
    SQL Server  APIs     CSV Files   JSON/XML
        |         |         |           |
        ---------------------------------
                       |
                Data Ingestion Layer
                       |
                AWS Landing Zone
                 (RAW S3 Bucket)
                       |
             PySpark + EMR Processing
                       |
         Curated S3 Bucket (Clean Data)
                       |
          Business Data Warehouse
        Athena / SQL Server / Glue Catalog
                       |
          BI + ML + REST APIs + Reports
```

---

# 3. Complete Data Sources

## Source 1

### SQL Server

Contains

* Customers
* Orders
* Sales
* Products
* Inventory
* Warehouse

Database Size

```
1.8 TB
```

Daily Increment

```
6-8 GB
```

Extraction

```
Incremental CDC
```

Frequency

```
Every 30 minutes
```

---

## Source 2

### Oracle ERP

Contains

* Manufacturing
* Purchase Orders
* Suppliers
* Finance
* Procurement

Database

```
4 TB
```

Daily

```
12 GB
```

---

## Source 3

### SAP

Contains

* Medicine Production
* Batch Numbers
* Warehouse Stock
* Quality Reports

Daily

```
10 GB
```

---

## Source 4

### Clinical Trial System

Format

JSON

Contains

```
Patient IDs
Drug Dosage
Adverse Events
Lab Reports
```

Daily

```
500 MB
```

---

## Source 5

### Hospital API

REST API

Returns

```json
{
Patient_ID,
Medicine,
Diagnosis,
Prescription,
Visit_Date
}
```

Daily

```
200,000 API Calls
```

---

## Source 6

### Vendor Upload

CSV

Contains

```
Supplier
Invoices
Raw Materials
```

Daily

```
300 CSV Files
```

---

## Source 7

### IoT Devices

Manufacturing Sensors

JSON

Contains

```
Temperature
Pressure
Humidity
Machine Status
```

Every

```
10 Seconds
```

---

## Source 8

### Excel Files

Business Teams upload

* Sales Forecast
* Budgets
* Market Research

Weekly

---

# Total Daily Incoming Data

| Source     | Size  |
| ---------- | ----- |
| SQL Server | 8 GB  |
| Oracle     | 12 GB |
| SAP        | 10 GB |
| APIs       | 2 GB  |
| CSV        | 4 GB  |
| JSON       | 3 GB  |
| IoT        | 6 GB  |

Total

Approximately

```
45 GB / Day
```

---

# Annual Storage

```
45 × 365

≈16.5 TB/year
```

---

# AWS Architecture

---

## Layer 1

# RAW Layer

Bucket

```
s3://sanofi-raw-data/
```

Purpose

Store exactly as received.

Nothing changes.

Formats

```
CSV
JSON
XML
Avro
ORC
Parquet
Images
ZIP
```

Folder Structure

```
raw/

    sqlserver/

    sap/

    oracle/

    api/

    csv/

    iot/

    excel/

```

---

Metadata Stored

```
Arrival Time

Source

Checksum

File Size

File Name

Source System
```

---

# Layer 2

# Curated Layer

Bucket

```
s3://sanofi-curated/
```

Processed using

```
PySpark

AWS EMR
```

Transformations

Remove duplicates

Remove nulls

Standardize date

Rename columns

Merge datasets

Flatten JSON

Normalize tables

Validate Data Types

Encrypt PII

Mask Patient IDs

Generate Surrogate Keys

Business Rule Validation

Schema Validation

---

Converted Into

Mostly

```
Parquet
```

Reason

Columnar

Compressed

Fast

Athena Compatible

---

Partitioning

```
Year

Month

Day

Country

Department
```

Example

```
curated/

sales/

year=2025/

month=07/

day=20/

```

---

# Layer 3

# Analytics Layer

Bucket

```
s3://sanofi-analytics/
```

Contains

Gold Tables

Aggregated Tables

Fact Tables

Dimension Tables

KPIs

Business Metrics

Star Schema

---

Examples

Fact_Sales

Fact_Orders

Fact_Production

Fact_Clinical

Dim_Date

Dim_Product

Dim_Customer

Dim_Supplier

Dim_Location

---

Data Quality

99.9%

---

# ETL Workflow

---

Step 1

Extract

Using

Python

PySpark

JDBC

REST APIs

AWS Lambda

---

SQL Example

```sql
SELECT *
FROM Orders
WHERE ModifiedDate > Last_Run_Time
```

---

Files

Copied into RAW

---

Step 2

Validation

Python

Checks

Missing Files

File Size

Checksum

Schema

Encoding

Delimiter

Duplicate Files

---

Step 3

Transformation

EMR Cluster

PySpark

Operations

Join

Filter

Group By

Window

Deduplication

Normalization

Data Standardization

---

Example

CSV

↓

Parquet

---

Example

JSON

↓

Flatten

↓

Parquet

---

Example

XML

↓

Spark XML

↓

Parquet

---

Step 4

Load

Store

Curated

↓

Analytics

↓

Glue Catalog

↓

Athena

---

# Glue Catalog

Registers

```
Database

Tables

Columns

Partitions

Schema
```

Athena queries S3 directly.

---

# AWS Services Used

| Service      | Purpose            |
| ------------ | ------------------ |
| S3           | Data Lake          |
| EMR          | PySpark Processing |
| EC2          | Python Jobs        |
| Lambda       | Event Trigger      |
| Athena       | SQL Queries        |
| Glue Catalog | Metadata           |
| CloudWatch   | Monitoring         |
| IAM          | Security           |
| SNS          | Alerts             |
| DynamoDB     | Job Metadata       |

---

# DynamoDB Table

Stores

Pipeline Metadata

```
Job Name

Last Run

Status

Rows Processed

Execution Time

Retry Count

Error Logs
```

---

# Lambda

Triggered when

```
New File Arrives
```

Lambda

↓

Validates

↓

Moves File

↓

Starts EMR

↓

Updates DynamoDB

↓

Sends SNS Notification

---

# Python Used For

API Extraction

Validation

Logging

Automation

Scheduling

Email Notifications

Retry Logic

File Comparison

Checksum Validation

---

# PySpark Used For

Reading Huge Files

Join

Aggregation

Window Functions

Partitioning

Compression

Writing Parquet

Schema Evolution

Optimization

---

# File Format Strategy

| Format  | Used For                        | Reason                                      |
| ------- | ------------------------------- | ------------------------------------------- |
| CSV     | Vendor Files                    | Universal exchange                          |
| JSON    | APIs & IoT                      | Semi-structured, nested data                |
| XML     | Legacy healthcare integrations  | Standard enterprise exchange                |
| Parquet | Curated & Analytics             | Columnar, compressed, fast analytics        |
| Avro    | Streaming/intermediate exchange | Compact binary format with schema evolution |
| ORC     | Hive/Spark analytical workloads | High compression and predicate pushdown     |
| Excel   | Business uploads                | Manual planning and forecasts               |
| ZIP     | Bulk vendor deliveries          | Reduced transfer size                       |

---

# Data Quality Rules

Missing Values

Duplicate Records

Invalid Email

Invalid Product

Future Dates

Negative Quantity

Invalid Country

Null Primary Keys

Business Rule Validation

Referential Integrity

---

# Monitoring

CloudWatch

Tracks

CPU

Memory

Job Duration

Failures

S3 Upload

Lambda Errors

EMR Logs

---

# Error Handling

Retries

Dead Letter Queue

Failed Folder

Quarantine Bucket

Email Alerts

CloudWatch Alarms

---

# BI Layer

Power BI

Connected to

Athena

Dashboards

Sales

Manufacturing

Inventory

Supply Chain

Clinical Trial

Quality Assurance

Executive KPIs

---

# API Layer

Python (Flask/FastAPI)

Endpoints

```
/sales

/products

/inventory

/forecast

/patient-summary

/manufacturing
```

Used By

Power Apps

Internal Portal

Mobile Apps

External Partners

---

# Security

IAM Roles

Bucket Policies

Server-Side Encryption (SSE-KMS)

HTTPS

Least Privilege Access

PII Masking

Audit Logs

---

# Data Retention

| Layer     | Retention |
| --------- | --------- |
| Raw       | 7 years   |
| Curated   | 5 years   |
| Analytics | 3 years   |
| Logs      | 1 year    |

---

# CI/CD & Scheduling

* Source extraction jobs scheduled every 30 minutes or hourly, depending on the system.
* Event-driven ingestion for APIs and file uploads using S3 events and Lambda.
* PySpark transformation jobs orchestrated on EMR with configurable parameters.
* Infrastructure defined as code (e.g., CloudFormation/Terraform in a real environment).
* Version-controlled ETL scripts, SQL, and configuration stored in GitHub.
* Automated testing for schema validation and data quality checks before promotion.

---

# Proposed GitHub Repository Structure

```text
sanofi-data-engineering-project/
│
├── README.md
├── architecture/
│   ├── architecture-overview.png
│   ├── aws-architecture.drawio
│   ├── data-flow.drawio
│   ├── star-schema.drawio
│   └── sequence-diagrams/
│
├── docs/
│   ├── 01-business-problem.md
│   ├── 02-data-sources.md
│   ├── 03-ingestion.md
│   ├── 04-transformations.md
│   ├── 05-data-quality.md
│   ├── 06-security.md
│   ├── 07-monitoring.md
│   └── 08-performance-optimization.md
│
├── sql/
│   ├── extraction/
│   ├── incremental_loads/
│   ├── validation/
│   └── athena_queries/
│
├── pyspark/
│   ├── ingestion/
│   ├── cleansing/
│   ├── transformations/
│   ├── partitioning/
│   └── analytics/
│
├── python/
│   ├── api_extractors/
│   ├── validators/
│   ├── notifications/
│   └── utilities/
│
├── lambda/
├── sample-data/
├── powerbi/
├── dashboards/
└── images/
```

This repository structure tells a complete engineering story—from data generation and ingestion, through processing and governance, to analytics and business consumption—and closely mirrors how enterprise pharmaceutical data platforms are typically organized.
