# From Visual Insight to Conversational Insight: Adding an AI Agent to GraphXR for Telco Network Analysis

*A follow-up to ["From Spanner Graph to Operational Insight: Visual Telco Analysis with Kineviz GraphXR."](https://medium.com/kineviz/from-spanner-graph-to-operational-insight-visual-telco-analysis-with-kineviz-graphxr-8b281dceeb6b)*

---

## The gap between "the answer is in the graph" and "the analyst found it"

In our earlier post, we walked through how a telco operations analyst can use Kineviz GraphXR on top of Google Spanner Graph to investigate network incidents — visually expanding eNodeBs, cells, KPI snapshots, procedures, and devices until a root cause emerges from the topology.

The workflow is powerful. It is also, honestly, a lot of clicks.

A senior analyst who knows the schema and knows GQL can move fast. A junior analyst, or a regional ops lead who only opens GraphXR a few times a week, often can't. The graph contains the answer; the question is how quickly the right person can extract it.

So we built an AI agent into GraphXR. Not to replace the canvas — the canvas is what makes the answer *legible* — but to collapse the multi-step investigative dance into a single conversational turn, while leaving every step auditable.

This post walks through two scenarios that show what that looks like in practice. Both run on the same Spanner Graph schema from the previous post: `eNodeB`, `Cell`, `Incident`, `KPISnapshot`, `Procedure`, `Device`.

---

## Scenario 1 — Conversational Root Cause Analysis

It's 9:20am. A customer complaint surfaces about dropped calls in Mountain View. The cell is `C-4471`. In the manual workflow, the analyst would write a GQL query, expand the graph by hand, scroll through KPI charts, and check sibling cells to rule out a localized issue.

With the agent, they type one sentence:

> *"Why did cell C-4471 start dropping calls around 9:15 this morning?"*

What happens next is visible in the agent panel, step by step.

### Parsed intent

```
entity: Cell(id=C-4471)
metric: drop_rate
event_time: 2026-05-01 09:15 ± 30min
goal: causal_explanation
```

The agent infers the time window from "this morning" and "around 9:15", picks `drop_rate` as the relevant KPI from "dropping calls", and frames the question as a causal one rather than a descriptive one.

### Generated GQL (auditable)

```sql
GRAPH telco
MATCH (c:Cell {id: 'C-4471'})<-[:HAS_CELL]-(e:eNodeB)
OPTIONAL MATCH (c)-[:HAS_KPI]->(k:KPISnapshot)
  WHERE k.timestamp BETWEEN '2026-05-01T08:45Z' AND '2026-05-01T09:45Z'
OPTIONAL MATCH (i:Incident)-[:AFFECTS_CELL]->(c)
  WHERE i.opened_at BETWEEN '2026-05-01T08:45Z' AND '2026-05-01T09:45Z'
OPTIONAL MATCH (e)<-[:SERVES]-(d:Device)<-[:PERFORMS]-(p:Procedure)
RETURN c, e, k, i, d, p
```

Showing the query matters. In a regulated industry, "the agent figured it out" is not enough — analysts and their auditors need to see the question that was actually asked of the database.

### Canvas action

The agent lays out a parametric subgraph centered on `C-4471`, fans out the KPI snapshots as a timeline, pins the open incident, and highlights the upstream transport `Device` in red.

### Correlation pass

```
KPI drift detected:  drop_rate  0.8% → 11.4%  at 09:15Z  (Δ = +13σ)
Procedure spike:     PROC-RRC-SETUP failures 14 → 312/h  starting 09:14Z
Shared upstream:     DEV-882 serves EN-204 (this cell) AND EN-207 (C-5012, also degraded)
Sibling check:       C-4472, C-4473 healthy → not a site-wide radio issue
```

The sibling check is the interesting part. It's the kind of "ruling out" reasoning that a senior analyst does instinctively and a tired junior analyst forgets. The agent does it every time.

### Hypothesis ranking

| Hypothesis | Evidence | Score |
|---|---|---|
| Backhaul transport `DEV-882` degraded | shared-device pattern, time-aligned RRC failures, second cell `C-5012` co-affected | **0.92** |
| Radio interference at `EN-204` | ruled out — sibling cells healthy | 0.04 |
| Cell-local hardware fault | ruled out — failure pattern is procedure-level, not radio | 0.03 |

### The summary the analyst actually reads

> **Likely root cause: backhaul transport `DEV-882`.**
>
> Drop rate on `C-4471` jumped from 0.8% to 11.4% at 09:15Z, one minute after `PROC-RRC-SETUP` failures spiked 22× across the cluster. `DEV-882` is the only shared upstream between `C-4471` (under `EN-204`) and `C-5012` (under `EN-207`), which is showing the same symptom. Sibling cells `C-4472` and `C-4473` on the same eNodeB are healthy, ruling out a site-local radio issue.
>
> **Recommended next step:** open a transport ticket against `DEV-882` and check optical levels on the backhaul path.

The investigation that took 15 minutes of clicking now resolves in roughly ten seconds. More importantly, every claim in the summary corresponds to a node or edge highlighted on the GraphXR canvas. The agent and the canvas are one surface — clicking `DEV-882` pivots the agent to its 90-day maintenance history. Clicking a KPI snapshot scopes the agent to that timestamp.

The analyst is still in charge. They just no longer have to spend the first ten minutes of every investigation typing the same patterns.

---

## Scenario 2 — Asking the Graph in English

The previous scenario showed the agent reasoning. This one shows the agent *democratizing*.

A regional ops lead — not a graph specialist — wants to find a pattern across the week. They open GraphXR and type, in the awkward way people actually phrase questions in Slack:

> *"Show me every cell that had at least 3 incidents this week and shares an upstream device with another cell on the same list."*

This is a non-trivial query. It has two pattern matches, an aggregation, and a self-join — the kind of thing a graph specialist would write in ten minutes and get subtly wrong on the first try.

### Interpretation, before execution

The agent doesn't run the query immediately. It echoes back its understanding:

```
I'll interpret this as:

  Find cells C such that:
    1. count(incidents on C in last 7 days) >= 3
    2. there exists another cell C' (C ≠ C') matching #1, where
       C and C' share at least one upstream Device

  Time window: 2026-04-24 00:00Z → 2026-05-01 09:30Z (last 7 days)
  Output: cells, their shared devices, incident counts

Run as written, or refine?
```

If the agent guessed wrong, the analyst corrects it in English. They never have to learn GQL to course-correct. This is the trust beat that turns a flashy AI feature into something an analyst will actually use on their own data.

### Generated GQL

```sql
GRAPH telco
WITH datetime('2026-04-24T00:00:00Z') AS window_start

MATCH (c:Cell)<-[:AFFECTS_CELL]-(i:Incident)
  WHERE i.opened_at >= window_start
WITH c, count(i) AS incident_count
  WHERE incident_count >= 3

MATCH (c)<-[:HAS_CELL]-(:eNodeB)<-[:SERVES]-(d:Device)
WITH c, incident_count, collect(DISTINCT d) AS devices

MATCH (c2:Cell)<-[:AFFECTS_CELL]-(i2:Incident)
  WHERE c2 <> c AND i2.opened_at >= window_start
WITH c, incident_count, devices, c2, count(i2) AS c2_count
  WHERE c2_count >= 3

MATCH (c2)<-[:HAS_CELL]-(:eNodeB)<-[:SERVES]-(d2:Device)
  WHERE d2 IN devices
RETURN DISTINCT c.id AS cell,
       incident_count,
       collect(DISTINCT d2.id) AS shared_upstream,
       collect(DISTINCT c2.id) AS peers
ORDER BY incident_count DESC
```

The analyst doesn't have to read this. But it's there if they — or their auditor — want to.

### Result

Three cells light up on the canvas, all connected through the same upstream device:

| cell | incidents | shared_upstream | peers |
|---|---|---|---|
| C-7044 | 5 | DEV-882 | C-4471, C-5012 |
| C-4471 | 4 | DEV-882 | C-5012, C-7044 |
| C-5012 | 3 | DEV-882 | C-4471, C-7044 |

Two other cells (`C-6201`, `C-6202`) had enough incidents to clear the threshold but were correctly *excluded* — their upstream device wasn't shared with anyone else on the list. That subtle clause is the kind of thing an analyst writing GQL at 9pm would forget; the agent doesn't.

### The follow-up

The real moment is the second prompt:

> *"same thing but only enterprise-customer cells, last 30 days"*

The agent shows the diff against the previous query — just the changed clauses — and re-runs:

```diff
- WHERE i.opened_at >= datetime('2026-04-24T00:00:00Z')   -- last 7 days
+ WHERE i.opened_at >= datetime('2026-04-01T09:30:00Z')   -- last 30 days

+ MATCH (c)-[:HAS_TIER]->(:CustomerTier {name: 'enterprise'})
```

This is what a conversation with your data feels like. Not a query editor. Not a BI dashboard with seventeen filters. A back-and-forth where each turn refines the question and the canvas updates.

The analyst saves the final query as `"shared-upstream weekly"` and pins it to the regional dashboard. Tomorrow, anyone on the team can open it.

---

## What changed, and what didn't

What didn't change is the foundation. The graph still lives in Spanner Graph. The visualization is still GraphXR. The schema is the same. The auditability is the same — every query the agent runs is GQL the analyst can inspect, edit, save, and reuse.

What changed is who can ask. The article we wrote last quarter showed an experienced analyst doing remarkable things on the canvas. This post shows a regional ops lead doing those same things in plain English, with the agent handling the parts that used to require a specialist.

That shift — from "the senior analyst gets answers" to "anyone on the ops team gets answers" — is what we think AI agents are actually for in this domain. Not replacing the analyst. Replacing the gap between the analyst and the graph.

---

## What's next

We have several more scenarios in this series queued up:

- **Correlated multi-site failure detection** — turning a noisy NOC alert queue into a ranked list of distinct root causes.
- **Proactive KPI anomaly triage** — a morning briefing of tomorrow's incidents, today.
- **Investigation → Grovebook dashboard** — the agent watching an analyst's session and generating the reusable runbook automatically.

If you're running a Spanner Graph workload and want to try the agent against your own schema, [reach out](https://www.kineviz.com/contact). The agent introspects the DDL at session start, so it works with whatever entities and relationships you've already modeled — telco, fraud, supply chain, identity. The two scenarios above are just where we happen to be running our demos this quarter.

The graph has always had the answer. Now anyone on your team can ask for it.
