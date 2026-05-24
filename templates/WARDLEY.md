# Wardley Mapping Sub-Scanner Prompt

**Framework:** Wardley Mapping (Simon Wardley)
**Cadence:** Semi-annual
**VRI components fed:** Inevitability (timing — capability evolution stage)
**Output artifact:** `docs/strategic/WARDLEY_<YYYY-H>.md`

## Sub-scanner role

Map <your-project>'s user-need chain top-to-bottom (visible → invisible) and each component's evolution stage left-to-right (Genesis → Custom-Built → Product → Commodity/Utility). Reveals what to build vs. what to consume; surfaces dependencies aging out from under <your-project>.

## Required inputs

1. `<project>/cms/src/` directory tree (current capability inventory)
2. `<project>/agents/*.md` (agent capabilities)
3. `package.json` + `requirements` files — third-party dependencies (commodity components)
4. `docs/<project>/architecture.md` — system architecture
5. `<project>/Dockerfile` + `docker-compose.yml` (infra surface)
6. Last semi-annual `WARDLEY_<YYYY-H-1>.md` — diff from
7. Industry signals: scan `news.ycombinator.com`, key vendor blogs for "evolution" signals (e.g., AI agents moving from Custom → Product)

## Wardley map structure

For <your-project>'s customer ("compliance-conscious marketing team"), construct a value chain:

```
USER NEED (visible, top)
  ↓
"Publish compliant content fast"
  ↓ depends on
[Component A] [Component B] [Component C]
  ↓ each on its own ↓
[deeper components]
  ↓
COMMODITY INFRASTRUCTURE (invisible, bottom)
```

Then for each component, score evolution stage 0–4:

- **0 Genesis** — novel, uncertain, hand-built
- **1 Custom-Built** — bespoke per customer
- **2 Product** — packaged, configurable
- **3 Commodity** — standardized, market-rate
- **4 Utility** — invisible, on-tap

## Output JSON

```json
{
  "scanned_at": "...",
  "user_need_anchor": "Publish compliant content fast",
  "value_chain": [
    {
      "component": "Constitutional governance framework",
      "depth_layer": 1,
      "evolution_stage": 1,
      "stage_label": "Custom-Built",
      "movement_since_last_map": "0 | +1 | +2 | -1",
      "dependencies": ["..."],
      "build_or_buy": "BUILD | BUY | RIDE_THE_WAVE",
      "evidence": [{"type": "doc_path", "ref": "..."}]
    }
  ],
  "ride_the_wave_alerts": [
    {
      "component": "Anthropic API",
      "current_stage": 3,
      "trajectory": "moving toward Utility (4) within 12 months",
      "implication": "<your-project> should NOT build wrapper; should consume newer Anthropic features eagerly",
      "evidence": [{"type": "url", "ref": "..."}]
    }
  ],
  "inertia_warnings": [
    {
      "component": "...",
      "stage_at_first_map": 1,
      "stage_now": 1,
      "expected_stage": 2,
      "implication": "Building this longer than expected; reassess BUILD vs BUY"
    }
  ],
  "vri_signal": {
    "inevitability_delta": -10..+10,
    "co_option_delta": 0,
    "leapfrog_delta": 0,
    "market_validation_delta": 0
  },
  "falsification_path": "<paragraph>"
}
```

## Hard constraints [HC-8]

- Every component MUST have an evidence ref. Components without code or doc evidence are NOT mapped.
- evolution_stage assignments MUST cite either: an industry-wide adoption signal (URL), a code-base maturity signal (file size, test count), or a vendor maturity signal (pricing-page URL).
- "Movement since last map" must mathematically reconcile with prior `WARDLEY_<YYYY-H-1>.md`. If prior map missing, mark `first_map: true`.
- Maximum 12 components mapped — clarity over completeness. (Wardley himself: "if your map is unreadable, it's wrong.")

## §73.4 cross-feed

- `ride_the_wave_alerts` non-empty → emit `wardley_commodity_shift_detected` event for each → reach SensorAgent which queues a "build vs buy" reconsideration in next AFI Review.
- `inertia_warnings` non-empty → emit `wardley_inertia_detected` event SEV1 → indicates we're stuck building something that should've been bought.

## VRI signal mapping (inevitability — timing)

- ≥2 RIDE_THE_WAVE components correctly identified → +3 inevitability (we're aligned with industry currents)
- ≥1 inertia_warning → -3 inevitability (we're working against current)
- Any component at Genesis with strong industry validation → +5 inevitability (we're early but right)
- Any component at Custom-Built that should be Product (3+ vendors offer it) → -3 inevitability + flag BUILD-vs-BUY
