# Claims Ledger

| Claim | Status | Boundary |
|---|---|---|
| A scalar polynomial observable dictionary and EDMD-style fit are implemented | Demonstrated | Finite-dimensional empirical approximation only |
| The v0.1 runner is deterministic across repeated executions | Demonstrated | Five declared synthetic maps and fixed seeds |
| Degree-3 lifting improves one-step prediction on the selected smooth synthetic maps | Supported in v0.1 pilot | Not a generalization claim beyond these maps |
| Higher dictionary degree always improves OOD or long-horizon prediction | Rejected | Tanh OOD and piecewise long-horizon results are counterexamples |
| The fitted model spans an invariant Koopman subspace | Not claimed | No invariance proof |
| The method improves control or MPC performance | Not established | No controller or closed-loop evaluation |
| A separate 30-seed state-range experiment compares affine and degree-3 EDMD on linear, quadratic and cubic scalar maps | Reproduced synthetic result | One-step prediction only; no real-world OOD claim |
| The method is validated on physical or high-dimensional agent systems | Not established | Scalar synthetic data only |
| Peer-reviewed publication or arXiv submission | No | Manuscript remains in preparation |
| Affine EDMD outperforms degree-three EDMD at horizons 5–20 on the declared disjoint-support regime-shift experiment | Reproduced synthetic result | One map and one fixed state-support shift; not a general OOD or control claim |
| Degree-three EDMD has lower OOD horizon-20 RMSE than persistence on the regime-shift experiment | Not statistically established | Paired 95% interval includes zero |
