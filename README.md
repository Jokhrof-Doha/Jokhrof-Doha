<img src="assets/header.svg" width="100%" alt="Jokhrof Ahmed Doha, Applied Statistics and Data Science, University of Dhaka. Biostatistics, public health and R packages.">

<p align="center">
  <a href="https://github.com/Jokhrof-Doha/Jokhrof-Doha/blob/main/Jokhrof_Ahmed_Doha_CV.pdf"><img src="https://img.shields.io/badge/CV-e76624?style=for-the-badge" alt="CV"></a>
  <a href="mailto:jadoha28@isrt.ac.bd"><img src="https://img.shields.io/badge/Email-257de0?style=for-the-badge" alt="Email"></a>
  <a href="https://www.linkedin.com/in/jokhrof-ahmed-doha-b8614b261/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://jokhrof-doha.github.io/blog.html"><img src="https://img.shields.io/badge/Blog-1a7f64?style=for-the-badge" alt="Blog"></a>
  <a href="https://jokhrof-doha.github.io"><img src="https://img.shields.io/badge/Website-24344d?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://cran.r-project.org/package=StatDeriveR"><img src="https://img.shields.io/badge/CRAN-276dc3?style=for-the-badge&logo=r&logoColor=white" alt="CRAN"></a>
</p>

My academic journey began in Faridpur, at Faridpur Zilla School and Government Rajendra College, and it led me to the University of Dhaka. Today I continue my studies there, at the Institute of Applied Statistics and Data Science (IASDS, formerly ISRT).

I am drawn to statistics because it can make visible the people an average leaves out. In biostatistics and public health, I see that as a responsibility as much as a skill, and it is the work to which I hope to devote my career.

## Blog

<a href="https://jokhrof-doha.github.io/blog.html"><img src="assets/blog-banner.svg" width="100%" alt="Does the treatment work? A series on my blog, Notes on statistics. Forty simulated trials of a drug that does nothing; ten crossed the line of significance."></a>

<p align="center">
  <a href="https://jokhrof-doha.github.io/posts/evidence/relative-risk/"><img src="assets/blog-1.svg" width="49%" alt="Epidemiology: A drug cuts risk by 31%. 31% of what?"></a>
  <a href="https://jokhrof-doha.github.io/posts/evidence/better-in-every-group/"><img src="assets/blog-2.svg" width="49%" alt="Causal inference: Better in every group, worse overall"></a>
  <a href="https://jokhrof-doha.github.io/posts/evidence/peeking/"><img src="assets/blog-3.svg" width="49%" alt="Clinical trials: Why nobody should peek at a clinical trial"></a>
  <a href="https://jokhrof-doha.github.io/posts/evidence/phase-three/"><img src="assets/blog-4.svg" width="49%" alt="Bayesian: The drug worked in phase II. Will it work in phase III?"></a>
  <a href="https://jokhrof-doha.github.io/posts/evidence/time-varying/"><img src="assets/blog-5.svg" width="99%" alt="Causal inference: When adjusting is wrong, and not adjusting is wrong too"></a>
</p>

## Research

<h3><a href="https://github.com/Jokhrof-Doha/contraceptive-use-bangladesh"><img src="assets/study-contraceptive.svg" width="100%" alt="Modern contraceptive use in Bangladesh. Three curves of adjusted effects on modern contraceptive use. Use falls with the woman's age, most steeply after 35; it rises with age at first marriage up to about 27; and it rises sharply up to two living children, then levels off."></a></h3>

**Oral presentation**, [2nd International Conference of Physical Sciences (ICPS 2026)](https://icps2026.sust.edu), SUST, Sylhet, 10–12 December 2026

Two women are both thirty years old. One first married at fifteen, the other at twenty-five. A table organised by age places them side by side, yet their lives have been very different. With Anika Afrin Ridika, Sanjidul Alam and Md. Mahmudul Hasan Pranto, I studied 52,313 currently married women in the 2025 Multiple Indicator Cluster Survey to learn what such a table leaves unseen.

- Below about age 35, use followed the **years since first marriage** more than age itself.
- After adjustment, **18 districts**, mainly in the east, had lower use than expected and **19**, mainly in the north-west, had higher use.
- Smooth age curves and district effects improved the fit by **772 AIC points** over standard logistic regression.

[View the slides](https://github.com/Jokhrof-Doha/contraceptive-use-bangladesh/blob/main/slides/ICPS_2026_paper_286.pdf) · [See the R code](https://github.com/Jokhrof-Doha/contraceptive-use-bangladesh/tree/main/R) · [Read the abstract, page 569](https://icps2026.sust.edu/26_12_2026_ICPS_2026_Abstract_Book.pdf)

<br>

<h3><a href="https://github.com/Jokhrof-Doha/wash-districts-bangladesh"><img src="assets/study-wash.svg" width="100%" alt="Water, sanitation and hygiene in 64 districts. Range across 64 districts in 2019. Improved drinking water 31 to 99 percent, improved sanitation 40 to 86, basic handwashing facility 28 to 87, all three together 11 to 60."></a></h3>

**B.S. project**, University of Dhaka, March 2026

Safe water, a decent toilet and a place to wash one's hands are the foundations of a healthy life. In Bangladesh, they still depend greatly on where a family lives. In 2019, the share of households with improved water, improved sanitation and a basic handwashing facility together ranged from 11 percent in one district to 60 percent in another.

National averages hide that distance, and I wanted it to be seen. Using the 2019 Multiple Indicator Cluster Survey, I grouped all 64 districts by the services their households have, and compared three clustering methods to test whether the pattern holds.

- **28 districts** were classed as vulnerable, **33** as relatively secure and **3** as transitional.
- Vulnerable districts gather along the southern coast, in the south-east and in the north-centre.
- K-means and fuzzy C-means drew nearly the same map (adjusted Rand index 0.94); Ward's method agreed less closely (0.71 and 0.65).

I remain sincerely grateful to my supervisor, Nasrin Lipi, Assistant Professor at ISRT, whose steady guidance made this work possible.

[Read the report](https://github.com/Jokhrof-Doha/wash-districts-bangladesh/blob/main/Project_report_Doha.pdf) · [See the R code](https://github.com/Jokhrof-Doha/wash-districts-bangladesh/blob/main/analysis.Rmd)

## R packages

Mathematical statistics asks for patience, and one uncertain step can cast doubt on a whole derivation. I write these packages for students who, like me, want to see every step and trust the result.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Jokhrof-Doha/StatDeriveR"><img src="assets/card-statderiver.svg" width="100%" alt="Histogram of simulated draws with the derived Beta(4, 6) density drawn over it"></a>
<p><b><a href="https://github.com/Jokhrof-Doha/StatDeriveR">StatDeriveR</a></b><br>
My first package on CRAN. It derives the distributions of transformed variables and order statistics step by step, then checks each result by Monte Carlo simulation.</p>
<p><a href="https://cran.r-project.org/package=StatDeriveR"><img src="https://img.shields.io/cran/v/StatDeriveR" alt="CRAN version"></a> <a href="https://cran.r-project.org/package=StatDeriveR"><img src="https://cranlogs.r-pkg.org/badges/grand-total/StatDeriveR" alt="CRAN downloads"></a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Jokhrof-Doha/smartoptimr"><img src="assets/card-smartoptimr.svg" width="100%" alt="Contours of a gamma log-likelihood with Newton steps climbing to the maximum"></a>
<p><b><a href="https://github.com/Jokhrof-Doha/smartoptimr">smartoptimr</a></b><br>
It works out gradients and Hessians symbolically for maximum likelihood, with log-likelihoods for 30 distributions built in.</p>
<p><img src="https://img.shields.io/badge/status-in%20development-e76624" alt="In development"></p>
</td>
</tr>
</table>

```r
install.packages("StatDeriveR")
```

<details>
<summary>Cite StatDeriveR</summary>
<p>Doha, J. A. (2026). <i>StatDeriveR: Step-by-Step Derivation and Simulation Verification in Mathematical Statistics</i>. R package, CRAN. <a href="https://doi.org/10.32614/CRAN.package.StatDeriveR">doi:10.32614/CRAN.package.StatDeriveR</a></p>
</details>

## Apps and talks

It is a particular pleasure to turn a statistical idea into something that others can open, explore and use.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/Jokhrof-Doha/weather-atmospheric-intelligence-dashboard"><img src="assets/card-weather.jpg" width="100%" alt="Weather dashboard showing conditions for Dhaka"></a>
<p><b><a href="https://github.com/Jokhrof-Doha/weather-atmospheric-intelligence-dashboard">Weather dashboard</a></b><br>
Weather, air quality, solar and soil conditions for any city.</p>
<p><code>R</code> <code>Shiny</code> <code>plotly</code> · <a href="https://jokhrof-042.shinyapps.io/weather_dashboard/">Open live</a></p>
</td>
<td width="33%" valign="top">
<a href="https://github.com/Jokhrof-Doha/StatSolve"><img src="assets/card-statsolve.jpg" width="100%" alt="StatSolve descriptive statistics page"></a>
<p><b><a href="https://github.com/Jokhrof-Doha/StatSolve">StatSolve</a></b><br>
17 calculators for undergraduate statistics, from t-tests to PCA and Kaplan-Meier.</p>
<p><code>Python</code> <code>Flask</code></p>
</td>
<td width="33%" valign="top">
<a href="https://github.com/Jokhrof-Doha/Dynamic-Plots"><img src="assets/card-dynamic-plots.gif" width="100%" alt="Animated line chart from the presentation"></a>
<p><b><a href="https://github.com/Jokhrof-Doha/Dynamic-Plots">Dynamic plots in R</a></b><br>
Group talk on interactive and animated graphics, R Programming Fest, ISRT, January 2024.</p>
<p><code>R</code> <code>plotly</code> <code>xaringan</code></p>
</td>
</tr>
</table>

## Toolkit

<p>
  <img src="https://img.shields.io/badge/R-276dc3?style=for-the-badge&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/Shiny-1f65b7?style=for-the-badge" alt="Shiny">
  <img src="https://img.shields.io/badge/ggplot2-4a6fa5?style=for-the-badge" alt="ggplot2">
  <img src="https://img.shields.io/badge/Stata-1a5f91?style=for-the-badge" alt="Stata">
  <img src="https://img.shields.io/badge/SPSS-8a3ffc?style=for-the-badge" alt="SPSS">
  <img src="https://img.shields.io/badge/Python-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-3b4a5a?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/C-5c6bc0?style=for-the-badge&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="LaTeX">
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel">
  <img src="https://img.shields.io/badge/Git-f05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

| Area | Methods |
| :-- | :-- |
| **Multivariate analysis** | Cluster analysis (Ward, K-means, fuzzy C-means), principal component analysis |
| **Survey and spatial data** | Weighted survey indicators, district-level mapping |
| **Inference and computing** | Maximum likelihood, symbolic derivatives, Monte Carlo simulation |

## Education

I owe a great deal to the teachers and institutions that have shaped me.

| Years | Degree | Institution | Result |
| :-- | :-- | :-- | :-- |
| 2026 to present | M.S. in Applied Statistics and Data Science | IASDS, University of Dhaka | In progress |
| 2022 to 2026 | B.Sc. in Applied Statistics | IASDS, University of Dhaka | CGPA 3.69/4.00 |
| 2019 to 2021 | Higher Secondary Certificate | Govt. Rajendra College, Faridpur | GPA 5.00/5.00 |
| 2012 to 2019 | Secondary School Certificate | Faridpur Zilla School, Faridpur | GPA 5.00/5.00 |

**M.S. coursework:** causal inference, longitudinal and clustered data analysis, Bayesian methods, spatial statistics, statistical computing, survey sampling

<details>
<summary><b>B.Sc. coursework</b></summary>
<ul>
<li><b>Theory and modelling:</b> statistical inference, linear regression analysis, generalized linear models, multivariate statistics, advanced probability and stochastic processes</li>
<li><b>Data types and design:</b> sampling methods, design and analysis of experiments, time series, lifetime data analysis, econometric methods</li>
<li><b>Applications:</b> epidemiology, population studies and demography, research methodology and social statistics, industrial statistics and operations research</li>
<li><b>Computing:</b> 11 statistical computing courses using R, Python, C, SPSS, Stata and Excel</li>
<li><b>First-year group project:</b> <a href="https://drive.google.com/file/d/1qHubMTvNfNTeg5M0v0QBIUykDCcwwPnN/view">Statistical Measures</a>, a descriptive analysis of employee salary data</li>
</ul>
</details>

**Languages:** Bengali, English

## Beyond statistics

Away from my studies, I have a strong passion for photography and a profound love of singing. In 2025 I gave my first performance, at the ISRT picnic, with ["Aro Ekbar" by Fossils](https://www.youtube.com/watch?v=M36BD0jybY0).

<p>
  <a href="https://github.com/Jokhrof-Doha/Jokhrof-Doha/blob/main/photography/README.md"><img src="photography/flags.jpg" height="165" alt="Bangladesh flags in front of misty trees"></a>
  <a href="https://github.com/Jokhrof-Doha/Jokhrof-Doha/blob/main/photography/README.md"><img src="photography/crown-2.jpg" height="165" alt="Tree crowns against the sky"></a>
  <a href="https://github.com/Jokhrof-Doha/Jokhrof-Doha/blob/main/photography/README.md"><img src="photography/crescent.jpg" height="165" alt="Crescent moon beside a minaret at dusk"></a>
  <a href="https://github.com/Jokhrof-Doha/Jokhrof-Doha/blob/main/photography/README.md"><img src="photography/cosmos.jpg" height="165" alt="Orange cosmos flower"></a>
</p>

[See all the photographs](https://github.com/Jokhrof-Doha/Jokhrof-Doha/blob/main/photography/README.md)

---

Thank you for taking the time to visit. If my work speaks to yours, or if you see a way to improve it, I would be honoured to hear from you at [jadoha28@isrt.ac.bd](mailto:jadoha28@isrt.ac.bd).
