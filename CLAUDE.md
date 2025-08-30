# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a SQL data analytics project containing a comprehensive collection of SQL scripts for data exploration, analytics, and reporting. The project demonstrates various analyses including database exploration, measures and metrics, time-based trends, cumulative analytics, and segmentation using a data warehouse schema.

## Architecture

The project follows a layered data warehouse architecture:

- **Bronze Layer**: Raw data from CRM and ERP systems (datasets/csv-files/bronze.*)
- **Silver Layer**: Cleaned and standardized data (datasets/csv-files/silver.*)
- **Gold Layer**: Business-ready dimensional model with:
  - `gold.dim_customers` - Customer dimension table
  - `gold.dim_products` - Product dimension table  
  - `gold.fact_sales` - Sales fact table

## Database Setup

The project uses SQL Server with the `DataWarehouseAnalytics` database. Initialize the database using:

```sql
-- Run script in order:
scripts/00_init_database.sql
```

**Important**: The init script drops and recreates the entire database. Ensure proper backups exist before running.

## Script Execution Order

The scripts are numbered and should be executed sequentially:

1. `00_init_database.sql` - Creates database, schema, tables, and loads data via BULK INSERT
2. `01_database_exploration.sql` - Explores database structure using INFORMATION_SCHEMA
3. `02_dimensions_exploration.sql` - Explores dimension table contents
4. `03_date_range_exploration.sql` - Analyzes date ranges in the data
5. `04_measures_exploration.sql` - Explores key business metrics
6. `05_magnitude_analysis.sql` - Analyzes data magnitude and scale
7. `06_ranking_analysis.sql` - Implements ranking and window functions
8. `07_change_over_time_analysis.sql` - Time-based trend analysis
9. `08_cumulative_analysis.sql` - Running totals and cumulative metrics
10. `09_performance_analysis.sql` - Performance and efficiency analysis
11. `10_data_segmentation.sql` - Customer and product segmentation
12. `11_part_to_whole_analysis.sql` - Percentage and proportion analysis
13. `12_report_customers.sql` - Comprehensive customer reporting with segmentation (VIP, Regular, New)
14. `13_report_products.sql` - Comprehensive product reporting with performance segmentation

## Data Files

CSV data files are located in `datasets/csv-files/` and are referenced by absolute paths in the BULK INSERT statements. Update the file paths in `00_init_database.sql` to match your local directory structure:

- Change `C:\sql\sql-data-analytics-project\datasets\csv-files\` to your actual path
- Files needed: `gold.dim_customers.csv`, `gold.dim_products.csv`, `gold.fact_sales.csv`

## Key SQL Patterns

Scripts demonstrate various SQL techniques:
- Window functions and ranking
- CTEs for complex queries
- Aggregation and grouping
- Date/time functions
- Case statements for segmentation
- Joins across dimensional model

## Database Connection

Connect to SQL Server instance and use the `DataWarehouseAnalytics` database. The gold schema contains all analytical tables.