# C-qUR

## Research & Implementation: [Hopper Gate & Logic Gate Lab](https://github.com/C-qUR/hopper-gate)
Downstream verification harness, boundary-enforced architectural pattern set (`H1–H10`), and thermal graded-confidence model (`heat: u8`, `T1–T6`) built on the [Blood](https://github.com/anomalyco/blood) programming language (`0.0.25–0.28`).

### Implemented Architecture & Iterations
- **Boundary Enforcement (`H1–H10`):** Deterministic structural invariants, `u32` opaque handle isolation (`lab/live/ledger.blood`), and static boundary checks across `.blood`, `.ps1`, and `.py` artifacts ([Spec](https://github.com/C-qUR/hopper-gate/blob/main/docs/HOPPER_GATE_RULES.md)).
- **Thermal Priority Routing (`T1–T6`):** Graded-confidence routing model (`heat: u8`) governing verification state transitions, decay rules, and promotion thresholds ([Spec](https://github.com/C-qUR/hopper-gate/blob/main/docs/THERMAL_PRIORITY.md)).
- **Deterministic Lab & Promotion Pipeline:** Reproducible AST/syntax parsing (`lab/parse-all.ps1`), frozen-rubric evaluation scoring (`lab/eval-score.ps1`), dry-run staging promotion (`lab/auto-promote.ps1`), and zero-binary GitHub Actions CI (`verify.yml`).

## Upstream Signal Conditioning: [Thermal Bandpass Repeater](http://github.com/C-qUR/thermal-bandpass-repeater)
Zero-dependency Python standard-library Hop-0 thermal bandpass bus adapter preventing multi-agent context rot and token bloat.

- **Multi-Stage Bandpass Routing:** SHA-256 root specification lock (`AnchorDriftError`), conversational noise stripping, pre-GPU boundary leak rejection (`BoundaryLeakError`), and O(1) constant bus token footprint.
- **Verified Hardware Benchmarks (`qwen2.5-coder:7b`):** `54.5%` GPU prompt prefill latency reduction (`154.58 ms` -> `70.40 ms` across 5 hops) with `132.80 us` total CPU overhead on Ryzen 7 9850X3D + RX 9070 XT.

## Unified Two-Stage Proxy: [Hopper-Bandpass Pipeline](http://github.com/C-qUR/hopper-bandpass-pipeline)
Drop-in local inference proxy (`127.0.0.1:11435` -> `127.0.0.1:11434`) combining Hop-0 thermal bandpass conditioning with SHA-256 cryptographic handoff sealing and post-inference boundary verification.

- **Live End-to-End Telemetry:** `19.5 us` Hop-0 conditioning latency, canonical SHA-256 handoff seal (`X-Handoff-Seal`), and instant `HTTP 400` pre-GPU rejection (`0` GPU tokens wasted) on boundary leaks.
