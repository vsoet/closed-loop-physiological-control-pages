# Exploratory virtual three-arm study: results

Simglucose only. Not the preregistered advancement trial, clinical evidence, or dosing advice.

## Run accounting
| Arm | Profiles attempted | Virtual days scored / planned | Early stops |
|---|---:|---:|---:|
| Announced-meal reference | 30 | 420.000 / 420.0 | 0 |
| Event/delivery-aware MPC | 30 | 420.000 / 420.0 | 0 |
| Nominal MPC | 30 | 420.000 / 420.0 | 0 |

## Full-grid simulator glucose
Equal-profile means (%). CVGA cells below are counts per complete virtual day.
| Cohort | Arm | TIR | TBR <70 | TBR <54 | TAR | CV | CGM coverage | CVGA A or B-family | CVGA days |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| All | Announced-meal reference | 86.78 | 6.24 | 2.01 | 6.98 | 23.44 | 97.16 | 303 | 420 |
| All | Nominal MPC | 59.45 | 6.11 | 2.66 | 34.43 | 36.55 | 97.16 | 211 | 420 |
| All | Event/delivery-aware MPC | 59.23 | 5.17 | 2.27 | 35.61 | 35.81 | 97.16 | 229 | 420 |
| Adult | Announced-meal reference | 97.80 | 0.93 | 0.08 | 1.26 | 16.11 | 97.23 | 131 | 140 |
| Adult | Nominal MPC | 64.85 | 0.19 | 0.00 | 34.96 | 23.06 | 97.23 | 133 | 140 |
| Adult | Event/delivery-aware MPC | 63.08 | 0.01 | 0.00 | 36.90 | 22.67 | 97.23 | 139 | 140 |
| Adolescent | Announced-meal reference | 89.11 | 0.00 | 0.00 | 10.89 | 20.86 | 97.07 | 140 | 140 |
| Adolescent | Nominal MPC | 63.89 | 3.01 | 0.78 | 33.10 | 34.08 | 97.07 | 64 | 140 |
| Adolescent | Event/delivery-aware MPC | 64.21 | 1.68 | 0.28 | 34.11 | 32.87 | 97.07 | 73 | 140 |
| Child | Announced-meal reference | 73.42 | 17.79 | 5.94 | 8.80 | 33.35 | 97.18 | 32 | 140 |
| Child | Nominal MPC | 49.62 | 15.15 | 7.21 | 35.23 | 52.52 | 97.18 | 14 | 140 |
| Child | Event/delivery-aware MPC | 50.39 | 13.81 | 6.53 | 35.80 | 51.88 | 97.18 | 17 | 140 |

## Event/delivery-aware minus nominal: paired differences
Percentage points, 95% unadjusted profile-bootstrap intervals. Each arm scored on the common observable prefix for each profile.
| Cohort | Metric | Mean difference (95% interval) | Profiles |
|---|---|---:|---:|
| All | TIR 70–180 | -0.23 [-0.67, +0.23] | 30 |
| All | TBR <70 | -0.95 [-1.32, -0.60] | 30 |
| All | TBR <54 | -0.39 [-0.66, -0.17] | 30 |
| All | TAR >180 | +1.17 [+0.90, +1.46] | 30 |
| All | Glucose CV | -0.75 [-1.01, -0.50] | 30 |
| Adult | TIR 70–180 | -1.77 [-2.43, -0.94] | 10 |
| Adult | TBR <70 | -0.17 [-0.47, +0.03] | 10 |
| Adult | TBR <54 | +0.00 [+0.00, +0.00] | 10 |
| Adult | TAR >180 | +1.94 [+1.35, +2.52] | 10 |
| Adult | Glucose CV | -0.39 [-0.88, +0.03] | 10 |
| Adolescent | TIR 70–180 | +0.32 [-0.50, +1.23] | 10 |
| Adolescent | TBR <70 | -1.33 [-2.28, -0.43] | 10 |
| Adolescent | TBR <54 | -0.50 [-1.22, +0.00] | 10 |
| Adolescent | TAR >180 | +1.01 [+0.62, +1.44] | 10 |
| Adolescent | Glucose CV | -1.21 [-1.73, -0.73] | 10 |
| Child | TIR 70–180 | +0.77 [+0.06, +1.40] | 10 |
| Child | TBR <70 | -1.34 [-1.82, -0.88] | 10 |
| Child | TBR <54 | -0.67 [-1.09, -0.29] | 10 |
| Child | TAR >180 | +0.57 [+0.18, +1.05] | 10 |
| Child | Glucose CV | -0.64 [-1.04, -0.28] | 10 |

See results.json for all three paired contrasts, subgroup CGM and CVGA cells, worst ranges, individual profile metrics, and terminal status. See docs/EXPLORATORY_THREE_ARM.md for the protocol and limitations.
The previous delivery-aware warning gate remains failed. There is no clinical or pediatric benefit claim.
