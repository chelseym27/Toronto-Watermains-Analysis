# Toronto Watermains: ETL Pipeline and Spatial Analysis

An end-to-end geospatial data analysis project exploring Toronto's distribution watermain network using R.

## Project Overview

This project explores the characteristics, data quality and spatial distribution of Toronto's municipal watermain infrastructure through two connected R Notebooks:

- **ETL Pipeline:** Data extraction, cleaning, transformation, quality assessment and preparation.
- **Exploratory Data Analysis:** Statistical analysis, spatial aggregation and thematic mapping.

This project was originally developed as part of my GIS studies at COGS and was subsequently revised and expanded based on instructor feedback.

- **Course:** Fundamentals of Geospatial Data Analytics
- **Instructor:** Steven Edwards
- **Institution:** Centre of Geographic Sciences (COGS), Nova Scotia Community College (NSCC)
- **Semester:** Fall 2026

## Project Notebooks

| Notebook | Source Code | Online Report |
|---|---|---|
| 01 - ETL Pipeline | [View R Markdown](01_ETL_Pipeline.Rmd) | [View Report](https://chelseym27.github.io/Toronto-Watermains-Analysis/reports/01_ETL_Pipeline.nb.html) |
| 02 - Exploratory Data Analysis | [View R Markdown](02_Exploratory_Data_Analysis.Rmd) | [View Report](https://chelseym27.github.io/Toronto-Watermains-Analysis/reports/02_Exploratory_Data_Analysis.nb.html) |

## Data Sources

Both spatial datasets were obtained from the City of Toronto Open Data portal.

| Dataset | Description |
|---|---|
| [Watermains](https://open.toronto.ca/dataset/watermains/) | 46,967 distribution watermain segments |
| [Neighbourhoods](https://open.toronto.ca/dataset/neighbourhoods/) | 158 Toronto neighbourhood boundaries |

- Format: GeoPackage
- Coordinate reference system: NAD83(CSRS) / MTM zone 10 (EPSG:2952)

Fixed data snapshots are stored in the repository to support reproducibility.

## Methodology

### 1. ETL and Data Quality Assessment

- Standardized field names and corrected data types.
- Identified missing values and inconsistent attribute information.
- Assessed geometry validity and coordinate reference systems.
- Compared recorded watermain lengths with calculated geometry lengths.
- Estimated 120 missing measured lengths using spatial geometries.
- Preserved original measured values and documented the source of estimated lengths.
- Exported the cleaned spatial dataset as an RDS file.

### 2. Exploratory Data Analysis

- Examined distributions of pipe diameter, length, material and construction year.
- Investigated extreme values and relationships between variables.
- Compared material proportions by segment count and total length.
- Aggregated watermain lengths within neighbourhood boundaries using spatial intersection.
- Compared equal interval and quantile classification methods.
- Examined spatial patterns across different construction periods.

## Key Findings

- The cleaned dataset contains 46,967 watermain segments with a combined recorded and estimated length of approximately 5,595 km.
- Estimated lengths account for only 0.19% of the combined length.
- Cast iron is the most common material, representing approximately 53.1% of all segments.
- Watermain segment lengths show a right-skewed distribution, with a median of 91.4 m.
- Pre-1946 watermains are more prominent in central and southern Toronto, while watermains constructed between 1946 and 1969 are more prominent in surrounding suburban areas.
- Watermains built in 2000 or later account for relatively high proportions of the network in several suburban and downtown neighbourhoods.

## Selected Visualizations

### Historical Construction Patterns

![Historical watermain construction periods](figures/historical_watermain_periods.png)

Watermains built before 1946 and between 1946 and 1969 show distinct spatial patterns across Toronto's neighbourhoods.

### Recently Constructed Watermains

![Watermains built in 2000 or later](figures/watermains_since_2000.png)

Higher proportions of recently constructed watermains are found in both suburban and established urban areas.

### Material Composition over Time

![Watermain material composition by construction decade](figures/material_by_construction_decade.png)

The material composition of Toronto's existing watermain network varies considerably across construction decades, shifting from predominantly cast iron to ductile iron and later to PVC.

### Material Composition by Count and Length

![Watermain material proportions](figures/material_count_length.png)

Comparing segment counts with total lengths provides different perspectives on the material composition of the network.

## Tools and Technologies

- R and RStudio
- R Markdown
- tidyverse
- sf
- ggplot2
- tmap
- GeoPackage and RDS
- Git and GitHub

## Repository Structure

```text
Toronto-Watermains-Analysis/
├── data/
│   ├── raw/
│   └── processed/
├── figures/
├── reports/
├── 01_ETL_Pipeline.Rmd
├── 02_Exploratory_Data_Analysis.Rmd
├── .gitignore
└── README.md
```

## Reproducing the Analysis

1. Download or clone this repository.
2. Open the repository folder as a project in RStudio.
3. Run `01_ETL_Pipeline.Rmd` to reproduce the data preparation workflow.
4. Run `02_Exploratory_Data_Analysis.Rmd` to reproduce the exploratory and spatial analysis using the published cleaned dataset.

The notebooks include package installation instructions, data extraction, processing steps, visualizations and analytical explanations.

## Limitations

The analysis describes the recorded characteristics and age structure of Toronto's distribution watermain network. Additional information on pipe condition, maintenance history and failure records would be required for infrastructure risk assessment.

## Author

Chelsey Ma

Centre of Geographic Sciences (COGS)  
Nova Scotia Community College (NSCC)

## Data Licence

Contains information licensed under the [Open Government Licence – Toronto](https://open.toronto.ca/open-data-licence/).
