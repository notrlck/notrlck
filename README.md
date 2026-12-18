# notrlck

Empirical AI-assisted systems & agent orchestration. I route work across models where it pays off, measure the result with repeatable harnesses, and ship the glue that makes agent workflows dependable.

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
| [harness-bench](https://github.com/notrlck/harness-bench) | Clean-room side-by-side coding-agent benchmark reporting pass rate, latency, token usage, and retries per task across tiers. | Python 3 (stdlib only), JSON/JSONL, GitHub Actions |

**Archived / reference pattern:** [cowork-router](https://github.com/notrlck/cowork-router) is retained as an architectural reference artifact for routing and caching boundaries; modern agent harnesses (such as T3 Code) now subsume manual handoff documents.

## Engineering Principles

- **Empirical verification** — Claims require evidence: run the check, capture the output, and report what actually happened.
- **Explicit `PASS` / `HOLD` / `FAIL` gates** — Prefer deterministic verdicts over ad-hoc judgment; treat borderline movement as a warning that needs a human or a rerun, not a silent pass.
- **Clean-room reproducibility** — Keep templates and harnesses self-contained, dependency-light, and free of personal or environment-specific details so anyone can run them.

## Repository Guide

- **[pulse-guardrail](https://github.com/notrlck/pulse-guardrail)** — Example thresholds, a zero-dependency Python check harness, sample gate reports, and JSON/Markdown report output.
- **[prompt-eval-mini](https://github.com/notrlck/prompt-eval-mini)** — Deterministic prompt regression suite with baseline/candidate outputs and a stdlib-only evaluator.
- **[git-pii-guard](https://github.com/notrlck/git-pii-guard)** — Privacy and token scanner for staged diffs or paths, plus a pre-commit hook wrapper and unit tests.
- **[harness-bench](https://github.com/notrlck/harness-bench)** — Six clean-room coding tasks and a stdlib-only summarizer for comparing agent tiers.
- **[cowork-router](https://github.com/notrlck/cowork-router)** *(archived reference pattern)* — Architecture overview, routing decision matrix, reusable agent policy template, and handoff template.
