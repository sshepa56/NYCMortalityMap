
## Key Trends in Health Insurance Enrollment Across NYC ZIP Codes

### Overall Enrollment Patterns

- **Medicaid was the dominant insurance program**, accounting for 2,675,040 enrollments and 76.50% of total recorded enrollments.
- The Essential Plan was the second largest insurance program, accounting for 605,709 enrollments and 17.32% of total recorded enrollments.
- Medicaid and the Essential Plan collectively accounted for approximately 93.82% of recorded enrollments.
- Child Health Plus (CHP) accounted for 148,653 enrollments, representing 4.25% of total recorded enrollments.
- Qualified Health Plans (QHPs), including full-pay plans and plans with advance premium tax credits without cost-sharing reductions, collectively accounted for approximately 1.92% of recorded enrollments.
- Medicaid represented at least 57.57% of recorded enrollments in every ZIP code included in the dataset.

### Geographic Variation in Insurance Enrollment

| Insurance Program | Mean (%) | SD | Minimum (%) | Maximum (%) | Relative Variation (CV) |
|:------------------|---------:|---:|------------:|------------:|------------------------:|
| QHP Full Pay | 3.21 | 5.80 | 0.00 | 31.47 | 180.7% |
| QHP APTC w/o CSR | 1.40 | 1.41 | 0.00 | 6.29 | 100.7% |
| CHP | 4.02 | 1.87 | 0.00 | 10.53 | 46.5% |
| Essential Plan | 16.36 | 4.51 | 0.00 | 32.66 | 27.6% |
| Medicaid | 75.01 | 7.46 | 57.57 | 100.00 | 9.9% |

- Medicaid exhibited the greatest absolute variation in enrollment percentages but the lowest relative variation, indicating its consistently dominant representation across NYC ZIP codes.
- QHP Full Pay exhibited the greatest relative geographic variation, with enrollment percentages ranging from 0% to 31.47%.
- QHP APTC w/o CSR exhibited the second greatest relative variation, with a coefficient of variation exceeding 100%.
- Essential Plan enrollment demonstrated comparatively moderate geographic variation, with an average ZIP code enrollment percentage of 16.36%.
- Medicaid and Essential Plan enrollment distributions exhibited near-zero skewness, suggesting relatively symmetrical distributions.
- Both QHP categories exhibited substantial positive skewness, indicating that high enrollment percentages were concentrated within a smaller subset of ZIP codes.
 
### High Enrollment Outliers

Upper outlier thresholds were calculated using the interquartile range (IQR) method, defined as Q3 + 1.5 × IQR.

| Insurance Program | Mean (%) | Maximum (%) | Upper IQR Threshold (%) | Maximum Z-Score |
|:------------------|---------:|------------:|------------------------:|----------------:|
| QHP Full Pay | 3.21 | 31.47 | 6.98 | +4.87 |
| QHP APTC w/o CSR | 1.40 | 6.29 | 3.87 | +3.47 |
| Essential Plan | 16.36 | 32.66 | 26.96 | +3.61 |
| CHP | 4.02 | 10.53 | 8.48 | +3.48 |
| Medicaid | 75.01 | 100.00 | 95.38 | +3.35 |

- All five insurance programs exhibited maximum enrollment percentages that qualified as upper outliers under both the IQR and two-standard-deviation methods.
- QHP Full Pay exhibited the most pronounced upper extreme, with a maximum enrollment percentage approximately 9.8 times the ZIP code average.
- The maximum QHP APTC w/o CSR enrollment percentage was approximately 4.5 times the ZIP code average.
- Essential Plan enrollment reached a maximum of 32.66%, approximately twice the average ZIP code enrollment percentage.
- At least one ZIP code had 100% of its recorded enrollments attributed to Medicaid.

### Low Enrollment Outliers

Lower outlier thresholds were calculated using the interquartile range (IQR) method, defined as Q1 − 1.5 × IQR.

| Insurance Program | Mean (%) | Minimum (%) | Lower IQR Threshold (%) | Minimum Z-Score | IQR Outlier |
|:------------------|---------:|------------:|------------------------:|----------------:|:-----------:|
| Essential Plan | 16.36 | 0.00 | 6.28 | -3.63 | Yes |
| Medicaid | 75.01 | 57.57 | 54.74 | -2.34 | No |
| CHP | 4.02 | 0.00 | -0.61 | -2.15 | No |
| QHP APTC w/o CSR | 1.40 | 0.00 | -1.57 | -0.99 | No |
| QHP Full Pay | 3.21 | 0.00 | -4.19 | -0.55 | No |

- The Essential Plan was the only insurance program with an observed minimum that qualified as a lower outlier under the IQR method.
- Medicaid, CHP, and the Essential Plan exhibited minimum enrollment percentages more than two standard deviations below their respective means.
- All insurance programs except Medicaid had at least one ZIP code with a recorded enrollment percentage of zero.
- The absence of lower IQR outliers for the QHP categories is consistent with their positively skewed distributions and the natural lower enrollment boundary of zero.

### Summary of Key Findings

Medicaid, a federal-level program, unsurprisingly dominated recorded health insurance enrollment across NYC ZIP codes, exhibiting the lowest relative geographic variability despite substantial differences in enrollment percentages. In contrast, Qualified Health Plans exhibited pronounced geographic variation and positive skewness, suggesting that higher enrollment shares were concentrated within a smaller subset of ZIP codes. The Essential Plan represented the second-largest insurance program and was the only program to exhibit both upper and lower IQR outliers.

### Limitations

Enrollment percentages represent the distribution of recorded enrollments among the insurance programs included in the dataset rather than the percentage of the total residential population enrolled in each program. The statistics do not account for uninsured individuals or insurance coverage outside the included programs.

The mean enrollment percentage represents an unweighted average across 181 ZIP codes, while the overall enrollment percentage is calculated from aggregate enrollment counts. Differences between these measures may reflect variation in total enrollment across ZIP codes.

Because the dataset contains aggregated descriptive statistics, specific ZIP codes associated with outliers and the total number of outlier ZIP codes cannot be identified.
