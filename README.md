# C-qUR

## Unified Flagship Distribution: [Hopper Secure AI Suite (v0.5.3)](https://github.com/C-qUR/hopper-secure-ai-suite)
Nuclear-grade, zero-dependency local AI runtime unifying deterministic Python AST boundary enforcement, thermal KV-cache slot conditioning, MCP tool-schema stripping, cryptographic audit logging, and reverse-monitor proxying (`127.0.0.1:11435` -> `127.0.0.1:11434`) across **CUDA, ROCm, Metal, and CPU** backends.

### Nuclear-Grade Safety & Verified Telemetry (`15/15` CI-Verified Tests)
- **Multi-Agent Stress Showcase (`111 KB`, 50 turns, 12 MCP schemas):** **20.12x** faster latency (`4,944.0 ms` -> `245.7 ms`), **8.95x** prompt-token reduction (`3,938` -> `440` tokens), and **100% invariant recall** where unfiltered local inference overflows.
- **Tamper-Evident Audit & OOM Defense (`v0.5.3`):** Pre-allocation **1 MB payload circuit breaker** (`HTTP 413` with clean TCP half-close drain) and **SHA-256 hash-chained `audit.jsonl` ledger** (`verify_audit_chain`), validated across **1,000 mixed fuzz/OOM/AST requests on 25 concurrent workers** (`3,837.1 ms`, `0` socket aborts, `1000/1000` valid chain entries).
- **Adversarial AST, Recursion & Smuggling Defense:** Static Python AST walker + bounded parser achieving **10/10 (100%) exploit blocking** (`eval`, `exec`, `subprocess`, `ctypes`, split-word bypasses) with **0/10 (0%) false positives**, plus `HTTP 400` rejection on 2,500-level JSON recursion bombs, UTF-16 surrogates, and null-byte smuggling.
- **Single-Turn Conditioning & CPU Overhead:** **60.66x** wall-clock speedup (`3,736.4 ms` -> `61.6 ms`), **4.02x** token reduction (`193` -> `48` tokens), and `p50 = 47.6 us` (`p99 = 107.9 us`) pass-through CPU overhead.

### Direct Benchmarks & Verification Checks (Ordered by Impact)
- [Full Hardware & Systems Benchmarks (BENCHMARKS.md)](https://github.com/C-qUR/hopper-secure-ai-suite/blob/main/BENCHMARKS.md)
- [111 KB Multi-Agent Stress Showcase (showcase_benchmark.py -- 20.12x Speedup, 8.95x Token Drop, 100% Recall)](https://github.com/C-qUR/hopper-secure-ai-suite/blob/main/bin/showcase_benchmark.py)
- [1,000-Request Nuclear Soak & SHA-256 Chain (
uclear_soak.py -- 25 Workers, 0 Drops, 1000/1000 Valid)](https://github.com/C-qUR/hopper-secure-ai-suite/blob/main/bin/nuclear_soak.py)
- [Adversarial Chaos & Parser-Breaker Proof (chaos_probe.py -- 2,500-Level Recursion, Surrogate & Null-Byte Blocked)](https://github.com/C-qUR/hopper-secure-ai-suite/blob/main/bin/chaos_probe.py)
- [Latency Percentiles, Security Matrix & Concurrency (systems_benchmark.py -- 47.6 us p50, 10/10 AST Blocks)](https://github.com/C-qUR/hopper-secure-ai-suite/blob/main/bin/systems_benchmark.py)
- [15-Test Deterministic Verification Suite (erify_suite.ps1)](https://github.com/C-qUR/hopper-secure-ai-suite/blob/main/bin/verify_suite.ps1)

---

### Underlying Component Architecture
1. **Layer 3 Capstone -- [Hopper-Bandpass Pipeline](https://github.com/C-qUR/hopper-bandpass-pipeline) (`v0.5.3`):** Bidirectional reverse-monitor proxy, Python AST boundary gate, HTTP `413`/`502` circuit breakers, and SHA-256 hash-chained `audit.jsonl` ledger.
2. **Layer 2 Signal Conditioning -- [Thermal Bandpass Repeater](https://github.com/C-qUR/thermal-bandpass-repeater) (`v0.3.0`):** Zero-dependency thermal slot priority adapter (`54.5%` GPU prompt prefill reduction on `qwen2.5-coder:7b`).
3. **Layer 1 Static Invariants -- [Hopper Gate & Logic Gate Lab](https://github.com/C-qUR/hopper-gate):** Deterministic boundary enforcement rules and thermal graded-confidence routing model (`heat: u8`, `T1..T6`).
