# How to validate each requirement

For every point in the brief: **where it is answered**, **how to check it yourself**, **what you should see**, and **how strong the evidence is**.

**Evidence levels**

| Level | Meaning |
|---|---|
| **RUN** | Executed on the live stack; you can repeat it and see the result |
| **TEST** | Automated test or `promtool` replay passes |
| **SAMPLE** | Illustrative data that shows the design; not Skylo's real data |
| **DOC** | A design document to read and judge; nothing to execute |

Start the stack once (from `Part2/`): `podman-compose up -d` (or `docker compose up -d`).
Part 2 console http://localhost:8080 · Part 3 console http://localhost:8080/assurance · Prometheus http://localhost:9090 · Grafana http://localhost:3000

---

## Part 3: Service Assurance (most heavily weighted)

| # | Brief requirement | Where answered | How to validate | You should see | Evidence |
|---|---|---|---|---|---|
| 3.1 | **Incident A root-cause table** (cause, layer, confirm, fix) | `Part3/1_Incident_A_Root_Causes.md` | Read the 13-row table. Then on the Part 3 console, tab **3. Incident A**, press ① then ②. Look at "Cause mix" and "Root-cause hypotheses" | Each row has cause, layer, confirm, rule-out, fix. Live: the failing batch shows cause `policy_missing`, and the matching hypothesis turns "confirmed (live)" | DOC + RUN (the policy-missing cause) |
| 3.2 | **Incident A: first 4 hours** (who, what, what to tell partner) | `Part3/2_Incident_A_Response_and_Prevention.md` | Read the first-4-hours table. On tab 3, read "First 4 hours" and "Message to the partner" after pressing ② | Timeline with owners; a partner message generated from the live failing batch (no root cause promised) | DOC + RUN (message) |
| 3.3 | **Incident A: OSS changes that would have caught it** (signals, SLOs, alerts, e.g. attach success per batch) | Same file, section "preventive changes"; rules in `Part3/rules/gen_rules.py` | 1) Part 2 stage 1 or Part 3 ① activates a batch. 2) Part 3 ② silently drops policy. 3) Watch the batch table, then http://localhost:9090/alerts | Orders stay COMPLETED and inventory `active` (the blind spot); the batch attach rate falls under 95%; **BatchAttachSuccessLow** goes Pending then Firing within about 1 to 3 minutes | **RUN** |
| 3.4 | **Incident B: why static thresholds missed it** | `Part3/3_Incident_B_Detection_and_Localization.md` | Part 3 console tab **4. Incident B**: apply "4% of sessions fail" to one region | Region success about 96%, burn about 4x. No threshold-style page fires; `IotFastBurn` stays quiet, slow-burn rules go Pending | RUN |
| 3.5 | **Incident B: slow-burn detection** (burn rate, baselines, anomaly) | Same file; `Part3/rules/slo_rules_test.yml` | `promtool test rules Part3/rules/slo_rules_test.yml` (see section "Commands" below) | `SUCCESS`. The test replays 3 quiet days then a 10-day decline from 99.2% to 96.5%: the ticket rule (`IotSustainedBurn`) first fires about 2.5 days in, page rules stay silent, a hard outage pages | **TEST** |
| 3.6 | Incident B: baselines for satellite pass schedules / hour-of-day | Same file; rules `IotSuccessBelowSeasonalBaseline`, latency baseline | Tab 4, heatmap "Failures by hour of day" | Worse 10:00 to 14:00 UTC vs same-hour baseline | SAMPLE; the baseline rules are only syntax-checked (they need 4 weeks of history to replay) |
| 3.7 | **Incident B: localization** across satellite/beam, gateway, vRAN, core, interconnect | Same file; tab 4 | Tab 4, "Where do the excess failures sit?" and the drill-down flow in the doc | Ranked contribution by beam, gateway, cell, core pool, interconnect | SAMPLE / DOC |
| 3.8 | **Service impact model** (resource, service, partner/customer, SLA) and how topology is sourced and kept accurate | `Part3/4_Service_Impact_Model.md`; page `Part3/Service_Impact_Topology.html` | Console tab **5. Impact** (or http://localhost:8080/topology). Press "Beam B2 degraded", then each other scenario; click any resource node | Highlighted path with icons; table of devices affected, burn rate, alert level, SLA budget used. B2 case: 45,200 devices, 3 services, 2 partners, 3 customers, SOS touched = SEV1. "Incident A" scenario shows small damage spread over all services | SAMPLE (illustrative topology, real computation). Topology sources and accuracy controls: DOC |
| 3.9 | **SLI/SLO table for three services** (measurement point, window, target) | `Part3/5_SLI_SLO_and_Burn_Rate_Alerts.md`; console tab **2. Detect** | Read the table: IoT data 99.0% SLO / 98.0% SLA; messaging 99.5 / 99.0; SOS 99.9 / 99.5 | Each SLI has a measurement point, window and target; the SLA is deliberately looser than the SLO | DOC |
| 3.10 | **Multi-window burn-rate alert rules in PromQL** (at least one service) | `Part3/rules/slo_rules.yml` (42 rules; IoT, messaging, SOS) and the demo copy `Part2/observability/part3_rules.yml` | See the three checks in the next section | Both a long and a short window must exceed the burn multiple before the alert fires | **TEST + RUN** |
| 3.11 | **Closed-loop remediation + guardrails** (blast radius, rate limit, approval, rollback, audit) | `Part3/6_Closed_Loop_Remediation.md`; console tab **6. Respond** | Tab 6: press "Shadow run" (changes nothing), then "Run repair". Watch the five-stage flow and the audit trail | Shadow run reports what would be repaired; repair issues repair orders through the orchestrator; Verify turns done once the batch is back above 95% attach; audit lines appear | RUN for detect, diagnose, repair, verify. Guardrail limits (500 devices/hour etc.): DOC, enforced in the prototype only as the repair cap and grace window. Rollback and approval tiers: DOC |
| 3.12 | **Partner communication and SLA reporting** (notification, monthly report, credits from SLOs) | `Part3/7_Partner_SLA_and_Operating_Model.md`; console tab **7. Report** | Tab 7: read the notification matrix, the monthly report example and the credit tiers | Worked example: 98.59% achieved vs 98.0% SLA, 0% credit; severity-based notice times | SAMPLE / DOC |
| 3.13 | **Assurance operating model** (ownership, follow-the-sun on-call, runbooks, PIR, KPIs MTTD/MTTR/detected-before-partner/alert precision) | Same file; tab 7 | Tab 7: "On call now" and "Assurance KPIs" | On-call shows which of Bangalore, Espoo, Mountain View is on shift at the current UTC hour | DOC (on-call window computed live) |
| 3.13a | **Many regions: how does the overview differ?** | Console tab **1. Overview**, "Service health map" | A region × partner grid of live success over 2 minutes (green, amber, red), with device counts. Click a cell to open the SLI table. More regions or partners just add rows and columns | RUN |
| 3.13b | **SLI detail with dates and resources** | Tab **2. Detect**: "as of" line, rolling window start and end dates, "Measured at (resource)" column, and the live "IoT data SLI by region and partner" table with links to Localize and Impact | Window dates, data availability (the demo has only hours of history), attainment, last hour, last 2 minutes, burn and SLO/SLA status per region and partner | RUN |
| 3.13c | **Failures by hour with timestamps; which beam?** | Tab **4. Incident B**: hour axis 00 to 23 UTC with the date and current hour marked; live 30-minute trend with a time axis; live **beam table** (beam, satellite, feeder link, gateway, region, devices, success, share of failures) | Pick "Beam B2" in the control and Apply: B2 shows `degraded` and takes about 90% of the failure share within a minute or two | RUN |
| 3.13d | **Export the report as PDF** | Tab **7. Report**: "Export report as PDF" (or open http://localhost:8080/api/report.pdf) | A 2-page PDF: window dates, service promises, attainment by region and partner, beam localisation, incident log, credit calculation, method | RUN |
| 3.14 | **Assumptions stated** | `Part3/Assumptions.md` | Read it | A15 to A23 plus the extra signals needed | DOC |
| 3.15 | **Pack for the panel** | `Part3/Export/Skylo_Part3_Assurance_Pack.pdf` / `.docx` | Open the PDF | All seven documents with diagrams in one file | DOC |

### Validating the burn-rate rules (3.10), three ways

**1. Syntax.** Run `promtool check rules Part3/rules/slo_rules.yml`. Expect `SUCCESS: 42 rules found`.

**2. Logic (replay).** Run `promtool test rules Part3/rules/slo_rules_test.yml`. Expect `SUCCESS`. It asserts:
- the slow decline does **not** trigger `IotFastBurn` or `IotSlowBurn`;
- `IotSustainedBurn` (ticket, 1x on 3 days and 6 hours) fires about 2.5 days into the decline;
- a hard outage in another region **does** trigger `IotFastBurn` (page).

**3. Live.**
- Open http://localhost:9090/alerts and find `IotFastBurn`, `IotSlowBurn` and `IotSustainedBurn`.
- In Graph, run `sli:iot_error_ratio:5m` and `sli:iot_error_ratio:1h`. The alert is true only when **both** exceed `14.4 * 0.01`.
- On Part 3 console tab 4, set a region to 100% failing. `IotFastBurnDemo` (same rule, windows shortened to 1m and 5m) fires in about 2 to 3 minutes. The real `IotFastBurn` needs its 1-hour window to fill, so it takes much longer; that is by design.

Read the rule itself (`slo_rules.yml`, line 17):
```
sli:iot_error_ratio:5m > (14.4 * 0.01)
and sli:iot_error_ratio:1h > (14.4 * 0.01)
and sli:iot_attempts_per_second:5m > 0.5
```
The short window proves it is still happening, the long one proves it is sustained, and the last line is a traffic guard so quiet periods do not page.

| Alert | Burn | Windows (long and short) | Budget used at trigger | Action |
|---|---|---|---|---|
| IotFastBurn | 14.4x | 1 h and 5 m | 2% | Page |
| IotSlowBurn | 6x | 6 h and 30 m | 5% | Ticket, same day |
| IotSustainedBurn | 1x | 3 d and 6 h | 10% | Ticket, next day |

---

## Part 2 to Part 3: the interlinked use case

One command proves the link end to end (about 6 minutes), from `Part2/`:

```
python scripts/validate_link.py
```

It checks 13 things: 30 orders complete; the new batch attaches; policy is dropped silently while Part 2's inventory still says `active`; the batch attach rate falls with cause `policy_missing`; `BatchAttachSuccessLow` fires in Prometheus; reconciliation (report only) lists the same devices; repair orders restore the batch; a regional outage fires `IotFastBurnDemo` while Part 2's order success stays green. Add `--wait-clear` to also wait for the alert to clear (about 10 more minutes). Last run: **13 of 13 passed**.

By hand, the same story: Part 2 stage 1 (orders) → Part 3 tab 3 (attach batch) → Part 3 ② (drop policy) → Part 2 stage 5 (report-only reconcile lists them) → Part 2 stage 5 or Part 3 ③ (repair) → Part 3 tab 6 (flow reaches Verify).

---

## Part 2: working prototype

| Brief requirement | Where | How to validate | You should see | Evidence |
|---|---|---|---|---|
| One-command run | `Part2/docker-compose.yml` | `podman-compose up -d` (or docker compose) | All services up; console at :8080 | RUN |
| Service Order API, validation, order ID | `Part2/oss/` API; console stage 1 | Stage 1: send an order; then send an invalid one (empty device id) | `201` with an order id; invalid is `422` with a clear message | RUN + TEST |
| No duplicates on repeat submissions | Stage 2; `tests/test_idempotency.py` | Stage 2: send the same order again; then the same external id with a different payload | Same order id returned (`200`, header `Idempotent-Replay: true`); different payload is `409` | RUN + TEST |
| Async orchestration via queue, state machine, retries | `oss/orchestrator`, Redis Streams; stage 3; `tests/test_states.py`, `test_orchestrator.py` | Stage 3: set the core to Bad, send 20 orders, click one that retried | History shows attempts, backoff and the reason; states move ACKNOWLEDGED → IN_PROGRESS → RETRY_WAIT → COMPLETED or FAILED | RUN + TEST |
| Activation stub fails or times out about 10% | `oss/stub.py`; stage 3 | Send 100 orders at the default failure rate | About 10% of calls fail or time out and are retried; nearly all still complete | RUN |
| Service Inventory API (device, partner, state) | Console inventory card; API `/tmf-api/serviceInventory/v4/service` | Filter by device, partner, state, drift status | Paged list with filters | RUN |
| Reconciliation: report or fix drift | Stages 4 and 5; `tests/test_reconciliation.py` | Stage 4: make subscribers vanish, drop policies, add orphans. Stage 5: run **report only**, then **fix**, then run again | Findings: missing, policy dropped, orphan (reported only); after fix and about 10 s the next run is fully in sync | RUN + TEST |
| Tests for state machine, idempotency, reconciliation | `Part2/tests/` | `python -m pytest -q` in `Part2/` | 96 passed | TEST |
| Structured logs | `podman logs part2_orchestrator_1` | Run it | JSON log lines with order id and trace id | RUN |
| Prometheus metrics, tracing, Grafana, SLO alerts for order success and latency | `observability/`; stage 6 | Prometheus targets (:9090/targets) all up; Grafana :3000 dashboard; stage 6 shows burn rates and alert states | 4 targets up, dashboard provisioned, rules `OrderSuccessFastBurn` and the latency alerts loaded | RUN. The order-success alert firing under outage and Tempo trace lookups have **not** been exercised |
| README (architecture, run, known gaps, production at 10M devices) | `Part2/README.md` | Read it | All four sections present | DOC |

---

## Part 1: architecture (documents; nothing to execute)

| Brief requirement | Where to read |
|---|---|
| Target architecture, ODA/eTOM mapping, current-to-target transition | `Part1/Architecture.md` sections 2 and 4 |
| NTN resource model and how inventory stays reconciled | `Part1/Resource_Model.md`; `Architecture.md` section 3 |
| Build / buy / open source with effort and team size | `Part1/Buy_Build_Table.md` |
| Phased roadmap and success measures | `Part1/Roadmap.md` |
| Assurance and observability architecture (telemetry, retention, cardinality, SLO model, correlation and RCA, coverage changes, partner health views) | `Part1/Architecture.md` section 5 |
| Top three architectural risks | `Architecture.md` section 6; `Narrative.md` section 7 |
| Narrative, 4 pages maximum | `Part1/Export/Skylo_Part1_Narrative.pdf` (check the page count) |
| Combined pack | `Part1/Export/Skylo_Part1_Architecture_Pack.pdf` |

How Part 1 reappears in the demo: Part 1's reconciliation design is what Part 2 runs, and Part 1's SLO model is what Part 3's rules implement.

---

## Commands (copy and paste)

```bash
# From Part2/  ---------------------------------------------
podman-compose up -d                       # start everything
python -m pytest -q                        # 96 tests
python scripts/demo.py                     # scripted Part 2 demo
python scripts/validate_link.py            # Part 2 -> Part 3 link, 13 checks

# Rule checks (from Part3/rules/, using the promtool in the Prometheus image) ---
podman run --rm -v "$PWD:/r:ro" --entrypoint promtool prom/prometheus:v2.55.1 check rules /r/slo_rules.yml
podman run --rm -v "$PWD:/r:ro" --entrypoint promtool prom/prometheus:v2.55.1 test  rules /r/slo_rules_test.yml
# On Windows Git Bash, prefix with:  MSYS_NO_PATHCONV=1
```

## Reading the numbers in the console and PDF

- The demo stack only has hours of history, so "28-day" attainment uses the data available and says so on the page and in the PDF. Earlier outage tests also stay in Prometheus's history until it is restarted; recreating the Prometheus container (`podman rm -f part2_prometheus_1`, then `podman-compose up -d`) gives clean numbers.
- Beams, satellites, feeder links and gateways come from the same sample topology as the Impact page (B1 and B2 on SAT-A in region eu, B3 and B4 on SAT-B in region in). Devices are spread over beams by hash, so beam shares are illustrative of the method, not of real coverage.

## What is not proven (so nobody is surprised in the demo)

- Tempo trace lookups and the `DEMO_OUTAGE=1` order-success alert path have not been run on the stack.
- The seasonal-baseline and latency rules are syntax-checked only.
- Messaging and SOS have no live traffic in the demo; their SLOs and rules are checked by syntax only.
- The impact topology, SLA credits, KPIs and on-call names are illustrative.
- The closed loop is operator-triggered in the prototype (button or `?fix=true`); full guardrail enforcement, staged waves and rollback are design, not code.
- After an outage test, Prometheus keeps the failures in its 1-hour window, so `IotFastBurn` can show as firing for up to an hour after you reset the region.
