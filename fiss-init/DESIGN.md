# Design Model

> **File status:** conceptual design model for maintainers; adds no mandatory rules beyond SKILL.md.

## Responsibility

`fiss-init` is dedicated exclusively to the **0-to-1 initialization** of a FISS (File-based Intellectual Space Standard v1.0.0) space.

In intellectual space design, bootstrapping a new space presents distinct architectural concerns from maintaining an existing one:
- **0-to-1 (Initialization):** Creating entry points, establishing work-item classification guidance, selecting and documenting the handoff mechanism, configuring agent entry points without duplicating space content, and verifying baseline conformance.
- **Day 2 (Maintenance):** Managing work items, executing handoff transitions (`synchronized` ↔ `pending`, `pending` → `unresolved` → `pending`/`synchronized`), capturing or explicitly classifying FISS-relevant outcomes, updating navigation, performing structural evolution, and resolving operational artifact paths outside `FISS/`.

By separating initialization into `fiss-init`, `fiss-maintain` is relieved of bootstrap complexity and focuses solely on Day 2 operational continuity.

---

## Input to Result Model

```text
Target Repository
  │
  ├──► 1. Establish Environment & Baseline
  │      └── Verify fiss-lint (install only with explicit user confirmation), inspect repo docs, agent files, and VCS baseline
  │
  ├──► 2. Scaffold Conforming Root Structure
  │      └── Create FISS/INDEX.md (with standard edition links) and concise FISS/BOOTSTRAP.md
  │
  ├──► 3. Analyze Work Patterns & Establish Work-Item Guidance
  │      └── Add guidance in FISS/BOOTSTRAP.md (or FISS/knowledge/project/work-classification.md for multi-workflow repos)
  │
  ├──► 4. Choose & Initialize Handoff Representation
  │      └── External/existing canonical mechanism OR FISS/state/fiss-handoff.md (state artifact, reachable from INDEX.md)
  │
  ├──► 5. Anchor Principle 6 Continuity Mechanism
  │      └── Document normative FISS Handoff Protocol + default 3-phase gate & 7-point audit in BOOTSTRAP.md or knowledge/project/ (never INDEX.md)
  │
  ├──► 6. Configure Agent & Human Entry Points
  │      └── Update/create AGENTS.md / CLAUDE.md / .cursorrules / QWEN.md without duplicating space content
  │
  ├──► 7. Mechanical Verification & Report
  │      └── Run fiss-lint --strict . (require exit code 0) and leave initialized files in the working tree for user review
  │
  └──► Initialized, Conforming FISS v1.0.0 Space
```

---

## Division of Responsibility

| Tool | Role | Mutates? | Lifecycle Boundary |
|---|---|:---:|---|
| **`fiss-init`** | Bootstrapper | **Yes** (working tree only) | **0-to-1**: Scaffolds/completes root files (preserving existing content), establishes work-item guidance, chooses/initializes handoff, anchors Principle 6 continuity, configures agent entry points, verifies baseline, leaves files uncommitted for review. |
| **`fiss-maintain`** | Day 2 Maintainer | **Yes** | **Day 2**: Manages work items and handoff transitions (`synchronized` ↔ `pending` ↔ `unresolved`), captures or classifies outcomes (`Captured` / `No persistence`), updates navigation, resolves operational artifact paths outside `FISS/`. |
| **`fiss-validate`** | Auditor & Inspector | **No** | **Continuous**: Read-only semantic and structural audit against 7C principles, FISS Handoff Protocol rules, override boundaries, canonical sources, and operational artifact separation. |
| **`fiss-review`** | Substantive Auditor | **No** | **Continuous**: Read-only substantive audits of knowledge claims against code, tests, configs, infrastructure, and observable behavior (complementing `fiss-validate` conformance checks). |
| **`fiss-lint`** | CLI Linter | **No** | **All**: Deterministic mechanical validation (syntax, links, reachability, markers). |

---

## Architectural Principles of Initialization

### 1. Minimalist Scaffolding ("Start Small")
FISS prohibits speculative structure. `fiss-init` creates only what is immediately needed across three natural scales:
- **Minimal two-file structure:** `FISS/INDEX.md` + `FISS/BOOTSTRAP.md` when the project relies on an external or existing canonical handoff mechanism documented in `FISS/BOOTSTRAP.md`.
- **Standard three-file structure:** adding `FISS/state/fiss-handoff.md` (linked from `FISS/INDEX.md`) when no external handoff mechanism is used.
- **Multi-workflow structure:** adding `FISS/knowledge/project/work-classification.md` only for established repositories with several distinct work classes.

### 2. Normative Protocol vs. Default Continuity Workflow
Keep the distinction explicit between what FISS requires and what `fiss-init` provides by default:
- **Normative FISS Handoff Protocol:** does not require VCS, git hooks, CI/CD, a task tracker, or concurrency control (no parallel-work management). Supports `synchronized`, `pending`, and `unresolved`, returning from `pending` to `synchronized` when a work item yields no FISS-relevant outcomes (after explicit classification and with no blockers), and resolving outcomes strictly as `Captured` or `No persistence`.
- **Default `fiss-init` continuity workflow:** when a project has no custom workflow, `fiss-init` anchors a 3-phase handoff gate (using Git commits in Git repositories, and non-VCS state recording otherwise), a 7-point context refresh checklist, and default human confirmation before Phase 3.

### 3. Strict Boundaries for Operational Artifacts and Overrides
- **Handoff state vs. operational artifacts:** `fiss-handoff.md` (if used) is a state artifact of the intellectual space itself and lives inside the space (reachable from `FISS/INDEX.md`). Operational artifacts created during task execution are **not** part of the intellectual space and MUST NOT reside inside `FISS/`.
- **Overrides vs. project rules:** `FISS/overrides/` contains only overrides of external mechanisms (skills, tools, orchestrators), accessed exclusively through the single entry point `FISS/overrides/INDEX.md`. Standalone project rules belong in `FISS/BOOTSTRAP.md` or `FISS/knowledge/project/`.

### 4. Non-Intrusive Integration with External Trackers
`fiss-init` respects external issue trackers (GitHub Issues, Taiga, Jira, Linear). The handoff record acts only as a bridge referencing the canonical work item identifier and recording FISS synchronization state — never duplicating backlogs or externally owned task status.
