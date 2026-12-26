---
name: fiss-maintain
description: Maintains operational continuity and structural integrity of an existing FISS v1.0.0 intellectual space across Day 2 work. Use when a repository already has a conforming FISS space (FISS/INDEX.md and FISS/BOOTSTRAP.md) and work items, handoff state, navigation, structural evolution, or operational artifact boundaries must be maintained. Unlike fiss-init (0-to-1 setup), fiss-validate (read-only conformance audits), and fiss-review (read-only substantive audits), this skill mutates FISS files and executes handoff transitions.
---

# FISS Maintain

## Responsibility

Operates strictly on an **existing FISS v1.0.0 space**. If `FISS/INDEX.md` or `FISS/BOOTSTRAP.md` is absent, halt without mutating files and direct the caller to `fiss-init`.

- **Day 2 scope:** classify **work items** vs. read-only/operational requests; manage handoff transitions (`synchronized` ↔ `pending`, `pending` → `unresolved` → `pending`/`synchronized`); integrate (`Captured`) or explicitly classify (`No persistence`) FISS-relevant outcomes; maintain navigation and reachability; run preservation-first migrations (`Expand -> Migrate -> Contract`); resolve operational artifact paths strictly **outside `FISS/`**.
- **Boundaries:** specialized skills (e.g., `adr-maintain`) own domain semantics while `fiss-maintain` owns canonical FISS integration and navigation; `fiss-init` owns 0-to-1 setup; `fiss-lint` owns mechanical checks (`FISS-R001`–`FISS-R018`); `fiss-validate` owns read-only conformance audits; `fiss-review` owns read-only substantive audits.

## Non-negotiable Invariants

1. **Existing Space & Baseline:** Read project instructions, `FISS/INDEX.md`, `FISS/BOOTSTRAP.md`, and `FISS/overrides/INDEX.md` (when present; open only applicable overrides) before mutating files. Halt to `fiss-init` if root files are missing. Preserve unrelated user changes.

2. **Structure, Containers, Custom Areas & Assets:**
   - Every navigation entry in any `INDEX.md` MUST use the strict two-line format (`- [Title](target)` + `Read when: <non-empty condition>`) with the exact non-localized English marker `Read when:`; `FISS/INDEX.md` MUST link to `BOOTSTRAP.md` requiring it before work, and `BOOTSTRAP.md` is content, not an index.
   - Every used area is reachable from `FISS/INDEX.md`; composite areas have `INDEX.md`. Indexes navigate only (no primary content). Local links target existing `.md` files or `INDEX.md` (never bare directories); external HTTP(S) links use the same two-line `Read when:` format.
   - `FISS/knowledge/` holds only `subject/` (`subject.md`) and/or `project/` (`project.md`); `FISS/human/` holds only `knowledge/` (`knowledge.md`) and/or `hmm/` (`hmm.md`). No loose files directly in either container.
   - `subject/`, `project/`, `knowledge/`, `hmm/`, and subdirectories MAY be composite areas (`INDEX.md`) or containers without `INDEX.md` if all children are reachable from an enclosing index.
   - `FISS/state/` allows standalone state docs (e.g., `fiss-handoff.md`), while registries (ADRs, risks, open questions) MUST be composite areas or single consolidated files.
   - Custom areas follow all standard rules. Non-Markdown assets (`.svg`, `.png`) use wrapper `.md` files (with `Derived from:` when derived).

3. **Canonicality & Derivation:** One canonical source per unit of knowledge; never maintain duplicates or competing registries without an explicit `source rule`. Every derived file (summaries, diagrams, projections, and all content files in `FISS/human/hmm/` or `hmm.md`, excluding `INDEX.md`) MUST include the exact non-localized marker `Derived from:` as a dedicated line or block followed by Markdown links to all material sources (local links MUST resolve relative to the derived file's directory; external links are permitted). On conflict without a `source rule`, halt, emit `CONFLICT DETECTED`, and set `unresolved`.

4. **Handoff vs. Operational Artifacts:** Handoff files (e.g., `FISS/state/fiss-handoff.md`) are **FISS state artifacts**, reachable from `FISS/INDEX.md`, resolved via project handoff docs (`FISS/BOOTSTRAP.md`, `FISS/knowledge/project/`, or `FISS/overrides/`), never from a task-artifact directory. Operational artifacts (plans, drafts, temporary reports) are NOT part of FISS and MUST reside **outside `FISS/`**, resolved by: (1) explicit full path, (2) shared task-artifact directory (e.g., `<task-artifacts-dir>/`) + default filename, (3) mechanism default filename.

5. **Overrides & Governance:** Optional `FISS/overrides/` holds **only** overrides of external mechanisms, routed solely through `FISS/overrides/INDEX.md` (paths and `Read when:` MAY name the skill/mechanism, e.g., `FISS/overrides/skills/fiss-maintain.md`; group shared rules by subject). Standalone project rules belong in `FISS/BOOTSTRAP.md` or `FISS/knowledge/project/`. Never alter policy, authority, autonomy, approval, or required checks in `FISS/overrides/` without human approval.

6. **Normative Handoff Protocol (VCS- & Tracker-Agnostic):** Does not require VCS, hooks, CI/CD, or a tracker, and does not manage parallel work. Only `Captured` and `No persistence` are valid final outcome classes (no third class). Consult/update the project's work-classification location (`BOOTSTRAP.md` or `work-classification.md`; extract the latter only when concise guidance outgrows `BOOTSTRAP.md`). Transition rules: `synchronized` → `pending` (record `work item` before substantive work; read-only/operational requests leave `synchronized` unchanged unless uncovering useful context); from `pending`, continue only the already-identified work item (do not treat continuation as a new independent work item and do not start another independent work item while `pending`); if handoff state or work item identity cannot be determined, halt without mutating and resolve the ambiguity; `pending` → `synchronized` on no FISS-relevant outcomes only after explicit `No persistence`, no blockers, and compliance with the gate release policy; blocker → `unresolved` (blocks other independent work) → `pending` or `synchronized` after rule/human resolution. Never infer `synchronized` from task completion, low risk, or confidence.

7. **Preservation-First & Migration:** Preserve knowledge, historical meaning, links, read conditions, canonicality, applicability, relationships, and reachability. The initiator migrates consumers (`Expand -> Migrate -> Contract`). Use supersede/deprecate instead of rewriting historical decisions.

8. **Verification & Side-Effect Safety:** Mechanical checks run via `fiss-lint --strict .` (`FISS-R001`–`FISS-R018`); require fresh exit code `0` before reporting `synchronized`. Never install `fiss-lint` without explicit user confirmation. Never run `git add` or `git commit` autonomously — leave edits in the working tree (if explicitly instructed to commit in-session, stage only exact task-affected paths, never an entire directory).

---

## Establish

1. **Root, Baseline & Handoff Discovery:** Verify `FISS/INDEX.md` and `FISS/BOOTSTRAP.md` (if absent, halt with `Maintenance: blocked`, `Evidence: FISS root missing`, `Notice`: invoke `fiss-init`). Read root files, `FISS/overrides/INDEX.md` (applicable entries only), handoff documentation, work-classification guidance, and needed index branches. Record read-only baseline (status/diff, unrelated user edits). Resolve the project's handoff mechanism (documented external/existing mechanism, or file path defaulting to `FISS/state/fiss-handoff.md`; never create a duplicate handoff file) and operational artifact paths outside `FISS/`.

2. **Classify First, Then Verify Tooling (`fiss-lint` Confirmation Gate):** Run **Step 0** below before requiring `fiss-lint`. For purely read-only/operational requests with no new context, exit immediately with `Maintenance: operational_noop` (no `fiss-lint` required). For a **work item** (or an operational request uncovering useful context), probe `fiss-lint` (`command -v fiss-lint`, `~/.local/bin/fiss-lint`, `./bin/fiss-lint`, `~/go/bin/fiss-lint`, `%LOCALAPPDATA%\Programs\fiss-lint`). If missing, request **explicit user confirmation** before installing via:
   - Script (Linux/macOS): `curl -fsSL https://raw.githubusercontent.com/AndreyVorozhko/fiss-lint/main/scripts/install.sh | bash` (or Windows PowerShell installer).
   - Go 1.21+: `go install github.com/AndreyVorozhko/fiss-lint/cmd/fiss-lint@latest`.
   - Binary: GitHub Releases (`https://github.com/AndreyVorozhko/fiss-lint/releases`) in `PATH` (`chmod +x` on Unix).
   If declined or impossible, halt without mutating files, print the manual install commands, and report `Maintenance: blocked` (`Evidence: fiss-lint unavailable (<reason>)`).

---

## Work Classification & Handoff Protocol

### Step 0: Classify Request

- Purely read-only/operational request (no FISS-relevant outcomes, no unexpected context) → keep `synchronized` unchanged, skip audit/gate, report `Maintenance: operational_noop`.
- Read-only/operational request uncovering useful context (open question, risk, rule mismatch) → capture or treat as a work item before completion.
- Work item → follow the project workflow, or the default three-phase gate below.

### Handoff Record Schema

```markdown
# FISS Task Handoff

work item: <canonical work item reference>
fiss synchronization: pending | synchronized | unresolved

## Outcomes Summary
- Captured: <canonical paths updated or None>
- No persistence: <explicit rationale or None>
```

### State Transitions

```text
synchronized -> Phase 1 Lock (work item + pending) -> implementation
pending      -> continue only the identified work item (never start another independent work item)
  -> Phase 2 Prepare (7-point audit, Captured / No persistence, fiss-lint clean;
                      applies equally when all outcomes are explicit No persistence)
  -> [Policy check] DEFAULT: halt as pending (await human) -> [accepted] -> Phase 3 Release (synchronized)
                    EXPLICIT AUTONOMOUS RULE / OVERRIDE ---------------> Phase 3 Release (synchronized)
  -> [Blocker]      unresolved (blocks other independent work) -> [resolved] -> pending | synchronized
undetermined state/identity -> halt (Maintenance: blocked) until resolved
```

### Default Three-Phase Gate (Working-Tree-Only)

- **Phase 1: Lock** — From `synchronized`, record `work item` and `pending` before substantive work. From `pending`, continue only the already-identified work item (do not treat continuation as a new task or start a different independent work item). From `unresolved`, block other independent work until resolved. If state or work item identity cannot be determined, halt with `Maintenance: blocked`. Leave edits in the working tree (no `git add`/`git commit`; suggest commit command in `Notice` if project uses Git gates).
- **Phase 2: Prepare** — Run the **7-point context refresh audit**: (1) Subject knowledge, (2) Project knowledge, (3) ADRs, (4) Risks, (5) Open questions, (6) Subject terminology, (7) Project terminology. Integrate outcomes into canonical sources, check dependent `Derived from:` docs, run `fiss-lint --strict .` (exit `0`), update `Outcomes Summary`. Evaluate policy:
  - **Default (Human Confirmation):** keep `pending`, show Human Review Surface, halt (`Maintenance: pending_confirmation`).
  - **Explicit Autonomous Exception:** only via explicit project rule (`BOOTSTRAP.md` / `knowledge/project/`) or override (`FISS/overrides/skills/fiss-maintain.md` via `FISS/overrides/INDEX.md`), proceed directly to Phase 3.
- **Phase 3: Release** — After explicit human confirmation (or autonomous exception), set `synchronized` in the working tree (no autonomous `git add`/`git commit`).

---

## Outcome Classification & Structural Maintenance

| Final Class | Rule |
|---|---|
| **`Captured`** | Integrated into a canonical FISS source and navigation (`knowledge/{subject,project}`, `human/{knowledge,hmm}`, `state/`, custom areas, wrapper `.md`). Specialized-skill authoring (e.g., `adr-maintain`) runs in Phase 2 and becomes `Captured` only **after** integration into FISS (else remain `pending`/`unresolved`). |
| **`No persistence`** | Explicit verifiable rationale in report and `Outcomes Summary` proving no durable impact (including `pending` work items with no outcomes). Escalate (`unresolved`) if a domain decision is required. |

- Separate **evidence → decision → mutation**. Check canonical ownership, derived docs (`Derived from:`), and `source rule` (`CONFLICT DETECTED` → `unresolved`; never decide by timestamp).
- Structural changes require a `Preservation-First Record` (`Preserve` / `Change` / `Acceptable loss`).
- Single-file to composite migration: **Expand** (new dir + `INDEX.md`, keep old) → **Migrate** (extract, repoint all incoming links) → **Contract** (remove/archive old after fresh verification).
- Mechanical navigation repairs may be autonomous; policy/authority/approval changes require human approval.
- Batch/destructive migrations require a work packet: `Objective`, `Scope`, `Changes`, `Invariants`, `Preconditions`, `Validation`, `Stop conditions`, `Recovery`. Validate the packet before execution and obtain explicit user confirmation for irreversible/destructive steps.

---

## Verify and Report

1. Run `fiss-lint --strict .` (exit `0` across `FISS-R001`–`FISS-R018`).
2. Confirm updated artifacts are integrated, outcomes classified (`Captured` / `No persistence`), and derived docs reviewed. Recommend/invoke `fiss-validate` (conformance) or `fiss-review` (substantive audit) after major migrations.

### Reporting Contract

```text
Maintenance: synchronized | pending_confirmation | unresolved | operational_noop | blocked
Work classification: work_item | operational | n/a
FISS synchronization: synchronized | pending | unresolved | unchanged | n/a
FISS conformance: verified (fiss-lint --strict: clean) | failed (<summary>) | not_verified (<reason>) | n/a
FISS change: applied | not_required | blocked | none
Gate release policy: human confirmation required (default) | autonomous (<project rule or override path>) | n/a
Evidence: <fiss-lint --strict . (exit code 0: clean) | fiss-lint unavailable (<reason>) | FISS root missing | operational no-op | conflict/blocker or lint failure details>
Affected paths:
- <exact paths created or modified, or none>
Notice: <Human Review Surface / next step / suggested commit command / blocker details / none>
```

---

## Additional Materials

- **`DESIGN.md`** — Read when revising skill architecture or conceptual model; skip during routine maintenance.
- **`EXAMPLES.md`** — Read for ambiguous classification, autonomous overrides, migrations, conflicts, specialized-skill integration, or verification repairs; skip for unambiguous local edits.
- **`META.md`** — Do not read during runtime execution; maintainer record for provenance, validation status, and `Field Trial Markers`.
