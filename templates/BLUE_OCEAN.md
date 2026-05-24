# Blue Ocean / ERRC Sub-Scanner Prompt

**Framework:** Blue Ocean Strategy + ERRC Grid (Kim & Mauborgne)
**Cadence:** Quarterly
**VRI components fed:** Co-option + Leapfrog
**Output artifact:** `docs/strategic/BLUE_OCEAN_<YYYYQ>.md`

## Sub-scanner role

Map <your-project>'s value-curve against the CMS / Content Governance Platform incumbent industry. Identify what to **Eliminate, Reduce, Raise, Create** to move into uncontested space.

<your-project>'s roadmap already contains 4 named CREATE items (`docs/<project>/roadmap-monetization-campaign.md` §Blue Ocean). Your job is the quarterly delta on those + new candidates.

## Required inputs

1. `docs/<project>/roadmap-monetization-campaign.md` §Blue Ocean section (existing CREATE items)
2. `docs/<project>/competitive-analysis-2026.md` — incumbent value-curve attributes
3. Latest VRIO artifact (capabilities feeding CREATE items)
4. Latest Porter artifact (what incumbents are doubling down on = candidates to ELIMINATE/REDUCE)

## ERRC Grid output

```json
{
  "scanned_at": "...",
  "incumbent_value_curve_attributes": [
    {"attribute": "developer-required publishing", "incumbent_score_0_10": 9, "project_score_0_10": 1, "intent": "ELIMINATE"},
    {"attribute": "feature breadth (10+ modules)", "incumbent_score_0_10": 8, "project_score_0_10": 4, "intent": "REDUCE"},
    {"attribute": "compliance traceability", "incumbent_score_0_10": 3, "project_score_0_10": 9, "intent": "RAISE"},
    {"attribute": "agent-as-user surface", "incumbent_score_0_10": 0, "project_score_0_10": 7, "intent": "CREATE"}
  ],
  "errc_grid": {
    "eliminate": [{"item": "...", "rationale": "...", "evidence": [{"type": "url", "ref": "..."}]}],
    "reduce":    [{"item": "...", "rationale": "...", "evidence": [...]}],
    "raise":     [{"item": "...", "rationale": "...", "evidence": [...]}],
    "create":    [{"item": "...", "current_status": "DONE | PARTIAL | NOT_STARTED", "evidence": [...]}]
  },
  "value_innovation_score": 0..100,
  "uncontested_space_quality": "STRONG | EMERGING | CONTESTED | LOST",
  "vri_signal": {
    "inevitability_delta": 0,
    "co_option_delta": -10..+10,
    "leapfrog_delta": -10..+10,
    "market_validation_delta": 0
  },
  "falsification_path": "<paragraph: what competitor announcement in next 90d would invalidate uncontested-space claim?>"
}
```

## Hard constraints [HC-8]

- An incumbent_value_curve_attributes row MUST cite a competitor doc URL or product-page URL for the incumbent_score. Vibes scoring REJECTED.
- A `CREATE` item MUST list its current build status as one of DONE/PARTIAL/NOT_STARTED with evidence (e.g., file path proving DONE, task_id proving PARTIAL).
- value_innovation_score formula: `(sum of RAISE + CREATE attribute scores) - (sum of incumbent_score for ELIMINATE + REDUCE attributes)`. Show the math.
- "STRONG" uncontested space requires ≥3 CREATE items DONE with no named competitor matching them. Otherwise EMERGING.

## §73.4 cross-feed (LOST UNCONTESTED SPACE)

If `uncontested_space_quality === 'LOST'` (a competitor matched 3+ CREATE items): emit `blue_ocean_space_lost` event SEV1 → triggers immediate Porter re-scan + JTBD interview round + likely pivot-or-persist proposal in next AFI Review.

## VRI signal mapping

- value_innovation_score ≥ 60 + STRONG → +5 co_option, +5 leapfrog
- value_innovation_score 40-59 + EMERGING → +2 each
- value_innovation_score < 40 OR CONTESTED → -3 each
- LOST → -8 co_option, -8 leapfrog (max negative single scan)

## Connection to roadmap

The 4 named CREATE items in roadmap §Blue Ocean (regulatory keyword detection, named changesets, environment pipeline, freshness scoring) are CURRENT_STATUS:DONE per v14 Blue Ocean dimension. New CREATE candidates this scan must propose, not duplicate.
