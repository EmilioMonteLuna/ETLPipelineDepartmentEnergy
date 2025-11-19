# ETL Pipeline for Electricity Data

This is a case study project from DataCamp, demonstrating how to build an automated ETL (Extract, Transform, Load) pipeline for processing electricity sales and capability data using Python and pandas.

## Project Overview

As a Data Engineer at an energy company, the goal is to automate the quarterly data retrieval and cleaning process that previously took days. This pipeline pulls data monthly, providing rapid insights and freeing up analyst time.

The pipeline handles two raw data files:
- `electricity_sales.csv`: Contains sales data with fields like period, state, sector, price, etc.
- `electricity_capability_nested.json`: Nested JSON data for electricity capability.

## Features

- **Extract**: Functions to read CSV, Parquet, and JSON files.
- **Transform**: Clean and filter electricity sales data, focusing on residential and transportation sectors, and extract year/month from period.
- **Load**: Output processed data to CSV and Parquet formats.

## Skills Demonstrated

- Data extraction and ingestion from multiple sources (CSV, JSON, Parquet)
- Data transformation and cleaning using pandas
- ETL pipeline design and automation
- Handling nested JSON structures
- Data filtering and aggregation
- File I/O operations in Python

## Requirements

- Python 3.x
- pandas
- json (standard library)

## Usage

1. Ensure the raw data files (`electricity_sales.csv` and `electricity_capability_nested.json`) are in the workspace.
2. Run the `notebook.ipynb` Jupyter notebook to execute the ETL pipeline.
3. Processed files will be saved as `loaded__electricity_capability.parquet` and `loaded__electricity_sales.csv`.

## Data Dictionary (electricity_sales.csv)

| Field             | Data Type |
|-------------------|-----------|
| period            | str       |
| stateid           | str       |
| stateDescription  | str       |
| sectorid          | str       |
| sectorName        | str       |
| price             | float     |
| price-units       | str       |

## Files in Repository

- `notebook.ipynb`: Jupyter notebook containing the ETL code.
- `electricity_sales.csv`: Raw electricity sales data.
- `electricity_capability_nested.json`: Raw nested JSON for capability data.
- `loaded__electricity_capability.parquet`: Processed capability data.
- `loaded__electricity_sales.csv`: Processed sales data.
- `image.png`: Project image.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
