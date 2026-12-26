# Estimating Treatment Effects Under Noncompliance
Compares the naive difference-in-means estimator with instrumental variables (Wald/2SLS) when
students choose whether to enroll in private school after receiving a subsidy (Part 1) or voucher (Part 2). Adapted from graduate coursework. Written in Julia 1.13. 

- **Part 1:** Monte Carlo simulations of each estimator's bias, variance, and coverage. 
- **Part 2:** Application to the Milwaukee Parental Choice Program, a school voucher lottery. 

## Methods
Wald/2SLS estimators written by hand and checked against the FixedEffectModels package, 
bootstrap standard errors, and Monte Carlo simulations.

## Data
The voucher dataset from the WooldridgeDatasets package, a condensed
version of the data in Rouse (1998), ["Private School Vouchers and Student
Achievement: An Evaluation of the Milwaukee Parental Choice Program,"
*Quarterly Journal of Economics*, 113(2), 553-602.](https://eml.berkeley.edu/~saez/course131/rouse98.pdf)

## Results 
- **Simulation:** difference-in-means overstates the effect on compliers by 11.4
  points, and its confidence intervals never cover the true LATE, which the Wald/2SLS
  intervals cover 96% of the time.
- **Milwaukee voucher data:** estimates without controls are negative (2SLS: -5.17).
  Controlling for race-by-year groups, which approximate the voucher lotteries,
  changes the 2SLS estimate to 1.29, but its confidence interval contains 0 (95% CI: -2.42 to 5.00), so it may be that private school enrollment has no effect on MNCE scores.
