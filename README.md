# Scope + Methods 

This repository houses my INFO-644 python project Mapping Mortality and Medicaid Enrollment in NYC as a website using **GitHub Pages**. 

## Project Scope
This project examines geographic patterns in mortality across New York City using 2023 death count data to explore post-pandemic mortality alongside health insurance enrollment, causes of death, and demographic factors. Using Python, Pandas, and Plotly, the project develops interactive visualizations to examine differences across NYC community districts and ZIP codes.

## Datasets
**Sources**: U.S. Census, NYC Open Data, NY State
- [Mortality data by NYC community district, including total deaths and population, 2023](CommunityDistrictSingleYearCounts2023.csv)
- [Population data used to calculate crude death rates, 2020](Censuspopulationbycommunitydistrict2020.csv)
- [Health insurance enrollment counts by ZIP code, program type, and preferred written language, 2023](NYC_Program_Enrollment_by_ZIP.csv)
- [Geographic boundaries for NYC community districts](nyc_districts.geojson)
- [Geographic boundaries for NYC ZIP codes](nyc-zip-code-tabulation-areas-polygons.geojson)

## Pages
- [Demographic and Cause of Death Distribution](about.md)
- [Interactive Map NYC mortality and insurance coverage](InteractiveMap.md)
- [Code examples](embedding-code.md) — an example page with code examples (both as static markdown and as interactive [pyodide](https://pyodide.org/en/stable/) snippets)
- [A JupyterLite notebook](notebook/notebooks/index.html?path=week10.ipynb) hosted on your GitHub pages site, which can run in the browser without your viewers needing to have Jupyter Lab/Anaconda etc installed

## Methods 
