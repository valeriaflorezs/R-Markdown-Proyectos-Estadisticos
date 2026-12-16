# R Markdown: Applied Statistics Projects

**English** · [Español](README.es.md)

Collection of statistical analyses in **R**, documented with **R Markdown** for reproducibility. It covers hypothesis testing on categorical data (chi-square tests on contingency tables) and correlation analysis (Pearson and Spearman). All tests use α = 0.05.

## Results

### 1. Contingency tables and chi-square tests

Files: `TablaContingenciaME_VFS.Rmd` and `.html`

| Analysis | Conclusion |
|---|---|
| Animal survival by sex | No evidence that survival per time interval differs between males and females (p = 0.0556) |
| Social projects vs. number of PhDs | Significant association: having a social-work project depends on the number of PhDs at the university (p = 0.0310) |
| Sleep habits by sex | The share of students who go to bed early differs significantly between men and women (p = 0.00207) |
| Vision problems vs. computer use | Vision problems are significantly associated with computer work habits (p = 0.00072) |

### 2. Correlation coefficients

Files: `Taller_Correlacion_VF_KB.Rmd` and `.html`

| Analysis | Coefficient | Conclusion |
|---|---|---|
| Advertising vs. sales | Pearson r ≈ 0.062 | No significant linear relationship (p = 0.8191) |
| Projects vs. funding (universities) | Pearson r ≈ −0.667 | Significant negative correlation (p = 0.0177) |
| Weight vs. volume (containers) | Pearson r ≈ 0.792 | Strong, significant positive correlation |
| Past vs. current GPA | Spearman ρ ≈ 0.807 | Very strong positive correlation |
| Weight vs. blood pressure | Pearson r ≈ 0.773 | Strong, significant positive correlation |

## Tech stack

R · R Markdown · tidyverse · car · scatter plots and Q–Q plots for assumption checks

## Getting started

Open the `.html` files in a browser to read the full reports (code, plots and test output), or open the `.Rmd` files in RStudio to run or modify the analyses.

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López (correlation workshop)
