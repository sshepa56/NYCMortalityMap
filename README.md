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

## Study Design

This project uses an exploratory, ecological approach to examine the geographic distribution of mortality and health insurance enrollment across New York City's five boroughs. Through descriptive statistics, geographic mapping, and interactive data visualizations, the project investigates spatial patterns in mortality, demographic characteristics of deceased individuals, and the relationship between Medicaid enrollment and mortality rates. Community districts serve as the primary geographic unit of analysis, while ZIP codes serve as the geographic unit for health insurance enrollment data.

## Data Sources

This project integrates publicly available mortality, population, health insurance enrollment, and geographic boundary datasets.

- **Mortality data:** New York City mortality data from 2023 were used to examine death counts by community district, age, sex, race, country of birth, and cause of death.
- **Population data:** Population counts from the 2020 Decennial Census were used to calculate crude death rates. Age-specific population estimates from the 2019–2023 American Community Survey (ACS) five-year estimates were used to calculate age-adjusted mortality rates.
- **Health insurance enrollment data:** Enrollment data were used to examine the geographic distribution of Medicaid, Child Health Plus (CHP), Qualified Health Plans (QHP), and Essential Plan enrollment by ZIP code.
- **Geographic boundary data:** Community district and ZIP Code Tabulation Area (ZCTA) boundary files were used to construct geographic visualizations and examine spatial overlap between datasets.
- **Geographic equivalency data:** The New York City Department of City Planning's 2020 Census Tracts to Neighborhood Tabulation Areas and Community District Tabulation Areas equivalency file was used to aggregate census tract population estimates to community district approximations.

## Data Cleaning and Preparation

Data cleaning, transformation, aggregation, statistical analysis, and visualization were conducted in Python using Jupyter Notebook. Pandas and NumPy were used for data manipulation and statistical calculations, GeoPandas and Shapely were used for geographic processing, and Plotly was used to create interactive visualizations.

Column names and geographic identifiers were standardized across datasets to facilitate merging. Numeric fields were converted to appropriate data types, and ZIP codes were formatted as five-character strings to maintain consistency across geographic and enrollment datasets.

The analysis was restricted to New York City's 59 community districts. Joint Interest Areas, which are not part of the standard community district system, were excluded from the community district analysis.

Missing mortality values were examined to determine their distribution across demographic and cause-of-death categories. Missing values were consistent with the suppression of small death counts (<50) to protect privacy. Suppressed counts were not reconstructed, and analyses requiring complete age-specific mortality counts were restricted to age groups with sufficient data availability. For this reason, cause of death was rarely present for children and infants, whose mortality is less prevalent. This project intended to aggregate pregnancy mortality data, but complete 2023 data were unavailable in NYC Open Data's maternal mortality dataset.&#x20;

## Geographic Harmonization

The mortality and health insurance enrollment datasets use different geographic units. Mortality data are organized by community district, whereas health insurance enrollment data are organized by ZIP code. Because ZIP code and community district boundaries do not directly correspond, geographic intersections were used to examine the relationship between the two datasets.

Geographic boundary files were converted into a common projected coordinate reference system (EPSG:2263) to calculate the areas of intersection between ZIP code and community district polygons.

For community district-level bar charts, Medicaid enrollment percentages were estimated using an area-weighted average of the intersecting ZIP code enrollment percentages. Each ZIP code's contribution to the community district estimate was weighted according to the area of its geographic intersection with that district.

This approach facilitates geographic comparison but assumes that Medicaid enrollment percentages are distributed uniformly within each ZIP code. Consequently, these estimates do not account for differences in population density or the distribution of insurance enrollees within ZIP code boundaries.

## Calculation of Crude Death Rates

Crude death rates were calculated for each community district by dividing the total number of deaths recorded in 2023 by the district's population according to the 2020 Decennial Census. The resulting value was multiplied by 1,000 to express mortality as deaths per 1,000 residents.

**Crude Death Rate = (Total Deaths / Total Population) × 1,000**

Crude death rates provide a standardized measure of mortality relative to population size, allowing comparisons between community districts with different population sizes. However, crude death rates do not account for differences in the demographic composition of community districts, particularly differences in age distribution.

## Calculation of Age-Adjusted Death Rates

Age-specific population estimates were obtained through the United States Census Bureau API using the ACS B01001 Sex by Age table from the 2019–2023 five-year estimates.

Population estimates were retrieved for 2,327 New York City census tracts and merged with the Department of City Planning's geographic equivalency file using census tract geographic identifiers. Of these census tracts, 2,305 were associated with community district tabulation areas and 22 were associated with Joint Interest Areas. After excluding Joint Interest Areas, population estimates were aggregated to approximate the city's 59 community districts.

Age-specific population and mortality counts were initially organized into standardized age categories. However, missing mortality counts across younger age groups prevented the reliable calculation of age-adjusted mortality rates.

The age-adjusted mortality analysis was therefore restricted to individuals aged 65 years and older, for whom complete age-specific mortality counts were available across all 59 community districts. Three age groups were used:

- Ages 65–74
- Ages 75–84
- Ages 85 and older

Age adjustment was performed using the direct standardization method and the 2000 United States standard population. Standard population weights were recalculated to sum to one within the population aged 65 and older.

Age-specific death rates were calculated for each age group, multiplied by their corresponding standardized population weights, and summed to produce an age-adjusted death rate per 1,000 residents aged 65 and older.

These rates account for differences in age composition within the older adult population. They do not represent age-adjusted mortality rates for the entire population and are therefore not directly comparable to the all-age crude death rates.

## Health Insurance Enrollment Analysis

Health insurance enrollment counts were aggregated by ZIP code and insurance program. Five program categories were included in the analysis:

- Medicaid
- Child Health Plus (CHP)
- Qualified Health Plans with Advance Premium Tax Credits without Cost-Sharing Reductions (QHP APTC w/o CSR)
- Qualified Health Plans Full Pay (QHP Full Pay)
- Essential Plan

Total enrollment was calculated by summing enrollment counts across the five program categories. The percentage of enrollment associated with each program was then calculated for each ZIP code.

**Medicaid Enrollment Percentage = (Medicaid Enrollment / Total Enrollment Across Included Programs) × 100**

Medicaid enrollment percentage was used as the primary insurance-related variable in the geographic analysis. This measure represents Medicaid's proportion of enrollment across the included insurance programs rather than the percentage of all residents enrolled in Medicaid.

## Spatial Overlap Analysis

To explore the geographic relationship between Medicaid enrollment and mortality, two spatial overlap measures were constructed:

1. Medicaid enrollment and crude death rate overlap.
2. Medicaid enrollment and age-adjusted death rate overlap.

Medicaid enrollment percentages were normalized using a reference range of 50% to 100%. Crude and age-adjusted mortality rates were normalized separately using the minimum and maximum observed rates across community districts.

The normalized Medicaid and mortality values were multiplied together and scaled to a range of 0 to 100.

**Overlap Score = Normalized Medicaid Enrollment × Normalized Mortality Rate × 100**

Higher overlap scores indicate geographic areas characterized by both relatively high Medicaid enrollment percentages and relatively high mortality rates. Lower scores indicate that one or both measures are relatively low.

These overlap scores were developed as exploratory visualization measures. They do not constitute statistical correlation coefficients, measures of statistical significance, or evidence of a causal relationship between Medicaid enrollment and mortality.

## Descriptive Statistical Analysis

Descriptive statistics were calculated to examine the distribution and variability of mortality and health insurance enrollment across New York City.

Statistical measures included total counts, means, medians, standard deviations, variances, minimum and maximum values, quartiles, interquartile ranges, skewness, and kurtosis.

Cause-specific mortality statistics were calculated across community districts with available data. The number of districts contributing to each cause-specific analysis was recorded to account for differences in data availability.

The distribution of age at death was examined using grouped age categories. Estimated measures of central tendency and dispersion were calculated from grouped mortality data rather than individual-level ages. These statistics should therefore be interpreted as approximations.

Health insurance enrollment statistics were calculated across ZIP codes to examine differences in the distribution of enrollment percentages among insurance programs.

## Data Visualization

Interactive visualizations were developed using Plotly to facilitate exploration of mortality, demographic characteristics, health insurance enrollment, and geographic overlap.

Visualizations included:

- Choropleth maps of Medicaid enrollment, crude death rates, and age-adjusted death rates.
- Geographic overlap maps combining Medicaid enrollment with crude and age-adjusted mortality.
- Horizontal bar charts comparing mortality rates and Medicaid enrollment across community districts.
- Proportional stacked bar charts examining the distribution of causes of death.
- Scatterplots and bubble charts examining the relationship between age, cause of death, and community district.
- Stacked bar charts examining the distribution of deaths by age and sex.
- Visualizations examining race and country of birth among deceased individuals.

Interactive hover features provide additional information, including death counts, mortality rates, enrollment percentages, demographic distributions, and geographic identifiers.

Visualizations were exported as interactive HTML files and embedded within a GitHub Pages website using Jekyll and HTML iframes. This format allows users to explore the visualizations without installing Python or accessing the original Jupyter Notebook.

## Methodological Limitations
This project uses geographically aggregated data rather than individual-level records. Observed geographic relationships between Medicaid enrollment and mortality cannot establish that individuals enrolled in Medicaid experience higher mortality rates. The analysis is exploratory and is intended to identify geographic patterns that may warrant further investigation rather than establish causal relationships.

These limitations should be considered when interpreting the findings:

1. Crude death rates were calculated using 2023 mortality counts and 2020 Census population counts, which may not fully account for population changes following the COVID-19 pandemic.
2. The age-adjusted mortality analysis was restricted to individuals aged 65 and older due to missing mortality counts among younger age groups. Consequently, the age-adjusted and crude mortality rates represent different underlying populations.
3. Community districts, community district tabulation areas, ZIP codes, and ZIP Code Tabulation Areas do not have identical geographic boundaries. Geographic harmonization introduces uncertainty, particularly when area-weighted estimates are used instead of population-weighted estimates.
4. Medicaid enrollment percentages represent the proportion of enrollment across selected insurance programs rather than the proportion of the total residential population covered by Medicaid. Individuals with employer-sponsored insurance, Medicare, other insurance coverage, or no insurance are not necessarily represented in these enrollment calculations.

