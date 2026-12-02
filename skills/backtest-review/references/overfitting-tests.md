# Overfitting tests

Do this arithmetic in code or a calculator and show every input. `Φ` is the
standard normal CDF and `Φ⁻¹` its inverse. `γ ≈ 0.5772` is the Euler-Mascheroni
constant and `e ≈ 2.7183`.

## Inputs

| Symbol | Meaning |
| --- | --- |
| `SR` | Sharpe ratio of the chosen strategy, **per period** (daily, hourly), not annualised |
| `T` | Number of return observations |
| `skew` | Skewness of the returns |
| `kurt` | Kurtosis of the returns (3 for a normal distribution, not excess kurtosis) |
| `N` | Number of independent variants tried, from the trial ledger |
| `V` | Variance of the per-period Sharpe ratios across the `N` trials |

Annualise only for display: multiply a per-period Sharpe by the square root of
periods per year (365 for crypto days, about 252 for exchange trading days).
That scaling assumes returns are not autocorrelated (Lo, 2002).

## Probabilistic Sharpe ratio

The probability that the true Sharpe exceeds a benchmark `SR*`:

```text
PSR(SR*) = Φ( (SR − SR*) · √(T − 1) / √(1 − skew·SR + ((kurt − 1) / 4)·SR²) )
```

## Deflated Sharpe ratio

The PSR against the Sharpe you would expect from the best of `N` worthless
strategies:

```text
SR0 = √V · ( (1 − γ)·Φ⁻¹(1 − 1/N) + γ·Φ⁻¹(1 − 1/(N·e)) )
DSR = PSR(SR0)
```

If the Sharpe ratios of the other trials are not available, `V ≈ 1 / (T − 1)`
is the variance of a Sharpe estimate when the true Sharpe is zero. Say that
you used this approximation. Read `DSR` as a probability: below 0.95, the
result cannot be told apart from the best of `N` lucky draws.

## Multiple-testing haircut

1. t-statistic from an annualised Sharpe over `Y` years: `t ≈ SR_annual · √Y`.
2. Two-sided p-value: `p = 2 · (1 − Φ(t))`.
3. Adjust for `N` tests. Bonferroni: `p_adj = min(1, N · p)`. Holm and
   Benjamini-Hochberg-Yekutieli are less strict and need all `N` p-values.
4. Back to a Sharpe: `t_adj = Φ⁻¹(1 − p_adj / 2)`, `SR_haircut = t_adj / √Y`.

With many tries, require `t` above 3.0 before the haircut (Harvey, Liu and
Zhu, 2016).

## Minimum backtest length

The years of data needed so that the best of `N` trials is unlikely to reach
an annualised Sharpe `SR_target` by luck alone:

```text
MinBTL = ( ((1 − γ)·Φ⁻¹(1 − 1/N) + γ·Φ⁻¹(1 − 1/(N·e))) / SR_target )²
```

For `N = 45` and `SR_target = 1`, MinBTL is about 5 years.

## Worked example

A crypto strategy: 750 daily returns, annualised Sharpe 2.1, skewness −0.5,
kurtosis 6, chosen from 40 variants.

| Step | Value |
| --- | --- |
| Daily `SR` | 2.1 / √365 = 0.1099 |
| `V` (approximation) | 1 / 749 = 0.001335 |
| `SR0` daily (annualised) | 0.0800 (1.53) |
| `DSR` | 0.79, below 0.95: not distinguishable from luck |
| `t` over 2.05 years | 3.01 |
| Bonferroni `p_adj` | 40 × 0.0026 = 0.104 |
| Haircut Sharpe | 1.13 annualised, a 46% haircut |
| MinBTL for 40 trials at Sharpe 2.1 | 1.09 years, so length alone is not the problem |

Verdict for this example: promising but unproven. The edge does not survive
the number of variants tried.

## References

- Bailey, D. H. and López de Prado, M. (2014). The Deflated Sharpe Ratio.
  Journal of Portfolio Management 40(5). https://doi.org/10.3905/jpm.2014.40.5.094
- Bailey, D. H., Borwein, J., López de Prado, M. and Zhu, Q. J. (2014).
  Pseudo-Mathematics and Financial Charlatanism. Notices of the AMS 61(5).
  https://doi.org/10.1090/noti1105
- Bailey, D. H., Borwein, J., López de Prado, M. and Zhu, Q. J. (2017). The
  Probability of Backtest Overfitting. Journal of Computational Finance 20(4).
  https://doi.org/10.21314/JCF.2016.322
- Harvey, C. R., Liu, Y. and Zhu, H. (2016). … and the Cross-Section of
  Expected Returns. Review of Financial Studies 29(1). https://doi.org/10.1093/rfs/hhv059
- Harvey, C. R. and Liu, Y. (2015). Backtesting. Journal of Portfolio
  Management 42(1). https://doi.org/10.3905/jpm.2015.42.1.013
- Lo, A. W. (2002). The Statistics of Sharpe Ratios. Financial Analysts
  Journal 58(4). https://doi.org/10.2469/faj.v58.n4.2453
- White, H. (2000). A Reality Check for Data Snooping. Econometrica 68(5).
  https://doi.org/10.1111/1468-0262.00152
- Hansen, P. R. (2005). A Test for Superior Predictive Ability. Journal of
  Business and Economic Statistics 23(4). https://doi.org/10.1198/073500105000000063
- Romano, J. P. and Wolf, M. (2005). Stepwise Multiple Testing as Formalized
  Data Snooping. Econometrica 73(4). https://doi.org/10.1111/j.1468-0262.2005.00615.x
- Arnott, R., Harvey, C. R. and Markowitz, H. (2019). A Backtesting Protocol in
  the Era of Machine Learning. Journal of Financial Data Science 1(1).
  https://doi.org/10.3905/jfds.2019.1.064
