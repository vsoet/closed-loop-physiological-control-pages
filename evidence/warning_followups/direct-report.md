# Direct low-event prediction: virtual experiment

Exploratory in-silico results. No patient data, dosing, external device, or warning-system validation. The original advancement gate is unchanged.
Observed virtual days: fit 36.00, calibration 27.00, held-out 54.00. Terminal runs: 0.

## Primary horizon: 30 minutes

| Packet mask | Model | Lows caught | Lows caught during blackout | False alerts / day | Median lead, min |
|---|---|---:|---:|---:|---:|
| blackout_stress | CGM-only event model | 5/20 | 4/14 | 1.23 | 9 |
| blackout_stress | CGM + delivery event model | 4/20 | 3/14 | 0.86 | 7.5 |
| blackout_stress | CGM trend | 2/20 | 0/14 | 0.48 | 13.5 |
| ordinary | CGM-only event model | 5/20 | 0/0 | 0.56 | 9 |
| ordinary | CGM + delivery event model | 4/20 | 0/0 | 0.33 | 7.5 |
| ordinary | CGM trend | 6/20 | 0/0 | 0.71 | 15 |
| random_gap | CGM-only event model | 5/20 | 0/0 | 0.58 | 9 |
| random_gap | CGM + delivery event model | 4/20 | 0/0 | 0.35 | 7.5 |
| random_gap | CGM trend | 6/20 | 0/0 | 0.71 | 15 |

## Held-out blackout stress by age

| Group | CGM-only | CGM + delivery | Trend |
|---|---:|---:|---:|
| Adult | 1/2 | 1/2 | 0/2 |
| Adolescent | 0/0 | 0/0 | 0/0 |
| Child | 3/12 | 2/12 | 0/12 |

Paired blackout recall difference (delivery minus CGM-only): -7.1 pp (exploratory profile-bootstrap 95% interval -33.3 to +0.0 pp).

## Secondary horizons

| Horizon | CGM-only catches in stress gaps | CGM + delivery | Trend |
|---|---:|---:|---:|
| 15 min | 1/13 | 1/13 | 0/13 |
| 45 min | 2/19 | 0/19 | 0/19 |

The cap was applied to calibration separately for each mode, not forced equal on held-out data. An imposed stress gap cannot establish expected field performance. None of these new modes retests the original gate on its frozen sample. See methods for label definitions, denominators and reproduction.
