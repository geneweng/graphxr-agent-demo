# GraphXR AI Agent — Demo Scenarios

Companion demos to the Medium article *["From Spanner Graph to Operational Insight: Visual Telco Analysis with Kineviz GraphXR"](https://medium.com/kineviz/from-spanner-graph-to-operational-insight-visual-telco-analysis-with-kineviz-graphxr-8b281dceeb6b)*. Each scenario contrasts the **manual GraphXR workflow** an analyst performs today against what the **AI agent** does automatically, using the same Spanner Graph schema (`eNodeB`, `Cell`, `Incident`, `KPISnapshot`, `Procedure`, `Device`).

The goal of every demo: show the agent collapsing a multi-step, judgment-heavy investigation into a single conversational turn — while keeping the analyst in the loop on the visual canvas.

---

## 1. Conversational Root Cause Analysis

**Analyst prompt:** *"Why did cell `C-4471` start dropping calls around 9:15 this morning?"*

**Manual workflow today**
1. Write a GQL query to fetch the cell, its parent eNodeB, and incidents in a time window.
2. Right-click-expand to KPI snapshots.
3. Eyeball KPI charts for the dip; cross-reference with `Procedure` and `Device` nodes.
4. Repeat for sibling cells to rule out a localized vs. site-wide issue.

**Agent does**
- Parses the natural-language question and the implicit time window.
- Auto-generates the GQL, lays out the subgraph (parametric layout centered on `C-4471`), pulls KPI snapshots ±30 min around the event.
- Identifies the correlated `Procedure` failure spike and the shared `Device` upstream.
- Returns a one-paragraph causal summary with citations to the highlighted nodes on the canvas.

**Why it lands:** the demo that took a senior analyst 15 minutes of clicking now resolves in ~10 seconds, and a junior analyst can run it without knowing GQL.

---

## 2. Correlated Multi-Site Failure Detection

**Analyst prompt:** *"Are any of last night's incidents actually the same root cause?"*

**Manual workflow today**
- Pull the incident list, expand each one's affected cells and devices, and compare visually for shared upstream nodes. Tedious past 5–10 incidents.

**Agent does**
- Clusters the night's incidents by shared `Device`, `Procedure`, or geographic neighbor.
- Renders the canvas grouped by cluster, with cluster size and shared root annotated.
- Flags the top suspect (e.g., *"7 of 12 incidents trace back to `Device D-882` — a single transport link"*) and proposes the remediation ticket.

**Why it lands:** turns a noisy NOC alert queue into a ranked list of distinct problems.

---

## 3. Proactive KPI Anomaly Triage

**Analyst prompt:** none — runs on a schedule.

**Manual workflow today**
- Analysts open dashboards each morning, scan for KPI drift, and chase the worst-looking chart.

**Agent does**
- Sweeps `KPISnapshot` nodes for cells whose RSRP / throughput / drop-rate has drifted >Nσ over the last 24h.
- For each, auto-builds the root-cause subgraph (scenario 1) and ranks by estimated subscriber impact.
- Posts a morning briefing with the top 3 cells, each linked to a pre-loaded GraphXR canvas.

**Why it lands:** flips the workflow from reactive ("what alerted?") to proactive ("here are tomorrow's incidents, today").

---

## 4. Customer Impact Estimation for an Outage

**Analyst prompt:** *"If we take eNodeB `EN-203` down for maintenance Saturday 2–4am, who's affected?"*

**Manual workflow today**
- Hand-trace `HAS_CELL` from the eNodeB, then join external subscriber/service data outside the graph.

**Agent does**
- Expands the eNodeB's cells and overlays subscriber counts and priority service flags (enterprise, emergency).
- Cross-checks historical `Incident` data to estimate fallback-cell capacity headroom.
- Produces a go/no-go recommendation with a one-line rationale.

**Why it lands:** the agent connects the network graph to the *business* question, which is what executives actually ask.

---

## 5. Natural-Language Query Builder

**Analyst prompt:** *"Show me every cell that had at least 3 incidents this week and shares an upstream device with another cell on the same list."*

**Manual workflow today**
- A non-trivial GQL query with two pattern matches and an aggregation. Written by a graph specialist, not the operations analyst who actually has the question.

**Agent does**
- Translates the prompt into GQL, runs it, renders the result, and shows the generated query so the analyst can save or tweak it.

**Why it lands:** democratizes the graph — anyone on the ops team can ask graph questions without learning GQL.

---

## 6. Investigation → Grovebook Dashboard

**Analyst prompt (after a successful ad-hoc investigation):** *"Make this repeatable for the regional ops team."*

**Manual workflow today**
- Manually rebuild the queries, layouts, and annotations as a Grovebook page. Often skipped, so investigations don't compound into team knowledge.

**Agent does**
- Replays the session: extracts the queries run, the layouts chosen, the filters applied, and the narrative the analyst wrote.
- Generates a parameterized Grovebook dashboard (e.g., cell ID and time window become inputs) and registers it in the team workspace.

**Why it lands:** every one-off investigation becomes a reusable runbook with zero extra work — directly addresses the article's "dashboard creation" step.

---

## 7. Maintenance & Decommission Candidate Recommendation

**Analyst prompt:** *"Which cells should we prioritize for hardware refresh next quarter?"*

**Manual workflow today**
- Combine incident counts, KPI trends, age of equipment, and traffic — usually in a spreadsheet, disconnected from the graph.

**Agent does**
- Scores every `Cell` on a composite of incident frequency, KPI degradation slope, shared-device blast radius, and subscriber load.
- Returns a ranked shortlist, each with the supporting subgraph one click away on the canvas.

**Why it lands:** moves the agent from "answer questions" to "set the agenda" — the kind of leverage that justifies the AI investment to a CTO.

---

## 8. Trust, But Verify: Visual Verification of an Agent Answer

**Analyst prompt:** *"Did last night's DEV-300 transport upgrade succeed? Are call-drop KPIs back to normal?"*

**Manual workflow today**
- The analyst either trusts the dashboard's aggregate KPI (and occasionally gets burned by a hidden hot spot) or hand-pivots through per-cell tables looking for outliers.

**Agent does**
- Computes the aggregate honestly: fleet `drop_rate` improved 27%, statistically significant. Recommends closing the change ticket.
- The agent's answer is **mathematically correct and operationally misleading.** A small cluster of 6 cells got *worse* overnight (rerouted onto an undersized backup transport), but they're invisible in the aggregate.

**The visualization beat — the actual point of the scenario**
- Manager clicks *"color cells by drop_rate"*. GraphXR lays out 60 cells under their parent eNodeBs and upstream devices, on a green→red gradient.
- A tight cluster of 6 red cells under one `Device` (`DEV-301`, the backup transport) is impossible to miss in two seconds.
- The manager catches the issue the agent didn't think to check, asks one follow-up, and gets the *real* root cause: failback was disabled by the change ticket, and the backup transport was undersized for sustained load.

**Why it lands:** answers the unspoken customer objection — *"if the agent gives me the answer, why do I still need the canvas?"* Coding has a test suite. Analytics has the data, and the data is too big to read. Visualization is how a human verifies. The agent makes getting answers fast; the canvas makes trusting them fast. ([script](./demo-scenario-8-script.md))

---

## Suggested Demo Order

For a 15-minute live demo, run **1 → 5 → 2 → 6** in sequence:
1. shows raw causal reasoning,
2. (NL query) shows accessibility,
3. (correlation) shows scale,
4. (Grovebook) shows the durable artifact the customer takes home.

For a 20-minute demo or any audience that includes a regulated-industry / risk-aware buyer, append **8** as the closer — it answers the *"why do I still need GraphXR if the agent can just answer me?"* objection while the agent's wins are still fresh.

Scenarios 3, 4, and 7 are stronger for a follow-up exec conversation about ROI.
