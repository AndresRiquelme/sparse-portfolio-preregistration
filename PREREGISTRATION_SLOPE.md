# Pre-registration: out-of-sample validation of the cost-aware SLOPE rule

Written 2026-11-07 17:54 (America/Santiago) by Andrés Riquelme, **before** any of the data sets below were used with this rule.
The paper's earlier results (seven designs: 49 industries; 100 size/BM with and without the smallest decile,
T = 120 and T = 60; 349 and 319 combined portfolios) suggested that the minimum-variance portfolio with a sorted-l1
(SLOPE) penalty, tuned by the cost-aware rule, beats the no-short-sale minimum-variance portfolio after costs in a
large universe of liquid assets (319 portfolios: 0.72 vs 0.54, p = 0.008). That rule was not the pre-specified primary
rule in those designs, and a Holm correction over 14 comparisons gave p = 0.09. This test checks it on new data.

## Rule (fixed; no changes after seeing results)
- Minimum variance with the sorted-l1 penalty, full investment, BH-type sequence with q = 0.1 (Kremer et al. 2020).
- Penalty grid: 30 values, 10^seq(-5, 0.5) times the mean asset variance; ADMM as in portfolio_v1_5.R.
- Cost-aware choice: lambda maximizes -(gamma/2) * 12 * validation variance - 12 * c * turnover,
  with gamma = 5 and c = 50 bp. Validation block: last 24 months of the window (12 when T = 60).
- Comparison: no-short-sale minimum-variance portfolio (exact QP).
- Implementation: portfolio_v1_5.R and analysis_v1_5.R exactly as used for the paper (hashes below).

## Designs (12; none used before in the paper)
Monthly value-weighted returns, Kenneth French data library; out-of-sample from 2000-01 (2000-07 for the international
sets, whose data start in 1990-07) to the last available month; monthly rebalancing; T = 120 unless stated.
1. 17 industry portfolios.  2. 30 industry portfolios.  3. 38 industry portfolios.
4. 25 portfolios on book-to-market and operating profitability.  5. 25 on book-to-market and investment.
6. 25 on operating profitability and investment.
7. 25 on size and momentum (prior 12-2), smallest size quintile excluded (20 assets).
8-10. Europe, Japan, Asia Pacific ex Japan: 25 on size and book-to-market, smallest size quintile excluded (20 each).
11. International combined, T = 60 (p > T): Europe, Japan, Asia Pacific ex Japan and North America 25 size/BM sets,
    smallest size quintile excluded (80 assets).
12. US combined, T = 60 (p > T): 30 industries + designs 4, 5, 6 + design 7 (125 assets).
Size-based sorts exclude the smallest size quintile because the paper shows that micro-cap portfolios drive spurious
gains; sorts without a size dimension are value-weighted with NYSE breakpoints and dominated by large stocks.

## Primary test (one test)
H0: the average over the 12 designs of SR_net(SLOPE cost-aware) - SR_net(no-short), annualized Sharpe ratios of excess
returns net of 50 bp per unit of turnover and no borrowing fee, equals zero. Two-sided. Inference: joint circular block
bootstrap (identical resampled months across designs; block length 5; 4,999 replications; seed 20261107), centred,
over the common out-of-sample months of all designs. Significance level 5%.

## Secondary (reported regardless of the outcome)
- The same test for the cost-aware l1 rule (gamma = 5).
- The same tests with a 3% annual borrowing fee on the total short position.
- Per-design LW2008 bootstrap p-values and the number of designs with a positive difference.
- All other methods in portfolio_v1_5.R, reported descriptively.

## Commitment
The result goes into the paper whatever it is. If H0 is not rejected, the paper reports that the earlier SLOPE result
did not replicate, and the framing "safe, not reliably profitable" stands unchanged.

## Script hashes (SHA-256)
- portfolio_v1_5.R      f4bd55ac090b73952414518b5ce32e4c9c92dcac12ca2ba80a12f38f6f8474cd
- analysis_v1_5.R       529ebd5f1bcee6e44a298c0047e74f0d2de6330484f3605bc0b8a2b711fefae0
- pooled_slope_test.R   461dd48732d71cda4d1a7ca7d29916427127c05cc63f954472e8db4fa402f02b
- run_v1_6_validation.sh 3dcfa4d17be535a49fceb740f5aa79d51dc6c25bb138ef7a2069667d2449dc78
