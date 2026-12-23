# SQL Data Engineering Projects

Two SQL projects built with DuckDB on real job posting data: about 1.6 million postings from January 2023 to June 2025.

![Data pipeline](Images/Data_Pipeline_Storage.png)

## Projects

| Project | What it does | Details |
|---|---|---|
| **Data warehouse and marts** | Loads CSV files from Google Cloud Storage into a star schema, then builds four data marts | [DW_Mart_Build](DW_Mart_Build/README.MD) |
| **Exploratory analysis** | Finds the most demanded, best paid and most worthwhile skills for remote data engineers | [EDA](EDA/README.md) |

## Data warehouse

![Star schema](Images/Data_Warehouse.png)

- **Fact table:** `job_postings_fact`
- **Dimensions:** `company_dim`, `skills_dim`
- **Bridge table:** `skills_job_dim`

The marts built on top of it are flat, skills, priority and company.

## Quick start

You need the [DuckDB CLI](https://duckdb.org/docs/installation/), version 1.4 or newer (for `MERGE`), and an internet connection to download about 390 MB of CSV files.

```bash
git clone https://github.com/Badmosa/SQL_Data_Engineering_Projects.git
cd SQL_Data_Engineering_Projects/DW_Mart_Build
duckdb dw_marts.duckdb -c ".read Build_DW_Marts.sql"
```

Run it from inside `DW_Mart_Build`, because the build script finds the other scripts by relative path. To run an analysis query on the result:

```bash
duckdb dw_marts.duckdb -c ".read ../EDA/Top_demanded_skills.sql"
```

## Repository structure

```
├── DW_Mart_Build/     # warehouse and mart scripts
├── EDA/               # analysis queries
├── Images/            # diagrams
└── README.md
```

## Skills used

Star schema design, bridge tables, `MERGE` updates, window functions, CTEs, aggregations and DuckDB.

## Author

**Badmos Adesola Ayomide**, Data Engineer
[LinkedIn](https://linkedin.com/in/badmosayomide) · [Portfolio](https://datascienceportfol.io/badmosayomide02)
