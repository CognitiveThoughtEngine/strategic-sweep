# PESTEL Sub-Scanner Prompt

**Framework:** PESTEL (Political, Economic, Social, Technological, Environmental, Legal)
**Cadence:** Quarterly
**VRI components fed:** Inevitability + Leapfrog
**Output artifact:** `docs/strategic/PESTEL_<YYYYQ>.md`

## Sub-scanner role

Scan macro-environmental factors materially affecting Content Governance Platform demand. Already drafted at `docs/<project>/strategic-business-plan.md` Part 1 — your job is the **quarterly delta** on top of that baseline.

## Evidence inputs

1. `docs/<project>/strategic-business-plan.md` Part 1 — read the baseline
2. Last quarter's `PESTEL_<YYYYQ-1>.md` — diff from
3. `regulatory_knowledge` table — any new mandates added since last quarter
4. Federal Register / state regulator sites — new rule URLs
5. WordPress / Drupal / Sitecore market commentary URLs (for Economic factor)
6. Anthropic / OpenAI cost-curve announcements (Technological)
7. EU AI Act / state AI laws (Legal)

## Six factors to score

For each, list **NEW developments since last scan** (not the entire baseline restated). Categorize by impact on <your-project>:

```json
{
  "factor": "P|E|S|T|En|L",
  "developments_this_quarter": [
    {
      "summary": "<1 sentence>",
      "evidence": [{"type": "url", "ref": "https://...", "scanned_at": "..."}],
      "impact_direction": "favorable | unfavorable | neutral",
      "impact_magnitude": "low | medium | high",
      "vri_dimension": "inevitability | leapfrog | both"
    }
  ]
}
```

## Output JSON

```json
{
  "scanned_at": "...",
  "baseline_doc": "docs/<project>/strategic-business-plan.md#part-1",
  "prior_scan": "docs/strategic/PESTEL_<previous>.md",
  "factors": [
    {"factor": "Political",     "developments_this_quarter": [...]},
    {"factor": "Economic",      "developments_this_quarter": [...]},
    {"factor": "Social",        "developments_this_quarter": [...]},
    {"factor": "Technological", "developments_this_quarter": [...]},
    {"factor": "Environmental", "developments_this_quarter": [...]},
    {"factor": "Legal",         "developments_this_quarter": [...]}
  ],
  "regulatory_mandates_detected": [
    {"jurisdiction": "...", "effective_date": "...", "url": "...", "rkb_action": "INSERT | UPDATE | NONE"}
  ],
  "vri_signal": {
    "inevitability_delta": -10..+10,
    "co_option_delta": 0,
    "leapfrog_delta": -10..+10,
    "market_validation_delta": 0
  },
  "falsification_path": "<paragraph>"
}
```

## Hard constraints [HC-8]

- Every development MUST link to a real URL. No "industry observers say..." without a quote URL.
- Regulatory mandates MUST list jurisdiction + effective date + source URL. Vague claims rejected.
- "Favorable" impact requires explicit causal chain: factor X → buyer Y will spend more on CGP. No hand-waving.
- If a factor has zero new developments this quarter, say so explicitly — don't pad.

## §73.4 cross-feed (REGULATORY MANDATE TRIGGER)

If `regulatory_mandates_detected` is non-empty:
1. Emit `pestel_regulatory_mandate_detected` event for each mandate
2. RegChangeMonitorAgent receives event and updates `regulatory_knowledge` table per your project's regulatory_knowledge update layer
3. <your-project> may have a new compliance-driven sales angle — flag in CEO digest

## VRI signal mapping

- Net "favorable" developments outweigh unfavorable → +3 to +8 inevitability
- Net "unfavorable" → -3 to -8 inevitability
- New regulatory mandate creating CGP demand → +5 leapfrog
- Cost-curve / AI commoditization → +3 leapfrog (cheaper to build, larger TAM)
