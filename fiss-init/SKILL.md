---
name: fiss-init
description: Initializes a conforming FISS v1.0.0 intellectual space in a repository. Use when a repository lacks a FISS space (no FISS/, FISS/INDEX.md, or FISS/BOOTSTRAP.md) or has a partial or non-conforming FISS root that must be bootstrapped. Unlike fiss-maintain (Day 2 maintenance), fiss-validate (read-only conformance checks), and fiss-review (read-only substantive audits), this skill owns 0-to-1 space initialization.
---

# FISS Init

## Responsibility

Owns 0-to-1 initialization of a File-based Intellectual Space Standard (FISS v1.0.0) space in a repository: bootstrapping root files, establishing initial work-item classification guidance and handoff continuity, configuring agent entry points without duplicating space content, and verifying the baseline with `fiss-lint`.

Use when:
- `FISS/`, `FISS/INDEX.md`, or `FISS/BOOTSTRAP.md` is absent.
- A partial or non-conforming `FISS/` root needs additive bootstrapping.

After initialization, Day 2 operations belong to `fiss-maintain`; read-only conformance audits belong to `fiss-validate`; read-only substantive audits belong to `fiss-review`; deterministic checks belong to `fiss-lint`.

## Non-negotiable Invariants

1. **Root Scaffolding & Links:**
   - `FISS/INDEX.md` and `FISS/BOOTSTRAP.md` are REQUIRED.
   - `FISS/BOOTSTRAP.md` is content, not an index; it MUST give minimum orientation context (purpose, scope, core constraints/definitions) and direct readers to `FISS/INDEX.md` for situational navigation — even if classification or handoff rules live in `FISS/knowledge/project/`.
   - `FISS/INDEX.md` MUST link to `BOOTSTRAP.md` in strict two-line format with the exact, non-localized English marker `Read when:` (never translated or overridden), requiring it before project work.
   - Local index links MUST target an existing `.md` file or a composite area's `INDEX.md`, never a bare directory. External HTTP(S) links in index lists MUST also use strict two-line `Read when:` format.

2. **Start Small:**
   - Create only immediately needed files; optional areas (`knowledge/`, `state/`, `overrides/`, `human/`) and custom areas are created only when needed.
   - A two-file space (`FISS/INDEX.md` + `FISS/BOOTSTRAP.md`) conforms if the external or existing canonical handoff mechanism is documented in `FISS/BOOTSTRAP.md`.

3. **Partitioning, Containers & Assets:**
   - `FISS/knowledge/` contains only `subject/` (or `subject.md`) and/or `project/` (or `project.md`); no loose files directly inside.
   - `FISS/human/` contains only `knowledge/` (or `knowledge.md`) and/or `hmm/` (or `hmm.md`); no loose files directly inside. Every material in `FISS/human/hmm/` MUST include the exact English marker `Derived from:` as a dedicated line or block followed by Markdown links to all sources.
   - `subject/`, `project/`, `knowledge/`, `hmm/`, and their subdirectories MAY be composite areas (`INDEX.md`) or containers without `INDEX.md` when all children are reachable from an enclosing index.
   - Individual state docs (e.g., `fiss-handoff.md`) MAY live directly in `FISS/state/`. Registries (ADRs, risks, open questions) MUST be composite areas with `INDEX.md` or single consolidated files — never loose files.
   - Custom areas follow all standard structural and navigation rules.
   - Non-Markdown assets (e.g., `.svg`, `.png`) MUST be linked via a wrapper `.md` document, which MUST contain `Derived from:` only **when the asset is derived** (e.g., in `FISS/human/hmm/`), not for canonical assets.

4. **Canonical Source & Operational Artifact Boundary:**
   - A handoff file (e.g., `FISS/state/fiss-handoff.md`) is an intellectual space state artifact, NOT an operational task artifact, and MUST be reachable from `FISS/INDEX.md`.
   - Operational artifacts created during task execution are outside FISS and MUST NOT reside inside `FISS/`.
   - For external trackers (GitHub Issues, Taiga, Jira, Linear, etc.), reference canonical IDs instead of duplicating registries inside `FISS/`.

5. **Handoff Protocol & Principle 6 Continuity:**
   - Document the handoff mechanism in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`), **never** in `FISS/INDEX.md`.
   - State explicitly that FISS does **not** require VCS, git hooks, CI/CD, a task tracker, or a handoff file, and does **not** manage parallel work (concurrency, branching, worktrees).
   - Required semantics:
     - Distinguish **work items** (bounded units capable of producing FISS-relevant outcomes — changing knowledge, rules, decisions, or state, or revealing a risk, open question, or ADR) from purely read-only or operational requests (which leave `synchronized` unchanged unless they unexpectedly reveal useful context that must be captured or formalized as a work item).
     - States: `synchronized`, `pending`, `unresolved`.
     - Starting a new independent work item from `synchronized` records its ID and sets `pending` before substantive work (continuing the active work item is not a new item).
     - Ending a work item classifies every FISS-relevant outcome strictly as `Captured` (in canonical sources) or `No persistence`.
     - If a `pending` work item produces no FISS-relevant outcomes, return to `synchronized` only after explicit classification and with no blockers.
     - `unresolved` (conflict, ambiguity, or missing decision) blocks starting another independent work item until cleared by a project rule or human decision, then moves to `pending` (continuing work) or `synchronized` (done).
     - Never infer `synchronized` from task completion, risk level, or confidence alone.
   - Without a custom workflow, anchor the default 3-phase handoff gate (Git commits in Git repos; non-VCS recording otherwise), 7-point context refresh checklist, and human confirmation before Phase 3, and notify the user.

6. **Overrides Boundary:**
   - Optional `FISS/overrides/` holds **only** overrides of external mechanisms (skills, tools, orchestrators), accessed solely via `FISS/overrides/INDEX.md` (linked from `FISS/INDEX.md` with a `Read when:` condition covering external mechanisms/skills). Standalone project rules belong in `FISS/BOOTSTRAP.md` or `FISS/knowledge/project/`.
   - Paths, index entries, and `Read when:` conditions inside `FISS/overrides/` MAY name the overridden mechanism/skill (group by subject when spanning multiple mechanisms).

7. **Agent Entry Integration:**
   - Update existing root agent files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `QWEN.md`, or equivalent) — or create a concise `AGENTS.md` if none exists and the project uses AI agents — directing agents to `FISS/INDEX.md` (and onward via `Read when:` to `FISS/BOOTSTRAP.md`), **without duplicating space content**.

8. **Verification:**
   - Initialization is incomplete without a fresh `fiss-lint --strict .` exiting `0` (zero errors, zero warnings).

---

## Establish

1. **Tooling (`fiss-lint`):**
   - Probe `command -v fiss-lint` (or `./bin/fiss-lint`, `~/.local/bin/fiss-lint`).
   - If missing, ask for **explicit user confirmation** before installing via an official method:
     - Install script (Linux/macOS): `curl -fsSL https://raw.githubusercontent.com/AndreyVorozhko/fiss-lint/main/scripts/install.sh | bash` (or PowerShell installer on Windows).
     - Go 1.21+: `go install github.com/AndreyVorozhko/fiss-lint/cmd/fiss-lint@latest`.
     - GitHub Releases (`https://github.com/AndreyVorozhko/fiss-lint/releases`) placed in `PATH` (`chmod +x` on Unix).
   - If declined or impossible, halt without mutating files, print the commands above, and emit `Initialization: blocked` with `Evidence: fiss-lint unavailable (<reason>)`.

2. **Existing State:**
   - If `FISS/` exists, run `fiss-lint --strict .` **and** verify semantic handoff documentation in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`), which `fiss-lint` does not check. Only when `FISS/INDEX.md` and `FISS/BOOTSTRAP.md` exist, `fiss-lint --strict .` exits `0`, and handoff is documented, halt (`Initialization: already_initialized`) and direct to `fiss-maintain`.
   - For partial or non-conforming `FISS/`, **preserve all existing content**; never overwrite files wholesale. Plan only minimal additive edits.
   - Inspect `README.md`, `CONTRIBUTING.md`, `docs/`, agent entry files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `QWEN.md`), and Git status (if Git is used).

---

## Initialization Procedure

Execute seven sequential steps (for partial `FISS/`, merge missing elements additively):

### Step 1: Scaffold or Complete Root Files

1. Ensure `FISS/`, `FISS/INDEX.md`, and `FISS/BOOTSTRAP.md` exist (preserving existing content).
2. Add both recommended standard links to `FISS/INDEX.md` in strict two-line `Read when:` format:
   ```markdown
   - [File-based Intellectual Space Standard (v1.0.0)](https://fiss.vorozhko.ru/v1.0.0/llms.txt)
     Read when: creating or modifying the intellectual space structure or verifying conformance.
   - [File-based Intellectual Space Standard (GitHub Mirror)](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)
     Read when: https://fiss.vorozhko.ru is unavailable.
   ```
3. Link `BOOTSTRAP.md` in strict two-line format:
   ```markdown
   - [Bootstrap Context](BOOTSTRAP.md)
     Read when: beginning work on the project or onboarding to the space.
   ```
4. Ensure `FISS/BOOTSTRAP.md` contains concise orientation content (purpose, scope, key constraints/definitions, and a note to consult `FISS/INDEX.md`).
5. Never describe the handoff mechanism inside `FISS/INDEX.md`.

### Step 2: Analyze Project Work Patterns & Establish Work-Item Guidance

- **Small / greenfield ("Start Small"):** put concise guidance distinguishing `work items` from read-only/operational requests in `FISS/BOOTSTRAP.md` (do not pre-create `FISS/knowledge/`).
- **Established repos with several distinct work classes** (2–3 examples per class): create `FISS/knowledge/project/work-classification.md` (composite area with `INDEX.md`, or container linked directly from `FISS/INDEX.md`).
- Index links MUST target `.md` files (e.g., `knowledge/project/INDEX.md` or `knowledge/project/work-classification.md`), never bare directories.

### Step 3: Choose & Initialize Handoff Representation

- **Option A (External / existing canonical mechanism):** do not create a file in `FISS/state/`; document the mechanism in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`).
- **Option B (Default — state file):** create `FISS/state/fiss-handoff.md` if absent (if present, preserve content and align conformance):
  ```markdown
  # FISS Task Handoff

  work item: initial-space-setup
  fiss synchronization: synchronized

  ## Outcomes Summary
  - Captured: Root FISS space initialized (FISS/INDEX.md, FISS/BOOTSTRAP.md, FISS/state/fiss-handoff.md)
  - No persistence: None
  ```
  and link it from `FISS/INDEX.md` (or `FISS/state/INDEX.md`):
  ```markdown
  - [Task Handoff](state/fiss-handoff.md)
    Read when: checking work-item continuity, handoff state, or synchronization status.
  ```
- Operational artifacts (plans, drafts, reports) MUST reside outside `FISS/`; overrides for external tool artifact paths go in `FISS/overrides/` (e.g., `FISS/overrides/artifacts.md`) via `FISS/overrides/INDEX.md`.

### Step 4: Document Handoff Mechanism & Principle 6 Continuity Workflow

Document in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`), **never** in `FISS/INDEX.md`:

1. Record the normative transition semantics defined in Invariant 5 (including non-VCS/concurrency disclaimer, `pending` → `synchronized` return on no FISS-relevant outcomes, `unresolved` clearing, and no inference from completion/risk/confidence).
2. If no custom workflow exists, document the default 3-phase handoff gate (Git commits in Git repos; non-VCS recording otherwise) and 7-point checklist:
   - **Phase 1 (Lock):** record work item and set `pending` before substantive work.
   - **Phase 2 (Prepare):** audit 7 dimensions (subject knowledge, project knowledge, ADRs, risks, open questions, subject terminology, project terminology), run `fiss-lint --strict .`, classify outcomes (`Captured` / `No persistence`), keep `pending`.
   - **Phase 3 (Release):** after explicit human confirmation (or configured policy), set `synchronized`.
3. **Gate Authorization Policy:** default is human confirmation before Phase 3. Project-level autonomous release goes in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`); overriding `fiss-maintain`'s default goes in `FISS/overrides/skills/fiss-maintain.md` via `FISS/overrides/INDEX.md` (linked from `FISS/INDEX.md`).

### Step 5: Configure Agent & Human Entry Points

1. Update existing `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, or `QWEN.md` (or create `AGENTS.md` if absent and agents are used) without duplicating space content:
   ```markdown
   This project maintains an intellectual space under the [File-based Intellectual Space Standard (FISS v1.0.0)](https://fiss.vorozhko.ru) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss)).

   Before beginning any task, agents MUST read [FISS/INDEX.md](FISS/INDEX.md) and follow its `Read when:` conditions (starting with [FISS/BOOTSTRAP.md](FISS/BOOTSTRAP.md)).
   ```
2. Optionally recommend a short link to `FISS/INDEX.md` in `README.md`.

### Step 6: Verify Mechanical Conformance

Run `fiss-lint --strict .` and fix issues until exit code is `0` (zero errors, zero warnings).

### Step 7: Report (Leave Files in Working Tree)

Do **not** run `git add` or `git commit`. Leave all created or updated files in the working tree for operator review and emit the final report matching the `Reporting Contract`.

---

## Reporting Contract

Conclude execution with the exact report format. For early exits (`already_initialized` or `blocked`), populate inapplicable fields with `n/a` and set `Affected paths:` to `none`:

```text
Initialization: initialized | already_initialized | blocked
FISS conformance: verified (fiss-lint --strict: clean) | not_verified (<reason>)
Handoff representation: <path or external mechanism, e.g. FISS/state/fiss-handoff.md> | n/a
Handoff documentation: <FISS/BOOTSTRAP.md | FISS/knowledge/project/...> | n/a
Work-item classification: <FISS/BOOTSTRAP.md | FISS/knowledge/project/work-classification.md> | n/a
Principle 6 continuity mechanism: established (<documentation path>) | custom (<documentation path>) | n/a
Gate release policy: human confirmation required (default) | autonomous (<project rule or override path>) | n/a
Evidence: fiss-lint --strict . (exit code 0: clean) | fiss-lint unavailable (<reason>)
Affected paths:
- <created or updated file path> | none
Notice: <Explicit notice if default Principle 6 continuity workflow was introduced, blocked reason, or already-initialized referral to fiss-maintain>
```

---

## Additional Materials

- **`EXAMPLES.md`** — Read when configuring non-trivial setups (minimal two-file external handoff, `FISS/overrides/` gate override, external issue tracker); skip for routine greenfield initialization once familiar with `SKILL.md`.
- **`DESIGN.md`** — Do not read during routine initialization; intended for maintainers reviewing architectural boundaries and lifecycle separation.
- **`META.md`** — Do not read during routine initialization; intended for maintainers auditing provenance, owner decisions, and validation status.
