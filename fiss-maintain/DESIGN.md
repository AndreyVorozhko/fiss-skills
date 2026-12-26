# Design Model

> **File status:** Reference design architecture. Not a normative runtime override of `SKILL.md`.

## Responsibility

`fiss-maintain` provides Day 2 operational continuity on an **existing** FISS v1.0.0 intellectual space. A completed work item can leave valid code while losing durable context, current state, navigation edges, or operational artifact separation. The skill keeps two outcomes distinct:

1. **Synchronization completeness**: every FISS-relevant outcome is `Captured` in canonical sources (including after specialized-skill authoring in Phase 2) or explicitly classified as `No persistence`.
2. **FISS conformance**: affected files satisfy FISS v1.0.0 invariants and pass `fiss-lint --strict .`.

0-to-1 initialization from scratch belongs exclusively to **`fiss-init`**.

---

## Input to Result Model

```text
Request Trigger
  │
  ├──► 1. Establish Root & Baseline
  │      └── Verify existing FISS root (else halt to fiss-init); read INDEX.md, BOOTSTRAP.md, applicable overrides, handoff mechanism, and work-classification guidance
  │
  ├──► 2. Step 0: Classify Request
  │      ├── Read-only / operational (no FISS-relevant outcomes & no new context)
  │      │     └── Leave synchronized unchanged -> report operational_noop (no fiss-lint needed)
  │      ├── Read-only / operational uncovering useful context
  │      │     └── Capture context or handle as work item
  │      └── Work item -> proceed to Tooling & Lock
  │
  ├──► 3. Tooling & Lock (Phase 1)
  │      ├── Verify fiss-lint (install only with explicit user confirmation)
  │      ├── From synchronized: record work item + fiss synchronization: pending (working tree)
  │      ├── From pending: continue only the already-identified work item
  │      └── If state/identity is undetermined -> halt (Maintenance: blocked)
  │
  ├──► 4. Substantive Implementation
  │      └── Author code/documentation changes (operational artifacts strictly outside FISS/)
  │
  ├──► 5. Context Refresh & Verification (Phase 2: Prepare)
  │      ├── 7-point context refresh audit & canonical integration (applies equally when all outcomes are explicit No persistence)
  │      ├── Execute fiss-lint --strict . (exit code 0)
  │      ├── Stage outcomes (Captured / No persistence) in handoff record (working tree)
  │      └── If blocker (conflict / ambiguity / missing decision) -> unresolved (blocks other independent work)
  │            ├── Resolved, work continues -> pending
  │            └── Resolved, sync complete  -> synchronized
  │
  ├──► 6. Gate Release Policy Check (before halting; applies equally to No persistence)
  │      ├── Explicit autonomous rule / override? -> Proceed directly to Phase 3
  │      └── Default (human confirmation required) -> halt as pending, present review surface, await approval
  │
  └──► 7. Release (Phase 3)
         └── Update fiss synchronization: synchronized (working tree; commits performed by operator)
```

---

## Ownership Boundaries

### Division of Responsibility

| Tool | Role | Mutates? | Lifecycle Boundary |
|---|---|:---:|---|
| **`fiss-init`** | Bootstrapper | **Yes** (working tree only) | **0-to-1**: Scaffolds/completes root files (preserving existing content), establishes work-item guidance, chooses/initializes handoff, configures agent entry points, verifies baseline, leaves files uncommitted for review. |
| **`fiss-maintain`** | Day 2 Maintainer | **Yes** (working tree only) | **Day 2**: Classifies requests, manages handoff transitions (`synchronized` ↔ `pending` ↔ `unresolved`), integrates/classifies outcomes (`Captured` / `No persistence`), maintains navigation, preserves canonical consistency, leaves edits uncommitted for review. |
| **`fiss-validate`** | Auditor & Inspector | **No** | **Continuous**: Read-only conformance audit against 7C principles, FISS Handoff Protocol rules, override boundaries, canonical sources, and operational artifact separation. |
| **`fiss-review`** | Substantive Auditor | **No** | **Continuous**: Read-only substantive audits of knowledge claims against code, tests, configs, infrastructure, and observable behavior (complementing `fiss-validate` conformance checks). |
| **`fiss-lint`** | CLI Linter | **No** | **All**: Deterministic mechanical validation (`FISS-R001`–`FISS-R018`). |

- **Specialized skills** (e.g., `adr-maintain`) author domain semantic content during Phase 2; `fiss-maintain` owns integration into canonical FISS sources and navigation (an outcome becomes `Captured` only after integration).
- **Operational artifacts** are resolved and stored strictly **outside `FISS/`**; handoff state artifacts live inside the intellectual space (reachable from `FISS/INDEX.md`).

---

## Three-Phase Handoff Gate (Default Workflow)

Keep the distinction explicit between the normative protocol and the default workflow:
- **Normative FISS Handoff Protocol:** VCS- and tracker-agnostic; does not manage parallel work; supports `synchronized`, `pending`, and `unresolved`, returning from `pending` to `synchronized` when a work item yields no FISS-relevant outcomes (after explicit `No persistence` classification and with no blockers); allows only `Captured` and `No persistence` as final outcome classes.
- **Default `fiss-maintain` Workflow (working-tree-only):** leaves all edits in the working tree without running `git add` or `git commit` autonomously (the operator handles VCS commits when used):
  1. **Phase 1: Lock** — Record `work item` and `fiss synchronization: pending` before substantive work.
  2. **Phase 2: Prepare** — Audit all 7 context dimensions, integrate durable outcomes, verify with `fiss-lint --strict .`, record `Captured` / `No persistence`, and check release policy.
     - By default, **human confirmation is required** before Phase 3 (halt with `pending_confirmation` and present the Human Review Surface).
     - Autonomous release is permitted **only** via an explicit project rule (`FISS/BOOTSTRAP.md` / `FISS/knowledge/project/`) or skill override (`FISS/overrides/`, e.g., `FISS/overrides/skills/fiss-maintain.md` via `FISS/overrides/INDEX.md`).
  3. **Phase 3: Release** — Record `fiss synchronization: synchronized` in the working tree.

---

## Preservation-First Maintenance

Structural changes declare what must survive (`Preserve` / `Change` / `Acceptable loss`). `Expand -> Migrate -> Contract` keeps intermediate states inspectable and assigns consumer migration to the initiator:

1. **Expand**: create target directory and `INDEX.md`; preserve old file.
2. **Migrate**: move/extract content, preserve read conditions, update all incoming links.
3. **Contract**: remove or archive old file only after fresh verification proves all routes target the new index.

---

## Validation Scope

- **Mechanical Verification (`fiss-lint --strict .`):** covers `FISS-R001`–`FISS-R018` (root structure, navigation syntax, link integrity, topology, overrides entry, agent entry points, partitioning, derivation markers, file size, handoff validity). Exit code `0` is required before claiming `synchronized` or conformance.
- **Conformance Audit (`fiss-validate`):** read-only conformance audit for significant migrations or whole-space assessments.
- **Substantive Audit (`fiss-review`):** read-only substantive audits of knowledge claims against code, tests, configs, infrastructure, and observable behavior when factual drift is suspected.
