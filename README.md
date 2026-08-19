---
created: 2026-08-19T05:54
updated: 2026-08-19T16:57
---
# Hypothesis Testing Problems

The project includes 3 hypothesis-testing problems worked in R, solved using the five-step **HATPC framework** - Hypotheses, Assumptions, Test statistic, P-value/critical region, Conclusion.

## Purpose

This exercise demonstrates how to select the correct hypothesis test for a given problem and apply the HATPC framework to perform hypothesis test in R (or Python): state the hypotheses and parameter, verify the test's assumptions, compute the test statistic, evaluate it against a p-value or critical region, and draw a conclusion in context. Additional validation with bootstrap simulation to check if the test statistic follows the theoretical distribution is also illustrated. 

## The HATPC framework

| Step | What it covers |
|---|---|
| **H** - Hypotheses | Define the parameter of interest and state $H_0$ / $H_1$; this, together with the data structure, determines which test applies |
| **A** - Assumptions | Check the conditions the test relies on (independence, normality, equal/unequal variance, minimum expected cell counts, etc.) |
| **T** - Test statistic | Compute the observed test statistic from the sample data |
| **P** - P-value / critical region | Derive the p-value (or critical value threshold) from the test statistic's sampling distribution |
| **C** - Conclusion | Reject or fail to reject $H_0$ at the chosen significance level, and interpret the result in context |

## Problems covered

| # | Problem | Data structure | Test used |
|---|---|---|---|
| 1 | Tire design improvement | Same 20 vehicles measured under 2 conditions (paired) | Paired t-test |
| 2 | Teaching methods comparison | 2 independent groups, unequal sample sizes | Two-sample t-test (pooled and Welch) |
| 3 | Device preferences across age groups | Categorical counts across 4 age groups x 3 device types | Chi-squared test of independence |

For problem 1, the paired t-test result is also cross-checked against a bootstrap simulation (resampling from a "surrogate box" of the observed differences) to confirm the test statistic behaves as the theoretical Student's t distribution predicts.

## Contents

- `hypothesis-testing-problems.Rmd`: R Markdown source file, all code, working, and commentary
- `hypothesis-testing-problems.html`: knitted, self-contained report (open directly in a browser, no R required)

## How to view

Download `hypothesis-testing-problems.html` and open it in any browser - it's self-contained with all figures embedded. To re-run or edit the analysis, open `hypothesis-testing-problems.Rmd` in RStudio/VS Code with R and the `rmarkdown` package installed, then knit.


## License

MIT - see [LICENSE](LICENSE).
