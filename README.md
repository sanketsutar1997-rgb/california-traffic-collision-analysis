# California Traffic Collision ETL & Exploratory Analysis

**Status:** In Progress — notebook runs substantial cleaning and analysis steps, but date-related analyses have unresolved errors.

## Project Overview
Explore California collision records to understand severity, weather, victim, lighting and geographic patterns relevant to road-safety planning.

## Dataset
SWITRS California traffic collision data stored in SQLite tables: collisions, parties, victims and locations.

## Tools & Technologies
Python, PySpark, Pandas, Matplotlib

## Methodology
- Created a Spark session and loaded collision-related tables into Spark DataFrames.
- Inspected schemas and assessed missing values.
- Handled missing values, removed duplicate records using case_id where available, and examined numeric outliers using approximate quartiles/IQR.
- Encoded selected categorical fields and prepared cleaned DataFrames.
- Explored collision severity, weather, victim ages, lighting, county distribution and geographic coordinates.
- Added query sections for county, weather, time-of-day, road-type and lighting summaries.

## Key Results
- The notebook's final cleaned counts show 182,557 collision rows, 356,237 party rows and 676,644 victim rows.
- The displayed severity distribution includes 111,125 property-damage-only, 44,270 pain, 22,770 other-injury and 4,392 severe-injury records.
- The weather summary shows 150,002 clear, 24,037 cloudy and 6,301 raining records, among other categories.

## Limitations & Notes
- The notebook reports malformed date values (for example, '201') that prevent yearly/monthly/time trend queries from completing.
- The weekday analysis reports that no weekday column was found.
- The fatal-collision query returned zero fatalities; this needs validation before it can be interpreted as a genuine finding.
- The notebook conclusion itself acknowledges that some date/time analyses could not be completed. Do not present this project as fully validated or completed yet.

## Repository Contents
- `README.md` — project overview, methodology, results and limitations.
- `project-summary.pdf` — concise project summary.
- Notebook (`.ipynb`) — original working notebook, where included.

## How to Run
1. Open the notebook in Google Colab or Jupyter.
2. Install the required libraries if they are not already available.
3. Obtain the source dataset separately; do not expect large/raw datasets to be included in this repository.
4. Update file paths to match your environment.
5. Run the notebook cells in order.

> This repository documents an academic/practice project. Findings are descriptive and should not be interpreted as proof of causation or commercial impact.
