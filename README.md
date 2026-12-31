# C-qUR

## Capstone Architecture: [Hopper-Bandpass Pipeline](
https://github.com/C-qUR
/hopper-bandpass-pipeline) (`v0.4.0`)
Deterministic firewall, signal filter, and bidirectional reverse-monitor proxy (`127.0.0.1:11435` -> `127.0.0.1:11434`) uniting both foundational layers below into a live local AI enforcement pipeline.
- **Bidirectional Guardrails & Python AST Gate:** Enforces Hop-0 prompt conditioning, canonical SHA-256 handoff sealing (`X-Handoff-Seal`), and post-inference AST inspection (`HTTP 400` / `HTTP 422` boundary rejection).
- **Resilience & Audit Ledger:** HTTP `502` circuit breaker for offline upstreams, thread-safe telemetry (`threading.Lock`), append-only `audit.jsonl` verdict logging, and `10/10` CI-verified tests.

### Foundation Layer 2: [Thermal Bandpass Repeater](
https://github.com/C-qUR
/thermal-bandpass-repeater) (`v0.3.0`)
Zero-dependency Python standard-library Hop-0 thermal bandpass bus adapter preventing multi-agent context rot and token bloat (`54.5%` GPU prompt prefill latency reduction on `qwen2.5-coder:7b`).

### Foundation Layer 1: [Hopper Gate & Logic Gate Lab](
https://github.com/C-qUR
/hopper-gate)
Downstream verification harness, boundary-enforced architectural pattern set (`H1-H10`), and thermal graded-confidence routing model (`heat: u8`, `T1-T6`) built on the Blood programming language (`0.0.25-0.28`).
