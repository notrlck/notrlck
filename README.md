# notrlck

Empirical AI-assisted systems & agent orchestration. I route work across models where it pays off, measure the result with repeatable harnesses, and ship the glue that makes agent workflows dependable.

## Core Focus

- **Multi-model agent routing & token-caching workflows** — Send clear, low-risk tasks to fast models and reserve deep-reasoning models for ambiguity, architecture, and review, while keeping stable prompt prefixes cache-friendly.
- **Automated benchmarking & regression-gate harnesses** — Turn noisy performance measurements into explicit `PASS` / `HOLD` / `FAIL` verdicts with shared thresholds, reproducible runs, and CI-ready exit codes.
- **Systems & runtime tooling** — Build small, inspectable tools around execution, handoffs, and evidence capture so automation stays observable and reversible.

## Featured Systems

| Repo | What It Solves | Stack |
| --- | --- | --- |
| [cowork-router](https://github.com/notrlck/cowork-router) | Routes tasks between fast, low-cost executors and deep-reasoning planners with session hygiene, escalation rules, and safety guardrails. | Markdown, agent policy templates, CLI workflows |
| [pulse-guardrail](https://github.com/notrlck/pulse-guardrail) | Separates harmless noise (`HOLD`) from real performance regressions (`FAIL`) using configurable latency and throughput thresholds. | Python 3 (stdlib only), JSON config, CI-ready exit codes |

## Engineering Principles

- **Empirical verification** — Claims require evidence: run the check, capture the output, and report what actually happened.
- **Explicit `PASS` / `HOLD` / `FAIL` gates** — Prefer deterministic verdicts over ad-hoc judgment; treat borderline movement as a warning that needs a human or a rerun, not a silent pass.
- **Clean-room reproducibility** — Keep templates and harnesses self-contained, dependency-light, and free of personal or environment-specific details so anyone can run them.

## Repository Guide

- **[cowork-router](https://github.com/notrlck/cowork-router)** — Architecture overview, routing decision matrix, reusable agent policy template, and handoff template.
- **[pulse-guardrail](https://github.com/notrlck/pulse-guardrail)** — Example thresholds, a zero-dependency Python check harness, and sample gate reports.
