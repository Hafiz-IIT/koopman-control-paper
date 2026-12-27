# Koopman-Lifted Prediction of Scalar Nonlinear Dynamics

**Status: research manuscript in preparation; not submitted or published.**

This repository contains the manuscript and protocols for three reproducible synthetic scalar prediction studies: a five-map, ten-seed EDMD pilot; a three-map, 30-seed one-step state-range experiment; and a 30-seed disjoint-support long-horizon regime-shift experiment.

## Files
- `paper/main.tex` — manuscript source and results
- `paper/EXPERIMENT_PROTOCOL.md` — executed protocols and limitations
- `paper/claims.md` — claim ledger and evidence boundaries
- `paper/reproducibility.md` — companion experiment commands
- `results/manifest.json` — result status, code revision, and workflow provenance

## Key third-study result

On disjoint-support OOD initial states for the declared piecewise regime-shift map, affine EDMD had the lowest RMSE at horizons 5, 10 and 20. At horizon 20, RMSE was 0.3584 for affine EDMD, 0.5665 for degree-three EDMD, and 0.6383 for persistence. The paired degree-three-minus-affine difference was +0.2082 (95% Student-t interval [0.1326, 0.2838] across seeds). [Archived CI run](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/52156850538).

## Build
Requires LaTeX with geometry, AMS math, booktabs, hyperref, and microtype packages.

    make pdf
    make clean

## Evidence boundary
All three completed studies use synthetic scalar maps. The supplementary experiments quantify variation across their declared sampling procedures, not external-validity uncertainty. Neither experiment establishes an invariant Koopman subspace, physical-system validity, safety, or control/MPC performance.

Companion code and archived outputs: [koopman-control-lab](https://github.com/Hafiz-IIT/koopman-control-lab). The third-study artifact is attached to [CI run 52156850538](https://github.com/Hafiz-IIT/koopman-control-lab/actions/runs/52156850538).
