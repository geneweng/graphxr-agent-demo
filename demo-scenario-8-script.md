# Demo Scenario 8 — Trust, But Verify: Visual Verification of an Agent Answer

**Runtime:** ~3 minutes live. **Audience:** technical buyers, ops directors, anyone who has been burned by a confident-but-wrong dashboard.
**Goal:** answer the question every customer asks once they see the agent work — *"if the agent already gives me the answer, why do I still need the canvas?"*

**The thesis in one sentence:** an LLM agent collapses the work of *getting* an answer; it does not collapse the work of *trusting* it. Coding has a test suite. Analytics has the data — and the data is too big to read. Visualization is how a human verifies.

---

## Why this scenario exists

Every demo before this one shows the agent producing an answer faster than a human could. That's the easy half of the sale. The harder half — the one that closes regulated-industry buyers — is showing what happens when the answer needs to be defended, audited, or acted on under risk.

A senior analyst's verification habit isn't "re-read every row." It's "lay the data out structurally, look for what's anomalous, what's missing, what doesn't match the claim." That ritual is exactly what the GraphXR canvas exists to make fast — and it's exactly what no LLM, however capable, can do for the human reading its summary.

This demo shows a NOC manager about to act on an agent answer that is **statistically correct on the aggregate** but **structurally wrong in a way that matters**. One visual operation on the canvas catches it.

---

## Setup

### Mock graph

Last night the network team rolled a transport upgrade across the Bay Area cluster. The morning question is the simplest one possible: *did it work?*

**Nodes**
| Type | Count | Notes |
|---|---|---|
| eNodeB | 5 | `EN-201` … `EN-205` |
| Cell | 60 | 12 cells per eNodeB |
| Device | 3 | `DEV-300` (upgraded last night), `DEV-301` (backup transport), `DEV-302` (other region) |
| KPISnapshot | 60 | one per cell, `drop_rate` sampled at 06:00Z this morning |

**Edges:** standard `HAS_CELL`, `SERVES`, `HAS_KPI` from the article schema.

**Data is rigged so that:**
- 54 cells: `drop_rate` ∈ [0.2%, 0.9%] — at or better than baseline. The upgrade worked here.
- 6 cells: `drop_rate` ∈ [12%, 18%] — got *worse* overnight.
- The 6 bad cells share one thing: they're served by `DEV-301`, the **backup** transport that took unexpected load when `DEV-300` rebooted during the upgrade window. The backup was rated for 30 minutes of failover, not five hours — and automated failback was disabled by the change ticket.
- Fleet-wide mean `drop_rate`: **0.61%**, down from 0.84% baseline. By every aggregate test, the upgrade is a success.

**The "answer" the agent gives will be mathematically correct. The "answer" the manager actually needs is different.** That gap is the demo.

---

## The Demo

### Step 0 — Frame it (20 seconds)

> "It's 7am. The transport upgrade rolled at 2am. The NOC manager has 30 minutes before standup and one question to answer: *did the upgrade succeed?* Yes or no. Let's watch the agent answer — and then let's watch what happens when the manager **verifies**."

Open GraphXR. Empty canvas. Agent panel ready.

---

### Step 1 — The question

**Manager types:**
> *"Did last night's DEV-300 transport upgrade succeed? Are call-drop KPIs back to normal?"*

---

### Step 2 — The agent's confident, correct answer

```
✓ Upgrade window:                      2026-05-05 02:00–04:30Z
✓ Cells in scope:                      60 (EN-201..EN-205)
✓ Mean drop_rate, 24h pre-upgrade:     0.84%
✓ Mean drop_rate, 1h post-upgrade:     0.61%
✓ Δ:                                   -27%, p < 0.01

Recommendation: upgrade SUCCEEDED. Close CHG-2026-05-04-01.
```

> *"Last night's DEV-300 upgrade improved fleet drop_rate from 0.84% to 0.61% — a 27% improvement, statistically significant. Recommend closing the change ticket."*

The summary is plausible. The math is right. The query is auditable. **A junior manager would close the ticket here and move on.**

> "Pause. This is the moment the demo turns. The agent gave the manager exactly what they asked for. If we stop here, GraphXR is unnecessary — the agent has won. So watch what the manager does next."

---

### Step 3 — The verification ritual (15 seconds, one click)

The manager doesn't close the ticket. They click one button on the agent panel: **"Show me on the canvas — color cells by drop_rate."**

GraphXR renders 60 `Cell` nodes laid out by parent eNodeB and upstream `Device`, on a green→red `drop_rate` gradient.

What the eye sees in two seconds:

- 54 nodes are green or blue. Fine.
- A tight cluster of **6 red nodes**, all bunched under one `Device`: `DEV-301`.
- The other devices (`DEV-300`, `DEV-302`) are surrounded by green cells.

> "The aggregate said *the upgrade worked*. The picture says *the upgrade worked everywhere except the six cells that got pushed onto the backup transport — and those six are now in 12-to-18-percent drop-rate territory.*"

---

### Step 4 — The aha moment

The manager clicks the red cluster. The agent panel auto-updates with details on the selection:

```
Selection: 6 Cell nodes (C-3301..C-3306)
Common upstream: DEV-301 (backup transport)
drop_rate range:                12.4% – 17.8%
Pre-upgrade drop_rate (24h):    0.7% (baseline)
Subscriber load (07:00Z):       2,140 active sessions
Of which:                       3 enterprise SLA accounts (currently in breach)
```

The manager asks the follow-up the *visualization* made obvious — not the agent:

> *"How did these 6 cells end up on DEV-301?"*

Agent responds:
> *"`DEV-301` is the failover for `DEV-300`. When `DEV-300` rebooted at 02:14Z, traffic shifted to `DEV-301` and never failed back — automated failback was disabled by the change ticket. `DEV-301` is rated for 30 minutes of failover, not five hours."*

**This is the answer the manager actually needed.** The upgrade didn't fail — but the failback config did. Different ticket, different urgency, three enterprise customers in breach right now.

---

### Step 5 — Why visualization, not just a smarter agent? (30 seconds)

Pre-empt the buyer's natural rebuttal head-on:

> "Couldn't a smarter agent have caught this? In principle, yes — *if it had been asked the right question.* The manager asked 'did the upgrade succeed?' and the agent answered exactly that. The verification step doesn't need a smarter agent. It needs a way for the analyst to **see what the agent didn't think to look for**. A canvas colored by one metric, with one structural layout, exposes anomalies that no aggregate summary will surface — because aggregates are by definition the part of the data that *isn't* anomalous."

| What the agent's text gives you | What the canvas gives you |
|---|---|
| The answer the agent computed | Every neighbor of that answer |
| The aggregate | The distribution and where the outliers cluster |
| The path the agent traced | Every path the agent didn't trace |
| One claim with a confidence score | A picture you can disprove in two seconds |

This is the slide that goes in the deck.

---

## Speaker Notes

- **Don't oversell the agent's "mistake."** It didn't make one. It answered the question asked. The buyer's takeaway is *the question is never the only question* — and the canvas is how the human catches the second question.
- **Make the visual pop physically.** When the canvas resolves in Step 3, stand to the side, say nothing, and let the audience point at the red cluster themselves. The picture should do the work; your job is to not get in its way.
- **Tie back to the verification thesis.** Coding has a test suite — the spec defines correctness. Analytics has the data, and the data is too big to read. The canvas is how the analyst reads it. Say this out loud; it's the line buyers quote internally afterwards.
- **The buyer has been here.** Most ops directors have a story about acting on a clean dashboard and getting burned by a hidden cluster. Ask for the story; it sells the demo for you.
- **This scenario pairs well as the closer.** Run it after scenario 1 (root cause) and scenario 5 (NL query) — the audience has now seen the agent succeed twice, so the verification beat lands as *grown-up* tooling, not skepticism.

## Failure Modes to Rehearse

| Risk | Mitigation |
|---|---|
| Audience: *"wouldn't a better agent have run a per-cell check?"* | Concede yes — *if* you ask it to. The point is the human catching the unasked question. |
| The red cluster gets buried in the layout | Pre-pin a layout that puts each `Device` node at a centroid of its served cells; rehearse the color scale and gradient breakpoints. |
| Audience: *"why not just alert on a per-cell threshold?"* | Concede: alerts catch *known* patterns. Visualization catches the *new* pattern that nobody wrote an alert for yet. The 30-minute-failover-rating wasn't on anyone's alert list. |
| Audience: *"isn't this just a chart?"* | Show the same data as a histogram of drop-rate values — the 6 outliers show as a small bar but you can't tell *they all share one upstream device*. The graph layout is what makes the structural cause visible. |

## What to Hand the Customer Afterwards

1. This script and the canvas snapshot showing the red cluster under `DEV-301`.
2. A side-by-side: the agent's text summary vs. the canvas image, captioned *"both true, only one actionable."* This is the asset that travels best in customer Slack channels.
3. The "agent text vs. canvas" comparison table from Step 5, as a one-pager for executive readouts.
4. Pointer back to scenarios 1 and 6: once the verified investigation is correct, scenario 6 turns it into a runbook so this catch becomes a reusable check, not a lucky save.
