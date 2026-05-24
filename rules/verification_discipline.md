# Verification Discipline — R-V1 through R-V7

Six binding rules (R-V1 through R-V6) and one proposal (R-V7) that prevent strategic-sweep output from over-asserting. All rules trace to specific HC-8 inaccuracies surfaced across sweep cycles in a production deployment.

The rules are framework-agnostic. They apply to any signal-driven strategic synthesis where external claims (regulatory timelines, competitor positioning, market sizing) compound across artifact chains.

---

## R-V1 — Two-source rule for regulatory timelines

Any regulatory-mandate timeline claim recorded in PESTEL or sweep body **MUST** be triangulated via ≥2 independent legal-press sources before recording. A single source counts as a TENTATIVE finding tagged `[NEEDS VERIFY]`, not a binding mandate addition.

**Origin incident:** a Section 504 "private right of action for monetary damages" claim sourced from one legal-press article was generalized into binding regulatory analysis. Subsequent triangulation revealed Section 504 has NO PRA for damages — only injunctive relief + attorney's fees. Single-source generalization without re-verification.

---

## R-V2 — Primary-source URL inclusion

Any mandate cited in IMMEDIATE-bucket recommendation **MUST** include the primary regulatory source URL (regulations.gov, Federal Register, agency rulemaking PDF, or agency press release) in `inputs_consumed`. If the primary source is unreachable (e.g., HTTP 403 to WebFetch), the mandate is recorded with `[NEEDS PRIMARY VERIFY]` until accessible.

**Origin incident:** an HHS press-release URL returned HTTP 403 to WebFetch across multiple sweep cycles. Without R-V2 discipline, the mandate would have compounded as "verified" based on legal-press triangulation alone.

---

## R-V3 — Re-verification on chain

When a sweep cites a prior sweep's mandate (inheritance), the citing sweep **MUST** re-verify the underlying source against current state, not silently inherit. Inheritance without re-verification is the mechanism by which one inaccuracy compounds across N artifacts.

**Origin incident:** a GSA timeline error in one sweep was silently inherited by 3 subsequent sweeps + 2 framework addenda. Each citing artifact re-stated the error without re-verifying.

---

## R-V4 — HC-8 corrections protocol

When a sweep surfaces an inaccuracy in its own prior recommendations or chain artifacts, file a `STRATEGIC_SWEEP_HC8_CORRECTIONS_<YYYY-MM-DD>.md` artifact in the same orchestrator cycle that surfaced it — do not defer.

**Origin incident:** a corrections protocol existed informally but artifacts were filed days late. Deferral meant downstream framework fold-ins consumed the un-corrected prior artifact.

---

## R-V5 — Scope-discipline rule

Any claim of the form "X explicitly does NOT do Y" must be supported by ≥2 independent sources OR scoped explicitly to a single product release / time window / geography.

**Origin incident:** a sweep claimed "Anthropic explicitly NOT shipping CMS-aware tooling" based on a narrow May 7 release WebFetch. The release claim was correct; the broader extension to "Anthropic overall" missed the connector ecosystem entirely (a Webflow CMS connector had launched 90 days prior). Scope-discipline failure: the underlying source was correct but the framing extended beyond the source's scope.

---

## R-V6 — Repo-state re-verification

Any claim about local repo state (commit count, cron activity, code-tree dormancy, "N days since last commit") **MUST** be re-verified against origin via `git fetch origin && git log origin/master..HEAD` and `git log HEAD..origin/master` BEFORE recording.

The agent's local checkout is not the only source of commits — autonomous orchestrator cron + queue-guardian cron + scheduled audit jobs may push to origin without local awareness.

**Origin incident:** a sweep claimed "0 commits in 8 days; daily-orchestrator cron inactive" — true locally but false on origin (20 commits from autonomous cron). Fourth HC-8 inaccuracy in 4 sweeps; the prior 5 rules targeted external regulatory/competitor claims, not internal repo state.

---

## R-V7 — Competitor enumeration completeness + open-falsification re-check (PROPOSED)

Every sweep MUST:

1. **Re-query competitor enumeration** against G2 + Forrester + Gartner + at least one industry-comparison source (e.g., a CMS-Comparison-Matrix article) for any net-new top-N entrants in your category. Cross-reference against prior sweep's competitor enumeration; surface deltas as corrections-artifact candidates.
2. **Iterate prior sweep's open falsification triggers** and query current state for each. Surface fired triggers as counter-addendum candidates.
3. **Add Bucket 2.7 — Anthropic Connectors directory + MCP server directory direct check.** Explicit query against `claude.com/connectors` + `awesome-claude-connectors` GitHub registry + emerging community MCP server directories; flag any new CMS / governance / content category entrants.

**Origin incident:** a direct competitor with 11 years of market presence, full regulated-vertical cert stack, AI-driven agentic features, and top-5 G2 ranking went un-surfaced across 5 sweeps' competitor enumeration. The skill's WebSearch queries enumerated Contentful / Sanity / Payload / Strapi / Directus but never queried "top-5 enterprise CMS" or G2 directly — the competitor was discoverable but not discovered.

Status: PROPOSED. Not yet binding. Will be promoted to R-V7 binding in the next skill body revision if no maintainer pushback within 14 days of this file's publication.

---

## How the rules compose

R-V1, R-V2, R-V3 govern external-source claims (regulatory, competitor, market). R-V5 prevents over-generalization from narrow sources. R-V6 governs internal-state claims. R-V4 is the meta-rule that closes the loop when any of the others surface an inaccuracy post-hoc.

R-V7 (proposed) closes the structural gap that the prior six don't catch: the sweep can be internally consistent + source-disciplined + scope-honest + repo-state-honest while still missing a class of entity (competitor, regulatory action, ecosystem entrant) entirely. Completeness is harder than correctness; R-V7 forces explicit completeness checks against external taxonomies.

---

## Application

When running a sweep, the verification checklist (run BEFORE writing the sweep artifact):

```
□ R-V1: every regulatory-timeline claim has ≥2 independent legal-press sources?
□ R-V2: every IMMEDIATE-bucket mandate cites primary regulatory source URL?
□ R-V3: every claim inherited from prior sweep re-verified against current state?
□ R-V4: any inaccuracy surfaced in prior sweep → corrections artifact queued for same cycle?
□ R-V5: every "X does NOT do Y" claim has ≥2 sources OR explicit scope qualifier?
□ R-V6: every repo-state claim re-verified against origin?
□ R-V7 (proposed): competitor enumeration re-queried against G2/Forrester/Gartner top-N? Prior sweep's open falsification triggers re-checked? Anthropic Connectors directory checked?
```

A sweep that fails any of these is recorded with `[NEEDS VERIFY]` on the affected line OR re-run with verification before publish.
