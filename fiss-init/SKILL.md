---
name: fiss-init
description: Initializes a new conforming FISS v1.0.0 intellectual space from scratch in a repository. Scaffolds root files (FISS/INDEX.md, FISS/BOOTSTRAP.md), establishes navigation and optional areas as needed, documents the chosen handoff mechanism and work-item classification guidance, initializes handoff state, configures agent entry points without duplicating space content, and verifies the baseline with fiss-lint. Use when a repository does not have a conforming FISS space. Unlike fiss-maintain, owns 0-to-1 space initialization rather than Day 2 maintenance.
---

# FISS Init

## Responsibility

Initialize a conforming File-based Intellectual Space Standard (FISS v1.0.0) space from scratch in a repository. The skill owns the 0-to-1 bootstrap boundary: creating the root entry points, analyzing the repository to establish initial **work-item classification guidance** (creating `FISS/knowledge/project/work-classification.md` only for established repositories with several distinct work classes), discovering existing task and state mechanisms, selecting and initializing the handoff representation, documenting the chosen handoff mechanism and Principle 6 continuity workflow, configuring agent entry points without duplicating space content, and verifying the initial baseline with `fiss-lint`.

Use this skill when:
- The repository does not yet have a FISS intellectual space (`FISS/` directory, `FISS/INDEX.md`, or `FISS/BOOTSTRAP.md` is absent).
- A partial or non-conforming root exists and must be bootstrapped into a conforming FISS foundation.

Once the initial space is verified and synchronized, subsequent Day 2 operations belong exclusively to `fiss-maintain`: managing work items and handoff transitions (`synchronized` ↔ `pending`, `pending` → `unresolved` → `pending`/`synchronized`), capturing or explicitly classifying FISS-relevant outcomes, updating navigation, and resolving operational artifact paths **outside `FISS/`**. Read-only structural and semantic auditing belongs to `fiss-validate`. Deterministic mechanical validation belongs to `fiss-lint`.

## Non-negotiable Invariants

1. **Root Scaffolding & Link Invariant:**
   - `FISS/INDEX.md` and `FISS/BOOTSTRAP.md` are REQUIRED.
   - `FISS/BOOTSTRAP.md` is content, not an index; it MUST provide the minimum project context required for initial orientation (purpose, scope, core constraints/definitions) and direct readers to `FISS/INDEX.md` for situational navigation — even when work-item classification or handoff rules reside in `FISS/knowledge/project/`.
   - `FISS/INDEX.md` MUST link to `BOOTSTRAP.md` in the strict two-line format with the exact, non-localized English marker `Read when:` (MUST NOT be translated or overridden), requiring it before project work begins.
   - Every local link in an index MUST target an existing `.md` file or the `INDEX.md` of a composite area, and MUST NOT target a bare directory.
   - External HTTP(S) links in index navigation lists MUST also follow the strict two-line format with `Read when:`.

2. **Minimalist Bootstrap ("Start Small") Invariant:**
   - Create only the minimum necessary files. Optional areas (`knowledge/`, `state/`, `overrides/`, `human/`) and custom areas are created **only** when immediately needed.
   - The minimal two-file structure (`FISS/INDEX.md` + `FISS/BOOTSTRAP.md`) conforms to FISS provided that the chosen external or existing canonical handoff mechanism is documented in `FISS/BOOTSTRAP.md`.

3. **Partitioning, Containers & Asset Invariant:**
   - `FISS/knowledge/` is a container: only `subject/` (or `subject.md`) and/or `project/` (or `project.md`). No loose files directly in `FISS/knowledge/`.
   - `FISS/human/` is a container: only `knowledge/` (or `knowledge.md`) and/or `hmm/` (or `hmm.md`). No loose files directly in `FISS/human/`. Every material in `FISS/human/hmm/` MUST contain the exact English marker `Derived from:` as a dedicated line or block followed by Markdown links to all material sources.
   - `subject/`, `project/`, `knowledge/`, `hmm/`, and their nested subdirectories MAY function either as composite areas with `INDEX.md` or as containers without their own `INDEX.md`, provided all their child files and areas are directly reachable from an enclosing index.
   - `FISS/state/`: individual state documents (such as `fiss-handoff.md`) MAY reside directly in `FISS/state/`. Registries of state items (ADRs, risks, open questions) MUST NOT be scattered as loose files in `FISS/state/` — each registry is structured as a composite area with `INDEX.md` or as a single consolidated file.
   - Custom areas MAY be created inside `FISS/` when needed and follow all standard structural and navigation rules.
   - Non-Markdown assets (for example, `.svg` or `.png` diagrams) MUST be referenced in index navigation through a wrapper `.md` document that embeds or links to the asset — and contains `Derived from:` **when the asset is derived** (for example, in `FISS/human/hmm/`). Do NOT require `Derived from:` for canonical assets.

4. **Canonical Source & Operational Artifact Boundary Invariant:**
   - The handoff file (if a separate file such as `FISS/state/fiss-handoff.md` is used) is a **state artifact of the intellectual space itself**, NOT an operational task artifact, and MUST be reachable through `FISS/INDEX.md`.
   - Operational artifacts created during task execution are **not part** of the intellectual space and **MUST NOT** reside inside `FISS/`.
   - If the project uses an external issue tracker (GitHub Issues, Taiga, Jira, Linear, etc.), reference its canonical identifier rather than creating a duplicate registry inside `FISS/`.

5. **Handoff Protocol & Principle 6 Continuity Invariant:**
   - The choice and description of the handoff mechanism MUST be stored in `FISS/BOOTSTRAP.md` (or in project rules under `FISS/knowledge/project/`, if used) and **MUST NOT** be stored in `FISS/INDEX.md`.
   - Explicitly document that FISS **does not require** VCS, git hooks, CI/CD, a task tracker, or a dedicated handoff file, and **does not manage** parallel work (concurrency, branching, or worktrees).
   - Documented handoff semantics MUST conform to FISS v1.0.0:
     - Distinguish **work items** (bounded units of work capable of producing FISS-relevant outcomes — changing knowledge, rules, decisions, or project state, or revealing new useful context such as an open question, risk, or ADR) from purely read-only or operational requests. Purely read-only or operational requests without FISS-relevant outcomes do not alter an already `synchronized` state; if such a request unexpectedly reveals useful context, that context MUST be recorded (or formalized as a work item) before completion.
     - Support three states: `synchronized`, `pending`, and `unresolved`.
     - Starting a new independent work item from `synchronized` records the work item identifier and sets the state to `pending` before substantive work begins (continuing the work item already identified in handoff is NOT a new independent work item).
     - When a work item ends, all FISS-relevant outcomes MUST either be **captured in canonical sources (`Captured`)** or **explicitly classified as not requiring persistence (`No persistence`)**.
     - **Exiting `pending` with no changes:** if a work item transitioned handoff to `pending` and produced no FISS-relevant outcomes, once that outcome is explicitly classified as not requiring FISS changes and no other blockers remain, the state MUST transition back to `synchronized`.
     - **`unresolved` state:** if synchronization is blocked by a conflict, ambiguity, or missing decision, the state transitions to `unresolved` (blocking start of another independent work item). After clearing the blocker via a project resolution rule or human decision, the state transitions to `pending` (if the current work continues) or `synchronized` (if synchronization is complete).
     - Agents MUST NOT infer `synchronized` from task completion, risk level, or confidence alone.
   - If the project does not specify a custom continuity workflow, `fiss-init` MUST autonomously document the default workflow (3-phase handoff gate — with Git commits when the repository uses Git, and without requiring Git in non-VCS projects — plus the 7-point context refresh checklist and default human confirmation before Phase 3) and explicitly notify the user in the final report.

6. **Overrides Boundary Invariant:**
   - `FISS/overrides/` is optional and MUST contain **only** overrides of external mechanisms (agent skills, tools, orchestrators). Standalone project rules belong in `FISS/BOOTSTRAP.md` or `FISS/knowledge/project/`.
   - If `FISS/overrides/` is used, it MUST be a composite area with the single entry point `FISS/overrides/INDEX.md`, linked from `FISS/INDEX.md` with a `Read when:` condition covering external mechanisms/skills.
   - Paths, index entries, and `Read when:` conditions inside `FISS/overrides/` MAY explicitly name the overridden skill or mechanism (grouping by subject is preferred when a rule applies across multiple mechanisms).

7. **Agent Entry Integration Invariant:**
   - If a root agent instruction file exists (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `QWEN.md`, or equivalent), configure it to direct agents to `FISS/INDEX.md` (and onward via `Read when:` to `FISS/BOOTSTRAP.md`) and it **MUST NOT duplicate intellectual space content**. If no such file exists and the project uses AI agents, create a concise `AGENTS.md`.

8. **Verification Invariant:**
   - Initialization is never complete without a fresh run of `fiss-lint --strict .` returning exit code `0` (zero errors, zero warnings).

---

## Establish

Before mutating files, inspect the repository environment:

1. **Verify Tooling Availability (`fiss-lint`):**
   - Run `command -v fiss-lint` (or check local project binaries `./bin/fiss-lint`, `~/.local/bin/fiss-lint`).
   - If missing, ask the user for **explicit confirmation** before installing `fiss-lint` using one of the three official methods:
     - Official install script (Linux/macOS): `curl -fsSL https://raw.githubusercontent.com/AndreyVorozhko/fiss-lint/main/scripts/install.sh | bash` (or the PowerShell installer on Windows).
     - Via Go 1.21+: `go install github.com/AndreyVorozhko/fiss-lint/cmd/fiss-lint@latest`.
     - Prebuilt binaries from GitHub Releases (`https://github.com/AndreyVorozhko/fiss-lint/releases`) placed in `PATH` (`chmod +x` on Unix).
   - If the user declines installation or installation is impossible, halt without mutating files, provide the official install commands above, and emit `Initialization: blocked` and `Evidence: fiss-lint unavailable (<reason>)`.

2. **Inspect Existing Repository State:**
   - If a `FISS/` directory already exists, run `fiss-lint --strict .` **and** verify whether the chosen handoff mechanism is semantically documented in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`), because `fiss-lint` does not verify that semantic requirement. Only when `FISS/INDEX.md` and `FISS/BOOTSTRAP.md` exist, `fiss-lint --strict .` returns exit code `0`, and the handoff mechanism is documented, halt (`Initialization: already_initialized`) and direct the operator to `fiss-maintain`.
   - If a partial or non-conforming `FISS/` exists, **preserve all existing content**; do not overwrite existing files wholesale. Plan only minimal, additive edits to fill missing conforming elements.
   - Inspect `README.md`, `CONTRIBUTING.md`, `docs/`, agent instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `QWEN.md`), and Git status (if Git is used).

---

## Initialization Procedure

Execute initialization in seven sequential steps. When completing a **partial or non-conforming `FISS/`**, merge missing conforming elements into existing files without overwriting existing project content.

### Step 1: Scaffold or Complete Root Files

1. Ensure `FISS/`, `FISS/INDEX.md`, and `FISS/BOOTSTRAP.md` exist (preserving any existing content).
2. In `FISS/INDEX.md`, include recommended links to **both** the primary specification website and the official GitHub mirror using strict two-line `Read when:` entries:
   ```markdown
   - [File-based Intellectual Space Standard (v1.0.0)](https://fiss.vorozhko.ru/v1.0.0/llms.txt)
     Read when: creating or modifying the intellectual space structure or verifying conformance.
   - [File-based Intellectual Space Standard (GitHub Mirror)](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)
     Read when: https://fiss.vorozhko.ru is unavailable.
   ```
3. Link to `BOOTSTRAP.md` in strict two-line format with `Read when:`:
   ```markdown
   - [Bootstrap Context](BOOTSTRAP.md)
     Read when: beginning work on the project or onboarding to the space.
   ```
4. Ensure `FISS/BOOTSTRAP.md` contains concise orientation content (not an index): project purpose, scope, key constraints/definitions, and an explicit note to consult `FISS/INDEX.md` for situational navigation.
5. Do **not** describe the handoff mechanism inside `FISS/INDEX.md`.

### Step 2: Analyze Project Work Patterns & Establish Work-Item Guidance

- **For small or greenfield repositories ("Start Small"):** place concise guidance distinguishing `work items` from read-only/operational requests directly in `FISS/BOOTSTRAP.md` (do not pre-create `FISS/knowledge/`).
- **For established repositories with several distinct work classes** (2–3 concrete examples per class): create `FISS/knowledge/project/work-classification.md` (either inside a composite area with `FISS/knowledge/project/INDEX.md`, or inside a container without its own `INDEX.md` when linked directly from `FISS/INDEX.md`).
- Local links in `FISS/INDEX.md` MUST target a `.md` file (for example, `knowledge/project/INDEX.md` or `knowledge/project/work-classification.md`), NOT a bare directory such as `knowledge/project/`.

### Step 3: Choose & Initialize Handoff Representation

The handoff file is a state artifact of the intellectual space itself, not an operational task artifact.

- **Option A (External or existing canonical mechanism):** if the project already uses an external mechanism (VCS/hooks/CI) or an existing canonical state mechanism, do not create a file in `FISS/state/`; document the mechanism in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`).
- **Option B (Recommended default — state file):** if `FISS/state/fiss-handoff.md` does not already exist, create it using the exact template (if it already exists, preserve its content and ensure it conforms):
  ```markdown
  # FISS Task Handoff

  work item: initial-space-setup
  fiss synchronization: synchronized

  ## Outcomes Summary
  - Captured: Root FISS space initialized (FISS/INDEX.md, FISS/BOOTSTRAP.md, FISS/state/fiss-handoff.md)
  - No persistence: None
  ```
  and link to it from `FISS/INDEX.md` (or `FISS/state/INDEX.md`):
  ```markdown
  - [Task Handoff](state/fiss-handoff.md)
    Read when: checking work-item continuity, handoff state, or synchronization status.
  ```
- **Operational artifacts note:** if the project uses task-execution operational artifacts (plans, drafts, reports), they MUST reside outside `FISS/`. Overrides for external tool default artifact paths belong in `FISS/overrides/artifacts.md` via `FISS/overrides/INDEX.md`.

### Step 4: Document Handoff Mechanism & Principle 6 Continuity Workflow

Store this documentation in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`), **never** in `FISS/INDEX.md`:

1. Document the normative FISS v1.0.0 transition semantics: `synchronized`, `pending`, `unresolved`, returning from `pending` to `synchronized` when a work item produces no FISS-relevant outcomes (after explicit classification and with no other blockers), clearing `unresolved` via a project resolution rule or human decision, and the prohibition against inferring `synchronized` from task completion, risk level, or confidence alone.
2. If no custom workflow exists, document the default 3-phase handoff gate (using Git commits in Git repositories; recording state without Git in non-VCS projects) and the 7-point context refresh checklist:
   - **Phase 1 (Lock):** record the work item and transition handoff to `pending` before substantive work (committing in Git repositories).
   - **Phase 2 (Prepare):** audit context across 7 dimensions (subject knowledge, project knowledge, ADRs, risks, open questions, subject terminology, project terminology), verify with `fiss-lint --strict .`, stage classified outcomes (`Captured` or `No persistence`), and keep `pending` (committing prepared state in Git repositories).
   - **Phase 3 (Release):** after explicit human confirmation/acceptance (or configured policy), transition handoff to `synchronized` (committing in Git repositories).
3. **Gate Authorization Policy:** default is human confirmation required before Phase 3. If the project adopts autonomous release as a **project rule**, document it in `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`). If overriding the default behavior of the external skill `fiss-maintain`, place the override in `FISS/overrides/skills/fiss-maintain.md`, register it in `FISS/overrides/INDEX.md`, and link `FISS/INDEX.md` to `overrides/INDEX.md`.

### Step 5: Configure Agent & Human Entry Points

1. Inspect and update any existing `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, or `QWEN.md` (or create `AGENTS.md` if none exists and the project uses AI agents) without duplicating space content:
   ```markdown
   This project maintains an intellectual space under the [File-based Intellectual Space Standard (FISS v1.0.0)](https://fiss.vorozhko.ru) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss)).

   Before beginning any task, agents MUST read [FISS/INDEX.md](FISS/INDEX.md) and follow its `Read when:` conditions (starting with [FISS/BOOTSTRAP.md](FISS/BOOTSTRAP.md)).
   ```
2. Optionally recommend adding a short link to `FISS/INDEX.md` in `README.md` for human readers (without duplicating space content).

### Step 6: Verify Mechanical Conformance

Run `fiss-lint --strict .` and fix any issues until exit code is `0` (zero errors, zero warnings).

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
