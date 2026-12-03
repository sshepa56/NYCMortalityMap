# Mortality Map

This series of choropleth maps visualizes crude and age-adjusted mortality and percentage of medicaid enrollment. 
- Medicaid Enrollment 
- Crude Death Rate Per 1000 
- Age-Adjusted Death Rate (65+) per 1000
- Medicaid Enrollment and Crude Death Rate Per 1000 Overlap
- Medicaid Enrollment and Age-Adjusted Death Rate (65+) per 1000


## How It Works
- View each tab to see the overlap between percentages of medicaid enrollment and mortality rates by each community district.
explore overlaps among death rates, insurance enrollment, and program type.  


## Map

<iframe src="NYCMortalityMedicaidOverlapMap.html" width="1100" height="700"></iframe> 

## Medicaid Enrollment and Mortality by Community District

<iframe
    src="{{ '/NYCMedicaidMortalityThreeBarCharts.html' | relative_url }}"
    width="100%"
    height="1900px"
    style="border: none;"
    title="NYC Medicaid Enrollment, Crude Death Rate, and Age-Adjusted Death Rate"
    loading="lazy">
</iframe>
 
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
