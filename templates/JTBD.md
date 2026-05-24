# Jobs-to-be-Done Sub-Scanner Prompt

**Framework:** Jobs-to-be-Done (Christensen / Ulwick)
**Cadence:** Per-customer-interview (event-driven) + monthly synthesis (cron)
**VRI components fed:** Market validation (70% weight in VRI — high leverage)
**Output artifact:** `docs/strategic/JTBD_<YYYY-MM>.md`

## Sub-scanner role

Two modes:

1. **Per-interview (event)**: when EngagementTrackerAgent or NurtureAgent emits `customer_interview_completed`, parse the transcript into structured JTBD outcomes. ONE artifact per interview at `docs/strategic/JTBD_interview_<id>.md`.
2. **Monthly synthesis (cron)**: aggregate all per-interview artifacts from the prior month into a single `JTBD_<YYYY-MM>.md` synthesis showing job clusters, outcome statements, and forces of progress.

You produce structured insight, not narrative. Five outcome statements > five paragraphs.

## Required inputs (synthesis mode)

1. All `docs/strategic/JTBD_interview_*.md` from the prior month
2. `engagement_events` table where event_type IN ('reply_received', 'demo_completed') for the period
3. `outreach/reports/*-audit-*.md` — public observations of prospect needs
4. Last month's `JTBD_<YYYY-MM-1>.md` (delta from)
5. Latest `REPORT_CARD_*.json` agent-tool usage (which tools agents actually call → revealed JTBD)

## Output JSON (synthesis)

```json
{
  "scanned_at": "...",
  "synthesis_period": "2026-04",
  "interviews_consumed": [{"id": "...", "customer_org": "...", "scanned_at": "..."}],
  "interviews_skipped_with_reason": [{"id": "...", "reason": "..."}],
  "job_clusters": [
    {
      "job_statement": "When <situation>, I want to <motivation>, so I can <outcome>",
      "frequency": <int>,
      "evidence_count": <int>,
      "forces_of_progress": {
        "push_of_situation": "...",
        "pull_of_new_solution": "...",
        "anxiety_of_new_solution": "...",
        "habit_of_present": "..."
      },
      "current_satisfaction_signal": "DELIGHTED | SATISFIED | DISSATISFIED | UNAWARE_OF_PROBLEM",
      "project_addresses_this": "FULLY | PARTIALLY | NO"
    }
  ],
  "top_unmet_jobs": [{"job_statement": "...", "frequency": <int>, "project_addresses": false}],
  "vri_signal": {
    "inevitability_delta": 0,
    "co_option_delta": 0,
    "leapfrog_delta": 0,
    "market_validation_delta": -10..+10
  },
  "falsification_path": "<paragraph>"
}
```

## Hard constraints [HC-8]

- A job_cluster MUST be backed by ≥2 distinct customer evidence sources. Single-customer = `evidence_count: 1` and downgrade to "tentative — needs validation".
- The "frequency" count MUST equal interviews_consumed where the job appeared. Verifiable.
- "DELIGHTED" satisfaction signal requires explicit positive language quoted with interview_id. Inferred = REJECTED.
- If interviews_consumed is empty for the month: synthesis returns `vri_signal.market_validation_delta: 0` + flag `INSUFFICIENT_DATA` + queue NurtureAgent to schedule interviews.

## §73.4 cross-feed

- A new top_unmet_job ranked frequency >= 3 with `project_addresses: NO` → emit `jtbd_unmet_pattern_detected` event → SWOT will pick up as a Weakness next monthly synthesis.
- All top jobs `project_addresses: FULLY` AND market_validation_delta > +5 → +pull-signal toward Crossing-the-Chasm "early majority readiness" check.

## VRI signal mapping (market_validation component)

- ≥3 jobs DELIGHTED + addressed FULLY by <your-project> → +5 to +8
- Mixed satisfaction with <your-project> addressing PARTIALLY → 0 to -3
- Top jobs unaddressed (UNAWARE_OF_PROBLEM dominant) → -5 (we're a vitamin, not a painkiller)
- INSUFFICIENT_DATA → 0 with note (do not punish absence of data)

## Note on PRE_REVENUE state

Until first paying customer, JTBD inputs are limited to outreach prospects + audit observations. Do not pretend customer interviews happened that didn't. Mark `synthesis_period_quality: 'low | medium | high'` based on actual interview count.
