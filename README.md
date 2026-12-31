# C-qUR

## Unified Flagship Distribution: [Hopper Secure AI Suite (v0.4.2)](https://github.com/C-qUR/hopper-secure-ai-suite)
Self-contained, zero-dependency local AI runtime unifying deterministic AST boundary enforcement, thermal KV-cache slot conditioning, MCP tool-schema stripping, and reverse-monitor proxying (`127.0.0.1:11435` -> `127.0.0.1:11434`) into one shippable package across **CUDA, ROCm, Metal, and CPU** backends.

- **Multi-Agent Stress Showcase (`111 KB`, 50 turns, 12 MCP schemas):** **8.95x** prompt-token reduction (`3,938` -> `440` tokens), **2.46x** faster latency, and **100% invariant recall** where unfiltered local inference overflows.
- **Single-Turn MCP & Filler Conditioning:** **4.02x** prompt-token reduction (`193` -> `48` tokens) and **60.66x** wall-clock speedup (`3,736.4 ms` -> `61.6 ms`).
- **Systems Overhead & Concurrency:** `p50 = 47.6 us` / `p99 = 107.2 us` CPU overhead, `10/10` adversarial AST blocks (`0%` false positives), and `340.5 req/s` under 20-worker concurrency (`12/12` CI-verified tests).

---

### Underlying Component Architecture
1. **Layer 3 Capstone -- [Hopper-Bandpass Pipeline](https://github.com/C-qUR/hopper-bandpass-pipeline) (`v0.4.2`):** Bidirectional reverse-monitor proxy, Python AST boundary gate, HTTP `502` circuit breaker, and thread-safe `audit.jsonl` verdict ledger.
2. **Layer 2 Signal Conditioning -- [Thermal Bandpass Repeater](https://github.com/C-qUR/thermal-bandpass-repeater) (`v0.3.0`):** Zero-dependency thermal slot priority adapter (`54.5%` GPU prompt prefill reduction on `qwen2.5-coder:7b`).
3. **Layer 1 Static Invariants -- [Hopper Gate & Logic Gate Lab](https://github.com/C-qUR/hopper-gate):** Deterministic boundary enforcement rules and thermal graded-confidence routing model (`heat: u8`, `T1..T6`).
