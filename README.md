# administrative-data-monitoring-workflow
# Administrative Data Monitoring Workflow

## Purpose
Demonstrate a structured, reproducible workflow for monitoring indicators using public administrative datasets (data cleaning, integration, and reporting).

## What’s inside
- Data preparation (SQL)
- Analysis workflow (notebook/script)
- Indicator outputs (CSV)
- Documentation (methodology + data dictionary)

## Data
This project uses public open data sources. See: `data/source_links.txt`

## Methodology (high level)
1. Ingest and clean raw data  
2. Standardize fields and validate quality checks  
3. Create monitoring indicators (counts, rates, trends)  
4. Export outputs for reporting and visualization  

## How to run
1. Download the datasets listed in `data/source_links.txt`
2. Run SQL scripts in `sql/` to prepare tables/views
3. Run analysis in `analysis/` to generate outputs in `output/`

## Tools
SQL, Python/R (optional), Excel

## Notes
This repository contains no confidential or restricted data.
