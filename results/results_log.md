# Results Log

Append one row every time you run an experiment, even if the result is
bad or preliminary. This table becomes the source for your report's
results section — don't let it go stale.

| Date | Representation | Model | PR-AUC | F1 | Utility Score | Notes | Run by |
|---|---|---|---|---|---|---|---|
| | A | Logistic Regression | | | | | |
| | A | HistGradientBoosting | | | | | |
| | B | Logistic Regression | | | | | |
| | B | HistGradientBoosting | | | | | |
| | C | Logistic Regression | | | | | |
| | C | HistGradientBoosting | | | | | |

## How to fill this in

- **Representation**: A (imputation only) / B (+ missingness masks) / C (+ time-since-measured)
- **Utility Score**: from PhysioNet's official `evaluate_sepsis_score.py`, not a custom implementation
- **Notes**: anything that affects interpretation — e.g. "threshold=0.5, not tuned yet", "ran on val set only"
- Always report **val set** results here until the final paper, where test set results appear once, at the end

 | A | Logistic Regression | 0.0686 | 0.0775 | | val set, thr=0.5, balanced weights, single run | 
 | A | HistGradientBoosting | 0.0886 | 0.1120 | | val set, thr=0.5, balanced weights, default params, seed 42 |

 ## Split (notebook 02, seed 42, stratified by ever-septic)
| Split | Patients | Rows | Ever-septic patients |
|---|---|---|---|
| train | 28,235 | 1,086,436 | 7.27% |
| val   | 6,050  | 231,472   | 7.27% |
| test  | 6,051  | 234,302   | 7.27% |

Random-guess PR-AUC on val = 0.018 (4,162 positive rows / 231,472).
Test split is untouched until the final paper.


| A | HistGradientBoosting | 0.0869 | 0.1124 |  | val set, thr=0.5, mean of 3 run(s) | |
| B | HistGradientBoosting | 0.0900 | 0.1150 |  | val set, thr=0.5, mean of 3 run(s) | |
| A | LogisticRegression | 0.0686 | 0.0775 |  | val set, thr=0.5, mean of 1 run(s) | |
| B | LogisticRegression | 0.0750 | 0.0862 |  | val set, thr=0.5, mean of 1 run(s) | |


| A | HistGradientBoosting | 0.0869 | 0.1124 |  | val set, thr=0.5, mean of 3 run(s) | |
| B | HistGradientBoosting | 0.0900 | 0.1150 |  | val set, thr=0.5, mean of 3 run(s) | |
| C | HistGradientBoosting | 0.0933 | 0.1180 |  | val set, thr=0.5, mean of 3 run(s) | |
| A | LogisticRegression | 0.0686 | 0.0775 |  | val set, thr=0.5, mean of 1 run(s) | |
| B | LogisticRegression | 0.0750 | 0.0862 |  | val set, thr=0.5, mean of 1 run(s) | |
| C | LogisticRegression | 0.0844 | 0.0969 |  | val set, thr=0.5, mean of 1 run(s) | |


## Notebook 05 (official utility, threshold tuned on 20% train holdout)
| A | HistGradientBoosting | 0.0827 | 0.1222 | 0.3384 | val set, trained on 80% train, thr tuned for utility on 20% train holdout (0.53/0.55/0.55), official scorer verified, mean of 3 run(s) | |
| B | HistGradientBoosting | 0.0878 | 0.1130 | 0.3539 | val set, trained on 80% train, thr tuned for utility on 20% train holdout (0.51/0.46/0.49), official scorer verified, mean of 3 run(s) | |
| C | HistGradientBoosting | 0.0910 | 0.1167 | 0.3607 | val set, trained on 80% train, thr tuned for utility on 20% train holdout (0.49/0.52/0.49), official scorer verified, mean of 3 run(s) | |
| A | LogisticRegression | 0.0658 | 0.0994 | 0.2448 | val set, trained on 80% train, thr tuned for utility on 20% train holdout (0.59), official scorer verified, mean of 1 run(s) | |
| B | LogisticRegression | 0.0711 | 0.1042 | 0.2868 | val set, trained on 80% train, thr tuned for utility on 20% train holdout (0.58), official scorer verified, mean of 1 run(s) | |
| C | LogisticRegression | 0.0824 | 0.1057 | 0.3217 | val set, trained on 80% train, thr tuned for utility on 20% train holdout (0.54), official scorer verified, mean of 1 run(s) | |

Utility bootstrap (seed 42, 1000 patient resamples): LR B-A +0.042 [+0.022, +0.062], C-A +0.077 [+0.050, +0.105], C-B +0.035 [+0.015, +0.056] (all exclude 0);
HGB B-A +0.012 [-0.004, +0.028], C-A +0.014 [-0.009, +0.040], C-B +0.002 [-0.018, +0.021] (all include 0; but C > A on all 3 seeds).
Loss decomposition (C/HGB, thr 0.49, utility 0.359): missed/late in useful window 0.375, false alarms 0.183, premature alerts 0.083.


## Notebook 06 (ablation: CTX = context only, M = time-since only with no values)
| CTX | HistGradientBoosting | 0.0665 | | 0.2506 | val set, trained on 80% train, utility thr tuned on 20% train holdout, mean of 3 run(s) | |
| M | HistGradientBoosting | 0.0818 | | 0.3372 | val set, trained on 80% train, utility thr tuned on 20% train holdout, mean of 3 run(s) | |
| CTX | LogisticRegression | 0.0585 | | 0.2244 | val set, trained on 80% train, utility thr tuned on 20% train holdout, mean of 1 run(s) | |
| M | LogisticRegression | 0.0810 | | 0.2919 | val set, trained on 80% train, utility thr tuned on 20% train holdout, mean of 1 run(s) | |

Utility bootstrap (seed 42): LR M-CTX +0.068 [+0.031, +0.105], M-A +0.047 [+0.010, +0.087], C-M +0.030 [+0.005, +0.054];
HGB M-CTX +0.078 [+0.046, +0.109], M-A -0.005 [-0.038, +0.028], C-M +0.019 [-0.007, +0.046].
Permutation (C/HGB, utility drop): all context 0.192, all time-since 0.116, all values 0.088; top single: FiO2 since 0.040, Temp value 0.038, Lactate since 0.017.

## Notebook 06 (cross-hospital, seed 42; utility thr tuned on the training hospital's tune split)
| A | LogisticRegression | 0.0737 | | 0.2561 | cross-hospital: train hosp A -> val hosp A, seed 42 | |
| A | LogisticRegression | 0.0524 | | 0.1395 | cross-hospital: train hosp A -> val hosp B, seed 42 | |
| A | HistGradientBoosting | 0.0802 | | 0.3692 | cross-hospital: train hosp A -> val hosp A, seed 42 | |
| A | HistGradientBoosting | 0.0430 | | 0.1439 | cross-hospital: train hosp A -> val hosp B, seed 42 | |
| C | LogisticRegression | 0.0874 | | 0.3438 | cross-hospital: train hosp A -> val hosp A, seed 42 | |
| C | LogisticRegression | 0.0300 | | 0.0926 | cross-hospital: train hosp A -> val hosp B, seed 42 | |
| C | HistGradientBoosting | 0.0953 | | 0.3904 | cross-hospital: train hosp A -> val hosp A, seed 42 | |
| C | HistGradientBoosting | 0.0419 | | 0.1389 | cross-hospital: train hosp A -> val hosp B, seed 42 | |
| M | LogisticRegression | 0.0890 | | 0.3161 | cross-hospital: train hosp A -> val hosp A, seed 42 | |
| M | LogisticRegression | 0.0272 | | 0.0647 | cross-hospital: train hosp A -> val hosp B, seed 42 | |
| M | HistGradientBoosting | 0.0932 | | 0.3746 | cross-hospital: train hosp A -> val hosp A, seed 42 | |
| M | HistGradientBoosting | 0.0364 | | 0.1171 | cross-hospital: train hosp A -> val hosp B, seed 42 | |
| A | LogisticRegression | 0.0526 | | 0.2376 | cross-hospital: train hosp B -> val hosp A, seed 42 | |
| A | LogisticRegression | 0.0572 | | 0.1854 | cross-hospital: train hosp B -> val hosp B, seed 42 | |
| A | HistGradientBoosting | 0.0660 | | 0.2593 | cross-hospital: train hosp B -> val hosp A, seed 42 | |
| A | HistGradientBoosting | 0.0649 | | 0.2642 | cross-hospital: train hosp B -> val hosp B, seed 42 | |
| C | LogisticRegression | 0.0593 | | 0.1828 | cross-hospital: train hosp B -> val hosp A, seed 42 | |
| C | LogisticRegression | 0.0883 | | 0.2761 | cross-hospital: train hosp B -> val hosp B, seed 42 | |
| C | HistGradientBoosting | 0.0709 | | 0.2659 | cross-hospital: train hosp B -> val hosp A, seed 42 | |
| C | HistGradientBoosting | 0.0777 | | 0.3060 | cross-hospital: train hosp B -> val hosp B, seed 42 | |
| M | LogisticRegression | 0.0658 | | 0.1905 | cross-hospital: train hosp B -> val hosp A, seed 42 | |
| M | LogisticRegression | 0.0756 | | 0.2569 | cross-hospital: train hosp B -> val hosp B, seed 42 | |
| M | HistGradientBoosting | 0.0560 | | 0.1789 | cross-hospital: train hosp B -> val hosp A, seed 42 | |
| M | HistGradientBoosting | 0.0685 | | 0.2569 | cross-hospital: train hosp B -> val hosp B, seed 42 | |

Measurement rates differ sharply by site (% of hours measured, hosp A vs B): EtCO2 0.0 vs 7.6, BaseExcess 10.4 vs 0.2, HCO3 8.1 vs 0.2, FiO2 14.3 vs 2.3.

## Notebook 07 (alert persistence: smoothing w / hold k / thr tuned on 20% train holdout)
| A + persistence | HistGradientBoosting | 0.0823 | 0.1175 | 0.3405 | val set, trained on 80% train, smoothing w / hold k / thr tuned for utility on 20% train holdout (w1-k2-t0.53/w1-k6-t0.60/w1-k3-t0.63), raw utility 0.3384, mean of 3 run(s) | |
| B + persistence | HistGradientBoosting | 0.0885 | 0.1084 | 0.3571 | val set, trained on 80% train, smoothing w / hold k / thr tuned for utility on 20% train holdout (w1-k1-t0.51/w1-k2-t0.50/w1-k1-t0.50), raw utility 0.3539, mean of 3 run(s) | |
| C + persistence | HistGradientBoosting | 0.0915 | 0.1170 | 0.3623 | val set, trained on 80% train, smoothing w / hold k / thr tuned for utility on 20% train holdout (w1-k1-t0.54/w1-k0-t0.52/w1-k1-t0.50), raw utility 0.3607, mean of 3 run(s) | |
| A + persistence | LogisticRegression | 0.0652 | 0.0975 | 0.2464 | val set, trained on 80% train, smoothing w / hold k / thr tuned for utility on 20% train holdout (w1-k6-t0.62), raw utility 0.2448, mean of 1 run(s) | |
| B + persistence | LogisticRegression | 0.0740 | 0.1049 | 0.3005 | val set, trained on 80% train, smoothing w / hold k / thr tuned for utility on 20% train holdout (w1-k3-t0.64), raw utility 0.2868, mean of 1 run(s) | |
| C + persistence | LogisticRegression | 0.0827 | 0.1141 | 0.3179 | val set, trained on 80% train, smoothing w / hold k / thr tuned for utility on 20% train holdout (w1-k6-t0.67), raw utility 0.3217, mean of 1 run(s) | |

Persistence vs raw (bootstrap, seed 42): no significant utility change for any model (largest: LR B +0.014 [-0.001, +0.030], HGB C +0.006 [-0.000, +0.014]). Smoothing (w>1) never selected.
After persistence, LR C-A +0.072 [+0.038, +0.102] (excludes 0); HGB C-A +0.015 [-0.008, +0.039] (C > A on all 3 seeds).
Alert burden, C/HGB seed 42, raw -> persistence (utility 0.359 -> 0.365): non-septic patients with >=1 false alarm 43.9% -> 36.7%; alert episodes per non-septic patient 0.93 -> 0.62; septic alerted in useful window 85.5% -> 80.7%.

## Notebook 08 (FINAL - held-out TEST split, run once; locked protocol from notebooks 02-07)
| A | HistGradientBoosting | 0.1053 | 0.1283 | 0.3754 | TEST set (final, run once), trained on 80% train, thr tuned for utility on 20% train holdout (0.53/0.55/0.55), official scorer verified, mean of 3 run(s) | |
| B | HistGradientBoosting | 0.1108 | 0.1189 | 0.3938 | TEST set (final, run once), trained on 80% train, thr tuned for utility on 20% train holdout (0.51/0.46/0.49), official scorer verified, mean of 3 run(s) | |
| C | HistGradientBoosting | 0.1146 | 0.1256 | 0.4153 | TEST set (final, run once), trained on 80% train, thr tuned for utility on 20% train holdout (0.49/0.52/0.49), official scorer verified, mean of 3 run(s) | |
| A | LogisticRegression | 0.0797 | 0.1222 | 0.3426 | TEST set (final, run once), trained on 80% train, thr tuned for utility on 20% train holdout (0.59), official scorer verified, mean of 1 run(s) | |
| B | LogisticRegression | 0.0878 | 0.1204 | 0.3630 | TEST set (final, run once), trained on 80% train, thr tuned for utility on 20% train holdout (0.58), official scorer verified, mean of 1 run(s) | |
| C | LogisticRegression | 0.0971 | 0.1171 | 0.3837 | TEST set (final, run once), trained on 80% train, thr tuned for utility on 20% train holdout (0.54), official scorer verified, mean of 1 run(s) | |

Test AUROC (mean): HGB A 0.823 / B 0.834 / C 0.846; LR A 0.768 / B 0.791 / C 0.819. Random-guess PR-AUC on test = 0.018.
Test paired bootstrap (seed 42; utility 1000 resamples, PR-AUC 200):
LR  utility B-A +0.020 [-0.000, +0.041], C-A +0.041 [+0.011, +0.072], C-B +0.021 [+0.001, +0.041]; PR-AUC C-A +0.017 [+0.010, +0.028].
HGB utility B-A +0.018 [+0.001, +0.035], C-A +0.037 [+0.013, +0.062], C-B +0.019 [+0.000, +0.038]; PR-AUC C-A +0.013 [+0.001, +0.025].
Test utility 95% CI (seed 42): HGB C 0.412 [0.374, 0.448], HGB A 0.375 [0.336, 0.413]; LR C 0.384 [0.345, 0.421], LR A 0.343 [0.298, 0.383].
Test error analysis (C/HGB seed 42): lost to missed/late 0.321, false alarms 0.177, premature 0.091; septic alerted in useful window 85.5%, never alerted 10.5%; non-septic with >=1 false alarm 43.4%.
Per hospital (test, HGB seed 42, utility A/B/C): hosp A 0.411/0.418/0.431; hosp B 0.323/0.357/0.384.
