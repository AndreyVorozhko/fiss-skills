# Examples

> **File status:** illustrative examples; adds no mandatory rules beyond SKILL.md.

## Example 1: Greenfield Initialization (Default State File & Human Confirmation Gate)

In a new project without any existing intellectual space:

1. **Invoke `fiss-init`.**
2. **Resulting File Structure:**
   ```text
   .
   ├── AGENTS.md
   └── FISS/
       ├── INDEX.md
       ├── BOOTSTRAP.md
       └── state/
           └── fiss-handoff.md
   ```
3. **`FISS/INDEX.md`:**
   ```markdown
   # Intellectual Space Index

   Entry point for navigating the project's intellectual space.

   - [File-based Intellectual Space Standard (v1.0.0)](https://fiss.vorozhko.ru/v1.0.0/llms.txt)
     Read when: creating or modifying the intellectual space structure or verifying conformance.
   - [File-based Intellectual Space Standard (GitHub Mirror)](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)
     Read when: https://fiss.vorozhko.ru is unavailable.
   - [Bootstrap Context](BOOTSTRAP.md)
     Read when: beginning work on the project or onboarding to the space.
   - [Task Handoff](state/fiss-handoff.md)
     Read when: checking work-item continuity, handoff state, or synchronization status.
   ```
4. **`FISS/BOOTSTRAP.md`:**
   ```markdown
   # Bootstrap Context

   ## Project Scope
   Backend service for customer notifications.

   ## Navigation & Boundaries
   Consult `FISS/INDEX.md` for situational routing. Operational artifacts created during task execution (plans, drafts, temporary reports) are NOT part of the intellectual space and MUST NOT be stored inside `FISS/`.

   ## Work-Item Guidance
   - **Work items:** bounded units of work capable of producing FISS-relevant outcomes (changing knowledge, rules, decisions, or project state, or uncovering a risk, open question, or ADR).
   - **Read-only / operational requests:** requests that neither create nor change useful context do not alter an already `synchronized` state. If such a request unexpectedly reveals useful context, capture it (or formalize it as a work item) before completion.

   ## Handoff Mechanism & Principle 6 Continuity Protocol
   Handoff state is stored in `FISS/state/fiss-handoff.md`. FISS does not manage parallel work (concurrency, branching, or worktrees) and does not require VCS, hooks, CI/CD, or a task tracker.

   Default three-phase handoff gate (using Git commits in this Git repository):
   1. **Phase 1 (Lock):** Before starting a new independent work item from `synchronized`, record the work item and set `fiss synchronization: pending` (commit: `chore(handoff): close transition gate (pending)`).
   2. **Phase 2 (Prepare):** Audit context across the 7-point checklist below, verify with `fiss-lint --strict .`, classify outcomes strictly as `Captured` or `No persistence`, and retain `pending` (commit: `chore(handoff): prepare context refresh and outcomes (pending confirmation)`).
   3. **Phase 3 (Release):** Upon explicit human confirmation/acceptance, transition handoff to `synchronized` (commit: `chore(handoff): open transition gate (synchronized)`).

   ### 7-Point Context Refresh Checklist
   1. Subject knowledge (domain rules, facts, constraints)
   2. Project knowledge (architecture, conventions, tooling)
   3. ADRs (architectural decisions and trade-offs)
   4. Risks (failure modes, impacts, mitigations)
   5. Open questions (unresolved uncertainties)
   6. Subject terminology (domain glossary entries)
   7. Project terminology (code and architecture glossary entries)

   - If a work item transitioned handoff to `pending` and produced no FISS-relevant outcomes, once explicitly classified as `No persistence` and with no other blockers, transition back to `synchronized`.
   - If a conflict, ambiguity, or missing decision blocks synchronization, set `unresolved` (blocks starting another independent work item). After resolving via a project rule or human decision, transition to `pending` (if continuing the current work item) or `synchronized` (if synchronization is complete).
   - Never infer `synchronized` from task completion, risk level, or confidence alone.
   ```
5. **`FISS/state/fiss-handoff.md`:**
   ```markdown
   # FISS Task Handoff

   work item: initial-space-setup
   fiss synchronization: synchronized

   ## Outcomes Summary
   - Captured: Root FISS space initialized (FISS/INDEX.md, FISS/BOOTSTRAP.md, FISS/state/fiss-handoff.md)
   - No persistence: None
   ```
6. **Report Output:**
   ```text
   Initialization: initialized
   FISS conformance: verified (fiss-lint --strict: clean)
   Handoff representation: FISS/state/fiss-handoff.md
   Handoff documentation: FISS/BOOTSTRAP.md
   Work-item classification: FISS/BOOTSTRAP.md
   Principle 6 continuity mechanism: established (FISS/BOOTSTRAP.md)
   Gate release policy: human confirmation required (default)
   Evidence: fiss-lint --strict . (exit code 0: clean)
   Affected paths:
   - FISS/INDEX.md
   - FISS/BOOTSTRAP.md
   - FISS/state/fiss-handoff.md
   - AGENTS.md
   Notice: Default Principle 6 continuity workflow (3-phase handoff gate and 7-point context refresh checklist) established in FISS/BOOTSTRAP.md.
   ```

---

## Example 2: Minimal Two-File Initialization (External Handoff Mechanism)

When a small project already tracks handoff continuity externally (for example, through a CI/PR check) and needs no `FISS/state/` directory:

1. **Resulting File Structure:**
   ```text
   .
   ├── AGENTS.md
   └── FISS/
       ├── INDEX.md
       └── BOOTSTRAP.md
   ```
2. **`FISS/INDEX.md`:** contains only the standard reference links and the navigation link to `BOOTSTRAP.md` (no handoff description inside `INDEX.md`):
   ```markdown
   # Intellectual Space Index

   - [File-based Intellectual Space Standard (v1.0.0)](https://fiss.vorozhko.ru/v1.0.0/llms.txt)
     Read when: creating or modifying the intellectual space structure or verifying conformance.
   - [File-based Intellectual Space Standard (GitHub Mirror)](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt)
     Read when: https://fiss.vorozhko.ru is unavailable.
   - [Bootstrap Context](BOOTSTRAP.md)
     Read when: beginning work on the project or onboarding to the space.
   ```
3. **`FISS/BOOTSTRAP.md`:** describes the project scope, concise work-item guidance, and the external handoff mechanism (for example, how CI/PR checks enforce continuity).

---

## Example 3: Overriding `fiss-maintain` Gate Policy via `FISS/overrides/`

When initializing a project that explicitly overrides the default human-confirmation gate behavior of the external skill `fiss-maintain`:

1. **Scaffold root structure and handoff state.**
2. **Create `FISS/overrides/skills/fiss-maintain.md`:**
   ```markdown
   # fiss-maintain Autonomous Gate Release

   ## Applicability
   Applies when closing work items or transitioning handoff state with the `fiss-maintain` skill.

   ## Rule
   `fiss-maintain` MAY transition `fiss synchronization` from `pending` to `synchronized` autonomously only when:
   - all FISS-relevant outcomes are either `Captured` in canonical sources or explicitly classified as `No persistence`;
   - no `unresolved` blockers remain;
   - `fiss-lint --strict .` returns exit code `0`.
   ```
3. **Register in `FISS/overrides/INDEX.md`:**
   ```markdown
   # Project Overrides Index

   - [fiss-maintain Autonomous Gate Release](skills/fiss-maintain.md)
     Read when: closing work items or transitioning handoff state with the fiss-maintain skill.
   ```
4. **Link `FISS/INDEX.md` strictly to `overrides/INDEX.md` (NOT directly to `overrides/skills/fiss-maintain.md`):**
   ```markdown
   - [Project Overrides](overrides/INDEX.md)
     Read when: before using any external mechanism or agent skill (including fiss-maintain).
   ```
5. **Report Output:**
   ```text
   Initialization: initialized
   FISS conformance: verified (fiss-lint --strict: clean)
   Handoff representation: FISS/state/fiss-handoff.md
   Handoff documentation: FISS/BOOTSTRAP.md
   Work-item classification: FISS/BOOTSTRAP.md
   Principle 6 continuity mechanism: established (FISS/BOOTSTRAP.md)
   Gate release policy: autonomous (FISS/overrides/skills/fiss-maintain.md)
   Evidence: fiss-lint --strict . (exit code 0: clean)
   Affected paths:
   - FISS/INDEX.md
   - FISS/BOOTSTRAP.md
   - FISS/state/fiss-handoff.md
   - FISS/overrides/INDEX.md
   - FISS/overrides/skills/fiss-maintain.md
   - AGENTS.md
   Notice: Default Principle 6 continuity workflow established in FISS/BOOTSTRAP.md; autonomous gate release override configured for fiss-maintain.
   ```

---

## Example 4: Repository with External Issue Tracker (e.g., Taiga / GitHub Issues)

When initializing a project already tracked in an external issue tracker:

1. **`FISS/state/fiss-handoff.md` links to the canonical external work item:**
   ```markdown
   # FISS Task Handoff

   work item: https://taiga.example.com/project/myproject/us/42
   fiss synchronization: synchronized

   ## Outcomes Summary
   - Captured: Root FISS space initialized (FISS/INDEX.md, FISS/BOOTSTRAP.md, FISS/state/fiss-handoff.md)
   - No persistence: Routine repository bootstrap
   ```
2. FISS does NOT create a competing issue list or duplicate backlog in `state/`. It maintains only the bridge to the active canonical work item.
