# Koopman-Lifted Prediction of Scalar Nonlinear Dynamics

**Status: research manuscript in preparation; not submitted or published.**

This repository contains the manuscript and protocols for two reproducible synthetic scalar prediction experiments: a five-map, ten-seed EDMD pilot with one-step/OOD/20-step rollout metrics, and a separate three-map, 30-seed state-range experiment with noisy training targets and one-step evaluation.

## Files
- `paper/main.tex` — manuscript source and results
- `paper/EXPERIMENT_PROTOCOL.md` — executed v0.1 and supplementary protocols
- `paper/claims.md` — claim ledger and evidence boundaries
- `paper/reproducibility.md` — exact companion experiment commands
- `results/manifest.json` — result status, code revision, and workflow provenance

## Build
Requires LaTeX with geometry, AMS math, booktabs, hyperref, and microtype packages.

    make pdf
    make clean

## Evidence boundary
Both completed studies use synthetic scalar maps. The supplementary experiment's 30 seeds quantify variation across the declared synthetic training procedure, not external-validity uncertainty. Neither experiment establishes an invariant Koopman subspace, physical-system validity, safety, or control/MPC performance.

Companion code and archived outputs: [koopman-control-lab](https://github.com/Hafiz-IIT/koopman-control-lab). The supplementary experiment artifact is attached to [CI run 51772152686](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/51772152686); the v0.1 pilot artifact is attached to [CI run 43946042060](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/43946042060).
