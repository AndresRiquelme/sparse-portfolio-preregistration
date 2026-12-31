# Pre-registration: holdout test of the repaired cost-aware l1 rule

Written 2026-12-31 11:15 (America/Santiago) by Andrés Riquelme, **before** the anomaly-portfolio data below were
downloaded or used with any rule, and before any run of portfolio_v1_8.R.

## Why this test
In the paper's designs for 2000 to 2026, the l1-penalized minimum-variance portfolio with the penalty chosen by a
cost-aware utility (L1GMV_tc5) beats the no-short minimum-variance portfolio after costs in the 100 size/BM portfolios
(Sharpe 0.92 vs 0.72, p = 0.004). Out of period, 1970 to 1999, the same rule fails in the two designs with more
assets than months (T = 60 size/BM: -0.33 vs 0.42; 349 combined portfolios: -0.04 vs 0.51; both p <= 0.001).
Diagnosis: the first trade is free, so the rule starts at the cross-validation choice, which in 1970 is dense
(short position 3.5 times capital); afterwards the turnover term makes leaving it look too costly and the rule stays
dense. The repair below was designed **after** seeing this failure, so the French data cannot test it. This note fixes
the test on data not yet used.

## Rule (fixed; no changes after seeing results)
- L1GMV_tc5ns: as L1GMV_tc5 in the paper (l1-penalized GMV, full investment, 30 penalty values 10^seq(-5, 0.5)
  times the mean asset variance, ADMM; lambda maximizes -(gamma/2) * 12 * validation variance - 12 * c * turnover,
  gamma = 5, c = 50 bp; validation block the last 24 months of a T = 120 window), with one change: in the first
  window turnover is measured from the no-short minimum-variance portfolio of that window instead of being zero.
  In later windows it is measured from the drifted own portfolio, as before.
- Benchmark: no-short-sale minimum-variance portfolio (exact QP), GMV_noshort.
- Implementation: portfolio_v1_8.R and analysis_v1_7.R exactly as hashed below.

## Data (holdout)
Chen and Zimmermann, Open Source Asset Pricing, release 2026.10: value-weighted decile portfolios of every predictor
(file Portfolios/Full Sets Alt/PredictorAltPorts_DecilesVW.parquet), extreme deciles 1 and 10 of each, prepared by
cz_prepare.R. Monthly; T = 120; out of sample from 2000-01 to the last month in the file; monthly rebalancing.

## Primary test (one test)
H0: SR_net(L1GMV_tc5ns) - SR_net(GMV_noshort) = 0, annualized Sharpe ratios of excess returns net of 50 bp per unit
of turnover and no borrowing fee. Two-sided, 5% level. Inference: Ledoit and Wolf (2008) studentized circular block
bootstrap, block length 5, 4,999 replications, as in analysis_v1_7.R.

## Pre-specified secondary results (reported whatever they show)
1. Non-inferiority: the lower end of the 90% interval for the same difference (a value above -0.10 is read as
   "not materially worse").
2. The same comparison for SLOPE_tc5ns, L1GMV_tc5 (unrepaired), GMV_TO5 and GMV_TO5cv.
3. Head-to-head L1GMV_tc5ns vs GMV_TO5 (same bootstrap), with average number of active assets and short position of
   each, to show whether the repaired rule differs from the turnover-penalized portfolio by being sparser.
4. The primary comparison with a 3% annual borrowing fee and at 10 and 25 bp; log-variance and certainty-equivalent
   differences.
5. The two French periods (2000-2026 and 1970-1999, run_v1_8.sh), reported as in-sample evidence for the repair,
   not as a test.

## Commitment
The result goes into the paper whatever it is. If H0 is not rejected or the repaired rule is worse, the paper reports
that, and the safe rule in the paper is the turnover-penalized portfolio (GMV_TO5). The unrepaired rule's failure in
1970-1999 is reported in any case.

## Script hashes (SHA-256)
- portfolio_v1_8.R   ee32377546679e1a97bb31e4b81d8811361d97e2f48017d657788714d213f26e
- analysis_v1_7.R    5b42c070e22848b16e38db14f8b1777ba88454b6435cb600cb54047fbfd36ac7
- cz_prepare.R       72c8b4c7141a9c7a38c1852e6e890eee5417430416dd26a73c2b1969bab9a88e
- run_v1_8_cz.sh     51136658f5f52066754dc55c9e3612e59444fc64599c8204db8bc53ec2e1c6a2
