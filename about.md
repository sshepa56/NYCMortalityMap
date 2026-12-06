# Demographic and Cause of Death Distributions

[← Back to home](README.md)

## Gender and Age Distribution by Community District

### Overall Mortality Patterns

- **Heart disease was the leading recorded cause of death**, accounting for 13,334 deaths across the 59 community districts, with an average of 226 deaths per district.
- **Cancer was the second leading specific cause of death**, accounting for 9,914 deaths, with an average of 168 deaths per district.
- **Psychoactive substance poisoning/use was the third leading specific cause of death**, accounting for 2,695 deaths, exceeding cerebrovascular disease, diabetes, and chronic lower respiratory disease.
- **Lung cancer had the highest recorded death count among the individually identified cancer types**, with 1,751 deaths, followed by pancreatic cancer (934) and colorectal cancer (925).
- **Psychoactive substance-related deaths exceeded recorded COVID-19 deaths by approximately 3.5 times**, although COVID-19 data were available for only 55 districts.
- All 23 cause categories exhibited positive skewness, indicating that higher death counts in some community districts pulled the mean above the median.

<div style="width: 100%; overflow-x: auto;">
    <iframe
        src="{{ '/GenderandAgeDistributionbyCommunityDistrictHorizontal.html' | relative_url }}"
        width="1450"
        height="2500"
        style="border: none;"
        title="Gender and Age Distribution by NYC Community District"
        loading="lazy">
    </iframe>
</div>

<hr style="margin: 50px 0;">

## Cause of Death by Community District

<div style="width: 100%; overflow-x: auto;">
    <iframe
        src="{{ '/CauseofDeathPercentagebyCommunityDistrict.html' | relative_url }}"
        height="2050"
        width="940"
        style="border: none;"
        title="Proportional Distribution of Causes of Death by NYC Community District">
    </iframe>
</div>

<hr style="margin: 50px 0;">

## Age and Cause of Death by Community District

<div style="width: 100%; overflow-x: auto;">
    <iframe
        src="{{ '/AgeandCauseofDeathbyCommunityDistrictScatterplot.html' | relative_url }}"
        height="960"
        width="950"
        style="border: none;"
        title="Causes of Death by Age Group and NYC Community District"
        loading="lazy">
    </iframe>
</div>

## Geographic Variation in Causes of Death

| Cause of Death | Mean | Standard Deviation | Minimum | Maximum | Coefficient of Variation (CV) |
|:---------------|-----:|-------------------:|--------:|--------:|------------------------------:|
| Alzheimer's disease | 14.39 | 9.03 | 5 | 54 | 62.8% |
| Chronic lower respiratory disease | 23.80 | 14.04 | 6 | 72 | 59.0% |
| Psychoactive substance poisoning/use | 45.68 | 26.36 | 7 | 99 | 57.7% |
| Influenza and pneumonia | 23.79 | 13.07 | 5 | 59 | 54.9% |
| Diabetes mellitus | 27.28 | 14.01 | 5 | 83 | 51.4% |
| Lung cancer | 29.68 | 15.20 | 5 | 80 | 51.2% |
| COVID-19 | 14.11 | 7.18 | 5 | 38 | 50.9% |

Alzheimer's disease exhibited the greatest relative geographic variation
(CV = 62.8%), followed by chronic lower respiratory disease (59.0%)
and psychoactive substance poisoning/use (57.7%).

Heart disease exhibited the greatest absolute variation in death counts
across community districts. Chronic liver disease exhibited the lowest
relative variation (28.7%), followed by other causes (37.9%), homicide
(38.4%), accidents (39.0%), and cancer (39.6%).

**Note:** The coefficient of variation (CV) measures relative variability
by dividing the standard deviation by the mean and multiplying by 100.
Higher values indicate greater relative variation across community districts.
These statistics reflect raw death counts rather than population-adjusted
mortality rates. Data suppression may affect observed variability,
particularly for less prevalent causes of death.

<hr style="margin: 50px 0;"> 
