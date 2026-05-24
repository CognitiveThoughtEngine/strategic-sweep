# Crossing the Chasm Sub-Scanner Prompt

**Framework:** Crossing the Chasm — Technology Adoption Lifecycle (Geoffrey Moore)
**Cadence:** Semi-annual
**VRI components fed:** Market validation (segment maturity)
**Output artifact:** `docs/strategic/CHASM_<YYYY-H>.md`

## Sub-scanner role

Determine <your-project>'s current stage on the technology adoption curve, identify the chasm-crossing target segment (the "head pin"), and surface signals indicating proximity to (or fall-back from) the chasm.

The 5 stages: **Innovators → Early Adopters → [CHASM] → Early Majority → Late Majority → Laggards**.

<your-project> at v14 is PRE_REVENUE — almost certainly in **Innovators** or **Early Adopters**. Your job is to confirm and identify what would constitute crossing into Early Majority.

## Required inputs

1. `outreach/prospects.md` + all `outreach/reports/*-audit-*.md` (prospect characteristics)
2. `engagement_events` (response patterns by prospect type)
3. Latest `REPORT_CARD_*.json` (#4 MRR, customer count, named customers)
4. Latest `JTBD_*.md` (interview characteristics — pragmatist vs visionary signals)
5. `docs/<project>/strategic-business-plan.md` (target customer profile)
6. Last `CHASM_<YYYY-H-1>.md` — diff from

## Stage indicators (Moore's heuristics)

For each potential stage, score signal strength 0–10:

| Stage | Signals indicating this stage |
|---|---|
| Innovators | Free trials, technical curiosity, no PO, "let me try" attitude |
| Early Adopters | Visionary buyer, willing to bet on incomplete product, expects future-roadmap promises, mid-5-figure deals possible |
| Early Majority | Pragmatist buyer, references required, demands proven implementation, asks "who else uses this in my industry?", expects 90% feature parity with incumbents |
| Late Majority | Conservative buyer, wants commodity pricing, demands compliance certifications (SOC 2, ISO), full vendor support |
| Laggards | Skeptic, only adopts when forced, demands status quo preservation |

## Output JSON

```json
{
  "scanned_at": "...",
  "current_stage_assessment": {
    "primary_stage": "Innovators | Early Adopters | crossed_to_Early_Majority | ...",
    "confidence": 0.0..1.0,
    "evidence": [{"type": "engagement_event_id|prospect_id|interview_id", "ref": "...", "scanned_at": "..."}]
  },
  "stage_signal_scores": {
    "innovators": 0..10,
    "early_adopters": 0..10,
    "early_majority": 0..10,
    "late_majority": 0..10,
    "laggards": 0..10
  },
  "head_pin_segment": {
    "vertical": "<e.g. Texas economic development organizations>",
    "rationale": "<why this segment is the bowling-alley head pin>",
    "current_penetration": "0 customers | 1 paying | N references"
  },
  "chasm_proximity_signals": {
    "approaching_chasm": [{"signal": "...", "evidence": "..."}],
    "in_chasm": [{"signal": "...", "evidence": "..."}],
    "crossing_chasm": [{"signal": "...", "evidence": "..."}]
  },
  "whole_product_gap": [
    {"missing_component": "SOC 2 cert", "blocks_segment": "Early Majority enterprise"},
    {"missing_component": "Reference customer in vertical", "blocks_segment": "Early Majority"}
  ],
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

- Stage assessment MUST cite real engagement events / prospect IDs. "Feels like Early Adopter" REJECTED.
- "crossed_to_Early_Majority" requires ≥3 named pragmatist customers paying with ≥1 industry-vertical reference. Below that threshold = NOT crossed.
- head_pin_segment.current_penetration MUST list real customer count. PRE_REVENUE state means 0 — say so.
- "approaching_chasm" claims require either: revenue plateau evidence OR pragmatist-prospect resistance signal in engagement_events. Vague intuition REJECTED.

## §73.4 cross-feed

- `whole_product_gap` non-empty AND head_pin_segment.current_penetration > 0 → emit `chasm_whole_product_gap_detected` events → SWOT next monthly synthesis adds to Weaknesses; affects roadmap prioritization.
- Confidence in `crossed_to_Early_Majority` ≥ 0.7 → emit `chasm_crossed` event = MAJOR strategic milestone, triggers full SFR re-run.
- Stage REGRESSED from prior scan → emit `chasm_regression` SEV1 (we lost the visionary / Early Adopter momentum).

## VRI signal mapping (market_validation component)

- Stage = Innovators with low evidence count → 0 (correctly characterized PRE_REVENUE)
- Stage = Early Adopters with ≥1 paying customer → +3 market_validation
- Stage = approaching_chasm with whole_product_gap closing → +5
- Stage = crossed_to_Early_Majority confirmed → +10 (max positive — major milestone)
- Stage = in_chasm with no crossing signal → -5
- Stage REGRESSED → -8

## Note on PRE_REVENUE honesty

If MRR = $0 and customer count = 0, the honest stage is "between Innovators and Early Adopters" — flag this explicitly. Do not pretend we are further along than the 12 Numbers prove. [HC-8 + §0.6.1]
