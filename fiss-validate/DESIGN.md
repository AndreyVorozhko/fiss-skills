# Design Model

> **File status:** Reference design architecture. Not a normative runtime override of `SKILL.md`.

## 1. Architectural Role and Operational Boundaries

`fiss-validate` is the read-only, evidence-grounded conformance auditor of the File-based Intellectual Space Standard (FISS v1.0.0). It separates deterministic filesystem checks from qualitative architectural principles (7C).

### The FISS Tooling Ecosystem

| Tool | Role | Mutates? | Boundary |
|---|---|:---:|---|
| **`fiss-lint`** | CLI Linter | **No** | **All**: Deterministic mechanical validation (`FISS-R001`–`FISS-R018`) — root structure, navigation syntax, link integrity, topology, overrides entry, agent entry points, partitioning, derivation markers, file size, and handoff format. |
| **`fiss-validate`** | Conformance Auditor | **No** | **Continuous**: Read-only conformance audit combining `fiss-lint --format json` (with confirmation-gated discovery and Variant A graceful degradation) and 7C semantic checks. |
| **`fiss-init`** | Bootstrapper | **Yes** (working tree only) | **0-to-1**: Scaffolds/completes root files (preserving existing content), establishes work-item guidance, chooses/initializes handoff, configures agent entry points, verifies baseline, leaves files uncommitted for review. |
| **`fiss-maintain`** | Day 2 Maintainer | **Yes** (working tree only) | **Day 2**: Classifies requests, manages handoff transitions (`synchronized` ↔ `pending` ↔ `unresolved`), integrates (`Captured`) or classifies (`No persistence`) outcomes, maintains navigation, preserves canonical consistency, leaves edits uncommitted for review. |
| **`fiss-review`** | Substantive Auditor | **No** | **Continuous**: Read-only substantive audits of knowledge claims against code, tests, configs, infrastructure, and observable behavior (complementing `fiss-validate` conformance checks). |

```text
   fiss-maintain                         fiss-validate                         fiss-review
 (Day 2 Maintainer)                  (Conformance Auditor)                 (Substantive Auditor)
         │                                     │                                     │
         ▼                                     ▼                                     ▼
 What changed / persisted?            Does space conform?                 Do claims match reality?
         │                                     │                                     │
         ▼                                     ▼                                     ▼
 [Working-Tree Mutation]              [7C Semantic Audit]                 [Code/Infra Fact Audit]
         │                                     │
         └─────────────────┬───────────────────┘
                           ▼
                   [ fiss-lint CLI ]
            (Deterministic Engine, R001–R018)
                           │
                           ▼
             [Unified Diagnostic Payload]
```

Neither `fiss-validate` nor `fiss-maintain` duplicates `fiss-lint` parsing or link-graph traversal; `fiss-lint` is never installed without explicit user confirmation.

---

## 2. Core Evidentiary Model

```text
FISS v1.0.0 Spec + Applicable Overrides
                 │
                 ▼
      Applicable Requirements
                 │
                 ▼
       Observable Properties
                 │
                 ▼
          Fresh Evidence
                 │
                 ▼
     Determination + Severity
                 │
                 ▼
        Structured Finding
```

Every non-trivial statement satisfies:

```text
Observation (file:line, verbatim quote) + Evidence + Rule -> Finding
```

---

## 3. Calibration of Degrees of Freedom

```text
Level 1: Deterministic Invariants (Low Freedom / fiss-lint CLI)
- Rules FISS-R001..FISS-R018 via `fiss-lint --format json`
- CommonMark fenced code block isolation
- Root existence, INDEX/BOOTSTRAP links, strict two-line `Read when:` format
- Local link integrity, composite area INDEX.md, reachability, overrides entry
- Container partitioning (knowledge/, human/, state/), Derived from: & HMM rules
- Agent entry points, recommended standard link, 32 KiB warning, handoff format
- Outcome: VERIFIED, FAILED (ERROR), ADVISORY (WARNING), or NOT RUN (FISS-MECH-UNAVAILABLE)

Level 2: Evidence-Backed Semantic Heuristics (Medium Freedom / fiss-validate)
- BOOTSTRAP orientation, Read when: clarity, index leakage, classification
- Operational artifacts inside FISS/ (FISS-SEM-OPART-001)
- Canonical duplication, conflicts, drift, homonyms, external tracker registries
- Compactness smells, overrides boundary (skill names MAY), untrusted directives
- Handoff docs, normative protocol semantics, project-declared continuity workflow
- Outcome: VERIFIED, FAILED, UNRESOLVED, ADVISORY, or INSUFFICIENT_EVIDENCE

Level 3: Epistemically Unprovable Properties (Open Field / Excluded)
- "Has all unwritten project knowledge been captured?"
- "Which conflicting decision is historically correct?"
- Outcome: Excluded from conformance (declared not provable)
```

---

## 4. Operationalization of the 7C Principles

| Principle | Observable Property | Inspection Tier | Determinations |
|:---|:---|:---|:---|
| **Compact** | No empty shells or clearly redundant single-child composite areas (valid containers inside `knowledge/` and `human/` without `INDEX.md` are allowed). | Structural Heuristic | `VERIFIED`, `ADVISORY` |
| **Context-aware** | Every index entry uses strict two-line `Read when:` with a clear situational trigger. | Deterministic + Semantic | `FAILED` (missing), `ADVISORY` (vague) |
| **Context-first** | Indexes navigate rather than store primary content; `BOOTSTRAP.md` gives orientation. | Structural + Semantic | `VERIFIED`, `ADVISORY`, `FAILED` (proven primary storage) |
| **Classified** | Separation of durable knowledge, current state, rules, and external **operational artifacts** (prohibited inside `FISS/`, `FISS-SEM-OPART-001`). | Deterministic + Semantic | `VERIFIED`, `ADVISORY`, `FAILED` (operational artifacts inside `FISS/`) |
| **Canonical** | Canonical by default; `Derived from:` + links on derived/HMM materials; no independent duplication or competing external-state registry without `source rule`; homonyms scoped separately. | Deterministic + Semantic | `FAILED`, `ADVISORY`, `UNRESOLVED` (conflict) |
| **Continuous** | Discoverability of preserved context; documented handoff mechanism (`BOOTSTRAP.md` / `knowledge/project/`, never `INDEX.md`); VCS-agnostic normative protocol (`synchronized`/`pending`/`unresolved`, `Captured`/`No persistence`, `pending -> synchronized`, `unresolved -> pending|synchronized`, pending continuation). Optional mechanisms (e.g., 3-phase Git-committed gate, separate `work-classification.md`) are checked **only** when declared by the project. | Deterministic + Semantic | `VERIFIED`, `FAILED`, `UNRESOLVED`, `ADVISORY`, `INSUFFICIENT_EVIDENCE` |
| **Composable** | `FISS/overrides/` contains only overrides of external mechanisms, routed solely via `FISS/overrides/INDEX.md`; skill/tool names are permitted (`MAY`); standalone project rules belong outside `overrides/`. | Deterministic + Semantic | `FAILED`, `ADVISORY` |

Conceptual qualitative model (not a numeric score):

```text
Continuous ~ Preserved Context * Discoverability * Context Selection * Source Clarity
```

---

## 5. Deterministic Validation Checks (`fiss-lint` v1.0.0)

| Rule | Severity | Check |
|:---|:---:|:---|
| `FISS-R001` | ERROR | `FISS/` root directory exists at repository root. |
| `FISS-R002` | ERROR | Mandatory root files `FISS/INDEX.md` and `FISS/BOOTSTRAP.md` exist. |
| `FISS-R003` | ERROR | `FISS/INDEX.md` links to `BOOTSTRAP.md`. |
| `FISS-R004` | ERROR | `BOOTSTRAP.md` entry in `FISS/INDEX.md` has a `Read when:` condition requiring reading before project work. |
| `FISS-R005` | ERROR | Every navigation entry in any `INDEX.md` uses the strict two-line format (`- [Title](target)` + indented `Read when: <condition>`). |
| `FISS-R006` | ERROR | Local index link integrity (existing `.md` file or `INDEX.md`; no bare dirs; valid two-line external HTTP(S) links; non-Markdown assets wrapped in `.md` (with `Derived from:` when the asset is derived)). |
| `FISS-R007` | ERROR | Composite areas contain `INDEX.md` (containers inside `knowledge/` and `human/` allowed without `INDEX.md` when children are reachable). |
| `FISS-R008` | ERROR | Reachability of all used areas from `FISS/INDEX.md` through indexes. |
| `FISS-R009` | ERROR | `FISS/overrides/` (when present) is a composite area with `INDEX.md` linked from `FISS/INDEX.md` with a `Read when:` condition before using any external mechanism (including agent skills). |
| `FISS-R010` | ERROR | Root agent instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `QWEN.md`, etc.) direct agents to `FISS/INDEX.md` without duplicating space content. |
| `FISS-R011` | WARNING | Recommended link in `FISS/INDEX.md` to `https://fiss.vorozhko.ru/` and/or `https://github.com/AndreyVorozhko/fiss/`. |
| `FISS-R012` | ERROR | `FISS/knowledge/` holds only `subject/` (`subject.md`) and/or `project/` (`project.md`); no loose files. |
| `FISS-R013` | ERROR | `FISS/human/` holds only `knowledge/` (`knowledge.md`) and/or `hmm/` (`hmm.md`); no loose files. |
| `FISS-R014` | ERROR | `FISS/state/` registry hygiene (standalone state docs allowed; registries as composite areas or consolidated single files). |
| `FISS-R015` | ERROR | `Derived from:` syntax — dedicated line/block followed by Markdown links (local links relative to derived file; external links allowed). |
| `FISS-R016` | ERROR | HMM derivation — every content file in `FISS/human/hmm/` (and `hmm.md`, excluding `INDEX.md`) declares `Derived from:` with source links. |
| `FISS-R017` | WARNING | Recommended `.md` file size limit inside `FISS/` (32 KiB / 32,768 bytes). |
| `FISS-R018` | ERROR | Handoff artifact format validity (`fiss synchronization:` in `synchronized | pending | unresolved`, plus `work item:` identity). |

---

## 6. Determination and Severity Taxonomy

```text
VERIFIED               -> no finding, no severity
FAILED                 -> ERROR (proven MUST/MUST NOT breach)
UNRESOLVED             -> WARNING (decision needed; breach not proven)
INSUFFICIENT_EVIDENCE  -> WARNING (required check cannot complete / fiss-lint NOT RUN)
ADVISORY               -> WARNING or INFO (non-normative signal / fiss-lint WARNING)
```

**Variant A Graceful Degradation Aggregation:** When `Mechanical Conformance (fiss-lint)` is `NOT RUN` (declined install or CLI error) and Level 2 semantic audit executes, `In-Scope Conformance` and `Space-wide Conformance` **never** become `VERIFIED`:
1. `FAILED` if any semantic `FAILED` finding is proven;
2. `INSUFFICIENT_EVIDENCE` otherwise (even if zero semantic breaches are found).

For partial scopes (`navigation`, `canonical`, `overrides`, `local <paths>`), `Space-wide Conformance` is always `NOT EVALUATED (Bounded Scope)`.

---

## 7. Pipeline Integration

```text
fiss-maintain (Day 2 Lifecycle)
  1. Establish Root & Baseline -> Classify Request (Step 0)
  2. Lock (Phase 1) -> Implement -> Prepare (Phase 2: 7-point audit, Captured / No persistence)
  3. Verification:
       ├── Routine mutation -> fiss-lint --strict .
       └── Broad / topology change -> invoke fiss-validate:
             1. fiss-lint --format json (or NOT RUN + FISS-MECH-UNAVAILABLE)
             2. Semantic 7C Audit (FISS-SEM-*)
             3. Unified Diagnostic Payload
  4. Gate Release Policy Check -> Phase 3 Release (working tree)
```

### Diagnostic Payload Schema

Each JSON finding object includes:
- `id`: Stable report finding ID (e.g., `FIND-01`).
- `origin`: `"fiss-lint"` | `"fiss-validate"`.
- `rule_id`: Standard rule code (e.g., `FISS-R006`, `FISS-SEM-OPART-001`, `FISS-SEM-HANDOFF-001`, `FISS-MECH-UNAVAILABLE`).
- `determination`: `FAILED` | `UNRESOLVED` | `ADVISORY` | `INSUFFICIENT_EVIDENCE`.
- `severity`: `ERROR` | `WARNING` | `INFO`.
- `principle`: One of 7C (or `Untrusted Evidence`).
- `file`, `line` (`1-indexed line number, or null for whole-file/repository findings`), `quote`, `evidence`, `remedy_hint`.
