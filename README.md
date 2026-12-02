# Silent Failure Sentinel

A monitoring layer for n8n that catches runs reported as successful with wrong output, and workflows that stop running.

```mermaid
flowchart LR
    A[Workflow run<br/>finishes] --> B[Check item count<br/>and required fields]
    S[Every 5 minutes] --> H[Check heartbeats<br/>for overdue runs]
    B -- ANOMALY --> T[Telegram alert<br/>tap to acknowledge]
    H -- ABSENT --> T
```

*Two checks, one alert channel: wrong output after a run, and runs that stop arriving.*

- **Problem:** n8n can report success on wrong data, and shows nothing when a schedule stops.
- **Tools:** n8n, Google Sheets, Telegram.
- **Tested:** three injected failures all detected; a missed partial drop (3 in, 1 out) later fixed and re-tested.

Built by Amear B. Ahmad under his freelance practice, Harbour Frameworks. Every figure below traces to a measured stress-test result or to a re-verification pulled from n8n's execution API — node-by-node run data, not the system's own report of itself.

Last updated 2026-12-01.

---

## Results

| 3 injected failures | 5 minutes | 1 alert per outage |
|:---:|:---:|:---:|
| All three detected. n8n's own execution log flagged none of them. | Polling interval for absence detection | Cooldown plus human acknowledgement, proven under a real outage |

---

## The problem

Workflow engines report on execution, not on outcome. If a node runs without throwing, the run is a success — even when a mapping quietly dropped a field, even when a step returned zero rows instead of three hundred. And when a scheduled workflow stops firing entirely, there is nothing in the executions list at all. No red X, no failed run, no alert. Nothing ran, so nothing is reported.

## What it does

Two n8n workflows sit alongside the automations you already run.

**The output-contract detector** is called by a workflow after it finishes. It gets told what the workflow promised — how many items went in, which fields are required — and checks what actually came out. Fewer items than expected, or a required field that is null, and the run is logged as an ANOMALY and pushed to Telegram.

**The absence monitor** runs on its own schedule every 5 minutes. It reads the heartbeat each monitored workflow writes on every run and compares the newest one to the clock. If a workflow has not checked in within its expected interval plus a grace window, it is logged ABSENT and pushed to Telegram.

Both write every check — pass or fail — to a ten-column audit log in Google Sheets, so there is a record that the detector ran even when nothing was wrong.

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

Alerts that fire too often get ignored, so the threshold work matters as much as the detection logic. Four controls, and the reasoning behind each:

**A grace window on top of the expected interval.** A workflow due every 10 minutes is not late at 11 minutes — schedulers drift, a run takes longer than usual, a queue backs up briefly. The threshold is the expected interval plus 5 minutes. Under a real outage, four consecutive monitor cycles stayed completely silent while the gap was still inside that window. The alert fired on the fifth, at 20 minutes.

**A cooldown, so one outage is one alert.** The monitor polls every 5 minutes. Without suppression, a two-hour outage is 24 identical Telegram messages. The cooldown is 60 minutes per workflow: after an alert fires, that workflow cannot alert again until either the cooldown expires or the alert is acknowledged.

**An acknowledgement state that stops repeat firing.** Every alert row is written `PENDING`. The Telegram tap flips it to `ACKNOWLEDGED` with a timestamp. While the newest alert for a workflow is still `PENDING` and inside the cooldown, no repeat fires — you have told the system you are handling it. Past the cooldown with no acknowledgement, it re-escalates, so an ignored problem does not quietly disappear.

**Silence is the pass condition.** Clean runs write a log row and send nothing. Recovery sends nothing either — under the live outage test, the workflow came back, the next monitor cycle wrote no row and sent no message. The Telegram channel is used only when something is wrong.

Alert text is one plain-English line, not a stack trace. The real one from the live outage:

```
Sentinel Demo has missed a check-in.

Last check-in was 20 minutes ago. It should check in every 10 minutes.

Tap below once you have seen this.

                     [ ✓ Acknowledge ]
```

⚠️ **One honest limit:** the 60-minute cooldown's re-escalation path has not yet been exercised by a real un-acknowledged outage. In the live test the acknowledgement came back in under 8 minutes, so the cooldown was never tested at full width. It is verified as configured and verified to suppress, not verified across a full 60-minute lapse.

⚠️ **A second limit:** while an output-contract alert waits for its tap, the workflow that called the check waits too, so its heartbeat is late. An alert left unanswered past that workflow's interval plus grace could raise a second, absence alert for the same problem. Not yet changed.

---

## Proof

**Three failures injected on purpose, then one real outage run end to end.**

| Injected failure | What n8n reported | What Sentinel reported |
|---|---|---|
| Removed a field from a mapping node, sent a clean payload | Execution **success**. Webhook returned 200. | ANOMALY row, `missing_fields=email`, Telegram alert fired |
| Forced a step to return zero items instead of three | Execution **success** | ANOMALY row, `count_mismatch=true`, `item_count_in=3`, `item_count_out=0`, alert fired |
| Deactivated a scheduled workflow entirely | **Nothing.** No execution, no error, no entry in the executions list. | ABSENT row and Telegram alert, 20 minutes after deactivation |

Two of the three failures were reported by n8n as successes. The third was not reported at all, because a workflow that never runs generates nothing to report on.

Each test was reverted afterwards and re-run to confirm the system returned to clean OK rows.

**A gap found and closed in November 2026.** The first version of the count check compared a fixed number against a single item. It caught a run that returned nothing, but it logged a partial drop (three items in, one out) as OK. The fix passes the real input count and the full output list, and flags any difference. Re-tested against live runs on 2026-11-25: all three items through logged OK; one out and none out were each logged ANOMALY with one alert (for the partial drop: "3 item(s) went in, but 1 came out."). The November zero-item test ran with Always Output Data on the faulty Code node, so the check still received the empty result. The contract path now has the same 60-minute cooldown as the absence monitor: repeating the fault minutes later sent no further alert.

```
Partial-drop fix, live test on 2026-11-25
Items in     3
Items out    1
Result       ANOMALY: "3 item(s) went in, but 1 came out."
```

**The live outage cycle.** The full sequence was then run for real: deactivate a monitored workflow, wait, let the alert fire on its own schedule, acknowledge it from Telegram, reactivate, confirm recovery. Verified against n8n's execution API rather than the audit log or a narrated account — the code node's run data was pulled for every monitor cycle in the outage window. Four cycles returned zero items. The fifth returned exactly one alert. The acknowledgement wrote back cleanly with no node error. Recovery wrote one heartbeat row, and the next cycle went silent.

Four defects surfaced and were fixed before that run, in pre-delivery stress testing. See build notes below.

---

## What this is not

**Sentinel detects and alerts. It does not remediate.** There is no automated fix, no restart, no rollback, no touching production. The Telegram button gates a human *acknowledgement* — it records that a person saw the alert. It does not execute an action.

It is **not self-healing**, and it should not be described that way. Nothing in this build repairs anything.

It also does not watch for you in real time. Absence is checked every 5 minutes, and an overdue workflow is flagged at its interval plus a 5-minute grace — the shortest honest description is "detected within minutes," never "instantly."

Published alongside my AI-assisted remediation case study, these are two separate tiers and stay labelled that way: **Sentinel is the detection layer. That build is the remediation-with-approval layer.** Two honestly separated claims are worth more than one blurred one.

---

## Build notes — known failure modes

Defects found in pre-delivery stress testing, fixed, and re-verified under a real outage. Not a production incident at a client.

**The bug class — a monitor measuring against state it wrote itself.** Absence detection compares the newest heartbeat to now. If the heartbeat rows are missing the fields that identify them, the monitor falls back to the newest row it can see: its own last alert. It then measures time since its own alerting, not since a real check-in, and fires indefinitely while the monitored workflow is fine. It was fine the whole time.

**The fix pattern.** The heartbeat writer emits its own identity fields — timestamp, workflow name, execution id — on every write. The monitor reads only heartbeats it did not write. Alert cooldown plus acknowledge state caps one outage at one alert.

**How it was found — the transferable part.** Every individual execution looked healthy in n8n's per-execution data pane. The loop was visible only in the raw audit log, read end to end. Absence detection has to be checked as a sequence, not execution by execution.

**Two n8n platform behaviours, not defects.** A Code node returning a true zero-item output halts propagation entirely — downstream nodes never run. And Edit Fields ("Set") defaults "Include Other Input Fields" to OFF, silently stripping passthrough fields.

**One noise source:** a separate stream of phantom alerts traced to an unset Telegram node in an unrelated workflow. When alerts turn noisy, audit the instance, not just the build.

---

## Contact

Amear B. Ahmad · bani.amear@gmail.com

---

<sub>This documents a working build on a self-hosted n8n instance. Every figure above traces to a measured stress-test result or to a fresh re-verification pulled from n8n's execution API. Workflow JSON exports are available on request.</sub>
