# GraphXR Agent Demo — Telco Network Analysis

Demo materials for an AI agent built into [Kineviz GraphXR](https://www.kineviz.com/graphxr) on top of [Google Spanner Graph](https://cloud.google.com/spanner/docs/graph/overview), targeting telco network operations use cases.

Companion to the Medium post *["From Spanner Graph to Operational Insight: Visual Telco Analysis with Kineviz GraphXR."](https://medium.com/kineviz/from-spanner-graph-to-operational-insight-visual-telco-analysis-with-kineviz-graphxr-8b281dceeb6b)*

The original post showed a senior analyst doing manual visual investigation on the GraphXR canvas. This repo proposes how an AI agent collapses those multi-step investigations into a single conversational turn — while keeping every query auditable and every claim grounded in nodes on the canvas.

## What's here

| File | Purpose |
|---|---|
| [`demo-scenarios.md`](./demo-scenarios.md) | Eight proposed demo scenarios, each contrasting the manual GraphXR workflow against what the agent automates. Suggested 15-minute demo order at the bottom. |
| [`demo-scenario-1-script.md`](./demo-scenario-1-script.md) | Detailed run-of-show for **Scenario 1: Conversational Root Cause Analysis** — mock graph, prompt, agent steps, speaker notes, failure-mode rehearsal. |
| [`demo-scenario-5-script.md`](./demo-scenario-5-script.md) | Detailed run-of-show for **Scenario 5: Natural-Language Query Builder** — the "anyone on the ops team can ask graph questions in English" demo. |
| [`demo-scenario-8-script.md`](./demo-scenario-8-script.md) | Detailed run-of-show for **Scenario 8: Trust, But Verify** — the agent's aggregate answer is statistically correct but operationally misleading; one visual operation on the canvas catches what the text summary hides. |
| [`medium-article-draft.md`](./medium-article-draft.md) | Draft follow-up Medium article walking readers through scenarios 1 and 5 in narrative form. |
| [`medium-article-verify-draft.md`](./medium-article-verify-draft.md) | Draft Medium article focused on **Scenario 8** — answers *"why do I still need the canvas if the agent can answer me?"* Screenshot placeholders to be filled in from a real run. |

## Schema (shared by all demos)

The Spanner Graph schema introduced in the original article:

- **Nodes:** `eNodeB`, `Cell`, `Incident`, `KPISnapshot`, `Procedure`, `Device`
- **Edges:** `HAS_CELL`, `AFFECTS_CELL`, `HAS_KPI`, `PERFORMS`, `SERVES`

Each demo script seeds a small, deterministic slice of this schema so the demo is reproducible on stage.

## The eight scenarios at a glance

1. **Conversational Root Cause Analysis** — *"Why did cell C-4471 start dropping calls at 9:15?"* → causal explanation in seconds. ([script](./demo-scenario-1-script.md))
2. **Correlated Multi-Site Failure Detection** — cluster the night's incidents by shared root cause.
3. **Proactive KPI Anomaly Triage** — morning briefing of tomorrow's incidents, today.
4. **Customer Impact Estimation** — go/no-go recommendation for a maintenance window.
5. **Natural-Language Query Builder** — replace GQL writing with English. ([script](./demo-scenario-5-script.md))
6. **Investigation → Grovebook Dashboard** — every ad-hoc investigation becomes a reusable runbook.
7. **Maintenance & Decommission Recommender** — ranked shortlist of cells for hardware refresh.
8. **Trust, But Verify** — the agent's aggregate answer says the upgrade succeeded; one visual operation on the canvas reveals the 6-cell hot spot the aggregate hides. Answers *"if the agent gives me the answer, why do I still need the canvas?"* ([script](./demo-scenario-8-script.md))

See [`demo-scenarios.md`](./demo-scenarios.md) for the full breakdown and recommended demo order.

## Status

Draft demo materials. Mock data and walkthroughs only — no live agent or backend code in this repo.
