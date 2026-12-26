# Provenance and Design Decisions

> **File status:** Provenance, validation record, and field-trial tracking. Not a normative runtime policy source.

## Status

- **Specification alignment:** [FISS v1.0.0 specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)) and [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint) v1.0.0 (`FISS-R001`–`FISS-R018`).
- **Static validation:** `pending_re_review` (2026-12-27 skill-review fixes applied: restored pending-continuation and undetermined-state rules, aligned `No persistence` release with Human Confirmation Default, synchronized `Establish`/`Step 0` ordering across `SKILL.md` and `DESIGN.md`, tightened `FISS-R005`/`FISS-R015` wording, and added 5th Field Trial Marker; awaiting final confirmation).
- **Behavioral validation:** `not_run` (live runtime observation deferred to operational field trials; see `Field Trial Markers`).

## Field Trial Markers

High-risk invariants to verify in real operational sessions (violations trigger bug-driven regression):
1. `fiss-lint` is never installed without explicit user confirmation (clean halt + manual install commands + `Maintenance: blocked` if declined).
2. `git add` / `git commit` is never executed autonomously (mutated FISS files remain in the working tree unless explicitly instructed, staging only exact task-affected paths when instructed).
3. Handoff is never closed (`synchronized`) with an unintegrated specialized-skill artifact (no shortcut final class), and no-outcome work items in `pending` cleanly return to `synchronized` via explicit `No persistence`.
4. Operational artifacts are never placed inside `FISS/`, and `fiss-handoff.md` is never resolved via a shared task-artifact directory.
5. Batch or destructive structural migrations require a validated 8-field work packet and explicit user confirmation before irreversible steps (Plan → Validate → Execute).

---

## Provenance Entries

### 1. Alignment with Updated FISS v1.0.0, `fiss-lint`, and `fiss-init` Parity (2026-12)

- **Concept:** Full reconciliation of `fiss-maintain` with FISS v1.0.0, `fiss-lint` (`FISS-R001`–`FISS-R018`), `fiss-init` conventions, and `skill-creator` Full Package hygiene.
- **Source:** [FISS v1.0.0 specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)), [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint), and sibling skills (`fiss-init`, `fiss-review`).
- **Key Adjustments:**
  - Restricted final handoff outcome classes strictly to `Captured` and `No persistence` (authoring via specialized skills occurs in Phase 2 and becomes `Captured` only after integration into FISS and navigation).
  - Unified `fiss-handoff.md` schema with `fiss-init` (`work item:`, `fiss synchronization:`, `Captured:`, `No persistence:`) and separated handoff state artifacts (inside FISS) from operational artifacts (outside FISS).
  - Added `fiss-lint` installation confirmation gate and prohibited autonomous `git add` / `git commit` (working-tree-only by default).
  - Replaced the legacy blocked status with `Maintenance: blocked` inside a single closed `Reporting Contract` covering early exits and `operational_noop`.
  - Standardized `FISS/overrides/` routing via `FISS/overrides/INDEX.md` (with `FISS/overrides/skills/fiss-maintain.md` as an illustrative skill override) and corrected `Example 8` from `FISS-R004` to `FISS-R006`.
  - Harmonized `fiss-review` role wording (`read-only substantive audits`) and added the 5-tool `Division of Responsibility` table in `DESIGN.md`.
  - Compacted `SKILL.md` by removing multi-section duplication, added one-line `File status:` notes to secondary files, removed the redundant reading-contract section from `EXAMPLES.md`, fixed duplicate `### 2.` heading and `Gate Authorization Policy` contradiction in `META.md`, and replaced unverified `passed` statuses with honest `pending_review` / `not_run` plus `Field Trial Markers`.
  - Completed `skill-creator` compliance pass: removed Workflow Summary Bypass from `description`, replaced the repo-specific task-directory example with generic `<task-artifacts-dir>/`, added pre-Execute validation and human confirmation requirement to the batch/destructive work packet (`Plan → Validate → Execute`), and replaced bare local filenames in `META.md` `## Status` with canonical upstream URLs.
  - Closed `skill-review` findings: restored `pending`-continuation and undetermined-state rules, aligned `No persistence` gate release with Human Confirmation Default, harmonized `Establish` / `Step 0` order across `SKILL.md` and `DESIGN.md`, tightened `Read when:` / `Derived from:` and external-handoff wording, and added the 5th Field Trial Marker.
- **Decision:** Applied across `SKILL.md`, `DESIGN.md`, `EXAMPLES.md`, and `META.md`.

### 2. Work-Item Classification Model (FISS v1.0.0 Clarification)

- **Concept:** Distinction between work items (bounded units capable of producing FISS-relevant outcomes or uncovering useful context) and purely read-only or operational requests.
- **Source:** FISS v1.0.0 specification clarification (2026-10-06).
- **Adaptation:**
  - Step 0 classifies requests before applying handoff procedures.
  - The three-phase gate and 7-point context refresh audit apply only to work items; purely read-only/operational requests leave `synchronized` unchanged unless they unexpectedly reveal useful context.
  - Guidance resides in the project's established location (`FISS/BOOTSTRAP.md` or `FISS/knowledge/project/work-classification.md`).
- **Decision:** Retained as core invariants in `fiss-maintain/SKILL.md`.

### 3. Three-Phase Handoff Gate (Default Workflow)

- **Concept:** Observable, phased transition gate decoupling the VCS-agnostic normative FISS protocol from the default continuity workflow.
- **Source:** Task lifecycle integrity and prevention of drift across agent turns.
- **Adaptation:** Structured into `Phase 1: Lock` (`pending`), `Phase 2: Prepare` (7-point audit, `fiss-lint --strict .`, outcome staging, policy check), and `Phase 3: Release` (`synchronized`). Updated in 2026-12 to operate working-tree-only by default (leaving commits to the operator).
- **Decision:** Standardized in `fiss-maintain/SKILL.md` and `DESIGN.md`.

### 4. Gate Authorization Policy (Human Confirmation Default)

- **Concept:** Decoupling gate mechanics from project governance models.
- **Source:** Human-in-the-loop acceptance requirements.
- **Adaptation:** **Human confirmation is required by default before Phase 3 (Release).** Autonomous release is permitted only when explicitly authorized by a project rule (`FISS/BOOTSTRAP.md` / `FISS/knowledge/project/`) or a skill override in `FISS/overrides/` (e.g., `FISS/overrides/skills/fiss-maintain.md`, routed via `FISS/overrides/INDEX.md`).
- **Decision:** Corrected historical contradiction and aligned across `SKILL.md`, `DESIGN.md`, and `EXAMPLES.md`.

### 5. Extraction of Initialization to `fiss-init`

- **Concept:** Single Responsibility Principle applied to Agent Skills.
- **Source:** Cognitive complexity management and lifecycle separation.
- **Adaptation:** Extracted 0-to-1 root creation, entry point configuration, and bootstrap scaffolding into `fiss-init`; `fiss-maintain` handles strictly Day 2 continuity and halts toward `fiss-init` when root files are absent.
- **Decision:** Implemented across `fiss-init` and `fiss-maintain`.

### 6. Preservation-First Structural Maintenance

- **Concept:** Additive structural migration (`Expand -> Migrate -> Contract`) and initiator-owned consumer migration.
- **Source:** Deprecation-and-migration patterns and FISS navigation invariants.
- **Decision:** Retained as core invariant in `fiss-maintain/SKILL.md`.

### 7. Deterministic Verification via `fiss-lint`

- **Concept:** Offload deterministic syntax, topology, link, marker, and file-size checks (`FISS-R001`–`FISS-R018`) to the compiled native CLI.
- **Source:** Tooling division of responsibility (`fiss-lint`).
- **Decision:** Retained as core invariant in `fiss-maintain/SKILL.md` (with explicit user confirmation required before installation).
