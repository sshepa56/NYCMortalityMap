# Mortality Map

This map visualizes mortality rate per 1000, medicaid coverage by percentage, and age-adjusted death rates per 1000. You can explore overlaps among death rates, insurance enrollment, and program type. The dots in each community district are sized to show death-rate magnitude. Hovering over a dot lets you view the underlying statistics.
## Map

<iframe src="NYCMortalityMedicaidOverlapMap.html" width="1100" height="700"></iframe> 

## How It Works
View each tab to see the overlap between percentages of medicaid enrollment and mortality rates by each community district.

## Medicaid Enrollment and Mortality by Community District

<iframe
    src="{{ '/NYCMedicaidMortalityThreeBarCharts.html' | relative_url }}"
    width="100%"
    height="1900px"
    style="border: none;"
    title="NYC Medicaid Enrollment, Crude Death Rate, and Age-Adjusted Death Rate"
    loading="lazy">
</iframe>

## Medicaid and Mortality Overlap by Community District

<iframe
    src="{{ '/NYCMedicaidMortalityTwoOverlapBarCharts.html' | relative_url }}"
    width="100%"
    height="1900px"
    style="border: none;"
    title="NYC Medicaid and Crude and Age-Adjusted Mortality Overlap"
    loading="lazy">
</iframe>
 
## Data in Context
Missingness in data to protect privacy
To protect privacy, counts for community districts with fewer than 50 enrollments in Medicaid were withheld. Similarly, counts for cause of death by  community district were represented as <50 to protect privacy. 
