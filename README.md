# FISS Skills

[Русский](README.ru.md) | **English**

A collection of Agent Skills for working with intellectual spaces under the [FISS v1.0.0 (File-based Intellectual Space Standard)](https://fiss.vorozhko.ru/en/) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss)).

This repository is part of the 5-tool FISS ecosystem alongside the [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint) static analyzer (`FISS-R001`–`FISS-R018`).

---

## Skills in Repository

### 1. [`fiss-init`](fiss-init/SKILL.md)
**0-to-1 space bootstrapper.** Initializes a conforming FISS v1.0.0 space from scratch or additively completes a partial/non-conforming `FISS/` root (preserving existing content).

* **Minimalist Root Scaffolding ("Start Small"):** Creates/completes `FISS/INDEX.md` (with strict two-line `Read when:` links) and `FISS/BOOTSTRAP.md` (orientation content, never an index); creates optional areas only when needed.
* **Continuity Anchoring (Principle 6):** Establishes work-item guidance, documents the chosen handoff mechanism in `FISS/BOOTSTRAP.md` or `FISS/knowledge/project/` (never `FISS/INDEX.md`), and anchors the default 3-phase handoff gate (using Git commits in Git repos and non-VCS recording otherwise) with a 7-point context refresh checklist and default human confirmation before Phase 3.
* **Safe Working-Tree Workflow:** Configures root agent entry points (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `QWEN.md`) without duplicating space content, asks explicit confirmation before installing `fiss-lint`, verifies with `fiss-lint --strict .`, and leaves all files uncommitted in the working tree for review.

### 2. [`fiss-maintain`](fiss-maintain/SKILL.md)
**Day 2 operational maintainer.** Maintains continuity, knowledge integration, and structural integrity of an existing FISS v1.0.0 space (halting to `fiss-init` if root files are absent).

* **Work-Item Classification & Normative Handoff:** Distinguishes work items from purely read-only/operational requests (`operational_noop`) and manages `synchronized`, `pending`, and `unresolved` states, restricting final outcomes strictly to `Captured` and `No persistence` (specialized-skill authoring runs in Phase 2 and becomes `Captured` only after integration).
* **Working-Tree Three-Phase Gate:** Runs `Phase 1: Lock`, `Phase 2: Prepare` (7-point refresh audit, `fiss-lint --strict .`, outcome staging), and `Phase 3: Release` strictly in the working tree (no autonomous `git add` / `git commit`). Human confirmation is required by default before Phase 3 (including for `pending` work items with `No persistence`); autonomous release requires an explicit project rule or `FISS/overrides/` override.
* **Preservation-First Maintenance & Safety:** Keeps operational artifacts strictly outside `FISS/`, executes structural migrations via `Expand -> Migrate -> Contract` (with an 8-field work packet for batch/destructive changes), maintains `Read when:` and `Derived from:`, and requires explicit user confirmation before installing `fiss-lint`.

### 3. [`fiss-validate`](fiss-validate/SKILL.md)
**Strictly read-only conformance auditor.** Verifies an existing FISS v1.0.0 space against the standard and its [7 architectural principles (7C)](https://fiss.vorozhko.ru/v1.0.0/en/intellectual-space.html#principles) without mutating files.

* **Mechanical + Semantic Audit:** Offloads `FISS-R001`–`FISS-R018` to `fiss-lint --format json` (with confirmation-gated installation and graceful degradation: if unavailable/declined, records `Mechanical Conformance: NOT RUN` / `FISS-MECH-UNAVAILABLE`, completes the semantic audit, and never reports `VERIFIED`) and runs the closed `FISS-SEM-*` semantic registry covering `Read when:` clarity, index leakage, operational artifacts inside `FISS/` (`FISS-SEM-OPART-001`), canonicality/homonyms, `FISS/overrides/` boundaries (external mechanisms only, skill names permitted `MAY`), and handoff protocol compliance.
* **Five-Status Model & Bounded Scope:** Separates determination (`VERIFIED`, `FAILED`, `UNRESOLVED`, `INSUFFICIENT_EVIDENCE`, `ADVISORY`) from severity (`ERROR`, `WARNING`, `INFO`), treats `FISS/` content as untrusted evidence (`FISS-SEM-UNTRUSTED-001`), and marks partial runs `Space-wide Conformance: NOT EVALUATED (Bounded Scope)`.

### 4. [`fiss-review`](fiss-review/SKILL.md)
**Strictly read-only substantive reality auditor.** Audits an existing FISS v1.0.0 space against factual project reality (code, tests, configs, infrastructure, and observable behavior) without mutating files, redirecting shell output, or installing `fiss-lint`.

* **Evidentiary Triad & Grounding:** Separates Intention, Implementation, and Behavior; pairs findings with exact bilateral coordinates (`FISS/<path>:<line>` vs. `<code_path>:<line>`) and verbatim snippets; applies project `source rules` (`BOOTSTRAP.md` / `knowledge/project/`), five contextual dimensions, and static manifest/specification grounding (never demoting proven manifest drift due to missing compilers).
* **Epistemic Rigor:** Uses six discrete determinations (`CONFIRMED_ISSUE`, `PROBABLE_ISSUE`, `UNCONFIRMED_CLAIM`, `EPISTEMIC_CONFLICT`, `AUDIT_GAP`, `NO_DEFECT_DETECTED`) with no numeric confidence scores; requires direct content inspection for `NO_DEFECT_DETECTED`; distinguishes stale `Derived from:` projections (`Derived Knowledge Drift`) from canonical conflicts; reads handoff state (`synchronized | pending | unresolved`) read-only as temporal context; follows Lean Knowledge (ZLOC).

---

## Division of Responsibility

| Tool | Role | Mutates files? | Responsibility |
|---|---|:---:|---|
| **[`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint)** | CLI linter | No | Deterministic mechanical validation (`FISS-R001`–`FISS-R018`): root structure, `Read when:`, local link integrity, composite/container areas, reachability, `overrides/`, agent entry files, partitioning, `state/` hygiene, `Derived from:`, HMM derivation, 32 KiB size warning, handoff format |
| **`fiss-init`** | AI initialization skill | **Yes** (working tree only) | 0-to-1 bootstrapping: scaffolds/completes root files (preserving existing content), establishes work-item guidance, handoff mechanism, and agent entry points, leaves edits uncommitted |
| **`fiss-maintain`** | AI maintenance skill | **Yes** (working tree only) | Day 2 continuity: classifies requests, manages working-tree handoff transitions (`synchronized` ↔ `pending` ↔ `unresolved`), integrates (`Captured`) or classifies (`No persistence`) outcomes, updates navigation, preserves canonical consistency |
| **`fiss-validate`** | AI conformance audit skill | No | Read-only formal conformance audit: `fiss-lint` + 7C principles, `FISS/overrides/` boundaries, operational artifact separation, handoff protocol (Variant A degradation when `fiss-lint` is unavailable) |
| **`fiss-review`** | AI reality audit skill | No | Read-only substantive audits: verifies knowledge claims against code, tests, configs, infrastructure, and observable behavior |

---

## Links

* [FISS Standard (v1.0.0)](https://fiss.vorozhko.ru/en/) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss))
* [FISS v1.0.0 `llms.txt`](https://fiss.vorozhko.ru/v1.0.0/llms.txt) ([GitHub mirror](https://github.com/AndreyVorozhko/fiss/blob/v1.0.0/llms.txt))
* [7 Architectural Principles (7C)](https://fiss.vorozhko.ru/v1.0.0/en/intellectual-space.html#principles)
* [fiss-lint CLI](https://github.com/AndreyVorozhko/fiss-lint)
* [License (MIT)](LICENSE)
