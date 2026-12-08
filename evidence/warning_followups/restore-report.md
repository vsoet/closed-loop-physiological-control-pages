# Restoring masked CGM: frozen-model stress replay

Synthetic research only; no dosing, treatment or device. Masks were imposed offline, then only their observations were restored. The original independent 2% packet loss remained.
Same 9 held-out virtual profiles and 54 virtual days. No refit or threshold change; no future values, reference glucose or event labels entered the model. The same original blackout windows define eligibility and credit in both conditions.

## Primary 30-minute horizon: dense blackout stress

| Model | Alerts in original gap windows, masked → restored | Net event changes | False alerts/day, masked → restored | Average precision, masked → restored |
|---|---:|---:|---:|---:|
| CGM-only event | 4 → 4 of 14 | +3 / −3 | 1.23 → 0.56 | 0.030 → 0.088 |
| CGM + delivery event | 3 → 3 of 14 | +3 / −3 | 0.86 → 0.33 | 0.031 → 0.091 |
| Trend | 0 → 3 of 14 | +3 / −0 | 0.48 → 0.71 | 0.039 → 0.106 |

Average precision is over matched decision ticks (not independent episodes). A difference between ranking and alert recall does not prove which threshold would work prospectively. Event differences, lead times, false alerts and uncertainty for 15, 30 and 45 minutes are in results.json. The trial did not advance the original warning gate.

## Reproduce

Use Python 3.12, dependencies in requirements-sim.txt and Eigen 3.4. From the ZIP root:

```bash
python -m pip install -r requirements-sim.txt
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 EIGEN_INCLUDE=/path/to/eigen3
g++ -std=c++17 -O2 -ffp-contract=off -DEIGEN_STACK_ALLOCATION_LIMIT=1048576 -Icpp/include -I"$EIGEN_INCLUDE" cpp/tools/delivery_filter.cpp -o /tmp/direct-low-filter
python -m research.restore_low_event --experiment results/direct_low_event --binary /tmp/direct-low-filter --output results/reproduction_restore
cmp results/reproduction_restore/results.json results/restore_low_event/results.json
```
