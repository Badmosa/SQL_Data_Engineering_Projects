# Data Warehouse & Mart Build: Production ETL Pipeline
An end-to-end data engineering pipeline that transforms raw CSV files from Google Cloud Storage into a normalized star schema data warehouse, then builds analytical data marts.

![Project 1 Overview](../Images/Data_Pipeline_Storage.png)

## 🧾 Executive Summary (For Hiring Managers)

- ✅ Pipeline scope: Built a complete ETL pipeline from raw CSVs to star schema warehouse to analytical marts
- ✅ Data modeling: Designed a star schema with fact tables, dimensions, and bridge tables for many-to-many relationships
- ✅ ETL development: Implemented extract, transform, load processes with idempotent operations and data quality checks
- ✅ Mart architecture: Created specialized data marts (flat, skills, priority, company) with additive measures and incremental update patterns

## 🧩 Problem & Context

Raw job posting data arrives as flat CSV files in Google Cloud Storage—not structured for analytical queries. Analysts need to answer:

- Which skills are most in-demand over time?
- What are hiring trends by company and location?
- How do salary patterns vary by role and skill?

**Challenge**: Data teams need a single source of truth system—a data warehouse—to enable consistent, reliable analysis across the organization. Additionally, specialized data marts are required to optimize resources by pre-aggregating data for specific business use cases, reducing query complexity and improving performance for common analytical patterns.

**Solution**: End-to-end ETL pipeline that extracts CSVs from cloud storage, normalizes them into a star schema warehouse (separating facts from dimensions), and creates specialized data marts optimized for specific use cases (flat queries, skill demand analysis, priority role tracking).

## 🧰 Tech Stack

-  Database: DuckDB (file-based OLAP database with GCS integration via httpfs)
- 🧮 Language: SQL (DDL for schema design, DML for data loading and transformation)
- 📊 Data Model: Star schema (fact + dimension + bridge tables)
- 🛠️ Development: VS Code for SQL editing + Terminal for DuckDB CLI execution
- 🔧 Automation: Master SQL script for pipeline orchestration
- 📦 Version Control: Git/GitHub for versioned pipeline scripts
- ☁️ Storage: Google Cloud Storage for source CSV files

![alt text](image.png)

## Pipeline Architecture

![Project 1 Overview](../Images/Data_Pipeline_Storage.png)

The pipeline transforms job posting CSVs from Google Cloud Storage into a normalized star schema data warehouse, then builds specialized analytical data marts. BI tools (Excel, Power BI, Tableau, Python) consume from both the warehouse and marts.

## How to Run

You need the DuckDB CLI, version 1.4 or newer (for `MERGE`). Run this from inside `DW_Mart_Build`:

```bash
duckdb dw_marts.duckdb -c ".read Build_DW_Marts.sql"
```

`Build_DW_Marts.sql` runs the scripts in this order:

1. `DW_Tables.sql`
2. `DW_Load_schema.sql`
3. `Flat_Marts.sql`
4. `Skills_Mart.sql`
5. `Create_Priority_Mart.sql`
6. `Update_Priority_Mart.sql`
7. `DW_Company_Mart.sql`

## Data Warehouse

The data warehouse implements a star schema with company_dim, skills_dim, job_postings_fact, and skills_job_dim tables.

![Project 1 Overview](../Images/Warehouse.png)

- **SQL Files:**

1. DW_Tables.sql – Defines star schema with 4 core tables
2. DW_Load_schema.sql – Extracts CSVs from GCS and loads into warehouse tables
- **Purpose:** Star schema serving as single source of truth for analytical queries
- **Grain:** One row per job posting in the fact table (job_postings_fact)

## Flat Mart

Denormalized table with all dimensions for ad-hoc queries.

![Project 1 Overview](../Images/Flat_Mart.png)

- **SQL File:** Flat_Marts.sql – Builds denormalized table with all dimensions joined
**Purpose:** Denormalized table for quick ad-hoc queries
**Grain:** One row per job posting with all dimensions joined

## Skills Mart

Time-series skill demand analysis with additive measures.

**SQL File:** Skills_Mart.sql – Builds time-series skill demand mart
**Purpose:** Time-series analysis of skill demand over time with additive measures.
**Grain:** skill_id + month_start_date + job_title_short
**Key Features:** All measures are additive (counts/sums) for safe re-aggregation
## Priority Mart

Priority role tracking with incremental updates using MERGE operations.

![Project 1 Overview](../Images/Priority_Mart.png)

- SQL Files:
1. Create_Priority_Mart.sql – Initial build of priority roles and jobs snapshot
2. Update_Priority_Mart.sql – Incremental update using MERGE (upsert pattern)
- Purpose: Track priority roles and job snapshots with incremental update capabilities
- Grain: One row per job posting with priority level assignment
- Key Features: MERGE operations for incremental updates - demonstrates production-ready upsert patterns (INSERT, UPDATE, DELETE in single statement)

## Company Mart (Optional)
Company hiring trends by role, location, and month.

![Project 1 Overview](../Images/Company_Mart.png)

- **SQL File:** DW_Company_Mart.sql – Builds company hiring trends mart.
- **Purpose**: Company hiring trends analysis by role, location, and month.
**Grain:** company_id + job_title_short_id + job_country + month_start_date. 
**Key Features:** Bridge tables for many-to-many relationships (company-location, job title hierarchies)
**Note:** This mart is optional. To skip it, remove the `.read DW_Company_Mart.sql` line from `Build_DW_Marts.sql`

## Data Engineering Skills Demonstrated

### ETL Pipeline Development
- **Extract:** Direct CSV loading from Google Cloud Storage using DuckDB's httpfs extension
- **Transform:** Data normalization, type conversion (CAST, DATE_TRUNC), and quality filtering
- **Load:** Idempotent table creation with DROP TABLE IF EXISTS patterns
-  **Incremental Updates:** MERGE operations for upsert patterns (INSERT, UPDATE, DELETE in single statement)
Orchestration: Master SQL script (Build_DW_Marts.sql) for automated pipeline execution

### Dimensional Modeling
- **Star Schema Design:** Fact table (job_postings_fact) with dimension tables (company_dim, skills_dim)
- **Bridge Tables:** Many-to-many relationship handling (skills_job_dim, bridge_company_location, bridge_job_title)
- **Grain Definition:** Proper fact table granularity (skill+month, company+title+country+month)
- **Additive Measures:** Counts and sums that can be safely re-aggregated at any level
Surrogate Keys: Sequential ID generation using `ROW_NUMBER()` (optional company_mart build only)

### SQL Advanced Techniques

- **DDL Operations:** `CREATE TABLE`, `DROP` TABLE`, `CREATE SCHEMA` for schema management
- **DML Operations:** `INSERT INTO ... SELECT` with explicit column mapping from CSV sources
- **MERGE Operations:** Incremental updates using `MERGE INTO` with `WHEN MATCHED`, `WHEN NOT MATCHED`, and `WHEN NOT MATCHED BY SOURCE` clauses for production-ready upsert patterns
- **Date Functions:** `DATE_TRUNC('month')`, `EXTRACT(quarter)` for temporal dimension creation
- **Nested Types:** `ARRAY_AGG` with `STRUCT_PACK` to store each job's skills as a list
- **Boolean Logic:** `CASE WHEN` conversions for aggregating flags (remote, health insurance, no degree)

###  Data Quality & Production Practices

- **Idempotency:** All scripts safely rerunnable without side effects
- **Data Validation:** Verification queries at each pipeline step to ensure data integrity
- **Type Safety:** Proper data type definitions (VARCHAR, INTEGER, DOUBLE, BOOLEAN, TIMESTAMP)
- **Schema Organization:** Separate schemas (flat_mart, skills_mart, priority_mart, company_mart) for logical separation
- **Error Handling:** Structured script execution with clear error messages and progress reporting