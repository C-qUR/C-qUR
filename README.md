# C-qUR

[![C-qUR](https://github.com/C-qUR/C-qUR/actions/workflows/verify.yml/badge.svg)](https://github.com/C-qUR/C-qUR/actions/workflows/verify.yml) [![hopper-secure-ai-suite](https://github.com/C-qUR/hopper-secure-ai-suite/actions/workflows/verify.yml/badge.svg)](https://github.com/C-qUR/hopper-secure-ai-suite/actions/workflows/verify.yml) [![hopper-bandpass-pipeline](https://github.com/C-qUR/hopper-bandpass-pipeline/actions/workflows/verify.yml/badge.svg)](https://github.com/C-qUR/hopper-bandpass-pipeline/actions/workflows/verify.yml) [![hopper-gate](https://github.com/C-qUR/hopper-gate/actions/workflows/verify.yml/badge.svg)](https://github.com/C-qUR/hopper-gate/actions/workflows/verify.yml)

**Deterministic, zero-dependency security and thermal signal-conditioning infrastructure for local AI and Model Context Protocol (MCP) systems.**

---

## 1. Flagship: [Hopper Secure AI Suite (v2.0.0 -- Blood Membrane Architecture)](https://github.com/C-qUR/hopper-secure-ai-suite)

A **`~17.5 us`**, pure-stdlib (`0` external dependencies) **Universal MCP Thermal Membrane** and bilateral AST Reference Monitor governed by one physical law (`0 <= temperature <= floor(value * 3)`):
* **Universal Zero-Config MCP Sheath:** Classifies *any* current or unseen MCP server tool (Hopper Gate, Blender, Filesystem, Unreal, CAD, SQL) into 4 capability bands (`0` Read -> `1` Verify -> `2` Mutate -> `3` Exec/Delete) and caps active schemas via prompt-resonance ranking (`MAX_ACTIVE_TOOLS = 12`) to protect 16 GB consumer GPU KV-caches.
* **Zero-Blacklist AST Structural Passband:** Enforces a default-closed `PURE_MODULES` (`temp=1`) and `PURE_DUNDERS` (`temp=0`) passband; unlisted modules (`pty`, `urllib`, `os`), reflection dunders (`__class__`, `__base__`), and stack-frame escapes (`gi_frame`, `f_builtins`) hit `temp=4` (unreachable) at both Hop-0 and Hop-1.
* **Stateless Refractory Anti-Loop & `O(1)` Compiler Rollback:** Fired tool slots cool out (`heat: 85 -> 15`) with marginal value decay (`val / (1 + calls)`), while writes execute inside `gate.Cell` + `gate.Journal` with automatic **`O(1)` rollback** on failed `.blood` compiler gates.

---

## 2. Six-Element Adversarial & Concurrency Scorecard (`35/35` CI-Verified Unit Tests)

| Stress Medium | Measured Telemetry | Guarantee |
| :--- | :--- | :--- |
| **Fire (`doomsday_gauntlet.py`)** | **`2,500` concurrent reqs (`50` threads) @ `200.2 req/s`, `0` drops** + power-loss `audit.jsonl` self-heal | High-load concurrency stability and crash-proof startup recovery |
| **Wind (`elemental_gauntlet.py`)** | **`500` property-fuzzed AST/Unicode/MCP mutations -> `0` crashes, `0` policy leaks** | Total input resilience under randomized mutation entropy |
| **Void (`elemental_gauntlet.py`)** | **`4/4` Byzantine upstream LLM escapes blocked at Hop-1 (`HTTP 422`)** | Zero trust in upstream model responses or tool arguments |
| **Ice (`elemental_gauntlet.py`)** | **`25` commit/`O(1)`-rollback fault cycles + `100x` bit-identical SHA-256 handoff seals** | Atomic disk integrity and deterministic bus serialization |
| **Earth & Water (`chaos_probe.py`)** | **Mid-body TCP hangup recovery + 2,500-deep JSON bomb & UTF-16 surrogate blocks (`HTTP 400`)** | Wire-level socket and parser boundary enforcement |

---

## 3. Repository Ecosystem (Ordered by System Impact)

1. **[hopper-secure-ai-suite](https://github.com/C-qUR/hopper-secure-ai-suite)** -- Unified production distribution (`35/35` tests): Universal MCP Thermal Membrane (`proxy.py`), transactional MCP bridge (`mcp_bridge.py`), `gate.Cell`/`Journal`, and 6-Element adversarial gauntlets.
2. **[hopper-bandpass-pipeline](https://github.com/C-qUR/hopper-bandpass-pipeline)** -- Standalone sub-20us thermal KV-cache bandpass repeater and bilateral wire reference monitor (`35/35` tests).
3. **[hopper-gate](https://github.com/C-qUR/hopper-gate)** -- Deterministic phase-gated execution contracts (`package.blood`, `core_cell.blood`, `INTERFACES.md`) and H1/H10 static boundary verification lab.

---

## Authorship & Citation: The C-qUR Principle

**The C-qUR Principle (Thermal Capability Invariant)** -- originated by **Caleb Hornbeck (`C-qUR`)** ([ORCID: 0009-0006-7374-5540](https://orcid.org/0009-0006-7374-5540), 2026) -- states that no probabilistic AI context slot, tool schema, or code AST node may execute at a structural temperature exceeding its justified value floor (`0 <= temperature <= floor(value * 3)`), and fired capabilities must undergo refractory decay to prevent cyclic agent loops. Use GitHub's **Cite this repository** button (`CITATION.cff`) for attribution.
