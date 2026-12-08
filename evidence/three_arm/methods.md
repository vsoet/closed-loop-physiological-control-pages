# Three-arm simglucose comparison (exploratory)

**Research simulation only.** No human records, physical devices, dosing recommendations, clinical efficacy or evidence of readiness. This is a separate post-gate characterization requested after the delivery-aware warning gate failed. It does not pass, replace, retune, or erase that gate. The originally proposed confirmatory physiological trial remains blocked.

## Controllers and pairing

- **Announced reference:** upstream simglucose 0.2.11 basal–bolus policy with privileged, current-interval meal size and last available observed CGM. The two unannounced policies do not receive meal truth. This is an information-rich reference, not a mathematical upper bound on performance.
- **Nominal MPC fixture:** native C++17/Eigen seven-state Kalman bank, with no delivered-input feature in the prediction model, and point forecast control.
- **Event/delivery-aware MPC fixture:** same bank with historical delivered virtual output relative to baseline as input. An innovation-triggered decay statistic adds a prospective disturbance correction, while a one-sided uncertainty reserve can veto an increment. This is a package comparison: the three changes cannot be individually credited from these arms. The decay statistic is not a calibrated Hawkes intensity or an identified meal process. Neither arm uses age-group–fitted physiological coefficients. Body mass is fixed virtual metadata. Neither uses human data.

Both unannounced arms use the same scalar, move-blocked QP, baseline, shared native veto/ceiling and low latch. At each 3-minute event, predicted glucose at 15/30/60/90 min is affine in one increment held for 15 simulated minutes and then returned to baseline. The QP minimizes the sum of squared deviations from the common simulated prediction target plus a strictly positive ridge term, clipped to nonnegative proposals. The shared shield enforces its one-step maximum and modeled exposure ceiling and refuses extra output on stale sensors, invalid/unconfirmed input, or the low latch. Baseline remains under stale veto but the common low latch can suspend it. Only the first interval is executed; the next prediction uses realized simulator output in the aware arm. This is not the prior dimensionless 48-variable solver, nor a verification of all combinations of the HAZ-01–06 fault suite on this plant. The fixture implements no external interfaces.

Each arm is attempted on all 30 built-in profiles, 14 days each. Per subject, all arms share the same meal tape, seeded exogenous sensor-noise sequence and packet mask; counterfactual sensor values may differ because the plant does. At 3-minute grid points apply 2% random loss and four fixed 45-minute lunch blackouts across the 14 days. Upstream sensor updates stay on the fixed simulator grid; missing marks make assimilation irregular. Observations, not the fault schedule, are given to the controller. No additional drift, occlusion, sensitivity changes or induced solver failures in this comparison. No fitting or post-result threshold adjustment. Full schedule lives under configs/.

## Endpoints and failure handling

Main score uses every completed grid interval's simulator subcutaneous-glucose value averaged in the upstream environment, including during hidden CGM. Separately report received CGM endpoints and coverage. Range partitions follow the [2019 international CGM consensus definitions](https://pmc.ncbi.nlm.nih.gov/articles/PMC6973648/); these simulator outcomes are not clinical assessments. A paired sensitivity truncates every arm to the shortest observed run for that profile, never imputing post-termination values. Retain and report any simulator terminal tick and planned/observed days. The aggregate is an equal-profile mean, not a pooled fraction of observations. Percentile intervals resample complete virtual profiles within age stratum (10,000 draws, fixed seed); intervals are exploratory, unadjusted, and not probabilities of clinical benefit or evidence of a pediatric population effect.

Daily CVGA follows [Magni et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC2769756/) with each full grid day contributing one point: min/max on simulator subcutaneous glucose; 2.5th/97.5th percentile on recorded noisy CGM (at least half a day of packets required, no imputation). Cells are assigned directly by the paper's raw threshold rules, equivalent to applying the monotone display transforms; boundary ties go in the less extreme cell. Counts are descriptive, not treating 14 days within a profile as independent. No grid result is a safety claim.

## Reproduction

With Python 3.12, a C++17 compiler and Eigen 3.4 headers installed:
```bash
python -m pip install -r requirements-sim.txt
export EIGEN_INCLUDE=/path/to/eigen3
export MPLCONFIGDIR=/tmp/clpc-mpl
mkdir -p "$MPLCONFIGDIR"
bash scripts/run_exploratory_three_arm.sh --output results/reproduction --workers 8
```
Run the six focused checks with the resulting extension on the module path:
```bash
PYTHONPATH="${CLPC_EXPLORE_BUILD:-/tmp/clpc-explore-build}:${PYTHONPATH:-}" \
  python -m unittest discover -s tests -p test_exploratory_cohort.py
python research/audit_exploratory_three_arm.py results/reproduction
```
