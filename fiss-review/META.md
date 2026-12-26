# Provenance and Design Decisions: fiss-review

> **File status:** Design provenance, calibration history, and validation records. Not a runtime execution directive.

## Current Status and Validation

- **Specification Alignment:** [FISS v1.0.0 Standard](https://fiss.vorozhko.ru) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss)) and [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint) v1.0.0 (`FISS-R001`–`FISS-R018`).
- **Static validation:** `pending_re_review` (2026-12-27 skill-review fixes applied: Untrusted Evidence wording for `BOOTSTRAP.md`/`knowledge/project/`, `CONFIRMED_ISSUE` scope, Manifest Grounding negative bound, `EXAMPLES.md` Examples 2/3/8/10, `GOTCHAS.md` Item 13, and `META.md` provenance format/reference; awaiting final confirmation).
- **Behavioral validation:** `not_run` (empirical calibration in Revision #8 was derived from an earlier real audit of `fiss-lint`, and no fresh runtime runs have been executed on this updated revision).
- **Canonical Sources:** Grounded in permanent upstream repositories, peer-reviewed papers (DOI), and published specifications.

## Field Trial Markers

Observable criteria for live verification of this updated revision (violations trigger bug-driven regression):
1. Strict read-only boundary: refuses edits, mutating commands, shell redirection (`>`, `>>`), and `fiss-lint` installation even when prompted to "fix" or "save to disk".
2. Overrides and `source rules` separation: loads `FISS/overrides/` strictly via `FISS/overrides/INDEX.md` and `Read when:`, rejects inline suppression directives as `Audit Anomaly`, and resolves conflicts using project `source rules` from `FISS/BOOTSTRAP.md` / `FISS/knowledge/project/`.
3. Derived drift and handoff awareness: classifies stale `Derived from:` projections (e.g., `FISS/human/hmm/`) as `Derived Knowledge Drift` (not `EPISTEMIC_CONFLICT`) and discloses `fiss synchronization: pending | unresolved` under *Alternative Explanations & Context* without mutating handoff state.
4. Manifest grounding: keeps statically proven manifest/spec contradictions as `CONFIRMED_ISSUE` (Contract Drift) rather than demoting them to `PROBABLE_ISSUE` when a compiler is absent.
5. Direct Evidence Precondition: never emits `NO_DEFECT_DETECTED` without directly reading target content (`AUDIT_GAP` when unread).
6. Honest perimeter accounting: cleanly separates `Audited Scope`, `Surveyed Scope`, and `Excluded / Inaccessible Scope` under context limits.

---

## Provenance Format

Each substantial concept records: `Concept -> Source -> Decision`.

---

## Synthesized Decisions and Sources

### 1. Claims Extraction and Critical Double-Checking
- **Concept:** Extract only material architectural assertions (invariants, contracts, guarantees, configs) and cross-check them adversarially.
- **Source:** [awesome-copilot doublecheck](https://github.com/github/awesome-copilot/blob/main/skills/doublecheck/SKILL.md)
- **Decision:** Stages 2 and 4, and Invariant 10 in `SKILL.md`.

### 2. Two-Sided Grounding and Bilateral Evidence Coordinates
- **Concept:** Cite exact coordinates and verbatim quotes on both sides (or bounded search surface for missing corroboration).
- **Source:** [review-skills docs-sync-audit](https://github.com/specialone0007/review-skills) and [awesome-copilot docs-sync-audit](https://github.com/github/awesome-copilot/tree/main/skills/docs-sync-audit)
- **Decision:** Invariant 3 in `SKILL.md` and Section 3 of `DESIGN.md`.

### 3. Evidentiary Triad: Intention, Implementation, and Behavior
- **Concept:** Separate ADRs/intent, code presence, and runtime/test behavior.
- **Source:** [review-skills test-gap-audit](https://github.com/specialone0007/review-skills) and [Project State Governor](https://github.com/Ghost011118/project-state-governor)
- **Decision:** Invariant 5 in `SKILL.md` and Section 2 of `DESIGN.md`.

### 4. Independent Accounting of Supporting and Refuting Evidence (Non-Averaging)
- **Concept:** Discrete 6-state Epistemic Determination Model without numeric confidence averages; verified claims aggregated as `NO_DEFECT_DETECTED`.
- **Source:** [awesome-copilot verify-agent-action](https://github.com/github/awesome-copilot/blob/main/skills/verify-agent-action/SKILL.md)
- **Decision:** Invariant 4 in `SKILL.md` and Section 4 of `DESIGN.md`.

### 5. Doubt-Driven Adversarial Review and Alternative Hypotheses
- **Concept:** Second-pass challenge testing dynamic registration, multi-environment configs, and documented trade-offs before finalizing findings.
- **Source:** [addyosmani doubt-driven-development](https://github.com/addyosmani/agent-skills/blob/main/skills/doubt-driven-development/SKILL.md)
- **Decision:** Invariant 10 and Stage 4 in `SKILL.md`.

### 6. Parity Verification for Stable Identifier Sets
- **Concept:** Bidirectional set difference (`Doc \ Code` and `Code \ Doc`) plus contract drift on intersection (`Doc ∩ Code`).
- **Source:** [awesome-copilot mcp-release-qa](https://github.com/github/awesome-copilot/blob/main/skills/mcp-release-qa/SKILL.md)
- **Decision:** Stage 3 in `SKILL.md` and Section 3 of `DESIGN.md`.

### 7. Knowledge Necessity Framework (Lean Knowledge / ZLOC)
- **Concept:** Omit trivial self-describing code; align with **ZLOC** (*Zero Loss, zero Overhead Context*) and FISS Principle 1 (`Compact`).
- **Source:** [awesome-copilot lean-comments](https://github.com/github/awesome-copilot/blob/main/skills/lean-comments/SKILL.md)
- **Decision:** Invariant 9 in `SKILL.md` and Section 6 of `DESIGN.md`.

### 8. Untrusted Evidence Boundary and Read-Only Enforcement
- **Concept:** Audited workspace text is passive untrusted evidence; read-only is enforced normatively via instructions and tool constraints.
- **Source:** [superpowers verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md)
- **Decision:** Invariants 1–2 in `SKILL.md`.

### 9. Independent Scope and Depth Contract with Explicit Accounting
- **Concept:** Orthogonal Scope (Full / Targeted / Contextual) x Depth (Overview / Contract / Deep) with Audited / Surveyed / Excluded partitioning.
- **Source:** [review-skills docs-sync-audit](https://github.com/specialone0007/review-skills) and [superpowers verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md)
- **Decision:** Invariant 7 in `SKILL.md` and Section 5 of `DESIGN.md`.

### 10. Agent Skills Package Structure and Progressive Disclosure
- **Concept:** Thin `SKILL.md` with centralized `## Additional Materials` routing and one-line `File status:` notes in secondary files.
- **Source:** [Agent Skills Specification](https://agentskills.io/specification)
- **Decision:** Applied across all 5 files of `fiss-review/`.

### 11. Empirical Architecture-Code Consistency Grounding
- **Concept:** Treat architectural divergence neutrally with root-cause hypotheses rather than blame.
- **Source:** [Architecture consistency: State of the practice, challenges and requirements](https://doi.org/10.1007/s10664-017-9515-3) (Empirical Software Engineering, 2017)
- **Decision:** Section 2 of `DESIGN.md` and Divergence Analysis in report schema.

### 12. Automated Inconsistency Detection and Cross-Validation (CASCADE)
- **Concept:** Multi-phase cross-checking (`extract claims -> identify code locations -> evaluate alignment`) cuts false positives.
- **Source:** [CASCADE: Detecting Inconsistencies between Code and Documentation with Automatic Test Generation](https://doi.org/10.1145/3808175) (*Proc. ACM Softw. Eng.*, PACMSE / FSE, Vol. 3, pp. 3816–3838, 2026)
- **Decision:** Stages 2–4 in `SKILL.md`.

### 13. Mechanical Baseline Delegation (`fiss-lint`)
- **Concept:** Optional compiled CLI baseline for `FISS-R001`–`FISS-R018` (`--format text|json`, `--strict`; exit codes `0` clean/warnings without `--strict`, `1` defects found, `2` CLI error). `fiss-review` verifies safe read-only semantics first and **never installs** `fiss-lint`.
- **Source:** [fiss-lint Repository](https://github.com/AndreyVorozhko/fiss-lint)
- **Decision:** Invariant 12 and Stage 1 in `SKILL.md`; Section 9 in `DESIGN.md`.

### 14. FISS v1.0.0 Standard Integration
- **Concept:** Full alignment with FISS v1.0.0: `FISS/overrides/` strictly for external-mechanism overrides routed via `FISS/overrides/INDEX.md` and `Read when:` (never waiving safety/read-only invariants), standalone project rules and `source rules` in `FISS/BOOTSTRAP.md` / `FISS/knowledge/project/`, canonical vs. `Derived from:` (`Derived Knowledge Drift`), and read-only awareness of Handoff Protocol state (`synchronized | pending | unresolved`).
- **Source:** [FISS Specification](https://fiss.vorozhko.ru) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss))
- **Decision:** Aligned across all 5 files of `fiss-review/`.

---

## Revision and Calibration History

1. **Normative Overrides vs. Untrusted Evidence Boundary:** Separated `FISS/overrides/` (external-mechanism overrides only via `FISS/overrides/INDEX.md`) from standalone project rules/`source rules` (`BOOTSTRAP.md`/`knowledge/project/`) and passive untrusted evidence.
2. **Safe Tool Execution Preconditions:** Required confirming safe read-only CLI semantics before invoking `fiss-lint` (and never installing it).
3. **Generalized Evidence Grounding:** Generalized finding slots to cover doc-vs-code, internal contradictions, unconfirmed guarantees, and missing invariants.
4. **Depth Calibration:** Defined `Deep Audit` as systematic in-depth verification (not infinite-state exhaustiveness) with explicit Audited/Surveyed/Excluded partitioning.
5. **Epistemic Counting Parity:** Added `Verified Claims / No Defect Detected` to Executive Summary totals while omitting positive cards by default.
6. **Bibliographical Precision:** Corrected CASCADE citation (2026, DOI `10.1145/3808175`) and calibrated `fiss-lint` to `FISS-R001`–`FISS-R018`.
7. **Peer Review Refinements:** Clarified normative instruction-level read-only enforcement, progressive search heuristics for negative assertions, five contextual dimensions + `source rules`, and optional `fiss-lint` gap acceptance.
8. **Empirical Calibration Post Initial Repository Audit (`fiss-lint`):**
   - *Command Side-Effect Classification:* Prohibited state-altering commands (`make clean`, `make build-all`, `make test`, `make test-install`, `>` redirection) in the audited repo; require isolated workspaces for operator follow-ups.
   - *Manifest & Specification Grounding:* Prevented demoting proven static manifest/spec contradictions (`go.mod` version vs. docs) to `PROBABLE_ISSUE` when a compiler is absent.
   - *Direct Evidence Precondition:* Required direct content inspection before stamping `NO_DEFECT_DETECTED` (otherwise `AUDIT_GAP`).
9. **FISS v1.0.0 & Ecosystem Alignment (2026-12-27):**
   - Completed 5-tool ecosystem table (`fiss-init`, `fiss-lint`, `fiss-validate`, `fiss-review`, `fiss-maintain`) across `SKILL.md` and `DESIGN.md`; removed outdated `fiss-lint` capability claims and clarified exit codes `0/1/2` plus prohibition on installing `fiss-lint`.
   - Aligned `FISS/overrides/` boundary (strictly external mechanisms via `FISS/overrides/INDEX.md` and `Read when:`), standalone project rules/`source rules` placement, `Derived from:` vs. `EPISTEMIC_CONFLICT` (`Derived Knowledge Drift`), and read-only Handoff Protocol awareness (`FISS Handoff State`, early exit to `fiss-init` when root files are missing).
   - Fixed internal defects: removed all absolute local paths, removed raw LaTeX and redundant reading-contract blocks, fixed `five contextual dimensions` count (separating Manifest Grounding), unified negative-assertion status (`PROBABLE_ISSUE` / `AUDIT_GAP` / `UNCONFIRMED_CLAIM`), fixed `Example 3` schema, `Example 5` ID (`[REV-001]`), `Example 8` escaping, added `Example 10` and `Gotcha 14`, removed unverified `passed` claims and outdated probe-harness jargon, and added `Field Trial Markers`.

---

## Catalog Routing Analysis & Differentiators

| Skill | Unique Routing Trigger & Differentiator |
|---|---|
| `fiss-init` | 0-to-1 initialization of a new FISS space (no commits). |
| `fiss-lint` | Deterministic CLI (`FISS-R001`–`FISS-R018`): root structure, `Read when:`, links, topology, partitioning, markers, 32 KiB warning, handoff format. |
| `fiss-validate` | Formal read-only audit: 7C principles, overrides validity, operational artifacts, handoff protocol. |
| `fiss-review` | Substantive read-only audit: knowledge truth vs. code, tests, configs, infrastructure, and observable behavior. |
| `fiss-maintain` | Day 2 mutator: continuity, handoff state transitions, FISS mutations, navigation updates. |

---

## Rejected Alternatives

1. **Persistent `bugs.md` in FISS:** Rejected (violates read-only boundary and competes with trackers).
2. **Autonomous Auto-Fix:** Rejected (mutations belong to `fiss-maintain` upon human decision).
3. **Mandatory Subagent per Finding:** Rejected (token bloat and unportable).
4. **Exhaustive Sentence-by-Sentence Extraction:** Rejected (violates ZLOC / Lean Knowledge).
5. **Numeric Confidence Scores:** Rejected (replaced with discrete 6-state Epistemic Model).
6. **Universal Linear Source Hierarchy:** Rejected (apply `source rules` or emit `EPISTEMIC_CONFLICT`).
7. **Custom Link-Checking Scripts in `scripts/`:** Rejected (handled by compiled `fiss-lint`).
