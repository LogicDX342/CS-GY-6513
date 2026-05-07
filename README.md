# Project High-Level Code Logic

This repository contains data pipelines, analysis logic, and visualizations for investigating electricity market dynamics, entirely driven by the main notebook `project.ipynb`. It focuses on the **ERCOT (Texas)** and **PJM/DOM (Dominion Virginia)** power grids, correlating electricity demand and pricing with external factors like weather (temperature), fuel prices (natural gas), and emerging loads (like AI data centers).

## Code Structure Overview: `project.ipynb`

`project.ipynb` is the sole entry point and core analytical document for the project. The notebook executes an end-to-end data processing and analysis workflow, divided into the following key phases:

### 1. Environment Setup & Initialization
- **Dependencies & Libraries**: Imports necessary Python data science libraries (Pandas, NumPy, Matplotlib, Seaborn) and configures PySpark for big data processing.
- **Spark Session**: Initializes a local Apache Spark session (`SparkSession.builder`) configured to handle large datasets.

### 2. Data Ingestion & Collection
- Connects to various sources or reads raw CSV files into Spark DataFrames.
- Involves gathering localized data across:
  - **ERCOT (Texas)**: Grid demand, daily fuel mix, Day-Ahead Market (DAM) pricing, and regional temperature.
  - **PJM/DOM (Virginia)**: Zonal grid demand, corresponding weather data, and Natural Gas prices.

### 3. Data Cleaning & Transformation (PySpark)
- **Standardization**: Casts date strings into standard timestamp formats and normalizes schemas across disparate datasets.
- **Handling Missing Values**: Imputes or drops nulls in temperatures, prices, and demand curves.
- **Data Merging**: Joins weather, fuel price, and electricity demand data on standard unified date columns using PySpark DataFrame APIs (`join`). 

### 4. Exploratory Data Analysis (EDA)
- **Trend Analysis**: Uses Spark SQL and DataFrame aggregations to track demand spikes and load trends over the seasons.
- **Correlation Testing**: Computes statistical correlations between independent variables (like Natural Gas prices or temperature) and electricity prices/demand.

### 5. Visualization & Reporting
- Leverages Matplotlib and Seaborn (by converting aggregated Spark DataFrames back to Pandas) to generate visual insights.
- **Key Plots Include**:
  - Time-series plots of ERCOT and DOM energy demand overlaying temperature changes.
  - Scatter plots correlating Natural Gas prices with Day-Ahead Market spikes.
  - Visualizations estimating baseload shifts, which may indicate emerging load demands like AI data centers.

### 6. Export and Summary
- Writes the heavily processed and cleanly modeled datasets back out to disk (e.g., as partitioned Parquet or formatted CSVs) for final presentation usage.
