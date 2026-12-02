# Forest Fire Vulnerability Analysis – Sumatra (2021–2025)

## Project Overview

This project analyzes forest and land fire (Karhutla) patterns and vulnerability across Sumatra, Indonesia, from 2021 to 2025.

The analysis covers 154 regencies and cities across 10 provinces, focusing on hotspot distribution, burned areas, rainfall patterns, peatland characteristics, and regional fire vulnerability.

A scoring-based classification approach was developed to identify areas with different levels of fire vulnerability and support more targeted prevention planning.

## Project Objectives

- Analyze the spatial and temporal distribution of forest fire hotspots across Sumatra.
- Examine the relationship between fire occurrence, rainfall, and peatland characteristics.
- Classify regencies and cities based on fire vulnerability scores.
- Identify priority areas for forest fire prevention.

## Data Sources

The project uses remote sensing and geospatial datasets accessed through Google Earth Engine:

| Dataset | Description |
|---|---|
| NASA FIRMS MODIS Active Fire | Fire hotspot observations |
| MODIS MCD64A1 Burned Area | Monthly burned area estimates |
| CHIRPS Daily | Daily precipitation data aggregated into monthly rainfall |
| Peat-ML | Peatland probability estimates |
| FAO GAUL 2025 Level 2 | Administrative boundaries |

## Tools & Technologies

- Python
- Google Colab
- Google Earth Engine
- Pandas
- NumPy
- Google Sheets
- Looker Studio

## Methodology

The analysis was conducted in three main stages:

**1. Static Geospatial Data Extraction**

- Extracted administrative boundaries for 154 regencies and cities.
- Calculated geographical area and centroid coordinates.
- Estimated average peatland probability for each administrative region.

**2. Monthly Data Extraction (2021–2025)**

- Extracted monthly hotspot counts from NASA FIRMS with a minimum confidence threshold of 50%.
- Calculated monthly burned areas using MODIS MCD64A1.
- Aggregated daily CHIRPS precipitation into monthly rainfall.
- Classified hotspots into peatland and non-peatland categories.

The resulting panel dataset contains 9,240 observations covering 154 administrative regions over 60 months.

**3. Vulnerability Scoring and Classification**

Three factors were used to assess regional vulnerability:

- Hotspot density: annual average hotspots per 1,000 km².
- Rainfall: average annual rainfall, with lower rainfall receiving a higher vulnerability score.
- Peatland: average peatland probability.

Each factor was assigned a score from 1 to 3 with equal weighting. The total score ranged from 3 to 9 and was classified into:

- Low: Score ≤ 4
- Medium: Score 5–6
- High: Score ≥ 7

## Key Findings

- A total of 126,740 hotspots were recorded during 2021–2025.
- The estimated burned area reached 393,382.56 hectares.
- Approximately 36.26% of hotspots were detected in peatland areas.
- Hotspot activity generally increased between July and October.
- The year 2023 accounted for 73.3% of the total burned area.
- Ogan Komering Ilir recorded the highest number of hotspots at 17,384.
- A total of 22 out of 154 regencies and cities were classified as having high fire vulnerability.
- Riau had the largest number of highly vulnerable regions, with seven regencies/cities.

## Dashboard

The results were visualized using Google Looker Studio through three interactive pages:

1. Overview – General conditions and hotspot distribution.
2. Factors & Vulnerability – Analysis of factors associated with regional vulnerability.
3. Response Priorities – Identification of areas requiring greater attention.

[View Interactive Dashboard](https://datastudio.google.com/reporting/5255ca61-ebc1-4c05-a925-d54459eabc5c)

## Project Files

- `data/`: Processed datasets.
- `notebooks/`: Python-based data extraction and analysis workflow.
- `report/`: Project documentation.
- `images/`: Dashboard screenshots.

## Limitations

The vulnerability classification represents relative conditions across the study regions, not a certainty that a fire will occur. MODIS spatial resolution, peatland probability estimates, and the scoring approach should be considered when interpreting the results.

## Project Type

Data Analytics | Geospatial Analysis | Competition Project

**Study Period:** 2021–2025  
**Study Area:** Sumatra, Indonesia
