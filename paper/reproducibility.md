# Reproducibility

The canonical implementation and experiment runners are maintained in the companion repository:

https://github.com/Hafiz-IIT/koopman-control-lab

From a clone of that repository:

```bash
python -m unittest discover -s tests -v
python demo.py
python experiment.py
python run_synthetic_experiment.py
```

The v0.1 runner writes:
- `results/koopman_scalar_per_seed.csv`
- `results/koopman_scalar_summary.csv`

The supplementary runner writes `results/synthetic_edmd_experiment.json`.

## v0.1 five-map pilot

The v0.1 experiment used ten fixed seeds, five deterministic scalar maps, 600 training transitions, 300 in-domain and 300 OOD test transitions per seed, 100 rollout initial states, a fixed ridge coefficient of `1e-8`, separate train/test/OOD seed streams, and 20-step rollouts. The exact configuration and output SHA-256 hashes are recorded in the companion lab result manifest. Archived artifact: [CI run 43946042060](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/43946042060).

## Supplementary three-map, 30-seed experiment

The separate runner `run_synthetic_experiment.py` uses seeds 0–29, three deterministic maps (linear, quadratic, cubic), 120 training transitions per seed, 300 in-domain and 300 OOD test transitions per seed, training-target Gaussian noise with standard deviation 0.01, deterministic test targets, and ridge `1e-5`. Training states are sampled from `[-1,1]`; OOD states are sampled from `[-1.5,-1] ∪ [1,1.5]`. It compares persistence, affine degree-one EDMD, and degree-three polynomial EDMD using one-step RMSE. It does not evaluate rollout or control. The output JSON contains per-seed rows and mean/sample-standard-deviation summaries. Archived artifact: [CI run 51772152686](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/51772152686).

The two experiments use different maps, sample sizes, noise settings, and ridge values. Their results must not be pooled. Seed variation is not external-validity uncertainty. Neither study establishes physical-system validity, Koopman invariance, or control utility.


## Supplementary disjoint-support long-horizon regime-shift experiment

Run from the companion laboratory:

```bash
python run_regime_shift_ood_rollout.py
```

This writes `results/regime_shift_disjoint_ood_rollout.json`. The experiment uses 30 seeds, 120 training transitions per seed, 300 in-domain and 300 disjoint-support OOD initial states per seed, and horizons 1/5/10/20. It compares persistence, affine degree-one EDMD and degree-three EDMD on one piecewise regime-shift map. Archived artifact: [CI run 52156850538](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/52156850538).

At OOD horizon 20, affine EDMD mean RMSE was 0.3584, degree-three EDMD 0.5665, and persistence 0.6383. The paired degree-three-minus-affine difference was +0.2082 (95% Student-t interval [0.1326, 0.2838] across seeds). The polynomial-minus-persistence difference was -0.0718 (95% interval [-0.1467, 0.0031]), including zero. These are synthetic scalar results for the declared map and state support.
