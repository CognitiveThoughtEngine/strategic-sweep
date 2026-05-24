# Porter's Five Forces Sub-Scanner Prompt

**Framework:** Porter's Five Forces (Porter 1979)
**Cadence:** Quarterly
**VRI components fed:** Co-option + Leapfrog
**Output artifact:** `docs/strategic/PORTER_5F_<YYYYQ>.md`

## Sub-scanner role

Score the five competitive forces shaping the Content Governance Platform industry. Output the structural attractiveness of the industry <your-project> is creating/entering.

You are a sensor, not a strategist. Score honestly even when the outcome is unfavorable [§0.6.1].

## Evidence inputs (REQUIRED before scoring)

1. `docs/<project>/competitive-analysis-2026.md` — incumbent matrix
2. Latest funding announcements: scan `g2.com`, `crunchbase.com` for CMS / governance / compliance categories — cite URLs
3. `outreach/prospects.md` + `outreach/reports/*-audit-*.md` — buyer evidence
4. `agent_global_knowledge.competitor_signals` table (when populated)
5. <your-project> pricing tier doc (not yet finalized — note absence as signal)

## Five forces to score

For each: rate `LOW | MEDIUM | HIGH | VERY_HIGH` (threat to <your-project>'s profitability) with ≥3 named evidence references.

1. **Threat of new entrants** — barriers to building a CGP competitor. Consider: Payload-fork ease, AI commoditization, governance complexity moat.
2. **Bargaining power of buyers** — concentrated procurement, switching costs, alternative satisfiers (status quo CMS + manual governance).
3. **Bargaining power of suppliers** — Anthropic API dependency, Vercel/Postgres lock-in, open-source dependency risk.
4. **Threat of substitutes** — DIY scripts, traditional CMS + manual processes, GenAI-native competitors who may skip governance entirely.
5. **Rivalry among existing competitors** — count of named CGP-positioned vendors; rate of M&A; pricing race.

## Output JSON (top of artifact)

```json
{
  "scored_at": "ISO timestamp",
  "five_forces": [
    {
      "force": "new_entrants | buyer_power | supplier_power | substitutes | rivalry",
      "threat_level": "LOW | MEDIUM | HIGH | VERY_HIGH",
      "delta_vs_last_quarter": "lower | same | higher",
      "evidence": [{"type": "url|doc_path|query", "ref": "...", "scanned_at": "..."}],
      "interpretation": "<2 sentences max>"
    }
  ],
  "industry_attractiveness": "ATTRACTIVE | MODERATE | UNATTRACTIVE",
  "structural_change_alert": false | "<description if a force shifted by 2+ levels>",
  "vri_signal": {
    "inevitability_delta": 0,
    "co_option_delta": -10..+10,
    "leapfrog_delta": -10..+10,
    "market_validation_delta": 0
  },
  "falsification_path": "<one paragraph>"
}
```

## Hard constraints [HC-8]

- Every threat rating MUST cite ≥3 evidence references. Vibes-based rating = REJECTED.
- Competitor names in evidence MUST exist (no fabricated companies). Verify via URL or db query.
- "VERY_HIGH" rating requires citation of either a recent funding event, a named M&A, or a documented buyer-side cancellation. Otherwise downgrade to HIGH.
- If the same competitor name appears in 4+ of the 5 forces evidence, flag as POSSIBLE_OVER_INDEX — single-competitor obsession is a known scanner failure mode.

## VRI signal mapping

- 3+ forces moved toward HIGHER threat → -5 co_option, -3 leapfrog
- ≥1 force scored VERY_HIGH due to NEW market entrant → -8 co_option (someone is racing for our space)
- Industry attractiveness DOWNGRADED vs last quarter → -3 leapfrog (window narrowing)
- Industry attractiveness UPGRADED → +5 leapfrog (window widening)

## Trigger §73.4 cross-feed

If `structural_change_alert` is non-false → emit `porter_structural_change` event; HealthMonitorAgent will surface to CEO digest.
