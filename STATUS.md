# Status

The manuscript source compiles in CI. Three synthetic scalar prediction experiments are completed and documented:

1. **v0.1 pilot:** five scalar maps × ten fixed seeds × four methods, with in-domain, OOD, and 20-step rollout metrics.
2. **Supplementary state-range experiment:** three scalar maps × 30 fixed seeds × three methods, noisy training targets and deterministic in-domain/OOD test targets; one-step RMSE only.
3. **Supplementary regime-shift rollout experiment:** one piecewise scalar map × 30 seeds × 300 in-domain and 300 disjoint-support OOD initial states per seed; persistence, affine and degree-three EDMD compared at horizons 1/5/10/20.

On the third experiment's OOD split, affine EDMD is best at horizons 5–20. At horizon 20, mean RMSE is 0.3584 (affine), 0.5665 (degree 3) and 0.6383 (persistence). The paired degree-three-minus-affine difference is +0.2082 (95% Student-t interval [0.1326, 0.2838] across seeds). See [CI run 52156850538](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/52156850538).

All three studies are synthetic scalar prediction evidence only. No physical-system validation, Koopman-invariance proof, control/MPC evaluation, submission, or peer-reviewed publication is claimed.
