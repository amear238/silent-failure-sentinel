# Silent Failure Sentinel

**A monitoring layer for n8n that catches the failures n8n reports as successes — a workflow that runs green but returns the wrong data, and a workflow that stops running at all.**

![verification](https://img.shields.io/badge/verified_against-n8n_execution_API-2dd4bf?style=flat-square)
![absence check](https://img.shields.io/badge/absence_check-every_5_min-FFCC00?style=flat-square)
![alerts](https://img.shields.io/badge/alerts-cooldown_%2B_human_ack-22c55e?style=flat-square)
![stack](https://img.shields.io/badge/stack-n8n_·_Google_Sheets_·_Telegram-333?style=flat-square)

> A build record by **Harbour Frameworks**. Every figure below traces to a measured stress-test result or to a re-verification pulled from n8n's execution API — node-by-node run data, not the system's own report of itself.

---

## Results

| 3 injected failures | 5 minutes | 1 alert per outage |
|:---:|:---:|:---:|
| All three detected. n8n's own execution log flagged none of them. | Polling interval for absence detection | Cooldown plus human acknowledgement, proven under a real outage |

---

## The problem it solves

Your automation dashboard is green. The client is telling you the data is wrong.

Workflow engines report on execution, not on outcome. If a node runs without throwing, the run is a success — even when a mapping quietly dropped a field, even when a step returned zero rows instead of three hundred. And when a scheduled workflow stops firing entirely, there is nothing in the executions list at all. No red X, no failed run, no alert. Nothing ran, so nothing is reported.

That gap is where the expensive failures live. They are found by a customer, days later, in a spreadsheet full of blanks.

## What it does

Two n8n workflows sit alongside the automations you already run.

**The output-contract detector** is called by a workflow after it finishes. It gets told what the workflow promised — how many items went in, which fields are required — and checks what actually came out. Fewer items than expected, or a required field that is null, and the run is logged as an ANOMALY and pushed to Telegram.

**The absence monitor** runs on its own schedule every 5 minutes. It reads the heartbeat each monitored workflow writes on every run and compares the newest one to the clock. If a workflow has not checked in within its expected interval plus a grace window, it is logged ABSENT and pushed to Telegram.

Both write every check — pass or fail — to a ten-column audit log in Google Sheets. A detector you only hear from when it fires is one you cannot prove is working.

---

## Architecture

Two independent workflows, one shared audit log. Neither depends on the other being alive.

```mermaid
flowchart LR
    subgraph OC[Output contract detector]
    A[Monitored workflow<br/>finishes] --> B[Execute sub-workflow<br/>with declared contract]
    B --> C[Code · count + field check]
    C --> D[(Sheets · audit log)]
    D --> E{status =<br/>ANOMALY?}
    E -- no --> F[stop · silent]
    E -- yes --> G[Telegram · send &amp; wait]
    G --> H[Sheets · mark acknowledged]
    end
```

```mermaid
flowchart LR
    subgraph AB[Absence monitor]
    S[Schedule trigger<br/>every 5 min] --> R[(Sheets · read heartbeats)]
    R --> K[Code · age vs interval<br/>+ grace + cooldown]
    K --> L{Overdue and<br/>not suppressed?}
    L -- no --> M[zero items · silent]
    L -- yes --> N[(Sheets · ABSENT row)]
    N --> O[Telegram · send &amp; wait]
    O --> P[Sheets · mark acknowledged]
    end
```

| Component | Role |
|---|---|
| **Execute Sub-workflow trigger** | Makes the detector callable by any workflow, without duplicating logic into each one |
| **Code · contract check** | Compares declared item count and required fields against actual output |
| **Code · absence check** | Finds the newest heartbeat per workflow, applies interval, grace and cooldown |
| **Google Sheets audit log** | Ten columns, every check recorded — the state store and the evidence trail |
| **Telegram (send & wait for approval)** | Delivers the alert and captures a human acknowledgement |
| **Sheets update row** | Writes the acknowledgement back against the alert it belongs to |

**Stack:** n8n (self-hosted) · Google Sheets · Telegram · sub-workflow orchestration

Each monitored workflow writes its heartbeat on a branch of its own, separate from the detector call. One can fail without silencing the other.

---

## Tuning the alerts so they stay believable

A monitor that cries wolf gets muted. A muted monitor is worse than no monitor, because now there is a dashboard telling you that you are covered.

So the threshold work matters more than the detection logic. Four controls, and the reasoning behind each:

**A grace window on top of the expected interval.** A workflow due every 10 minutes is not late at 11 minutes — schedulers drift, a run takes longer than usual, a queue backs up briefly. The threshold is the expected interval plus 5 minutes. Under a real outage, four consecutive monitor cycles stayed completely silent while the gap was still inside that window. The alert fired on the fifth, at 20 minutes.

**A cooldown, so one outage is one alert.** The monitor polls every 5 minutes. Without suppression, a two-hour outage is 24 identical Telegram messages, and by message six nobody is reading them. The cooldown is 60 minutes per workflow: after an alert fires, that workflow cannot alert again until either the cooldown expires or the alert is acknowledged.

**An acknowledgement state that stops repeat firing.** Every alert row is written `PENDING`. The Telegram tap flips it to `ACKNOWLEDGED` with a timestamp. While the newest alert for a workflow is still `PENDING` and inside the cooldown, no repeat fires — you have told the system you are handling it. Past the cooldown with no acknowledgement, it re-escalates, so an ignored problem does not quietly disappear.

**Silence is the pass condition.** Clean runs write a log row and send nothing. Recovery sends nothing either — under the live outage test, the workflow came back, the next monitor cycle wrote no row and sent no message. The Telegram channel is used only when something is wrong, which is the only way an alert keeps meaning anything.

Alert text is one plain-English line, not a stack trace. The real one from the live outage:

```
Sentinel Demo has missed a check-in.

Last check-in was 20 minutes ago. It should check in every 10 minutes.

Tap below once you have seen this.

                     [ ✓ Acknowledge ]
```

⚠️ **One honest limit:** the 60-minute cooldown's re-escalation path has not yet been exercised by a real un-acknowledged outage. In the live test the acknowledgement came back in under 8 minutes, so the cooldown was never tested at full width. It is verified as configured and verified to suppress, not verified across a full 60-minute lapse.

---

## Proof

**Three failures injected on purpose, then one real outage run end to end.**

| Injected failure | What n8n reported | What Sentinel reported |
|---|---|---|
| Removed a field from a mapping node, sent a clean payload | Execution **success**. Webhook returned 200. | ANOMALY row, `missing_fields=email`, Telegram alert fired |
| Forced a step to return zero items instead of three | Execution **success** | ANOMALY row, `count_mismatch=true`, `item_count_in=3`, `item_count_out=0`, alert fired |
| Deactivated a scheduled workflow entirely | **Nothing.** No execution, no error, no entry in the executions list. | ABSENT row and Telegram alert, 20 minutes after deactivation |

That first column is the whole argument. Two of the three failures were reported by n8n as successes. The third was not reported at all, because a workflow that never runs generates nothing to report on.

Each test was reverted afterwards and re-run to confirm the system returned to clean OK rows — a detector that fires and then keeps firing is a different failure.

**The live outage cycle.** The full sequence was then run for real: deactivate a monitored workflow, wait, let the alert fire on its own schedule, acknowledge it from Telegram, reactivate, confirm recovery. Verified against n8n's execution API rather than the audit log or a narrated account — the code node's run data was pulled for every monitor cycle in the outage window. Four cycles returned zero items. The fifth returned exactly one alert. The acknowledgement wrote back cleanly with no node error. Recovery wrote one heartbeat row, and the next cycle went silent.

Four defects surfaced and were fixed before that run, in pre-delivery stress testing. See build notes below.

---

## What this is not

**Sentinel detects and alerts. It does not remediate.** There is no automated fix, no restart, no rollback, no touching production. The Telegram button gates a human *acknowledgement* — it records that a person saw the alert. It does not execute an action.

It is **not self-healing**, and it should not be described that way. Nothing in this build repairs anything.

It also does not watch for you in real time. Absence is checked every 5 minutes, and an overdue workflow is flagged at its interval plus a 5-minute grace — the shortest honest description is "detected within minutes," never "instantly."

Published alongside my self-healing infrastructure case study, these are two separate tiers and stay labelled that way: **Sentinel is the detection layer. That build is the remediation-with-approval layer.** Two honestly separated claims are worth more than one blurred one.

---

## Build notes — known failure modes

Defects found in pre-delivery stress testing, fixed, and re-verified under a real outage. Not a production incident at a client.

**The bug class — a monitor measuring against state it wrote itself.** Absence detection compares the newest heartbeat to now. If the heartbeat rows are missing the fields that identify them, the monitor falls back to the newest row it can see: its own last alert. It then measures time since its own alerting, not since a real check-in, and fires indefinitely while the monitored workflow is fine. It was fine the whole time.

**The fix pattern.** The heartbeat writer emits its own identity fields — timestamp, workflow name, execution id — on every write. The monitor reads only heartbeats it did not write. Alert cooldown plus acknowledge state caps one outage at one alert.

**How it was found — the transferable part.** Every individual execution looked healthy in n8n's per-execution data pane. The loop was visible only in the raw audit log, read end to end. Absence detection has to be checked as a sequence, not execution by execution.

**Two n8n platform behaviours, not defects.** A Code node returning a true zero-item output halts propagation entirely — downstream nodes never run. And Edit Fields ("Set") defaults "Include Other Input Fields" to OFF, silently stripping passthrough fields.

**One noise source:** a separate stream of phantom alerts traced to an unset Telegram node in an unrelated workflow. When alerts turn noisy, audit the instance, not just the build.

---

## How I work with clients

| Phase | What happens |
|---|---|
| **1 — System Definition** | Establish what each workflow actually promises — item counts, required fields, run cadence. That contract is what gets monitored. |
| **2 — Build & Deployment** | Build the detectors, wire them to your existing workflows, document every node, deploy on infrastructure you own |
| **3 — Stress Testing** | Break it on purpose. Inject the failure modes and confirm each one is caught before you rely on it. |
| **4 — Operational Ownership** | Hand off workflows and an audit log your team can run, extend, or keep managed — no vendor lock-in |

**You hire me once. You own the workflows. Another developer can extend them without a rebuild.**

---

## Contact

If you have automations you cannot currently prove are working, this is the kind of system I build.

- **Upwork:** https://www.upwork.com/freelancers/~01aa427689eacf68eb
- **Email:** harbourframeworks@gmail.com

---

<sub>This documents a working build on a self-hosted n8n instance. Every figure above traces to a measured stress-test result or to a fresh re-verification pulled from n8n's execution API. Workflow JSON exports are available on request.</sub>
