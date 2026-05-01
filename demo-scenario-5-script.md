# Demo Scenario 5 — Natural-Language Query Builder

**Runtime:** ~3 minutes live. **Audience:** ops analysts, regional NOC leads, anyone allergic to GQL.
**Goal:** show that anyone on the ops team can ask graph questions in English and get a correct, editable, auditable GQL query — no graph specialist required.

**Pairs naturally after scenario 1.** Scenario 1 sells *causal reasoning*; this one sells *accessibility*. Together they answer "is the agent smart?" and "is it for me?"

---

## Setup

Reuse the scenario 1 graph slice (Mountain View cluster) and extend it with a second cluster so the multi-pattern query has something to find:

**Additional nodes**
| Type | ID | Key properties |
|---|---|---|
| eNodeB | `EN-310` | site=Sunnyvale-1 |
| Cell | `C-6201` | parent=`EN-310`, incident_count_7d=4 |
| Cell | `C-6202` | parent=`EN-310`, incident_count_7d=3 |
| Cell | `C-7044` | parent=`EN-411`, incident_count_7d=5, shares `DEV-882` upstream |
| Device | `DEV-991` | type=transport-link, shared by `EN-310` only |
| Incident | `INC-9801..9815` | various, distributed across the above cells over 7 days |

**The answer baked in:** `C-4471`, `C-5012`, and `C-7044` all have ≥3 incidents this week *and* share `DEV-882` upstream. `C-6201` and `C-6202` have ≥3 incidents but share `DEV-991`, which is unique to their cluster — they should be excluded by the "shares upstream with another cell on the list" clause. This is the kind of pattern that's annoying to write in GQL and easy to get subtly wrong.

---

## The Demo

### Step 0 — Frame it (15 seconds)

> "Most of the value in a graph database is locked behind whoever can write the query. Here's what happens when we move that wall."

Open GraphXR. Empty canvas. Agent panel ready.

---

### Step 1 — The kind of question an ops lead actually asks

**Analyst types** (read it out loud — the awkward phrasing is the point):
> *"Show me every cell that had at least 3 incidents this week and shares an upstream device with another cell on the same list."*

> "Notice this isn't a clean spec — it's how a regional ops lead would actually ask it in Slack. Two pattern matches, an aggregation, and a self-join. Let's see what the agent does with it."

---

### Step 2 — Agent's structured interpretation

The agent panel renders its understanding *before* running anything — this is the trust beat:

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

**[Refine]** **[Run]**

> "If the agent guessed wrong, the analyst corrects it in English here — they never have to learn GQL to course-correct."

Click **Run**.

---

### Step 3 — Generated GQL (collapsible, but show it)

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

> "Two pattern matches, a self-join via `c <> c2`, an `IN` filter to enforce the shared-device constraint. This is the query the agent saved your team from writing — and would have taken a graph specialist 10 minutes and a couple of typos to get right."

---

### Step 4 — Result on canvas

Three cells light up (`C-7044`, `C-4471`, `C-5012`), connected through `DEV-882`. `C-6201` / `C-6202` are *not* in the result — verify out loud:

> "And notice the agent correctly excluded `C-6201` and `C-6202`. They had enough incidents, but their upstream `DEV-991` isn't shared with anyone else on the list. That's the subtle clause an analyst writing this by hand at 9pm would forget."

Result table in the agent panel:

| cell | incidents | shared_upstream | peers |
|---|---|---|---|
| C-7044 | 5 | DEV-882 | C-4471, C-5012 |
| C-4471 | 4 | DEV-882 | C-5012, C-7044 |
| C-5012 | 3 | DEV-882 | C-4471, C-7044 |

---

### Step 5 — The follow-up that makes it feel real (45 seconds)

**Analyst types:**
> *"same thing but only enterprise-customer cells, last 30 days"*

The agent shows the diff against the previous query (just the changed clauses, highlighted) and re-runs. This is the beat that sells *iteration speed* — the analyst is now in a conversation with their data, not a query editor.

```diff
- WHERE i.opened_at >= datetime('2026-04-24T00:00:00Z')   -- last 7 days
+ WHERE i.opened_at >= datetime('2026-04-01T09:30:00Z')   -- last 30 days

+ MATCH (c)-[:HAS_TIER]->(:CustomerTier {name: 'enterprise'})
```

---

### Step 6 — Save it

**Analyst types:**
> *"save this as 'shared-upstream weekly' and pin it to the regional dashboard"*

Agent confirms; the query becomes a parameterized Grovebook tile. (Natural handoff to scenario 6.)

---

## Speaker Notes

- **Read the prompt out loud, awkward phrasing and all.** The point is that the analyst doesn't have to translate their question into "query-shape" first. If the prompt sounds too clean, redo it with a hesitation: *"...uh, every cell that had a bunch of incidents, like 3 or more, and..."* — the agent should still get it.
- **Linger on Step 2 (the interpretation).** This is where skeptical buyers relax — they see the agent's understanding *before* it runs, which is the antidote to "AI hallucinated my query."
- **Show the GQL even though nobody will read it on stage.** The presence of it is the auditability story.
- **Step 4's exclusion of `C-6201`/`C-6202` is the proof point.** If you skip it, the demo is a cool toy; if you call it out, the demo is "the agent does the careful thinking my analysts skip when they're tired."
- **Step 5 is the secret weapon.** Anyone who's used a BI tool knows the pain of rewriting a query for a slightly different question. The diff view + re-run is what wins the second meeting.

## Failure Modes to Rehearse

| Risk | Mitigation |
|---|---|
| Agent misinterprets "this week" | Pre-pin the date in session context, or rephrase to "last 7 days" if the demo clock is ambiguous. |
| Generated GQL is correct but slow | Pre-warm against the demo dataset. Have the cached result table as a fallback. |
| Audience asks "what about JOIN-style SQL minds?" | Have a side-by-side: same question in SQL on a relational schema (3-table join, GROUP BY, HAVING, self-join) vs. the agent's prompt. |
| Audience asks "what if our schema is bigger?" | Mention schema introspection: at session start the agent reads the Spanner Graph DDL and only proposes nodes/edges that exist. Demo as a follow-up. |

## What to Hand the Customer Afterwards

1. This script.
2. The generated GQL from Step 3 (and the diff from Step 5) — both as starter snippets.
3. The 5-prompt cheat sheet of "how to ask the agent" tuned to their schema. *This is the artifact that gets passed around the customer's ops team after the meeting and drives organic adoption.*
4. Pointer to scenario 6 (auto-Grovebook) — Step 6 above is the natural lead-in.
