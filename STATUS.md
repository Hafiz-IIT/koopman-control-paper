# Status

The manuscript source compiles in CI. Two synthetic prediction experiments are completed and documented:

1. **v0.1 pilot:** five scalar maps × ten fixed seeds × four methods, with in-domain, OOD, and 20-step rollout metrics.
2. **Supplementary state-range experiment:** three scalar maps × 30 fixed seeds × three methods, with noisy training targets and deterministic in-domain/OOD test targets; one-step RMSE only.

The supplementary experiment is archived in the companion lab's [CI run](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/51772152686). Both studies are synthetic scalar prediction evidence only. No physical-system validation, Koopman-invariance proof, control/MPC evaluation, submission, or peer-reviewed publication is claimed.
