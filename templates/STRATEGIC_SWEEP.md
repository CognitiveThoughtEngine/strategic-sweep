# STRATEGIC_SWEEP artifact template

This is the template the `/strategic-sweep` skill uses to structure each on-demand sweep.

Each sweep is a NEW dated file at `docs/strategic/STRATEGIC_SWEEP_<YYYY>-<MM>-<DD>.md`. Per §13 (immutability), once written, never edit — re-runs produce a new dated file.

Distinct from `docs/strategic/STRATEGIC_SWEEP_<YYYY>Q<N>.md` which is the quarterly artifact owned by StrategicSensorAgent (cron-driven, framework-refresh focus). The dated sweeps are on-demand synthesis with fresh news.

---

## Required frontmatter

```yaml
---
artifact: STRATEGIC_SWEEP
date: <YYYY-MM-DD>
scanned_at: <ISO 8601 with Z timezone>
scanned_by: orchestrator (/strategic-sweep skill)
news_cutoff_iso: <ISO 8601 — latest source date observed in Phase 2>
prior_sweep_ref: <path to most recent prior sweep>
sources_consulted: <integer — total Phase 2 query results retained>
inputs_consumed:
  - docs/strategic/VRIO_<period>.md
  - docs/strategic/PORTER_5F_<period>.md
  - docs/strategic/PESTEL_<period>.md
  - docs/strategic/BLUE_OCEAN_<period>.md
  - docs/strategic/JTBD_<period>.md
  - docs/strategic/WARDLEY_<period>.md
  - docs/strategic/CHASM_<period>.md
  - reports/REPORT_CARD_<latest>.md
  - <project>/cms/PRODUCTION_GATE.json
inputs_missing:
  - <any framework artifact that doesn't exist or wasn't consulted>
  - <any WebSearch query that failed or returned only noise — HC-8 honest>
vri_components:
  inevitability: <0–100>
  co_option: <0–100>
  leapfrog: <0–100>
  market_validation: <0–100>
vri_score_weighted: <integer per Amendment 73 §73.6>
vri_delta_vs_prior: <±integer>
vri_ceiling_note: "Per §28.5.2.7, capped at 70 while any 12-Number below floor"
constitutional_authority: HRAO-E v1.5 §28 (SIA) + Amendment 73 §73.4 (signal trigger) + HC-8 + §0.6.1
status: DRAFT — pending CEO ratification per HC-19/A69 if used externally
immutable: true per §13
---
```

---

## Body sections (required, in order)

### 1. Executive Summary

One short paragraph. The sweep's net call in 2–3 sentences. State headline VRI score + delta + top 1 recommendation.

### 2. Top 3 Market Shifts Since Prior Sweep

For each shift:

- **Shift N:** <one-line description>
- **Mechanism:** <why this matters for your project>
- **Confidence:** HIGH | MED | LOW (with reason)
- **Sources** (≥2 per HC-8): URL, date, 1-line summary
- **Falsification criteria:** what evidence in 90 days would invalidate this shift?

### 3. Framework Deltas Since Prior Sweep

Table form. Only frameworks that moved.

| Framework | Component touched | Prior | New | Delta | Driver signal |
|---|---|---|---|---|---|
| PESTEL | Regulatory layer | <X> | <Y> | <±N> | <Phase 2 signal ref> |
| Porter | Regulator force | ... | ... | ... | ... |
| Blue Ocean | Create item | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... |

If a framework didn't move, do not list it (signal-to-noise discipline).

### 4. VRI Math (per Amendment 73 §73.6)

```
inevitability_delta : <breakdown by source framework>
co_option_delta     : <breakdown>
leapfrog_delta      : <breakdown>
market_validation   : <from 12 Numbers / direct customer evidence>

Components (baseline 50 + delta, clamped 0..100):
  inevitability     = ...
  co_option         = ...
  leapfrog          = ...
  market_validation = ...

Weighted VRI = 0.10·X + 0.10·Y + 0.10·Z + 0.70·W = N / 100
```

### 5. Recommendations (max 3 per bucket — 9 total)

For each recommendation, use this exact structure:

```markdown
**REC-N:** <one-sentence action verb + object>

- **Bucket:** IMMEDIATE (≤7d) | TACTICAL (30d) | STRATEGIC (quarter+)
- **Cynefin regime:** Clear (sense → categorize → respond) | Complicated (sense → analyze → respond) | Complex (probe → sense → respond) | Chaotic (act → sense → respond)
- **Reversibility:** REVERSIBLE | ONE-WAY (Real Options lens)
- **Why now:** <signal trigger + framework deltas it sits on>
- **Confidence:** HIGH | MED | LOW + reason
- **Cost / effort:** <minutes | hours | days | budget>
- **Owner / routing:** CEO | OutreachAgent | StrategicSensorAgent | PlatformOrchestrator | etc.
- **Blocked by:** <gate / CEO action / prerequisite — or "nothing">
- **Falsification criteria:** <what evidence in N days would prove this rec wrong>
- **Maps to TASK_QUEUE.md item:** <O-N | P-N | G-N | C-N | new task to file>
```

### 6. Disconfirming Evidence (§0.6.1 mandatory)

List ≥3 pieces of evidence AGAINST the sweep's net call. If you cannot find 3, the sweep is too internally coherent to trust — flag this loudly.

### 7. What This Sweep Does NOT Address

Honest scope-limit. Examples:
- "WebSearch only — no paywalled trade press (Bloomberg, FT) consulted"
- "No customer interviews this cycle — JTBD signal still synthetic"
- "Did not re-run individual framework artifacts — that's StrategicSensorAgent's job"

### 8. Routing — Next Cycle

What should trigger the next /strategic-sweep invocation? Specific conditions:
- "If <signal>, re-sweep within 7 days"
- "Default cadence: <weekly | monthly | event-only>"

---

## Anti-overstate self-check (before writing the artifact)

The skill instruction body enforces these via R-019. Template restates them so the artifact author keeps them in mind:

- Every claim cites ≥2 sources.
- Every recommendation has a falsification criterion.
- Disconfirming evidence section present (≥3 items).
- Cap of 9 recommendations total — more is noise.
- Generic strategic advice rejected — every rec maps to a project initiative or task.
- Marked DRAFT pending CEO ratification per HC-19/A69 if used externally.
- Immutable once written per §13 — re-runs produce new dated file.

---

## Authority

Template established 2026-05-02 alongside `.claude/commands/strategic-sweep.md` skill. Owned by orchestrator. Modifications require constitutional review under §20 if they affect what the skill produces (the artifact shape is part of the skill contract).
