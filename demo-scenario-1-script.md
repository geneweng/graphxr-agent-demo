# Demo Scenario 1 — Conversational Root Cause Analysis

**Runtime:** ~3 minutes live. **Audience:** telco NOC analyst, ops manager, or technical buyer.
**Goal:** show the agent collapsing a 15-minute manual investigation into one conversational turn, with the analyst still in control on the GraphXR canvas.

---

## Setup

### Mock graph (Spanner Graph)

A small, hand-tuned slice of the schema from the article — large enough to be believable, small enough to render cleanly on a projector.

**Nodes**
| Type | ID | Key properties |
|---|---|---|
| eNodeB | `EN-204` | site=Mountain View-3, vendor=Ericsson |
| Cell | `C-4471` | sector=2, band=B41, status=degraded |
| Cell | `C-4472` | sector=1, band=B41, status=ok (sibling) |
| Cell | `C-4473` | sector=3, band=B41, status=ok (sibling) |
| Cell | `C-5012` | parent=`EN-207`, status=degraded |
| Incident | `INC-9921` | severity=major, opened=2026-05-01T09:17Z |
| Incident | `INC-9922` | severity=major, opened=2026-05-01T09:19Z (on `C-5012`) |
| Procedure | `PROC-RRC-SETUP` | failure_count_1h=312 |
| Procedure | `PROC-S1-HANDOVER` | failure_count_1h=14 (baseline) |
| Device | `DEV-882` | type=transport-link, role=backhaul, shared by `EN-204` & `EN-207` |
| KPISnapshot | 12 nodes around `C-4471` | drop_rate, RSRP, throughput, sampled every 5 min from 08:30–10:00 |

**Edges**
- `EN-204 -[:HAS_CELL]-> C-4471, C-4472, C-4473`
- `EN-207 -[:HAS_CELL]-> C-5012`
- `INC-9921 -[:AFFECTS_CELL]-> C-4471`
- `INC-9922 -[:AFFECTS_CELL]-> C-5012`
- `C-4471 -[:HAS_KPI]-> KPISnapshot{*}` (drop_rate spikes from 0.8% → 11.4% at 09:15)
- `PROC-RRC-SETUP -[:PERFORMS]-> DEV-882`
- `DEV-882 -[:SERVES]-> EN-204, EN-207`

**The "answer" baked into the data:** `DEV-882` (a shared backhaul transport link) degraded at 09:14, causing `PROC-RRC-SETUP` failures to spike, which surface as drop-rate KPI degradation on every cell served by both `EN-204` and `EN-207`. `C-4471` is one symptom; `C-5012` is another. Sibling cells `C-4472` / `C-4473` are healthy because they're served by a different transport path.

---

## The Demo

### Step 0 — Frame it (15 seconds)

> "It's 9:20am. A NOC analyst sees a customer complaint about dropped calls in Mountain View. The cell is `C-4471`. In the manual workflow from the article, they'd open GraphXR, write a GQL query, expand the graph by hand, scroll through KPI charts, and check sibling cells. Let's watch the agent do it."

Open GraphXR with an empty canvas and the agent panel visible.

---

### Step 1 — Single conversational prompt

**Analyst types:**
> *"Why did cell C-4471 start dropping calls around 9:15 this morning?"*

---

### Step 2 — Agent's visible chain of work

The agent panel streams these steps live (each is a clickable artifact the analyst can audit):

**① Parse intent**
```
entity: Cell(id=C-4471)
metric: drop_rate
event_time: 2026-05-01 09:15 ± 30min
goal: causal_explanation
```

**② Generated GQL** (shown in a collapsible code block — auditability is a selling point)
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

**③ Canvas action:** parametric layout centered on `C-4471`, KPI snapshots fanned out as a timeline, incident pinned, transport device highlighted in red.

**④ Correlation pass:**
```
KPI drift detected:  drop_rate  0.8% → 11.4%  at 09:15Z  (Δ = +13σ)
Procedure spike:     PROC-RRC-SETUP failures 14 → 312/h  starting 09:14Z
Shared upstream:     DEV-882 serves EN-204 (this cell) AND EN-207 (C-5012, also degraded)
Sibling check:       C-4472, C-4473 healthy → not a site-wide radio issue
```

**⑤ Hypothesis ranking:**
| Hypothesis | Evidence | Score |
|---|---|---|
| Backhaul transport `DEV-882` degraded | shared-device pattern, time-aligned RRC failures, second cell `C-5012` co-affected | **0.92** |
| Radio interference at `EN-204` | ruled out — sibling cells healthy | 0.04 |
| Cell-local hardware fault | ruled out — failure pattern is procedure-level, not radio | 0.03 |

---

### Step 3 — Agent's natural-language summary

> **Likely root cause: backhaul transport `DEV-882`.**
>
> Drop rate on `C-4471` jumped from 0.8% to 11.4% at 09:15Z, one minute after `PROC-RRC-SETUP` failures spiked 22× across the cluster. `DEV-882` is the only shared upstream between `C-4471` (under `EN-204`) and `C-5012` (under `EN-207`), which is showing the same symptom. Sibling cells `C-4472` and `C-4473` on the same eNodeB are healthy, ruling out a site-local radio issue.
>
> **Recommended next step:** open a transport ticket against `DEV-882` and check optical levels on the backhaul path. I can prepare the ticket — want me to?
>
> *Sources: 12 KPI snapshots, 2 incidents, 1 device, 4 cells (highlighted on canvas).*

---

### Step 4 — The "wow" interaction (30 seconds)

The presenter clicks `DEV-882` on the canvas. The agent panel auto-updates:

> *"`DEV-882` is a Ciena transport link installed 2019-03; it has been the upstream for 4 prior incidents in the last 90 days, all clustered around peak hours. Want me to pull the maintenance history?"*

This is the moment that closes the deal — the canvas and the agent are one surface, not two.

---

## Speaker Notes

- **Don't skip step ②.** Buyers in regulated industries care that the agent's queries are auditable. Showing the GQL is what separates this from a black-box LLM demo.
- **Emphasize the sibling check.** It's the kind of "ruling out" reasoning that a junior analyst forgets and a senior analyst does instinctively. The agent doing it is the proof point that this isn't just keyword search.
- **The canvas stays primary.** Every claim in the summary corresponds to a node/edge highlighted on screen. The agent augments GraphXR, it doesn't replace it.
- **If asked "what if it's wrong?":** the agent shows its work — query, evidence, ranked hypotheses with scores. The analyst can dismiss the top hypothesis and the agent re-ranks. Demo this as a backup beat if there's time.

## Failure Modes to Rehearse

| Risk | Mitigation |
|---|---|
| Live Spanner query latency on stage | Pre-warm the cache; have a cached canvas snapshot as fallback. |
| LLM phrases the summary differently each run | Pin temperature low; have a screenshot fallback for the summary panel. |
| Audience asks "can it do *my* schema?" | Have the schema-introspection demo ready as a follow-up — the agent reads the Spanner Graph DDL at session start. |

## What to Hand the Customer Afterwards

1. This script.
2. A recording of the run.
3. The generated GQL from step ②, as a starter snippet for their own analysts.
4. Pointer to scenario 6 (auto-Grovebook) — the natural follow-up: *"now turn this into a runbook."*
