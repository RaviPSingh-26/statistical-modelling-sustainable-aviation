# Statistical Modelling for Sustainable Aviation

Assignment for the BSASS course (70 marks), written as a single R Markdown report by Ravi Pratap Singh.

The report models flight delays, airborne time and cancellations at the three New York airports (EWR, JFK, LGA) using the `nycflights13` data for 2013. Each analysis ties back to sustainable aviation: delays, holding, repositioning and cancellations all add fuel burn and emissions.

## Contents

| Question | Topic |
|----------|-------|
| Q1 | Data construction, cleaning flow, variable types and exploration |
| Q2 | Ordinary least squares for arrival delay, with robust and cluster-robust standard errors |
| Q3 | Airborne time: log-log and Gamma models, distance elasticity, retransformation |
| Q4 | Logistic regression for late arrival, ROC, calibration and cost-based threshold |
| Q5 | Poisson and negative binomial models for delayed departures per origin-day |
| Q6 | Cancellations: Poisson, negative binomial and zero-inflated models |
| Q7 | Box-Cox transformation and Jacobian-corrected model comparison |
| Q8 | Forward and backward selection by hand with AIC and BIC |
| Q9 | Empirical model selection, bootstrap stability and final model evaluation |

## Files

- `Modelling-Assignment.Rmd`: the full report with code, figures and written answers.

## Reproducing the report

The report needs R with these packages: `tidyverse`, `nycflights13`, `lubridate`, `car`, `lmtest`, `sandwich`, `broom`, `pROC`, `DHARMa`, `pscl`, `MASS`, `patchwork`, `knitr`, `digest` and `scales`.

```r
rmarkdown::render("Modelling-Assignment.Rmd")
```

Months, the train/test split and the personal profiles are all derived from the student ID in the document header, so the results are reproducible. The bootstrap in Q9 uses 200 resamples and takes the longest to run. Rendered HTML is not tracked in git.
