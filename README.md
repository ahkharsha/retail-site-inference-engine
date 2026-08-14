# 7-Eleven Bangalore: Strategic Site Selection

## Overview
This repository contains a data pipeline and SQL scoring model to determine the optimal location for a new 7-Eleven store in Bangalore.

The project implements a Bronze/Silver/Gold (Medallion) data architecture. It processes demographics, foot traffic, competitor density, and real estate data. The final analytical step is an in-memory SQL query that applies weighted percentile rankings (`PERCENT_RANK()`) across these metrics to calculate a Site Suitability Score for each micro-market.

## Architecture & Pipeline Stages
The pipeline is built with Python, Pandas, and Parquet, structured into three layers:

- **Bronze Layer (Raw Ingestion):** 
  - Raw CSV datasets are ingested and serialized into Parquet files.
- **Silver Layer (Cleansing & Conforming):** 
  - The pipeline cleanses the Bronze data, filters for `Commercial` or `IT Park` zoning, and ensures `liquor_license_eligible = True`.
  - Fact and dimension tables are joined into a single conformed metrics model.
- **Gold Layer (Inference & Scoring Engine):** 
  - An in-memory SQL engine connects to the Silver data and computes weighted percentile rankings using window functions (`PERCENT_RANK() OVER ()`). 
  - The engine outputs a final **Suitability Score (0-100)** to rank the markets.
  - Results are saved as a Parquet file and a standard CSV file for stakeholder review in Excel.

---

## Database Schema & Data Dictionary

The data lake models 5 core dimensions for every micro-market in Bangalore:

### 1. `dim_micro_market` (Core Real Estate & Zoning)
- `market_id`: Unique identifier for the micro-market.
- `macro_neighborhood`: The broader locality name (e.g., Koramangala, BTM Layout).
- `zoning_type`: Strict filtering parameter (`Commercial`, `Residential`, `IT Park`).
- `liquor_license_eligibility`: Boolean; critical for 24/7 convenience store margins.
- `public_parking_capacity`: Designated parking spaces available.
- `distance_to_nearest_metro_m`: Proximity to the nearest major transit hub.

### 2. `fact_demographics` (Target Audience)
- `gen_z_millennial_ratio`: Percentage of the population belonging to the target 18-40 age group (crucial for late-night and ready-to-eat sales).
- `bachelor_pg_population`: High-density bachelor accommodations (high propensity for convenience shopping).
- `daytime_office_workers`: Influx of IT professionals during work hours.

### 3. `fact_traffic` (Footfall Index)
- `daily_footfall_index`: Normalized index (0-100) of pedestrian traffic.

### 4. `fact_competition` (Market Saturation)
- `existing_convenience_stores`: Count of local unorganized mom-and-pop stores (Kirana).
- `distance_to_nearest_supermarket_m`: Distance to a major organized retailer (e.g., Spar, Reliance Smart).
- `qsr_density`: Fast-food restaurant density, indicating a strong commercial hub.

### 5. `fact_real_estate` (Commercial Costs)
- `avg_commercial_rent_psf`: The monthly lease cost per square foot.
- `truck_accessibility_score`: Logistics score for daily inventory delivery.

---

## Inference Scoring Logic (SQL Engine)

The Gold layer utilizes an in-memory SQLite engine to evaluate and score the micro-markets. 

Instead of relying on absolute values (which can heavily skew data), the engine calculates the **Percentile Rank** of each neighborhood relative to all others. For example:
- **Footfall is highly prized (15% Weight):** A neighborhood in the 99th percentile for daily footfall receives `0.99 * 0.15`.
- **Competitors are penalized (Negative Weight):** A high density of existing convenience stores negatively impacts the score.
- **Rent Affordability (10% Weight):** Lower rent per sqft yields a higher percentile rank for affordability.

All weighted percentile components are aggregated and scaled to a 100-point index, yielding the final `site_suitability_score`.

---

## Directory Structure
```text
.
├── data/
│   ├── raw/      # Daily CSV dumps (Demographics, Traffic, Competition, Real Estate)
│   ├── bronze/   # Raw ingested data stored as Parquet
│   ├── silver/   # Cleansed, joined, and filtered wide-table Parquet
│   └── gold/     # Final computed Suitability Scores (Business-ready Parquet + CSV)
│
├── 7_Eleven_Site_Selection.ipynb  # Primary ETL and Inference Notebook
├── requirements.txt               # Pipeline dependencies (Pandas, PyArrow, etc.)
└── README.md                      # Project documentation
```

## Setup & Execution Instructions

### 1. Environment Setup
Create a Python virtual environment and install the required dependencies:
```bash
python -m venv venv
# Activate on Windows:
.\venv\Scripts\activate
# Activate on Mac/Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 2. Run the Pipeline
Launch the Jupyter Notebook:
```bash
jupyter notebook 7_Eleven_Site_Selection.ipynb
```
Within the notebook, click **Restart & Run All**. This will execute the full ETL pipeline:
1. Process and load data through the Bronze, Silver, and Gold layers.
2. Execute the inference engine to rank the micro-markets.
3. Generate the visualization identifying the top recommended site.
4. Export the final rankings to `data/gold/site_suitability.csv` for stakeholder review.