# Examples

> **File status:** Illustrative diagnostic examples. Adds no normative requirements beyond `SKILL.md`.

## 0. `fiss-lint` v1.0.0 Output and Mapping

`fiss-validate` invokes `fiss-lint --format json .` (after confirming availability or obtaining explicit user confirmation before installing):

```json
{
  "issues": [
    {
      "rule_id": "FISS-R006",
      "severity": "ERROR",
      "file": "FISS/knowledge/INDEX.md",
      "line": 15,
      "message": "Index link 'project/architecture.md' does not resolve to an existing file"
    },
    {
      "rule_id": "FISS-R008",
      "severity": "ERROR",
      "file": "FISS/knowledge/security/INDEX.md",
      "line": 1,
      "message": "Composite area 'FISS/knowledge/security/' is unreachable from FISS/INDEX.md"
    },
    {
      "rule_id": "FISS-R017",
      "severity": "WARNING",
      "file": "FISS/knowledge/project/large-notes.md",
      "line": 1,
      "message": "Markdown file exceeds recommended 32 KiB size limit"
    }
  ],
  "summary": {
    "version": "1.0.0",
    "errors": 2,
    "warnings": 1,
    "total": 3
  }
}
```

Mapping: `ERROR` -> `Determination: FAILED, Severity: ERROR`; `WARNING` (`FISS-R011`, `FISS-R017`) -> `Determination: ADVISORY, Severity: WARNING` (does not fail FISS conformance unless `--strict` is requested).

---

## 1. Concrete Diagnostic Findings

### `FISS-R002`: Missing Mandatory Root Bootstrap

```markdown
### [FINDING-01] FISS-R002: Missing Root Bootstrap Document
- **Origin**: Mechanical (fiss-lint)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Continuous
- **Location**: `FISS/INDEX.md:12`
- **Quote**: `[Getting Started](start.md)`
- **Evidence**: `FISS/BOOTSTRAP.md` does not exist on disk.
- **Rule**: FISS v1.0.0 requires both `FISS/INDEX.md` and `FISS/BOOTSTRAP.md`.
- **Remedy Hint**: Invoke `fiss-init` (or `fiss-maintain`) to create `FISS/BOOTSTRAP.md` and link it from `FISS/INDEX.md` with `Read when:` requiring it before work.
```

### `FISS-R005`: Missing `Read when:` Marker

```markdown
### [FINDING-02] FISS-R005: Missing Read Condition Marker
- **Origin**: Mechanical (fiss-lint)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Context-aware
- **Location**: `FISS/knowledge/INDEX.md:18`
- **Quote**: `- [Database Schema](database.md)`
- **Evidence**: Navigation entry lacks the required two-line indented `Read when:` line.
- **Rule**: Every entry in any `INDEX.md` MUST use `- [Title](target)` followed by indented `Read when: <non-empty condition>`.
- **Remedy Hint**: Add `  Read when: modifying persistence models or running migrations.` immediately below the link.
```

### `FISS-R006`: Broken Local Link

```markdown
### [FINDING-03] FISS-R006: Unresolvable Index Link
- **Origin**: Mechanical (fiss-lint)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Continuous
- **Location**: `FISS/knowledge/INDEX.md:15`
- **Quote**: `- [System Architecture](project/architecture.md)`
- **Evidence**: Target `FISS/knowledge/project/architecture.md` does not exist.
- **Rule**: Local index links MUST resolve to an existing `.md` file or `INDEX.md` (no bare directories).
- **Remedy Hint**: Fix the target path or place the intended document via `fiss-maintain`.
```

### `FISS-R008`: Unreachable Used Area

```markdown
### [FINDING-04] FISS-R008: Unreachable Composite Area
- **Origin**: Mechanical (fiss-lint)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Continuous
- **Location**: `FISS/knowledge/security/INDEX.md:1`
- **Quote**: `# Security`
- **Evidence**: Composite area `FISS/knowledge/security/` has zero inbound links from `FISS/INDEX.md`.
- **Rule**: Every used area MUST be reachable from `FISS/INDEX.md` through indexes.
- **Remedy Hint**: Link `security/INDEX.md` from `FISS/knowledge/INDEX.md` with a situational `Read when:` condition.
```

### `FISS-R016`: HMM Material Missing `Derived from:`

```markdown
### [FINDING-05] FISS-R016: HMM Material Missing Derivation Declaration
- **Origin**: Mechanical (fiss-lint)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Canonical
- **Location**: `FISS/human/hmm/architecture-summary.md:3`
- **Quote**: `# Architecture Overview for Stakeholders`
- **Evidence**: Content material in `FISS/human/hmm/` lacks the exact `Derived from:` marker and source links.
- **Rule**: Every content material in `FISS/human/hmm/` (excluding navigation-only `INDEX.md`) MUST declare `Derived from:` followed by Markdown links.
- **Remedy Hint**: Add `Derived from:` with relative links, e.g., `- [System Architecture](../../knowledge/project/architecture.md)`.
```

### `FISS-SEM-REACH-001`: Unindexed Standalone Markdown File

```markdown
### [FINDING-06] FISS-SEM-REACH-001: Unindexed Markdown File
- **Origin**: Semantic (fiss-validate)
- **Determination**: ADVISORY
- **Severity**: INFO
- **Principle**: Continuous
- **Location**: `FISS/knowledge/project/notes.md:1`
- **Quote**: `# Notes on Caching`
- **Evidence**: File resides in `FISS/` with no incoming index links; active-area status is unestablished.
- **Rule**: Diagnostic signal only until the file's status as an active used area is confirmed.
- **Remedy Hint**: Link from an enclosing index if active, or move outside `FISS/` if it is a temporary note.
```

### `FISS-SEM-READ-001`: Vague `Read when:` Condition

```markdown
### [FINDING-07] FISS-SEM-READ-001: Vague Read Condition
- **Origin**: Semantic (fiss-validate)
- **Determination**: ADVISORY
- **Severity**: WARNING
- **Principle**: Context-aware
- **Location**: `FISS/knowledge/INDEX.md:22`
- **Quote**: `  Read when: useful for developers.`
- **Evidence**: Condition lacks a situational trigger, role, or lifecycle phase.
- **Rule**: `Read when:` SHOULD specify concrete selection criteria.
- **Remedy Hint**: Replace with `  Read when: writing or refactoring TypeScript services.`
```

### `FISS-SEM-LEAK-001`: Index Content Leakage

```markdown
### [FINDING-08] FISS-SEM-LEAK-001: Procedural Script in Index
- **Origin**: Semantic (fiss-validate)
- **Determination**: ADVISORY
- **Severity**: WARNING
- **Principle**: Context-first
- **Location**: `FISS/knowledge/deployment/INDEX.md:34-95`
- **Quote**: `#!/usr/bin/env bash`
- **Evidence**: `INDEX.md` embeds a 60-line deployment script instead of linking to a child document.
- **Rule**: Indexes navigate and select context rather than store primary procedural content.
- **Remedy Hint**: Extract the procedure into `deploy-procedure.md` and link it from `INDEX.md`.
```

### `FISS-SEM-CLASS-001`: Transient State in Durable Knowledge

```markdown
### [FINDING-09] FISS-SEM-CLASS-001: Sprint State in Domain Knowledge
- **Origin**: Semantic (fiss-validate)
- **Determination**: ADVISORY
- **Severity**: WARNING
- **Principle**: Classified
- **Location**: `FISS/knowledge/subject/billing.md:88`
- **Quote**: `TODO: In Sprint 42 we temporarily disable PayPal due to outage.`
- **Evidence**: Transient operational status is embedded inside durable domain rules.
- **Rule**: Durable knowledge and current state SHOULD remain separated.
- **Remedy Hint**: Move transient status to an external tracker or `FISS/state/`.
```

### `FISS-SEM-OPART-001`: Operational Artifact Inside `FISS/`

```markdown
### [FINDING-10] FISS-SEM-OPART-001: Task Execution Plan Stored Inside FISS/
- **Origin**: Semantic (fiss-validate)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Classified
- **Location**: `FISS/state/sprint-42-plan.md:1`
- **Quote**: `# Sprint 42 Execution Plan and Draft Checklists`
- **Evidence**: Temporary task-execution plan resides inside `FISS/`. Unlike a dedicated handoff state file (e.g., `FISS/state/fiss-handoff.md`), execution plans and run logs are operational artifacts.
- **Rule**: Operational artifacts created during task execution MUST NOT be stored inside `FISS/`.
- **Remedy Hint**: Move execution plans, drafts, and run logs outside `FISS/` (keeping only intellectual space state artifacts like `FISS/state/fiss-handoff.md` inside `FISS/state/`).
```

### `FISS-SEM-CANON-002`: Competing Authoritative Sources

```markdown
### [FINDING-11] FISS-SEM-CANON-002: Unresolved Competing Sources
- **Origin**: Semantic (fiss-validate)
- **Determination**: UNRESOLVED
- **Severity**: WARNING
- **Principle**: Canonical
- **Location**: `FISS/state/adr/`
- **Quote**: `adr-004-auth.md` mandates JWT; `adr-012-session.md` mandates session cookies.
- **Evidence**: Conflicting decisions exist without a superseding link or `source rule`.
- **Rule**: Competing sources lacking a selection rule require an explicit project decision.
- **Remedy Hint**: Request a human decision defining whether ADR-012 supersedes ADR-004 or scoping each decision.
```

### `FISS-SEM-OVR-001`: Standalone Project Rule Placed in `FISS/overrides/`

```markdown
### [FINDING-12] FISS-SEM-OVR-001: Standalone Project Rule in Overrides
- **Origin**: Semantic (fiss-validate)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Composable
- **Location**: `FISS/overrides/coding-standards.md:1`
- **Quote**: `# Repository TypeScript Coding Standards`
- **Evidence**: File defines standalone repository rules without overriding any external skill, tool, or mechanism. *(Note: naming override files after specific skills/tools, e.g., `FISS/overrides/skills/fiss-maintain.md`, IS permitted (`MAY`) under FISS v1.0.0.)*
- **Rule**: `FISS/overrides/` holds only overrides of external mechanisms, routed via `FISS/overrides/INDEX.md`. Standalone project rules belong in `FISS/knowledge/project/` or `FISS/BOOTSTRAP.md`.
- **Remedy Hint**: Move `coding-standards.md` to `FISS/knowledge/project/` and link it from the appropriate index.
```

### `FISS-SEM-HANDOFF-001`: Handoff Mechanism Described in `FISS/INDEX.md`

```markdown
### [FINDING-13] FISS-SEM-HANDOFF-001: Handoff Mechanism Stored in Root Index
- **Origin**: Semantic (fiss-validate)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Continuous
- **Location**: `FISS/INDEX.md:28`
- **Quote**: `## Handoff Protocol: Update handoff state before starting tasks...`
- **Evidence**: The project documents its handoff mechanism inside `FISS/INDEX.md` instead of `FISS/BOOTSTRAP.md` or `FISS/knowledge/project/`.
- **Rule**: Handoff mechanism documentation MUST reside in `FISS/BOOTSTRAP.md` or `FISS/knowledge/project/`, never in `FISS/INDEX.md`.
- **Remedy Hint**: Move the handoff documentation into `FISS/BOOTSTRAP.md` (or `FISS/knowledge/project/`), keeping only navigation links inside `FISS/INDEX.md`.
```

### `FISS-SEM-HANDOFF-002`: Normative Handoff Semantics Breach

```markdown
### [FINDING-14] FISS-SEM-HANDOFF-002: Missing Pending Exit & Deprecated Outcome Label
- **Origin**: Semantic (fiss-validate)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Continuous
- **Location**: `FISS/BOOTSTRAP.md:42`
- **Quote**: `Valid outcomes: Captured, Hand-off-to-owner, No persistence; no exit from pending without file edits.`
- **Evidence**: Document permits a legacy third final outcome class and omits the required `pending -> synchronized` return for work items with no FISS-relevant outcomes (after explicit `No persistence`).
- **Rule**: Normative FISS Handoff Protocol allows only `Captured` and `No persistence` as final classes, supports `synchronized`/`pending`/`unresolved`, and requires an explicit exit from `pending` when no FISS-relevant outcomes occur.
- **Remedy Hint**: Restrict final classes strictly to `Captured` and `No persistence`, and document the `pending -> synchronized` exit after explicit `No persistence` and no blockers.
```

### `FISS-SEM-HANDOFF-003`: Violation of Project-Declared Git Gate or Overapplication

```markdown
### [FINDING-15] FISS-SEM-HANDOFF-003: Overapplied Project-Declared Handoff Gate
- **Origin**: Semantic (fiss-validate)
- **Determination**: ADVISORY
- **Severity**: WARNING
- **Principle**: Continuous
- **Location**: `FISS/state/fiss-handoff.md:3`
- **Quote**: `work item: readme-typo-check (read-only lookup)`
- **Evidence**: The project's own `FISS/knowledge/project/workflow.md` declares a 3-phase Git-committed gate for work items only, yet a purely read-only lookup triggered a gate transition. *(Note: VCS gates are optional — this finding applies only because the project itself declared this workflow.)*
- **Rule**: Purely read-only or operational requests without FISS-relevant outcomes or newly uncovered context should leave `synchronized` unchanged.
- **Remedy Hint**: Follow the project's work-item guidance so read-only requests bypass gate transitions.
```

---

## 2. Sample Comprehensive Report

````markdown
# FISS Validation Report

- **Scope**: full
- **In-Scope Conformance**: FAILED
- **Space-wide Conformance**: FAILED
- **Mechanical Conformance (fiss-lint)**: FAILED
- **Semantic Conformance (7C)**: VERIFIED
- **Continuous Discoverability**: FAILED
- **Continuous Maintenance Mechanism**: VERIFIED
- **Total Findings**: 3 (FAILED: 2, UNRESOLVED: 0, INSUFFICIENT_EVIDENCE: 0, ADVISORY: 1; Mechanical: 2, Semantic: 1)
- **Surveyed But Uninspected**: None

## Findings

### [FIND-01] FISS-R006: Broken Index Link
- **Origin**: Mechanical (fiss-lint)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Continuous
- **Location**: `FISS/knowledge/INDEX.md:14`
- **Quote**: `- [API Guide](api/guide.md)`
- **Evidence**: Target `FISS/knowledge/api/guide.md` does not exist.
- **Rule**: Local index links MUST resolve to an existing `.md` file or `INDEX.md`.
- **Remedy Hint**: Fix the target path or create the file via `fiss-maintain`.

### [FIND-02] FISS-R008: Unreachable Used Area
- **Origin**: Mechanical (fiss-lint)
- **Determination**: FAILED
- **Severity**: ERROR
- **Principle**: Continuous
- **Location**: `FISS/knowledge/legacy/INDEX.md:1`
- **Quote**: `# Legacy Systems`
- **Evidence**: Zero inbound links from `FISS/INDEX.md` graph.
- **Rule**: Every used area MUST be reachable from `FISS/INDEX.md`.
- **Remedy Hint**: Link from `FISS/knowledge/INDEX.md` or move outside `FISS/`.

### [FIND-03] FISS-SEM-LEAK-001: Dense Prose in Root Index
- **Origin**: Semantic (fiss-validate)
- **Determination**: ADVISORY
- **Severity**: INFO
- **Principle**: Context-first
- **Location**: `FISS/INDEX.md:40-75`
- **Quote**: `## Comprehensive Setup Instructions...`
- **Evidence**: 35 lines of procedural setup text with zero child links.
- **Rule**: Indexes navigate rather than store primary content.
- **Remedy Hint**: Move instructions to `FISS/knowledge/project/setup.md`.

## Diagnostic Payload (for fiss-maintain)

```json
[
  {
    "id": "FIND-01",
    "origin": "fiss-lint",
    "rule_id": "FISS-R006",
    "determination": "FAILED",
    "severity": "ERROR",
    "principle": "Continuous",
    "file": "FISS/knowledge/INDEX.md",
    "line": 14,
    "quote": "- [API Guide](api/guide.md)",
    "evidence": "Target FISS/knowledge/api/guide.md does not exist",
    "remedy_hint": "Fix target path or create file via fiss-maintain"
  },
  {
    "id": "FIND-02",
    "origin": "fiss-lint",
    "rule_id": "FISS-R008",
    "determination": "FAILED",
    "severity": "ERROR",
    "principle": "Continuous",
    "file": "FISS/knowledge/legacy/INDEX.md",
    "line": 1,
    "quote": "# Legacy Systems",
    "evidence": "Zero inbound links from FISS/INDEX.md graph",
    "remedy_hint": "Link from FISS/knowledge/INDEX.md or move outside FISS/"
  },
  {
    "id": "FIND-03",
    "origin": "fiss-validate",
    "rule_id": "FISS-SEM-LEAK-001",
    "determination": "ADVISORY",
    "severity": "INFO",
    "principle": "Context-first",
    "file": "FISS/INDEX.md",
    "line": 40,
    "quote": "## Comprehensive Setup Instructions...",
    "evidence": "35 lines of procedural setup text with zero child links",
    "remedy_hint": "Move instructions to FISS/knowledge/project/setup.md"
  }
]
```
````

---

## 3. Scoped Audit Example (`--scope navigation`)

````markdown
# FISS Validation Report

- **Scope**: navigation
- **In-Scope Conformance**: VERIFIED
- **Space-wide Conformance**: NOT EVALUATED (Bounded Scope)
- **Mechanical Conformance (fiss-lint)**: VERIFIED
- **Semantic Conformance (7C)**: VERIFIED
- **Continuous Discoverability**: VERIFIED
- **Continuous Maintenance Mechanism**: NOT EVALUATED
- **Total Findings**: 0 (FAILED: 0, UNRESOLVED: 0, INSUFFICIENT_EVIDENCE: 0, ADVISORY: 0; Mechanical: 0, Semantic: 0)
- **Surveyed But Uninspected**:
  - `FISS-R012`–`FISS-R018` (out of `navigation` scope)
  - Semantic checks: `FISS-SEM-CLASS-001`, `FISS-SEM-OPART-001` outside inspected paths, `FISS-SEM-CANON-001..004`, `FISS-SEM-OVR-001`, `FISS-SEM-COMP-001`, `FISS-SEM-HANDOFF-001..003`
  - `FISS/knowledge/**/*.md` (content, classification, and derivation uninspected)
  - `FISS/human/hmm/**/*.md` (HMM derivation and drift uninspected)
  - `FISS/state/**/*.md` (state and handoff semantics uninspected)

## Diagnostic Payload (for fiss-maintain)

```json
[]
```
````

---

## 4. Graceful Degradation Example (`fiss-lint` Unavailable / Declined — Variant A)

When `fiss-lint` is absent and the user declines installation (or offline/permissions prevent install), `fiss-validate` does **not** mutate the host, prints manual install commands, runs the Stage 3 semantic audit, and refuses to declare `VERIFIED`:

````markdown
# FISS Validation Report

- **Scope**: full
- **In-Scope Conformance**: INSUFFICIENT_EVIDENCE
- **Space-wide Conformance**: INSUFFICIENT_EVIDENCE
- **Mechanical Conformance (fiss-lint)**: NOT RUN
- **Semantic Conformance (7C)**: VERIFIED
- **Continuous Discoverability**: INSUFFICIENT_EVIDENCE
- **Continuous Maintenance Mechanism**: VERIFIED
- **Total Findings**: 1 (FAILED: 0, UNRESOLVED: 0, INSUFFICIENT_EVIDENCE: 1, ADVISORY: 0; Mechanical: 0, Semantic: 1)
- **Surveyed But Uninspected**: Mechanical rules `FISS-R001`–`FISS-R018` (`fiss-lint` unavailable)

## Findings

### [FIND-01] FISS-MECH-UNAVAILABLE: Mechanical Verification Not Run
- **Origin**: Semantic (fiss-validate)
- **Determination**: INSUFFICIENT_EVIDENCE
- **Severity**: WARNING
- **Principle**: Continuous
- **Location**: repository root
- **Quote**: `fiss-lint: command not found`
- **Evidence**: `fiss-lint` is unavailable and installation was declined. Stage 3 semantic audit completed with zero semantic violations, but conformance cannot be declared `VERIFIED` without `fiss-lint`.
- **Rule**: Variant A graceful degradation — never substitute manual regex scans for `fiss-lint`, never install without explicit user confirmation, and never report `VERIFIED` when mechanical checks are `NOT RUN`.
- **Remedy Hint**: Install `fiss-lint` manually via official install script (`curl -fsSL https://raw.githubusercontent.com/AndreyVorozhko/fiss-lint/main/scripts/install.sh | bash`), Go (`go install github.com/AndreyVorozhko/fiss-lint/cmd/fiss-lint@latest`), or GitHub Releases (`https://github.com/AndreyVorozhko/fiss-lint/releases`), then rerun `fiss-validate`.

## Diagnostic Payload (for fiss-maintain)

```json
[
  {
    "id": "FIND-01",
    "origin": "fiss-validate",
    "rule_id": "FISS-MECH-UNAVAILABLE",
    "determination": "INSUFFICIENT_EVIDENCE",
    "severity": "WARNING",
    "principle": "Continuous",
    "file": ".",
    "line": null,
    "quote": "fiss-lint: command not found",
    "evidence": "fiss-lint is unavailable and installation was declined; Stage 3 semantic audit completed with zero semantic violations, but conformance cannot be declared VERIFIED",
    "remedy_hint": "Install fiss-lint manually via install.sh, go install, or GitHub Releases, then rerun fiss-validate"
  }
]
```
````
