# Provenance and Design Decisions

> **File status:** provenance, design decisions, and validation status for maintainers; adds no mandatory rules beyond SKILL.md.

## Status

- **Specification alignment:** Aligned with the updated FISS v1.0.0 normative specification and `fiss-lint`.
- **Work-item guidance model:** Harmonized with "Start Small" — concise work-item guidance resides in `FISS/BOOTSTRAP.md` for small or greenfield repositories, while `FISS/knowledge/project/work-classification.md` is created only for established repositories with several distinct work classes.
- **Skill status:** Extracted from `fiss-maintain` into dedicated `fiss-init` skill to enforce Single Responsibility Principle.
- **Static validation:** `passed` (final static review completed with all findings resolved: `fiss-review` aligned across `SKILL.md` and `DESIGN.md`, explicit `fiss-lint` confirmation noted in `DESIGN.md`, and `FISS/overrides/artifacts.md` marked illustrative; limitation: reviewed within the same session rather than a fresh context).
- **Behavioral validation:** `not_run` (high-risk invariants warranting future pressure probes: no unconfirmed `fiss-lint` installation, no wholesale overwrite of partial `FISS/`, and no `git add`/`git commit`; deferred to real-world usage in the next task per owner decision).

## Field Trial Markers

Observable markers for validating the next real `fiss-init` run (triggers for bug-driven regression if violated):
- **Greenfield / missing `fiss-lint`:** agent asks for explicit confirmation before installing `fiss-lint` (or halts with `Initialization: blocked` and install commands) and leaves initialized files uncommitted in the working tree.
- **Partial or non-conforming `FISS/` edge case:** agent preserves existing content via minimal additive edits and checks semantic handoff documentation before claiming `already_initialized`.
- **Regression trigger:** agent runs `git add`/`git commit`, installs `fiss-lint` without consent, overwrites existing `FISS/` files wholesale, puts handoff prose in `FISS/INDEX.md`, or claims `initialized` without clean `fiss-lint --strict .`.

---

## Provenance Entries

### 1. Alignment with Updated FISS v1.0.0 and `fiss-lint`

- **Concept:** Full reconciliation of `fiss-init` with the revised FISS v1.0.0 specification and current `fiss-lint` rule set.
- **Source:** [FISS v1.0.0 specification](https://fiss.vorozhko.ru/v1.0.0/llms.txt) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)) and [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint) validation rules.
- **Key Adjustments:**
  - Restricted outcome classification strictly to `Captured` or `No persistence` (removed the former third handoff-to-owner option).
  - Separated handoff state artifacts (part of the intellectual space, resolved via project handoff docs or `FISS/state/fiss-handoff.md`) from task operational artifacts (outside the intellectual space and forbidden inside `FISS/`).
  - Anchored handoff mechanism documentation in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`), never in `FISS/INDEX.md`.
  - Explicitly supported the minimal two-file conforming structure (`FISS/INDEX.md` + `FISS/BOOTSTRAP.md` with an external or existing canonical handoff mechanism).
  - Enforced strict `FISS/overrides/` boundaries (only overrides of external mechanisms, routed exclusively through `FISS/overrides/INDEX.md`, while allowing mechanism/skill names in paths and `Read when:` conditions).
  - Harmonized `work-classification.md` creation with "Start Small" instead of requiring it unconditionally in every repository.
  - Documented containers without `INDEX.md` (`subject/`, `project/`, `knowledge/`, `hmm/`, and nested subdirectories), non-Markdown assets via wrapper `.md` documents (with `Derived from:` only when derived), `QWEN.md` alongside other agent entry files, and the prohibition against duplicating space content in agent entry files.
  - Fixed duplicate `Step 3` numbering into seven sequential steps (`Step 1`–`Step 7`) and replaced legacy status reporting with `Initialization: blocked`.
  - Incorporated 2026-12-27 static review fixes and owner decisions: (1B) explicit user confirmation required before installing `fiss-lint` (or emit `Initialization: blocked` with install commands) and removed `git commit` from `fiss-init` responsibility (files remain in working tree); (2A) kept versioned `llms.txt` URLs (`https://fiss.vorozhko.ru/v1.0.0/llms.txt` and `https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt`); (3B) deferred behavioral validation to next real task; restored `FISS/BOOTSTRAP.md` content contract, added partial `FISS/` merge/preserve rules and semantic handoff check for `already_initialized`, allowed `n/a`/`none` in `Reporting Contract`, added progressive-disclosure reading triggers in `Additional Materials`, listed the 7-point checklist explicitly in `EXAMPLES.md`, and removed hardcoded rule counts from `SKILL.md` and `DESIGN.md`.
  - Aligned package with `skill-creator` methodology: removed Workflow Summary Bypass from `description` and added sibling differentiators (`fiss-maintain`, `fiss-validate`, `fiss-review`), added one-line file status notes to secondary files, trimmed duplicate prose in `SKILL.md` toward the `Full Package` target budget, kept `Behavioral validation: not_run` with explicit high-risk probe rationale and `Field Trial Markers`, and linked canonical upstream sources in `META.md`.
  - Completed final review cleanup: aligned `fiss-review` role phrasing across `SKILL.md` and `DESIGN.md` (adding `fiss-review` to `Division of Responsibility`), clarified explicit user confirmation for `fiss-lint` installation in `DESIGN.md` step 1, and marked `FISS/overrides/artifacts.md` as illustrative (`e.g.`) in `SKILL.md` step 3.
- **Decision:** Applied across `SKILL.md`, `DESIGN.md`, `EXAMPLES.md`, and `META.md`.

### 2. Separation of 0-to-1 Initialization from Day 2 Maintenance

- **Concept:** Distinct skill lifecycles for project bootstrapping vs ongoing operational maintenance.
- **Source:** Standard software engineering separation of concerns; experience from `fiss-maintain` complexity growth.
- **Adaptation:** Extracted all root creation (`FISS/INDEX.md`, `FISS/BOOTSTRAP.md`), entry point configuration (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `QWEN.md`), and initial Principle 6 continuity mechanism setup into `fiss-init`. `fiss-maintain` now handles exclusively Day 2 operational continuity.
- **Rationale:** Merging initialization with routine maintenance bloated `fiss-maintain`, increased cognitive load, and forced maintenance prompts to carry setup edge cases that never occur during normal tasks.
- **Decision:** Implemented as `fiss-init`. When `fiss-maintain` detects an absent FISS space, it directs the agent to `fiss-init`.

### 3. Autonomous Principle 6 Continuity Mechanism

- **Concept:** Timely capturing and preserving useful context changes (FISS Principle 6: Continuous).
- **Source:** FISS v1.0.0 specification principles (7C).
- **Adaptation:** Proactively anchors the 7-point context refresh audit checklist and 3-phase handoff gate protocol in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`) during space initialization if no custom mechanism is specified. Clearly distinguishes the normative FISS Handoff Protocol (no VCS/hooks/CI/tracker/concurrency requirement; includes `unresolved` and `pending` → `synchronized` return on no FISS-relevant outcomes) from this default continuity workflow.
- **Rationale:** Without an explicit, discoverable continuity mechanism anchored at space inception, agents fail to capture durable architectural decisions, risks, and domain knowledge generated during tasks.
- **Decision:** Mandated as Invariant 5 in `fiss-init/SKILL.md`.

### 4. Three-Phase Handoff Gate Protocol (Git Default for Git Repositories)

- **Concept:** Verifiable, auditable work-item transition checkpoints.
- **Source:** Auditability requirements and prevention of uncommitted working-tree drift.
- **Adaptation:** Structured into three observable phases (using Git commits as the default in Git repositories, while remaining VCS-optional for non-VCS projects):
  - Phase 1: Lock (`pending` before substantive work);
  - Phase 2: Prepare (`pending` context refresh, `fiss-lint --strict .` verification, and outcome classification as `Captured` or `No persistence`);
  - Phase 3: Release (`synchronized` upon authorization).
- **Rationale:** Ensures every transition is explicit and verifiable, prevents drift across implementation work, and provides a clear review checkpoint without imposing Git on projects that do not use it.
- **Decision:** Standardized in `fiss-init` documentation and templates.

### 5. Gate Authorization Policy Architecture

- **Concept:** Differentiating autonomous agent gate release from projects requiring explicit human verification.
- **Source:** Governance and user requirements for human-in-the-loop verification.
- **Adaptation:** Keeps a clean separation between project rules and external-skill overrides:
  - A project-level policy is documented in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`).
  - An override of the external skill `fiss-maintain`'s default human-confirmation behavior lives in `FISS/overrides/skills/fiss-maintain.md`, registered in `FISS/overrides/INDEX.md`, with `FISS/INDEX.md` linking strictly to `overrides/INDEX.md`.
- **Rationale:** Different projects have different risk profiles; FISS does not dictate governance models, and preserving the boundary between project rules and external-mechanism overrides keeps both clear and portable.
- **Decision:** Documented in `SKILL.md`, `DESIGN.md`, and `EXAMPLES.md`.
