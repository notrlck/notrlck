# notrlck

Empirical AI-assisted systems & agent orchestration. I route work across models where it pays off, measure the result with repeatable harnesses, and ship the glue that makes agent workflows dependable.

**Stack:** Python 3 · TypeScript · Rust · GitHub Actions · JSON-RPC / MCP

## Core Focus

- **Multi-model agent routing & token-caching workflows** — Send clear, low-risk tasks to fast models and reserve deep-reasoning models for ambiguity, architecture, and review, while keeping stable prompt prefixes cache-friendly.
- **Automated benchmarking & regression-gate harnesses** — Turn noisy performance measurements into explicit `PASS` / `HOLD` / `FAIL` verdicts with shared thresholds, reproducible runs, and CI-ready exit codes.
- **Systems & runtime tooling** — Build small, inspectable tools around execution, handoffs, and evidence capture so automation stays observable and reversible.

## Featured Systems

| Repo | What It Solves | Stack |
| --- | --- | --- |
| [pulse-guardrail](https://github.com/notrlck/pulse-guardrail) | Separates harmless noise (`HOLD`) from real performance regressions (`FAIL`) using configurable latency and throughput thresholds. | Python 3 (stdlib only), JSON config, GitHub Actions |
| [prompt-eval-mini](https://github.com/notrlck/prompt-eval-mini) | Versioned prompt and model regression suite with deterministic JSON key/type, forbidden-string, and length-budget checks. | Python 3 (stdlib only), JSONL, GitHub Actions |
| [git-pii-guard](https://github.com/notrlck/git-pii-guard) | Pre-push privacy and local-path scrubber for staged diffs or directory trees, catching drive paths, emails, PDB paths, and API tokens. | Python 3 (stdlib only), Git hooks, unittest, GitHub Actions |
| [harness-bench](https://github.com/notrlck/harness-bench) | Clean-room side-by-side coding-agent benchmark reporting pass rate with confidence intervals, latency, token usage, tokens per pass, retries, and paired significance tests across tiers. | Python 3 (stdlib only), JSON/JSONL, GitHub Actions |
| [llm-cost-ledger](https://github.com/notrlck/llm-cost-ledger) | Token-usage and spend ledger for LLM workflows: per-tier/model cost, cache hit rate, savings, budget `HOLD`/`FAIL` gates, and cache-bust detection. | Python 3 (stdlib only), JSONL, GitHub Actions |
| [mcp-tool-server](https://github.com/notrlck/mcp-tool-server) | Zero-dependency TypeScript MCP server over stdio exposing PII scanning, `PASS`/`HOLD`/`FAIL` metric gates, and offline token estimates as JSON-RPC tools. | TypeScript, Node.js (stdlib only), JSON-RPC 2.0 / MCP, node:test |
| [pulse-runner](https://github.com/notrlck/pulse-runner) | Stdlib-only Rust benchmark runner that executes a target command repeatedly, computes latency percentiles and spread, and emits metrics for `pulse-guardrail`. | Rust (std only), JSON, GitHub Actions |

**Archived / reference pattern:** [cowork-router](https://github.com/notrlck/cowork-router) is retained as an architectural reference artifact for routing and caching boundaries; modern agent harnesses (such as T3 Code) now subsume manual handoff documents.

## Engineering Principles

- **Empirical verification** — Claims require evidence: run the check, capture the output, and report what actually happened.
- **Explicit `PASS` / `HOLD` / `FAIL` gates** — Prefer deterministic verdicts over ad-hoc judgment; treat borderline movement as a warning that needs a human or a rerun, not a silent pass.
- **Clean-room reproducibility** — Keep templates and harnesses self-contained, dependency-light, and free of personal or environment-specific details so anyone can run them.

## Repository Guide

**Toolchain flow:** change a prompt or model -> [prompt-eval-mini](https://github.com/notrlck/prompt-eval-mini) catches deterministic output regressions -> [git-pii-guard](https://github.com/notrlck/git-pii-guard) blocks leaked paths, emails, and tokens before commit/push -> [harness-bench](https://github.com/notrlck/harness-bench) measures agent quality and cost per solved task -> [pulse-runner](https://github.com/notrlck/pulse-runner) measures command latency -> [pulse-guardrail](https://github.com/notrlck/pulse-guardrail) turns those numbers into `PASS` / `HOLD` / `FAIL` gates -> [llm-cost-ledger](https://github.com/notrlck/llm-cost-ledger) tracks token spend and cache efficiency -> [mcp-tool-server](https://github.com/notrlck/mcp-tool-server) exposes the checks to agents as MCP tools.

**Reference:** [cowork-router](https://github.com/notrlck/cowork-router) is archived as an architectural reference for routing and caching boundaries.
