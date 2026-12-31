# C-qUR

## Research & Implementation: [Hopper Gate & Logic Gate Lab](https://github.com/C-qUR/hopper-gate)
Downstream verification harness, boundary-enforced architectural pattern set (`H1–H10`), and thermal graded-confidence model (`heat: u8`, `T1–T6`) built on the Blood programming language (`0.0.25–0.28`).

### Implemented Architecture & Iterations
- **Boundary Enforcement (`H1–H10`):** Deterministic structural invariants and static boundary checks across `.blood`, `.ps1`, and `.py` artifacts.
- **Thermal Priority Routing (`T1–T6`):** Graded-confidence routing model (`heat: u8`) governing verification state transitions and promotion thresholds.
- **Automated Verification Pipeline:** End-to-end parsing (`parse-all.ps1`), evaluation scoring (`eval-score.ps1`), dry-run promotion (`auto-promote.ps1`), and zero-binary GitHub Actions CI (`verify.yml`).