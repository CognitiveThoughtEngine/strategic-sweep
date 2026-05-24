---
name: strategic-sweep
description: On-demand strategic re-evaluation. Pulls fresh external signal (regulatory, competitor, market, AI/agent governance, legacy/reactivation), maps signals to the 8 strategic frameworks already in the registry (Amendment 73), and emits project-specific recommendations with falsification criteria + Cynefin classification + reversibility annotation. Different from StrategicSensorAgent (which is scheduled cron and refreshes individual framework artifacts). This is on-demand synthesis with news pull.
---

# /strategic-sweep — On-demand strategic synthesis with news

**Constitutional Authority:** HRAO-E v1.5 §0.5 + §28 (SIA — observe + recommend, no execute) + §28.6.1 (Strategic Brief analog) + §28.7 (SIA constraint) + Amendment 73 §73.4 (signal-driven re-scan trigger) + HC-8 (cited evidence + falsification mandatory) + §0.6.1 (truth over comfort)

**When to invoke:**

- §6 alert fires OR DLI pivot gate fires
- Competitor ships a major feature (Payload, Directus, Strapi, Contentful, Sanity, WordPress.com)
- Regulatory enforcement action in target verticals (DOJ ADA Title II, SEC, FAR, EU AI Act)
- First customer signal received (or extended absence creates new context)
- Negative outreach response pattern (5+ "we don't have this problem")
- CEO requests fresh strategic read

**When NOT to use:**

- Routine cron refresh of individual frameworks (use StrategicSensorAgent)
- Code-level questions (use general-purpose)
- Investor artifact drafting (use seed-artifact-drafter)
- **Within 7 days of a prior /strategic-sweep UNLESS a signal-driven trigger from the "When to invoke" list above has fired** (cadence floor — added 2026-05-10 per STRATEGIC_SWEEP_2026-05-10 REC-4; rationale: 24-hour-cadence sweep on 2026-05-10 produced 1 net-new finding + 0 headline VRI movement vs prior sweep — borderline noise per §0.6.1 truth over comfort. Default cadence during PRE_REVENUE: weekly. If user invokes within 7 days without a trigger fired, the orchestrator should surface the cadence floor to the user before running, then proceed if user confirms with explicit override.)

---

## Instruction to Claude

When this command is invoked, execute the 5 phases below in order. Cite section numbers per §0.5. **Per §28.7, this skill RECOMMENDS only — it does not execute, allocate capital, or override gates.**

### Phase 1 — Read canon (no API calls)

Parallel-read these files. Skip any that don't exist (note as `inputs_missing` in artifact frontmatter):

**Strategic frameworks (8):**

- `docs/strategic/VRIO_*.md` (most recent)
- `docs/strategic/PORTER_5F_*.md` (most recent)
- `docs/strategic/PESTEL_*.md` (most recent)
- `docs/strategic/BLUE_OCEAN_*.md` (most recent)
- `docs/strategic/JTBD_*.md` (most recent)
- `docs/strategic/WARDLEY_*.md` (most recent)
- `docs/strategic/CHASM_*.md` (most recent)
- `docs/strategic/SWOT_*.md` (if present)

**Prior sweep + state:**

- `docs/strategic/STRATEGIC_SWEEP_*.md` (most recent — chain to it; report deltas)
- `reports/REPORT_CARD_*.md` (most recent; for current grades + day-in-PRE_REVENUE)
- `<project>/cms/PRODUCTION_GATE.json` (current gate state)
- `docs/strategic/CONSTITUTIONAL_PLAN_v1.md` (gate evaluations)

**Outreach state:**

- `outreach/prospects.md`
- `outreach/SEND_RUNBOOK.md` (CEO-action queue)
- Latest `outreach/reports/*audit*.md` (if any new since last sweep)

**Memory (cross-session context):**

- `memory/MEMORY.md` index
- `memory/feedback_naming.md` (project naming convention)
- `memory/project_orchestrator_structural_idle_*.md` (knows the orchestrator-doable backlog state)

### Phase 2 — Pull fresh signal via WebSearch

Run **2 queries per bucket** (10 queries total — keep tight). For each query, capture: source URL, date, 1-line summary, confidence (HIGH/MED/LOW based on source authority + recency).

**Bucket 1 — Regulatory (highest signal density for your ICP):**

- `"DOJ ADA Title II" enforcement action site OR settlement 2026`
- `"SEC" OR "FAR" digital accessibility OR Section 508 enforcement 2026`

**Bucket 2 — Competitor:**

- `Payload CMS release notes 2026 hierarchy OR workflow OR ACL`
- `Contentful OR Sanity OR Directus content governance feature 2026`

**Bucket 3 — Market:**

- `headless CMS market 2026 mid-market enterprise governance`
- `content governance platform funding OR acquisition 2026`

**Bucket 4 — AI/agent governance (rising adjacency):**

- `EU AI Act enforcement content moderation 2026`
- `NIST AI RMF compliance content workflow 2026`

**Bucket 2.5 — Connector / MCP ecosystems (added 2026-05-10 per STRATEGIC_SWEEP_2026-05-10 REC-4 + STRATEGIC_SWEEP_HC8_CORRECTIONS_2026-05-10 §2):**

- `Anthropic Claude connector directory CMS content management 2026` (catches Webflow / Sanity / Contentful / Payload / Strapi / Directus connectors that prior sweeps missed — Webflow connector launched Feb 9, 2026 was missed for 90 days)
- `Model Context Protocol MCP server content governance 2026` (catches RegTech + content-governance MCP launches like ComplyAI MCP Server May 2026)
- **Why this bucket exists:** STRATEGIC_SWEEP_2026-05-09 missed the Anthropic Webflow CMS connector in its co-option assessment; the Bucket 2 (Competitor) queries focused on first-party launches, not the integrated connector ecosystem. Per HC-8, any claim of the form "X explicitly does NOT do Y" must check the connector / extension layer, not just first-party releases.

**Bucket 5 — historical/legacy customer reactivation signal (project-specific — adapt or remove):**

- `Shell Energy OR Weatherford OR DNV CMS migration OR digital governance 2026`
- `(skip if results are noise — energy IR pages rarely produce news)`

**HC-17 binding:** every WebSearch call wrapped in error handling — if a search fails, log + continue with degraded results. Surface the gap in artifact `inputs_missing` field. Do NOT fabricate signal.

### Phase 3 — Map signals to framework deltas

For each signal captured in Phase 2, identify which of the 8 frameworks it touches AND in which direction:

| Signal type | Touches | Direction logic |
|---|---|---|
| Regulatory enforcement | PESTEL + Porter (regulator force) + JTBD (mandate-driven jobs) | Enforcement up → +inevitability, +market_validation if it pulls budget |
| Competitor ship | VRIO (resource gap closes) + Porter (rivalry) + Wardley (commoditization stage) | Major ship → +co_option_risk, possible -differentiation |
| Customer-signal absence | CHASM + JTBD | Sustained absence → -market_validation, +chasm distance |
| AI/agent capability | Wardley + Blue Ocean + JTBD | New capability → check if substitute or complement |
| Funding/M&A in adjacent | Porter + Wardley + Chasm | Validates category exists → +market_validation, +inevitability |

**Per HC-8:** every framework delta MUST cite the specific signal that drove it + the framework artifact section it modifies. No deltas without source.

### Phase 4 — Compute VRI delta (only what changed)

Use Amendment 73 §73.6 weighting:

```
VRI = 0.10·inevitability + 0.10·co_option + 0.10·leapfrog + 0.70·market_validation
Pre-revenue cap (§28.5.2.7): VRI ≤ 70 while any 12-Number below floor
```

Do NOT recompute the full framework outputs (that's StrategicSensorAgent's job). Only emit per-component delta + new VRI score + chain to prior STRATEGIC_SWEEP.

### Phase 5 — Emit recommendations + write artifact

**3-bucket recommendations (max 3 per bucket = 9 total to prevent noise):**

For each recommendation, structure as:

```
**REC-N:** <one-sentence action>

- **Bucket:** IMMEDIATE (≤7d) | TACTICAL (30d) | STRATEGIC (quarter+)
- **Cynefin regime:** Clear | Complicated | Complex | Chaotic (sense → categorize → respond → vs sense → analyze → respond, etc.)
- **Reversibility:** REVERSIBLE | ONE-WAY (Real Options lens — high-irreversibility moves get higher bar)
- **Why now:** <signal that triggered + framework deltas it sits on>
- **Confidence:** HIGH | MED | LOW (with reason)
- **Cost / effort:** <minutes | hours | days | budget>
- **Owner / routing:** CEO | OutreachAgent | StrategicSensorAgent | PlatformOrchestrator | etc.
- **Blocked by:** <constitutional gate, CEO action, prerequisite — or "nothing">
- **Falsification criteria:** <what evidence in N days would prove this rec wrong; HC-8 binding>
- **Maps to TASK_QUEUE.md item:** <O-N | P-N | G-N | C-N | new task to file — explicit routing>
```

**Disconfirming evidence section (§0.6.1 mandatory):** at end of artifact, list ≥3 pieces of evidence AGAINST the sweep's net call. If you can't find 3, the sweep is too internally coherent to trust — flag this.

**Artifact filename:** `docs/strategic/STRATEGIC_SWEEP_<YYYY>-<MM>-<DD>.md` (date-stamped; distinguishes from the quarterly `_2026Q2` artifact).

**Artifact frontmatter:** use the template at `docs/strategic/templates/STRATEGIC_SWEEP.md`. Required fields:

- `artifact: STRATEGIC_SWEEP`
- `date: <YYYY-MM-DD>`
- `scanned_at: <ISO timestamp>`
- `news_cutoff_iso: <ISO timestamp>` (latest source date observed in Phase 2)
- `prior_sweep_ref: <path to prior sweep>`
- `sources_consulted: <integer count from Phase 2>`
- `inputs_missing: <list of files/queries that didn't return — HC-8 honest>`
- `vri_components: { inevitability, co_option, leapfrog, market_validation }`
- `vri_score_weighted: <integer>`
- `vri_delta_vs_prior: <±integer>`
- `status: DRAFT — pending CEO ratification per HC-19/A69 if any external use`

### Verification BEFORE reporting done (R-019)

```bash
ls docs/strategic/STRATEGIC_SWEEP_$(date +%Y-%m-%d).md
wc -l docs/strategic/STRATEGIC_SWEEP_$(date +%Y-%m-%d).md
grep -cE "^\*\*REC-" docs/strategic/STRATEGIC_SWEEP_$(date +%Y-%m-%d).md   # recommendation count
grep -cE "Falsification criteria:" docs/strategic/STRATEGIC_SWEEP_$(date +%Y-%m-%d).md   # one per rec
grep -cE "^\*\*Disconfirming" docs/strategic/STRATEGIC_SWEEP_$(date +%Y-%m-%d).md   # mandatory section present
node <project>/scripts/constitutional-check.js 2>&1 | tail -3   # gate still passes
```

### Report (under 400 words)

Headline: VRI delta · top 3 recommendations · what changed since prior sweep · honest weaknesses (per §0.6.1). Paste verification grep outputs. Do NOT pad with the full artifact body — the file IS the artifact.

---

## Hard constraints (binding)

- **§28.7 SIA:** observe + recommend only. NO execute, NO allocate capital, NO override gates. Recommendations require CEO ratification before action.
- **HC-8:** every claim cites ≥2 sources; every recommendation has a falsification criterion. Mark unknowns as `[NEEDS VERIFY]`, never invent.
- **§0.6.1:** disconfirming evidence is mandatory. If the sweep has no honest weaknesses, the sweep is wrong.
- **HC-19 / Amendment 69 §69.5:** mark artifact `DRAFT — pending CEO ratification` if it informs any external communication.
- **§13:** once written, immutable. Re-runs produce a NEW dated sweep, never edit existing.
- **R-019:** verify recommendation count + falsification count + disconfirming section present BEFORE reporting done.
- **project-specific framing:** every recommendation maps to a project initiative or a numbered task in `docs/runbooks/TASK_QUEUE.md`. Generic strategic advice = REJECT.
- **HC-17:** WebSearch + WebFetch calls wrapped in error handling. Surface failures in `inputs_missing`.
- **Cap recommendations at 3 per bucket (9 total).** More is noise; the user is a solo founder with limited bandwidth. **The cap is a CEILING, not a target — if the sweep produces ≤4 genuine recommendations (e.g., 24-hour-cadence sweep with diminishing returns), file ≤4 RECs honestly. Do not pad to 9.**

### Verification-discipline rules (added 2026-05-10 per STRATEGIC_SWEEP_2026-05-10 REC-4 + STRATEGIC_SWEEP_HC8_CORRECTIONS_2026-05-09 §3)

Three HC-8 inaccuracies surfaced across 4 sweeps (Section 504 PRA, GSA 552.239-7001 timeline, Anthropic CMS-aware-tooling claim) indicated the structural R-019 verification catches missing sections but not factual errors in body. The 4 rules below are binding before any sweep is reported done:

- **R-V1: 2-source rule for regulatory timelines.** Any regulatory-mandate timeline claim recorded in PESTEL or sweep body MUST be triangulated via ≥2 independent legal-press sources before recording. A single source counts as a TENTATIVE finding tagged `[NEEDS VERIFY]`, not a binding mandate addition.
- **R-V2: Primary-source URL inclusion.** Any mandate cited in IMMEDIATE-bucket recommendation MUST include the primary regulatory source URL (regulations.gov, federal register, agency rulemaking PDF, or agency press release) in `inputs_consumed`. If the primary source is unreachable (e.g., HTTP 403 to WebFetch), the mandate is recorded with `[NEEDS PRIMARY VERIFY]` until accessible.
- **R-V3: Re-verification on chain.** When a sweep cites a prior sweep's mandate (inheritance), the citing sweep MUST re-verify the underlying source against current state, not silently inherit. Inheritance without re-verification is the mechanism by which the GSA timeline error compounded across 3 artifacts.
- **R-V4: HC-8 corrections protocol.** When a sweep surfaces an inaccuracy in its own prior recommendations or chain artifacts, file a `STRATEGIC_SWEEP_HC8_CORRECTIONS_<YYYY-MM-DD>.md` artifact in the same orchestrator cycle that surfaced it — do not defer.
- **R-V5: Scope-discipline rule (added 2026-05-10).** Any claim of the form "X explicitly does NOT do Y" must be supported by ≥2 independent sources OR scoped explicitly to a single product release / time window / geography. The Anthropic "no CMS-aware tooling" overstatement was a scope-discipline failure: the underlying May 7 release WebFetch was correct, but the framing extended to "Anthropic overall" without checking the connector ecosystem (Bucket 2.5 above closes that gap).
- **R-V6: Repo-state re-verification rule (added 2026-05-10 post-commit).** Any claim about local repo state (commit count, cron activity, code-tree dormancy, "N days since last commit") MUST be re-verified against origin via `git fetch origin && git log origin/master..HEAD` and `git log HEAD..origin/master` BEFORE recording. The Claude Code session is not the only source of commits — autonomous orchestrator + queue-guardian + outreach-auditor + weekly-SIA-brief crons may run on a different machine/session and push to origin without local awareness. STRATEGIC_SWEEP_2026-05-10 §6 Disconfirming #5 claimed "0 commits in 8 days; daily-orchestrator + §73.4 cron both inactive" — this was true locally but FALSE on origin (20 commits Pilot Day 120-125 from autonomous cron). Fourth HC-8 inaccuracy in 4 sweeps; the prior 5 verification rules target external regulatory/competitor claims, not internal repo state. R-V6 closes that gap.

## Authority

HRAO-E v1.5 §0.5 + §28 (SIA) + §28.6.1 (strategic brief) + §28.7 (constraint) + §0.6.1 (truth over comfort) + Amendment 73 §73.4 (signal-driven trigger) + HC-8 + HC-17 + HC-19.
