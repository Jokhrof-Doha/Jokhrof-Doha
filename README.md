<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Jokhrof Ahmed Doha, Applied Statistics, ISRT, University of Dhaka. Map of Bangladesh's 64 districts by WASH vulnerability." width="100%">
</picture>

I study Applied Statistics at the Institute of Statistical Research and Training (ISRT), University of Dhaka. My interests are biostatistics and public health research, and I write R packages that make statistical theory easier to check.

[Website](https://sites.google.com/view/jokhrofdoha0042) · [StatDeriveR on CRAN](https://cran.r-project.org/package=StatDeriveR) · [Live weather dashboard](https://jokhrof-042.shinyapps.io/weather_dashboard/)

## Research

**[District-level WASH vulnerability in Bangladesh](https://github.com/Jokhrof-Doha/BS_Project)**<br>
B.S. project, 2026, supervised by Nasrin Lipi, ISRT

National averages hide where water, sanitation and hygiene services fall short. I built district indicators from the 2019 Multiple Indicator Cluster Survey and grouped all 64 districts with Ward, K-means and fuzzy C-means clustering.

- 28 districts were classed as vulnerable, 33 as relatively secure and 3 as transitional.
- Vulnerable districts cluster along the southern coast, in the south-east and in the north-centre.
- K-means and fuzzy C-means produced nearly the same grouping (adjusted Rand index 0.94).

[Read the report](https://github.com/Jokhrof-Doha/BS_Project/blob/main/Project_report_Doha.pdf) · [See the R code](https://github.com/Jokhrof-Doha/BS_Project/blob/main/analysis.Rmd)

## R packages

**[StatDeriveR](https://github.com/Jokhrof-Doha/StatDeriveR)** &nbsp;[![CRAN version](https://img.shields.io/cran/v/StatDeriveR)](https://cran.r-project.org/package=StatDeriveR) [![CRAN downloads](https://cranlogs.r-pkg.org/badges/grand-total/StatDeriveR)](https://cran.r-project.org/package=StatDeriveR)<br>
Derives distributions of transformed variables and order statistics step by step, then checks each result by Monte Carlo simulation.

```r
install.packages("StatDeriveR")
```

**[smartoptimr](https://github.com/Jokhrof-Doha/smartoptimr)** (in development)<br>
Symbolic gradients and Hessians for maximum likelihood, with log-likelihoods for 30 distributions built in.

## Apps and teaching

| Project | What it does | Built with |
| :-- | :-- | :-- |
| [Weather dashboard](https://github.com/Jokhrof-Doha/weather-atmospheric-intelligence-dashboard) ([live](https://jokhrof-042.shinyapps.io/weather_dashboard/)) | Weather, air quality, solar and soil conditions for any city | R, Shiny, plotly |
| [StatSolve](https://github.com/Jokhrof-Doha/Statapp) | Browser calculators for undergraduate statistics, from t-tests to Kaplan-Meier | Python, Flask |
| [Dynamic plots in R](https://github.com/Jokhrof-Doha/Dynamic-Plots) | Group presentation on interactive and animated graphics | R, xaringan |

## Methods and tools

**Methods:** cluster analysis, survey data analysis, maximum likelihood, Monte Carlo simulation, spatial mapping<br>
**Tools:** R, Shiny, R Markdown, ggplot2, sf, Python, Flask, Git
