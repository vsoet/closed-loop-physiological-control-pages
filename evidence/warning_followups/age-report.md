# Separate thresholds for fresh and stale CGM

Synthetic warning replay only. No patient data, no dosing, and no change to the original failed advancement gate.
Fresh tapes: 27 virtual calibration days and 54 held-out virtual days. Early stops: 0.

## 30-minute held-out results

| Score | Policy | Loss regime | All lows caught | Blackout lows caught | False alerts/day | Median lead (minutes) |
|---|---|---|---:|---:|---:|---:|
| cgm_only | single | blackout_stress | 2/19 | 2/9 | 0.59 | 19.5 |
| cgm_only | single | ordinary | 0/19 | 0/0 | 0.26 | N/A |
| cgm_only | single | random_gap | 0/19 | 0/1 | 0.30 | N/A |
| cgm_only | age_split | blackout_stress | 1/19 | 1/9 | 0.93 | 30 |
| cgm_only | age_split | ordinary | 0/19 | 0/0 | 0.00 | N/A |
| cgm_only | age_split | random_gap | 0/19 | 0/1 | 0.11 | N/A |
| cgm_only | original_cutoff | blackout_stress | 2/19 | 1/9 | 1.30 | 16.5 |
| cgm_only | original_cutoff | ordinary | 1/19 | 0/0 | 0.87 | 12 |
| cgm_only | original_cutoff | random_gap | 1/19 | 0/1 | 0.91 | 12 |
| cgm_plus_delivery | single | blackout_stress | 2/19 | 2/9 | 0.56 | 18 |
| cgm_plus_delivery | single | ordinary | 0/19 | 0/0 | 0.24 | N/A |
| cgm_plus_delivery | single | random_gap | 0/19 | 0/1 | 0.28 | N/A |
| cgm_plus_delivery | age_split | blackout_stress | 1/19 | 1/9 | 0.76 | 18 |
| cgm_plus_delivery | age_split | ordinary | 0/19 | 0/0 | 0.24 | N/A |
| cgm_plus_delivery | age_split | random_gap | 0/19 | 0/1 | 0.28 | N/A |
| cgm_plus_delivery | original_cutoff | blackout_stress | 2/19 | 1/9 | 0.84 | 12 |
| cgm_plus_delivery | original_cutoff | ordinary | 1/19 | 0/0 | 0.43 | 6 |
| cgm_plus_delivery | original_cutoff | random_gap | 1/19 | 0/1 | 0.46 | 6 |
## Change in blackout recall: age split minus single cutoff

- cgm_only: -11.1 percentage points (95% exploratory profile bootstrap -30.0 to +0.0).
- cgm_plus_delivery: -11.1 percentage points (95% exploratory profile bootstrap -30.0 to +0.0).

The calibration cap is identical; the test rates are empirical and not forced equal. Very small age subgroup denominators do not support population conclusions. Full strata, decision rules, and per-profile data are in the JSON files. See docs/PACKET_AGE_WARNING.md for reproduction.
