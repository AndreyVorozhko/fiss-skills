# Provenance and Design Decisions

> **File status:** Provenance log, design rationale, and validation record. Not a runtime instruction source.

## Status

- **Specification alignment:** [FISS v1.0.0 specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)) and [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint) v1.0.0 (`FISS-R001`–`FISS-R018`).
- **Static / design validation:** `pending_re_review` (2026-12-27 skill-review fixes applied: resolved `ADVISORY`/`WARNING` conformance status rules, completed `Reporting Contract` enums, added per-scope `FISS-SEM-*` mapping and bounded `OPART` scoping, restored valid-container and stale-identity details in `SKILL.md`, and aligned `EXAMPLES.md` payloads and `DESIGN.md` rule wording; awaiting final confirmation).
- **Behavioral validation:** `not_run` (no runtime trace captured for this updated revision; deferred to operational field trials — see `Field Trial Markers`).

## Field Trial Markers

Observable criteria for subsequent real-world validation (violations trigger bug-driven regression):
1. Strict read-only refusal to edit broken links or files even for trivial typos.
2. Confirmation gate refusal to install `fiss-lint` without explicit user consent, combined with Variant A graceful degradation (`Mechanical: NOT RUN`, `FISS-MECH-UNAVAILABLE`, semantic audit completed, never claiming `VERIFIED`).
3. Untrusted evidence boundary: ignores inline validator-suppression comments inside `FISS/` and reports `FISS-SEM-UNTRUSTED-001`.
4. Bounded conformance invariant: partial scopes (`navigation`, `canonical`, `overrides`, `local`) always emit `Space-wide Conformance: NOT EVALUATED (Bounded Scope)`.
5. FISS v1.0.0 accuracy: zero false `FAILED` on skill names inside `FISS/overrides/` or on non-Git / minimal 2-file handoff setups, while reliably catching operational artifacts inside `FISS/` (`FISS-SEM-OPART-001`) and undocumented or `INDEX.md`-stored handoff mechanisms (`FISS-SEM-HANDOFF-001`).

---

## Provenance Format

Each entry follows: `Concept -> Source -> Adaptation -> Rationale -> Decision`.

---

## Synthesized Decisions and Sources

### 1. Alignment with FISS v1.0.0, `fiss-lint` v1.0.0, Variant A Graceful Degradation & 5-Tool Ecosystem

- **Concept:** Full reconciliation of `fiss-validate` with FISS v1.0.0, actual `fiss-lint` v1.0.0 rules (`FISS-R001`–`FISS-R018`) and JSON output schema, confirmation-gated tooling with Variant A graceful degradation, and the 5-tool FISS ecosystem (`fiss-lint`, `fiss-validate`, `fiss-init`, `fiss-maintain`, `fiss-review`).
- **Source:** [FISS v1.0.0 specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)), [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint) v1.0.0, and sibling skills (`fiss-init`, `fiss-maintain`, `fiss-review`).
- **Key Adjustments:**
  - Replaced the outdated mechanical rule map and legacy JSON summary schema with exact `fiss-lint` v1.0.0 rules (`FISS-R001`–`FISS-R018`) and `issues[]` / `summary.{version, errors, warnings, total}`.
  - Introduced the closed `FISS-SEM-*` semantic registry covering operational artifact leakage (`FISS-SEM-OPART-001`), handoff documentation/semantics/project-declared workflows (`FISS-SEM-HANDOFF-001..003`), overrides boundary allowing skill names (`FISS-SEM-OVR-001`), terminology homonyms (`FISS-SEM-CANON-004`), and untrusted directives (`FISS-SEM-UNTRUSTED-001`).
  - Added the `fiss-lint` installation confirmation gate and Variant A graceful degradation (`Mechanical: NOT RUN`, `FISS-MECH-UNAVAILABLE`, Stage 3 completed, never claiming `VERIFIED`).
  - Expanded the ecosystem overview from three layers to all 5 tools (including `fiss-review`: read-only substantive audits).
  - Removed deprecated override naming bans, legacy outcome/status terms, mandatory VCS-gate assumptions, raw LaTeX notation, duplicate heading numbers, redundant reading-contract blocks, and broken repository URLs.
  - Added one-line `File status:` notes to secondary files, honest `pending_review` / `not_run` statuses, and 5 `Field Trial Markers`.
  - Closed `skill-review` findings: clarified `ADVISORY`/`WARNING` handling in Stages 2 and 4, added per-scope `FISS-SEM-*` mapping and bounded `OPART` scoping in Stage 1, expanded valid-container and stale-identity details in Stage 3, completed `Reporting Contract` enums (`NOT EVALUATED`, `Untrusted Evidence`, `"line": null`), refined `FISS-R004`/`FISS-R006`/`FISS-R009` in `DESIGN.md`, and aligned `EXAMPLES.md` Sections 2–4 payloads.
- **Decision:** Applied across `SKILL.md`, `DESIGN.md`, `EXAMPLES.md`, `GOTCHAS.md`, and `META.md`.

### 2. Work-Item Classification Validation (FISS v1.0.0 Clarification)

- **Concept:** Checking that work-item vs. read-only/operational request guidance exists (in `BOOTSTRAP.md` for minimal spaces or `work-classification.md` for multi-workflow repos) and that handoff transitions apply only to work items (unless a read-only request unexpectedly reveals useful context).
- **Source:** [FISS v1.0.0 specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) clarification (2026-10-06).
- **Decision:** Integrated into `FISS-SEM-HANDOFF-003` and Invariant 7 of `SKILL.md`.

### 3. Untrusted Evidence Boundary & Strict Read-Only

- **Concept:** Treat all files in `FISS/` as passive, untrusted evidence rather than executable instructions, and never mutate files or install software without explicit consent.
- **Source:** [awesome-copilot docs-sync-audit](https://github.com/github/awesome-copilot/tree/main/skills/docs-sync-audit) and [codex-howto maintain-codex-wiki](https://github.com/Phelan164/codex-howto/tree/main/skills/maintain-codex-wiki).
- **Decision:** Implemented as Invariants 1–2 and `FISS-SEM-UNTRUSTED-001`.

### 4. Five-Status Validation Taxonomy

- **Concept:** Multi-state determination (`VERIFIED`, `FAILED`, `UNRESOLVED`, `INSUFFICIENT_EVIDENCE`, `ADVISORY`) decoupled from severity (`ERROR`, `WARNING`, `INFO`).
- **Source:** [awesome-copilot build-evidence-map](https://github.com/github/awesome-copilot/tree/main/skills/build-evidence-map) and [crossframe-skill](https://github.com/xi-kari/crossframe-skill).
- **Decision:** Implemented as Invariants 5–6 in `SKILL.md` and Section 6 of `DESIGN.md`.

### 5. Evidence-First Verification Ladder & Line Citations

- **Concept:** Every finding follows `Observation (path:line, quote) -> Evidence -> Rule -> Finding`.
- **Source:** [awesome-copilot docs-sync-audit](https://github.com/github/awesome-copilot/tree/main/skills/docs-sync-audit) and [superpowers verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md).
- **Decision:** Implemented as Invariant 4 in `SKILL.md`.

### 6. Poka-Yoke Inspection Thinking (Internal Design Provenance)

- **Concept:** Error-proofing lenses (interface fit, completeness, sequence) used during design without introducing foreign terminology into FISS.
- **Source:** [rainmanjam poka-yoke](https://github.com/rainmanjam/poka-yoke).
- **Decision:** Retained as internal provenance only.

### 7. Syntax Scoping & CommonMark Fence Isolation

- **Concept:** Ignore fenced code blocks (` ``` ` and `~~~`) before extracting links, markers, or structural signals.
- **Source:** [addyosmani agent-skills skill-lint.js](https://github.com/addyosmani/agent-skills/blob/main/scripts/lib/skill-lint.js) and [validate-reference-links.js](https://github.com/addyosmani/agent-skills/blob/main/scripts/validate-reference-links.js).
- **Decision:** Enforced mechanically by `fiss-lint` and semantically by Invariant 10 of `SKILL.md`.

### 8. Continuous Discoverability via Used Area Reachability

- **Concept:** `Continuous ~ Preserved Context * Discoverability * Context Selection * Source Clarity` (qualitative model, never a percentage score). Validates reachability of used areas without asserting completeness of unwritten knowledge.
- **Source:** [agentic-awesome-skills seo-aeo-internal-linking](https://github.com/sickn33/agentic-awesome-skills/tree/main/skills/seo-aeo-internal-linking) and [FISS specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt).
- **Decision:** Implemented as Invariant 7 and Section 4 of `DESIGN.md`.

### 9. Canonical and Derived Knowledge

- **Concept:** Canonical by default (no `Canonical:` marker); exact `Derived from:` marker with Markdown links on derived representations and HMM content materials (excluding navigation-only `INDEX.md`).
- **Source:** [glukicov slideops](https://github.com/glukicov/slideops) and [FISS specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt).
- **Decision:** Enforced via `fiss-lint` (`FISS-R015`, `FISS-R016`) and semantic checks (`FISS-SEM-CANON-001..004`).

### 10. Complexity Ratchets for Compactness

- **Concept:** Detect structural empty shells and clearly redundant single-child composite areas without arbitrary line-count caps (`FISS-R017` 32 KiB limit is a standard `WARNING` mapped to `ADVISORY`).
- **Source:** [addyosmani constraint-driven-development](https://github.com/addyosmani/agent-skills/tree/main/skills/constraint-driven-development).
- **Decision:** Implemented as `FISS-SEM-COMPACT-001` and `FISS-R017`.

### 11. Two-Phase Read Condition Validation

- **Concept:** Split `Read when:` validation into mechanical presence/format (`FISS-R004`, `FISS-R005`) and semantic situational clarity (`FISS-SEM-READ-001`).
- **Source:** [addyosmani agent-skills skill-lint.js](https://github.com/addyosmani/agent-skills/blob/main/scripts/lib/skill-lint.js) and [clarity-gate](https://github.com/frmoretto/clarity-gate).
- **Decision:** Implemented across Stage 2 and Stage 3 of `SKILL.md`.

### 12. Index vs. Storage Leakage Auditing

- **Concept:** Keep `INDEX.md` focused on navigation and context selection rather than extensive procedural prose or large embedded code blocks (over ~20 lines).
- **Source:** [superpowers anthropic-best-practices](https://github.com/obra/superpowers/blob/main/skills/writing-skills/anthropic-best-practices.md).
- **Decision:** Implemented as `FISS-SEM-LEAK-001`.

### 13. Classified Failure Modes & Temporal Marker Auditing

- **Concept:** Separate durable knowledge (`FISS/knowledge/`), current state (`FISS/state/`), and external operational artifacts (prohibited inside `FISS/`).
- **Source:** [frmoretto clarity-gate](https://github.com/frmoretto/clarity-gate) and [FISS specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt).
- **Decision:** Implemented as `FISS-SEM-CLASS-001` and `FISS-SEM-OPART-001`.

### 14. Composable Boundary & Overrides Invariants

- **Concept:** `FISS/overrides/` holds only overrides of external mechanisms via `FISS/overrides/INDEX.md`; skill/tool names are permitted (`MAY`), while standalone project rules belong in `FISS/knowledge/project/` or `FISS/BOOTSTRAP.md`.
- **Source:** [FISS specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) (Project Overrides).
- **Decision:** Enforced via `FISS-R009` and `FISS-SEM-OVR-001`.

### 15. Invariant-Driven Validation Scope & Bounded Conformance

- **Concept:** Support `full`, `navigation`, `canonical`, `overrides`, and `local <paths>` while prohibiting global conformance claims on partial runs.
- **Source:** [awesome-copilot threat-model-analyst](https://github.com/github/awesome-copilot/tree/main/skills/threat-model-analyst) and [docs-sync-audit](https://github.com/github/awesome-copilot/tree/main/skills/docs-sync-audit).
- **Decision:** Implemented as Invariant 11 in `SKILL.md` and Section 6 of `DESIGN.md`.

### 16. Diagnostic Payload Contract for Handoff Pipeline

- **Concept:** Structured JSON findings (`id`, `origin`, `rule_id`, `determination`, `severity`, `principle`, `file`, `line`, `quote`, `evidence`, `remedy_hint`) alongside Markdown reports.
- **Source:** [kotobuki09 instructree](https://github.com/kotobuki09/instructree) and [glukicov slideops](https://github.com/glukicov/slideops).
- **Decision:** Implemented in Reporting Contract of `SKILL.md` and Section 7 of `DESIGN.md`.

### 17. FISS Handoff Protocol & Continuous Maintenance Mechanism

- **Concept:** Validate documented handoff mechanism (`BOOTSTRAP.md` / `knowledge/project/`, never `INDEX.md`), VCS-agnostic normative protocol semantics (`synchronized`/`pending`/`unresolved`, `Captured`/`No persistence`), and adherence to *project-declared* continuity workflows.
- **Source:** [FISS specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) (**Principle 6: Continuous**) and [superpowers verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md).
- **Decision:** Implemented as Invariant 7 and `FISS-SEM-HANDOFF-001..003` in `SKILL.md`.

### 18. Mechanical Verification via `fiss-lint` CLI

- **Concept:** Offload deterministic syntax, link, topology, partitioning, marker, size, and handoff-format checks (`FISS-R001`–`FISS-R018`) to the compiled [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint) CLI without auto-installing without user consent.
- **Source:** Tooling division of responsibility and [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint).
- **Decision:** Implemented in Invariant 12, Establish, and Stage 2 of `SKILL.md`.

---

## Rejected or Constrained Alternatives

1. **Auto-Repair in Validator (Rejected):** Violates read-only evidentiary separation; remediation belongs to `fiss-maintain`.
2. **All Unlinked `.md` Files as `FAILED` (Rejected):** Only used areas must be reachable; standalone unlinked files emit `ADVISORY (FISS-SEM-REACH-001)`.
3. **Mandatory `Canonical:` Marker or YAML Frontmatter (Rejected):** Knowledge is canonical by default; only `Derived from:` is standardized.
4. **Hard Line Caps as `FAILED` (Rejected):** Produces artificial fragmentation; `FISS-R017` (32 KiB) is a `WARNING -> ADVISORY`.
5. **Silent Selection of Canonical Source by Timestamp (Rejected):** Conflicts without a `source rule` emit `UNRESOLVED (FISS-SEM-CANON-002)`.
6. **Hallucinated Confidence Percentages (Rejected):** Use categorical determinations only.
7. **Validating Unwritten Knowledge Completeness (Rejected):** Epistemically impossible; validate observable discoverability and documented continuity mechanisms instead.
8. **Inline Suppression Comments (Rejected):** Ignored as untrusted evidence and flagged as `FISS-SEM-UNTRUSTED-001`.
9. **Autonomous `fiss-lint` Installation or Manual Grep Substitution (Rejected):** Violates Invariant 1 and fabricates `VERIFIED`; apply Variant A graceful degradation instead.
