# Research roadmap

## Original research ambition

The intended research direction is to use finite-dimensional Koopman-inspired lifted representations to make nonlinear dynamical systems more amenable to linear prediction and, eventually, control. The longer-term target is data-driven modeling and predictive control for more complex systems, potentially including robotic or agent-like dynamics—not only the current scalar synthetic benchmark.

## Research sequence

1. Formalize the approximation method, operator conventions and assumptions.
2. Extend data-driven identification beyond the current scalar polynomial pilot.
3. Evaluate on public, measured and higher-dimensional dynamical datasets with transparent train/validation/test splits.
4. Study dictionary selection, regularization, sample complexity, noise sensitivity, out-of-distribution coverage and uncertainty.
5. Compare against stronger nonlinear and system-identification baselines.
6. Investigate closed-loop control and MPC utility, including constraint handling and failure cases.
7. Evaluate robustness and stability conditions rather than inferring them from prediction error.
8. Draft evidence-backed results only after each extension is implemented and reproducible.

## Current evidence boundary

The completed v0.1 study is a scalar synthetic prediction pilot. It does not establish Koopman invariance, physical-system validity, high-dimensional generalization, closed-loop control utility or stability. The research ambition remains the broader path described above; these are future milestones, not current results.
