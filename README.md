# Skylo OSS take-home: submission

Three parts, one thread: **order → inventory → assurance**.

| Part | What it is | Start here |
|---|---|---|
| 1 | Architecture pack: target architecture, resource model, build/buy table, roadmap, assumptions | `Part1/Export/Skylo_Part1_Architecture_Pack.pdf` (sources in `Part1/*.md`); one-page narrative `Part1/Export/Skylo_Part1_Narrative.pdf` |
| 2 | Working prototype: order API, orchestrator with retries and idempotency, inventory, reconciliation, observability | `Part2/README.md`; run `podman-compose up -d` (or `docker compose up -d`), console at http://localhost:8080 |
| 3 | Service assurance: Incident A and B, impact model, SLI/SLO and burn-rate alerts, closed-loop remediation, SLA and operating model | `Part3/Export/Skylo_Part3_Assurance_Pack.pdf` (sources `Part3/*.md`); live in the Part 2 stack at http://localhost:8080/assurance |

**How to validate each requirement: `Validation_Guide.md`** (per brief point: where answered, how to check, what you should see, evidence level).

## Run it (5 minutes)

```bash
cd Part2
podman-compose up -d          # or: docker compose up -d   (first build takes a few minutes)
# Part 2 console   http://localhost:8080
# Part 3 console   http://localhost:8080/assurance
# Prometheus       http://localhost:9090/alerts     Grafana http://localhost:3000
python scripts/validate_link.py   # 13 checks across Part 2 and Part 3, about 6 minutes
```

No Python or containers? Read the PDFs; open `Part3/Service_Impact_Topology.html` in any browser for the impact topology.

Tests (no containers needed): `cd Part2 && python -m venv .venv && .venv/bin/pip install -r requirements-dev.txt && .venv/bin/python -m pytest -q` (96 tests).
Part 3 rules: `Part3/rules/gen_rules.py` generates the alert rules and a replay test that `promtool` can run (see `Part3/README.md`).

## How the parts connect

Part 2 produces the signals Part 3 reads: simulated devices attach to what the orders provisioned, so a silent policy drop (Incident A) shows up as a failing attach batch while orders and inventory still look healthy. Reconciliation finds the same devices and its repair closes the loop. `scripts/validate_link.py` proves this end to end.

## Honest status

Verified: 96 unit and integration tests; full stack run under Podman; end-to-end link validation (13 of 13 checks); alert rules checked and replayed with `promtool`.
Not verified: Tempo trace lookups; the seasonal-baseline and latency rules beyond syntax; the real production topology (the sample is illustrative). Metric names, targets, credit tiers and shift times are stated assumptions (`Part1/Assumptions.md`, `Part3/Assumptions.md`).
