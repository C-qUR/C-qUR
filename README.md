# C-qUR

**PyPI:** `pypi.org/project/cqur-lang` | **GitHub:** `https://github.com` | **License:** MIT

Deterministic, zero-dependency capability policy compilation and runtime governance for AI agents and Model Context Protocol (MCP) systems.

---

## 1. Flagship: `C-qUR/cqur-lang` (v0.9.7 -- Deterministic AI Firewall)

A **zero-dependency `.cqur` Capability Policy Language**, static invariant verifier (`H-01`--`H-05`), and multi-target compiler (**232.58 ns** C23 native / **47.15 us** MCP stdio proxy) that acts as a physical circuit breaker for AI agents.

* **Install & Zero-Trust Self-Verify in Seconds:**
  ```bash
  pip install cqur-lang
  cqurc verify      # Run 5/5 built-in deterministic invariant & emitter checks
  cqurc --redteam   # Launch 6 live adversarial attacks (path escape, smuggling, tamper) against the firewall
  cqurc --demo      # Run live allowed vs. blocked MCP path-escape & tool-denial demo
  cqurc --bench     # Benchmark IR lowering, MCP firewall latency, and native C23 on your CPU
  cqurc --auto-guard  # Wrap Claude Desktop, Cursor, or AnythingLLM MCP servers
  ```
* **Static Safety Proofs (`H-01`--`H-05`):** Default-deny capability tables, canonical root path confinement (`realpath` + `commonpath`), refractory caps, and `SHA-256` receipt attestation.
* **Enterprise Control Plane:** Signed fleet policy bundles (`HMAC-SHA256`), ticketed expiring break-glass elevation (`INC-*`), and centralized Fleet Compliance Console (`caleb@cqur.io`).

---

## 2. Repository Ecosystem

1. **`C-qUR/cqur-lang`** -- Open-core `.cqur` compiler, static verifier (`H-01`--`H-05`), C23/Blood/MCP codegen, MCP stdio firewall proxy, and built-in `cqurc verify` live on PyPI (`49/49` tests).
2. **`C-qUR/cqur-enterprise`** *(Private Commercial)* -- Signed fleet policy bundles, ticketed break-glass elevation, and SQLite Fleet Compliance Console.
3. **`C-qUR/hopper-secure-ai-suite`** -- Thermal membrane and AST reference monitor research suite.

---

## Authorship & Citation

The C-qUR Principle and `cqur-lang` are originated by **Caleb Hornback** (`C-qUR` / ORCID: `0009-0006-7374-5540`). For enterprise pilots, security audits, or licensing, contact `caleb@cqur.io`.
