---
name: fiss-maintain
description: Maintains operational continuity and structural integrity of an existing FISS intellectual space across task changes. Distinguishes FISS-relevant work (changing what the space represents) from operational work (using the space as context). Manages the three-phase Git-committed handoff gate for FISS-relevant outcomes, maintains work classification taxonomy, integrates outcomes across 7 context dimensions, updates navigation, and preserves canonical consistency. For initializing FISS from scratch, use fiss-init. Unlike fiss-validate, it mutates files and executes handoffs rather than performing read-only audits.
---

# FISS Maintain

## Responsibility

Maintain continuity between completed work and the project's FISS intellectual space. The skill owns integration into an existing space: placement, navigation, links, read conditions, reachability, canonical-source clarity, work classification taxonomy, and synchronization evidence across task lifecycles.

**Core distinction:** FISS v1.0.0 distinguishes **FISS-relevant work** (changes what the intellectual space represents and preserves) from **operational work** (uses the space as context without changing it). This skill:
- Classifies completed work as FISS-relevant or operational
- Applies the three-phase Git-committed handoff gate and 7-point context refresh audit ONLY to FISS-relevant work
- Maintains `FISS/knowledge/project/work-classification.md` with project-specific work classes and examples
- Discovers and documents new work classes as they emerge

A specialized skill owns domain content; `fiss-maintain` does not decide domain truth, architecture, risk acceptance, ADR content, or open-question semantics.

This skill operates strictly on an **existing FISS intellectual space**. If the repository does not yet have a conforming FISS entry point (`FISS/INDEX.md` and `FISS/BOOTSTRAP.md` are absent), halt immediately and instruct the caller to invoke **`fiss-init`**.

`fiss-lint` performs deterministic mechanical validation of the space, while `fiss-validate` provides full mechanical and semantic verification. This skill answers what must be handed off, what must change, and how to transition the handoff gate cleanly between tasks. Use `fiss-lint` or `fiss-validate` for conformance evidence; do not perform manual link-by-link checking or duplicate mechanical validation.

## Non-negotiable Invariants

- Before mutation, establish the repository baseline and read applicable project instructions, `FISS/INDEX.md`, `FISS/BOOTSTRAP.md`, and the `FISS/overrides/INDEX.md` entry point when it exists. If `FISS/INDEX.md` or `FISS/BOOTSTRAP.md` is absent, halt and direct caller to `fiss-init`. Read only override documents whose subject and read conditions apply.
- A conforming root contains `FISS/INDEX.md` and `FISS/BOOTSTRAP.md`; the root index links to bootstrap with a read condition requiring it before project work.
- Every used area is reachable from the root index through indexes. Every composite area has `INDEX.md`. Every index link is formatted as a strict two-line item with the exact English read condition marker `Read when:` and a non-empty condition, resolving to an existing target. The marker MUST NOT be localized or overridden.
- Durable knowledge under `FISS/knowledge/` MUST be partitioned strictly into `subject` and/or `project` areas (as directories or `.md` files). Never create loose files directly in `FISS/knowledge/` (e.g. place architecture in `knowledge/project/` or `knowledge/project.md`, never directly in `knowledge/architecture.md`).
- Human-oriented materials under `FISS/human/` MUST be partitioned strictly into `knowledge` and/or `hmm` areas (as directories or `.md` files). Never create loose files directly in `FISS/human/`.
- In `FISS/state/`, standalone files (such as `fiss-handoff.md`) may reside directly in `state/`. Collections or registries of items (such as ADRs, risks, open questions) MUST NOT be scattered loosely across `FISS/state/`; structure them as composite areas with `INDEX.md` or consolidated single files.
- Indexes navigate and select context. Do not turn an index into the primary store for detailed content.
- New knowledge is canonical by default. A summary, restatement, map, diagram, projection, or other representation derived from existing knowledge MUST contain the exact, non-localized marker `Derived from:` followed by Markdown links to all material sources. Resolve each relative link from the derived material's actual containing directory and verify that it reaches the intended source. Do not introduce another derivation marker.
- The same knowledge MUST NOT be maintained independently in multiple places. Preserve one canonical source, mark every intentional derived representation, and do not silently choose between conflicting sources or create a competing task/state registry.
- Content materials in the composite area `FISS/human/hmm/`, and the single-file area `FISS/human/hmm.md`, are derived Human Mental Model representations, not independent sources. Every such HMM material MUST contain `Derived from:` and may link directly to relevant sources in any area of the intellectual space. A composite area's navigation-only `INDEX.md` is not itself an HMM representation.
- Preserve useful context, historical meaning, incoming links, read conditions, applicability boundaries, and relationships before changing structure.
- The component that changes structure owns migration of its consumers. Do not leave backlinks or navigation repair to a later task.
- Do not mutate project policy, authority, autonomy, approval, escalation, required checks, or other semantic behavior in `FISS/overrides/` without the project's required human approval.
- Do not claim synchronization or conformance without fresh verification evidence. Static reasoning and an intended command are not evidence.
- **FISS-Relevant Outcome Classification Invariant:** Before applying the three-phase handoff gate, classify the completed work. A **FISS-relevant outcome** changes information, rules, state, or relationships that the intellectual space represents and preserves. **Operational work** uses the intellectual space as context without changing what it represents. The three-phase handoff gate and 7-point context refresh audit apply ONLY to FISS-relevant work. Operational work leaves the synchronization state unchanged. Consult `FISS/knowledge/project/work-classification.md` when it exists; if the work class is ambiguous or novel, update that document with the discovered pattern.
- **Work Classification Maintenance Invariant:** When discovering a new work class or pattern (FISS-relevant or operational), update `FISS/knowledge/project/work-classification.md` with the work type, description, examples, and classification decision. This enables agents to classify future work correctly.
- **Three-Phase Git-Committed Transition Gate Invariant (for FISS-Relevant Work Only):** Every transition of the FISS handoff gate for FISS-relevant work MUST be immutably recorded in version control via an atomic Git commit:
  1. **Phase 1: Lock (Gate Closure before Task Implementation):** Before starting substantive work or authoring any implementation commits for a new independent task, transition the handoff record from `synchronized` to `pending` (declaring the new canonical task identity and `task status: in_progress`) and **immediately author an atomic Git commit recording the closed gate** (e.g., `chore(handoff): close transition gate (pending) . T-<id>`). Leaving `fiss synchronization: pending` uncommitted in the working tree across implementation commits is strictly prohibited. From `pending`, continue only the work item already identified there; from `unresolved`, do not start different work until the blocker is resolved. If state or work identity cannot be determined, stop and resolve the ambiguity. Do not mistake continuation for a new task.
  2. **Phase 2: Prepare (Execution, Context Refresh, Verification & Outcome Staging):** Substantive implementation proceeds while the gate is closed (`pending`). Upon concluding implementation:
     - Conduct the mandatory 7-point context refresh audit (subject knowledge, project knowledge, ADRs, risks, open questions, subject terminology, project terminology) and integrate durable outcomes.
     - Execute deterministic verification via `fiss-lint --strict .`.
     - Stage/record all classified outcomes in the handoff artifact (`Capture here`, `Delegate`, `No persistence`).
     - **Author an atomic Git commit recording the prepared outcomes while retaining `fiss synchronization: pending`** (e.g. `chore(handoff): prepare context refresh and outcomes (pending confirmation) . T-<id>`).
     - **Default Gate Release Policy (Human Authority Invariant):** The human operator holds ultimate responsibility for task acceptance. By default, **human confirmation is REQUIRED before transitioning to `synchronized`**. Present the completion summary / review surface to the operator and halt. Do NOT transition to `synchronized` (Phase 3) autonomously.
     - *Autonomous Release Exception:* Permitted ONLY if an explicit project override (`FISS/overrides/`, e.g. `FISS/overrides/handoff.md`) or workflow documentation explicitly declares autonomous gate release for this work class.
  3. **Phase 3: Release (Gate Opening upon Human Authorization or Manual Action):**
     - Triggered ONLY when explicit human confirmation/command is given to close the gate and conclude the task (or performed manually by the user, or under an explicit autonomous override):
     - Transition the handoff record to `fiss synchronization: synchronized` and `task status: completed`.
     - **Immediately author an atomic Git commit recording the opened gate** (e.g., `chore(handoff): open transition gate (fiss synchronization: synchronized) . T-<id>`).
- **Principle 6 Maintenance Invariant (for FISS-Relevant Work):** A completed task that produced FISS-relevant outcomes remains `pending` until all 7 context refresh dimensions are audited, durable outcomes captured or delegated, no-persistence classifications justified, and fresh evidence from `fiss-lint --strict` confirms zero defects. Operational work that produced no FISS-relevant outcomes leaves the synchronization state unchanged and does not require the 7-point audit or gate transitions.
- Mechanical verification of the intellectual space is delegated to `fiss-lint` (or `fiss-validate`). `fiss-maintain` MUST NOT perform manual link-by-link checking or duplicate linter rules; before declaring a space synchronized, run `fiss-lint --strict` (or `fiss-validate`) to obtain fresh observable verification evidence.

---

## Establish

Probe the environment before assuming paths or tooling:

1. **Ensure `fiss-lint` Availability:**
   - Verify `fiss-lint` CLI availability: run `command -v fiss-lint` (or `which fiss-lint`).
   - If available: check version via `fiss-lint --version`.
   - If not found in PATH:
     - Check candidate local project binaries: `./bin/fiss-lint`, `/workspace/bin/fiss-lint`, `~/go/bin/fiss-lint`, `~/.local/bin/fiss-lint`.
     - If local binary exists, invoke it directly or add its containing directory to `PATH`.
     - If not found locally:
       - If Go toolchain is available (`command -v go`): install into the system via `go install github.com/AndreyVorozhko/fiss-lint/cmd/fiss-lint@latest` (or if inside the `fiss-lint` repository, compile with `go build -o ~/.local/bin/fiss-lint ./cmd/fiss-lint`).
       - If Go is unavailable: download the prebuilt binary from GitHub Releases for current OS/architecture into `~/.local/bin/fiss-lint` (or `/usr/local/bin/`) and run `chmod +x`.
       - If installation is blocked (e.g. no network, read-only filesystem), report `INSUFFICIENT_EVIDENCE` and request `fiss-lint` installation from the operator.
2. Identify repository root, applicable instruction files, current task/handoff state, user changes, available validation commands, and the logical location of operational artifacts. Resolve the handoff artifact in this order: explicit project path, shared task-artifact directory plus its default name, repository convention, then this skill default location `FISS/state/fiss-handoff.md`. Never create a second instance because another location was expected.
3. **Verify Existing FISS Root:**
   - Check whether `FISS/` exists and root files `FISS/INDEX.md` and `FISS/BOOTSTRAP.md` are present.
   - If missing: **HALT IMMEDIATELY**. Emit `FISS NOT INITIALIZED: invoke fiss-init to bootstrap the intellectual space.` Do not attempt to initialize FISS within `fiss-maintain`.
   - If present: inspect the root index, bootstrap, applicable overrides, and only the linked branches needed for this task.
4. Record a read-only baseline before mutation: relevant status/diff, affected paths, and observable evidence. Do not overwrite unrelated user changes.
5. If the baseline is ambiguous, an applicable rule is unavailable, or a source conflict is found, stop the affected mutation and report the ambiguity.
6. **Execute Phase 1: Lock before New Task Work:**
   - Before a new independent task, determine the state using the resolved handoff representation. Apply an applicable project-defined transition mechanism; otherwise, from `synchronized`, transition the handoff record to `pending` before substantive work, and **immediately author an atomic Git commit recording the closed gate (`fiss synchronization: pending`)**.
   - From `pending`, proceed only as a continuation of its identified work.
   - From `unresolved`, stop different independent work until the required resolution.
   - Do not leave the pending handoff uncommitted in the working tree across implementation commits.
   - If the record or state cannot be determined, stop and report the uncertainty.

---

## Handoff Gate and Transition Protocol

The handoff artifact records FISS synchronization, not a second task tracker. It references the task identity held by an external canonical tracker:

```text
task: <canonical task reference>
task status: in_progress | completed
fiss synchronization: pending | synchronized | unresolved
```

### Three-Phase State Machine

```text
 synchronized -> Phase 1 (Lock): record pending (GIT COMMIT: Gate Closed)
       ^                                  |
       |                                  | task implementation & 7-point refresh audit
       |                                  v
       |                     Phase 2 (Prepare): outcomes staged & fiss-lint clean
       |                                  |
       |                     [GIT COMMIT: Prepared State (pending)]
       |                                  |
       |                [Gate Release Policy: Human confirmation required (default)]
       |                      /                                    \
       |              DEFAULT (Human Decision)               EXPLICIT OVERRIDE (Autonomous)
       |                    /                                        \
       |        await operator verification                           \
       |        and explicit closing command                           \
       |                   |                                            |
       |           [Human Command / Acceptance]                         |
       |                   \                                            /
       |                    v                                          v
       +---------------- Phase 3 (Release): record synchronized (GIT COMMIT: Gate Opened)
                                          |
                          blocker requiring decision -> unresolved
                                          |
                             resolution -> pending -> synchronized
```

### Protocol Steps

#### Phase 1: Lock (Gate Closure)
- **Trigger:** Starting work on a new independent task from `synchronized`.
- **Action:** Update the handoff artifact (`task status: in_progress`, `fiss synchronization: pending`, pointing to the new canonical task reference).
- **Commit:** **Immediately author an atomic Git commit** before any substantive implementation commits:
  ```bash
  git add FISS/state/fiss-handoff.md
  git commit -m "chore(handoff): close transition gate (fiss synchronization: pending)"
  ```
  *(In projects with task tracking conventions, e.g., `chore(handoff): close transition gate (pending) . T-50`)*.
- **Invariant:** Leaving `fiss synchronization: pending` uncommitted across implementation commits is strictly prohibited.

#### Phase 2: Prepare (Context Refresh, Verification & Outcome Staging)
- **Trigger:** Implementation commits for the task are complete.
- **Audit:** Conduct the 7-point context refresh audit:
  1. Subject knowledge (domain rules, facts, constraints)
  2. Project knowledge (technical facts, architectural patterns, conventions)
  3. ADRs (architectural decisions, tradeoffs, lineage)
  4. Risks (potential failure modes, impacts, mitigations)
  5. Open questions (unresolved uncertainties, research gaps)
  6. Subject terminology (domain glossary entries)
  7. Project terminology (code/architecture glossary entries)
- **Integrate:** Integrate identified outcomes using specialized skills or `fiss-maintain`.
- **Verify:** Run `fiss-lint --strict .` to prove zero mechanical defects.
- **Stage Outcomes:** Document classified outcomes in the handoff record (`Capture here`, `Delegate`, `No persistence`).
- **Commit Prepared State:** Author an atomic Git commit recording outcomes while retaining `pending`:
  ```bash
  git add FISS/state/fiss-handoff.md FISS/
  git commit -m "chore(handoff): prepare context refresh and outcomes (pending confirmation) . T-<id>"
  ```
- **Gate Release Policy (Human Authority Invariant):**
  - **Standard Default:** Human confirmation is REQUIRED before transitioning to `synchronized`. Present the review surface / summary to the operator and halt. Do NOT open the gate autonomously.
  - **Autonomous Exception:** Proceed directly to Phase 3 ONLY if an explicit project override (`FISS/overrides/handoff.md`) or workflow documentation explicitly declares autonomous gate release.

#### Phase 3: Release (Gate Opening upon Human Authorization or Manual Action)
- **Trigger:** Explicit instruction from the operator to close the gate / accept the task, manual user commit, or explicit autonomous override.
- **Action:** Update handoff artifact (`task status: completed`, `fiss synchronization: synchronized`).
- **Commit:** **Author the concluding atomic Git commit**:
  ```bash
  git add FISS/state/fiss-handoff.md
  git commit -m "chore(handoff): open transition gate (fiss synchronization: synchronized) . T-<id>"
  ```

---

## Capture and Handoff

**First, classify the work:** Determine whether the completed work produced FISS-relevant outcomes. Consult `FISS/knowledge/project/work-classification.md` when it exists. If the work class is novel or ambiguous, update that document.

- **Operational work (no FISS-relevant outcomes):** Leaves synchronization state unchanged. No 7-point audit, no gate transitions, no handoff artifact updates required. Document the classification decision in the task completion report.
- **FISS-relevant work:** Requires handoff completion. Treat work completion as `pending` until handoff is complete.

For FISS-relevant work, inspect the actual result, not only the requested file diff. For every result with plausible durable value, assign exactly one class:

| Class | Action | Ownership |
|---|---|---|
| **Capture here** | Place or update it in FISS and integrate its navigation and source rule. Durable knowledge belongs in `knowledge/subject/` (`subject.md`) or `knowledge/project/` (`project.md`), never directly in `knowledge/`. Standalone human-oriented knowledge may belong in `human/knowledge/`; an HMM representation belongs in the composite area `human/hmm/` or single-file area `human/hmm.md` and is always derived. State registries belong in composite areas (e.g. `state/adr/INDEX.md`) or consolidated single files, never as loose files in `state/`. | `fiss-maintain` owns placement/integration. |
| **Delegate** | Hand semantic content to the specialized skill and ensure its resulting artifact can be integrated into FISS. | Specialized skill owns meaning; this skill owns integration. |
| **No persistence** | Record the explicit rationale in the current task report; do not create a permanent record merely to prove the classification. | No durable artifact required. |

No persistence is never an implicit “probably unimportant” choice. It requires observable grounds that the result cannot affect durable knowledge, current state, rules, decisions, navigation, canonical sources, operational-artifact relationships, or other FISS-relevant context. Record the explicit rationale in the current task report; do not create a permanent record merely to prove the classification. If classification cannot be made without deciding domain truth, escalate and leave the handoff `unresolved`; do not start the next task. A result is not synchronized until every durable result is captured or delegated and every no-persistence result is explicitly classified.

---

## Analyze before Mutation

**Step 0: Classify Work (FISS-Relevant vs Operational)**

Before applying handoff procedures, determine work classification:
1. Read `FISS/knowledge/project/work-classification.md` if it exists
2. Did this work change: domain rules, architecture, process, decisions, risks, FISS structure, or navigation?
3. If YES → FISS-relevant (proceed with full handoff protocol below)
4. If NO → Operational (document decision, leave state unchanged, finish)
5. If AMBIGUOUS or NOVEL work class → Update `work-classification.md` with the pattern

**For FISS-Relevant Work:**

Separate **evidence**, **decision**, and **mutation**. During evidence collection, do not edit files. Then produce a small decision set containing affected paths, affected invariants, preservation obligations, selected action, required approval, and verification command or observable check.

Use the smallest justified scope:
- If no durable result belongs in FISS and no FISS invariant is affected, finish with **FISS CHANGE NOT REQUIRED** and provide the classification evidence.
- For new knowledge, treat the selected material as canonical unless it is based on existing knowledge. If it is a restatement, summary, map, diagram, projection, or other derived representation, add `Derived from:` and direct Markdown links to every material source.
- For content changes, update only the canonical owner. If the changed reality is outside FISS, update the external source or report drift; do not rewrite FISS by age or guesswork. Search for materials that derive from the changed source and review them for required updates.
- If the same knowledge is maintained in several places, identify the established canonical source, convert intentional secondary representations to derived knowledge, and eliminate independent maintenance. If no source rule establishes the canonical source, report a conflict and stop the affected mutation.
- For navigation changes, preserve target, read condition, parent index, reachability, and backlinks.
- For a possible split, merge, deletion, or move, first inspect why the existing structure exists, including history and incoming references. A size signal alone is not a reason to fragment.
- For competing sources, apply the project's established source rule. Without one, emit **CONFLICT DETECTED**, show the conflicting sources and choices, and escalate; never synthesize a winner silently.

### Preservation-First Record

Before a structural mutation, state:

```text
Preserve: knowledge, historical meaning, incoming links, read conditions,
          canonicality, applicability, relationships, and reachability.
Change:   exact files and paths within the task scope.
Acceptable loss: only explicitly approved and documented loss.
```

---

## Maintain

Operate strictly within the established project workflow and handoff gate; do not inject new workflow mechanisms or alter project workflow policy during routine task maintenance. Apply one minimal logical mutation at a time. Keep indexes concise and use existing project conventions. Do not globally regenerate or re-style the space for a local defect.

For a single-file area becoming a composite area, use this gate:
1. **Expand**: create the directory and its `INDEX.md`; preserve the old file.
2. **Migrate**: move or extract content, preserve applicable read conditions, and update every incoming link to the new index. The initiator owns this migration.
3. **Contract**: only after fresh evidence shows the new route is reachable and no required reference targets the old file, remove or archive the old file according to project policy.

For historical decisions, preserve historical meaning. Supersede or deprecate with a new decision and a status link when the project supports that lifecycle; do not rewrite the old decision as if it always meant the new state. Correct factual errors only when the correction does not falsify the historical decision.

Mechanical link/path/navigation repairs may be autonomous when evidence is sufficient. Changes to authority, autonomy, approval, escalation, mandatory checks, or project behavior require the project's approval threshold. Deletion, unresolved canonical conflict, and destructive topology changes are stop conditions unless explicitly authorized.

For a batch or destructive migration, use a work packet with `Objective`, `Scope`, `Changes`, `Invariants`, `Preconditions`, `Validation`, `Stop conditions`, and `Recovery`. Validate the packet before execution and keep ownership of overlapping files unambiguous.

---

## Verify and Hand Off

**For Operational Work (No FISS-Relevant Outcomes):**
- Document the classification decision and rationale
- No handoff gate transitions required
- No 7-point audit required
- Report: `OPERATIONAL WORK: No FISS integration required`

**For FISS-Relevant Work:**

Choose verification based on the affected invariants and delegate mechanical checks directly to `fiss-lint`:

1. **Deterministic Verification via `fiss-lint`:**
   - Execute:
     ```bash
     fiss-lint --strict [target_path]
     ```
   - Exit code `0` confirms that all mechanical invariants (root structure, index syntax, link resolution, composite area indexes, reachability, area partitioning, and derivation markers) are clean.
   - If `fiss-lint` emits errors or warnings, resolve them before proceeding. Do not attempt manual link verification in place of the linter.
2. **Semantic and State Verification:**
   - Verify that changed artifacts exist, contain intended durable content, and are integrated into navigation.
   - For complex semantic audits or whole-space assessment, invoke the `fiss-validate` skill.
   - Verify that all durable outcomes are explicitly classified (`Capture here`, `Delegate`, `No persistence`) per the Principle 6 continuity mechanism.
   - Verify precedence, applicability, and semantic risk when overrides were changed.
3. **Gate Release Policy Evaluation:**
   - By default, retain `pending`, commit prepared state, present review surface / summary, and await operator instruction.
   - If explicit autonomous release override applies, author Phase 3 commit (`synchronized`).

Only after fresh command output from `fiss-lint` confirms zero defects and all outcomes are classified may you report `SYNCHRONIZED`. When awaiting human confirmation (standard default), report `PENDING_CONFIRMATION`; this preserves continuity and keeps the handoff gate locked until the operator accepts the task.

Report format:

```text
Work classification: FISS-relevant | operational
Synchronization: synchronized | pending (awaiting confirmation) | unresolved | unchanged (operational)
FISS conformance: verified | not verified | failed
FISS change: applied | not required | blocked
Gate release policy: human confirmation required (default) | autonomous (explicit override) | not applicable (operational)
Evidence: commands/checks (e.g. fiss-lint --strict), affected paths, and relevant results
```

---

## Additional Materials

- **`DESIGN.md`** — read when designing or revising the skill, explaining its conceptual model. Do not read for ordinary maintenance execution when this contract is sufficient.
- **`META.md`** — read when reviewing provenance, rationale, rejected alternatives, or validation status. It is not a runtime policy source.
- **`EXAMPLES.md`** — read when the task involves an ambiguous handoff classification, migration, canonical conflict, gate confirmation, or verification report. Skip it for an unambiguous local change.

These files explain or illustrate the contract. They never replace the critical invariants above.
