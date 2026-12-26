# Examples

> **File status:** Non-normative illustrative examples. Not a normative runtime override of `SKILL.md`.

## Example 1: Three-Phase Handoff Gate (Default Human Confirmation Flow)

Standard working-tree-only flow: the operator reviews prepared outcomes and explicitly authorizes Phase 3 before the gate opens.

### Phase 1: Lock (Before Substantive Work)
Update `FISS/state/fiss-handoff.md` and leave in the working tree:

```markdown
# FISS Task Handoff

work item: https://taiga.example.com/project/myproject/us/51
fiss synchronization: pending

## Outcomes Summary
- Captured: None
- No persistence: None
```

*(Do not run `git add` or `git commit` autonomously. If the project commits gate phases, suggest the commit command in `Notice`.)*

### Implementation Phase
Implement code, tests, and documentation changes (keeping operational plans/drafts strictly outside `FISS/`).

### Phase 2: Prepare (Context Refresh & Verification)
1. Run the 7-point context refresh audit and update canonical FISS documents.
2. Verify mechanically:
   ```bash
   fiss-lint --strict .
   # Output: clean (exit code 0)
   ```
3. Update `FISS/state/fiss-handoff.md` while keeping `pending`:
   ```markdown
   # FISS Task Handoff

   work item: https://taiga.example.com/project/myproject/us/51
   fiss synchronization: pending

   ## Outcomes Summary
   - Captured: Updated FISS/knowledge/project/architecture.md and workflow.md
   - No persistence: Routine install-script formatting check
   ```
4. Present the Human Review Surface and halt:
   ```text
   Maintenance: pending_confirmation
   Work classification: work_item
   FISS synchronization: pending
   FISS conformance: verified (fiss-lint --strict: clean)
   FISS change: applied
   Gate release policy: human confirmation required (default)
   Evidence: fiss-lint --strict . (exit code 0: clean)
   Affected paths:
   - FISS/knowledge/project/architecture.md
   - FISS/knowledge/project/workflow.md
   - FISS/state/fiss-handoff.md
   Notice: Review prepared updates and confirm Phase 3 release. If your project commits gate phases, you may commit these exact paths after review.
   ```

### Phase 3: Release (Upon Explicit Human Confirmation)
After the operator approves, update `FISS/state/fiss-handoff.md` in the working tree:

```markdown
# FISS Task Handoff

work item: https://taiga.example.com/project/myproject/us/51
fiss synchronization: synchronized

## Outcomes Summary
- Captured: Updated FISS/knowledge/project/architecture.md and workflow.md
- No persistence: Routine install-script formatting check
```

```text
Maintenance: synchronized
Work classification: work_item
FISS synchronization: synchronized
FISS conformance: verified (fiss-lint --strict: clean)
FISS change: applied
Gate release policy: human confirmation required (default)
Evidence: fiss-lint --strict . (exit code 0: clean)
Affected paths:
- FISS/state/fiss-handoff.md
Notice: Gate opened in working tree; ready for operator commit if Git is used.
```

---

## Example 2: Autonomous Release via Skill Override (`FISS/overrides/skills/fiss-maintain.md`)

When `FISS/INDEX.md` links to `FISS/overrides/INDEX.md`, which registers `FISS/overrides/skills/fiss-maintain.md` explicitly authorizing autonomous release:

1. **Phase 1 (Lock):** Set `work item` and `fiss synchronization: pending` in `FISS/state/fiss-handoff.md` (working tree).
2. **Implementation:** Complete code and tests.
3. **Phase 2 (Prepare):** Run the 7-point audit, integrate outcomes, run `fiss-lint --strict .` (exit `0`), record `Captured` / `No persistence`, and check gate policy → explicit autonomous override detected.
4. **Phase 3 (Release):** Proceed directly to `fiss synchronization: synchronized` in the working tree (no intermediate halt and no autonomous Git commit):
   ```text
   Maintenance: synchronized
   Work classification: work_item
   FISS synchronization: synchronized
   FISS conformance: verified (fiss-lint --strict: clean)
   FISS change: applied
   Gate release policy: autonomous (FISS/overrides/skills/fiss-maintain.md)
   Evidence: fiss-lint --strict . (exit code 0: clean)
   Affected paths:
   - FISS/knowledge/project/architecture.md
   - FISS/state/fiss-handoff.md
   Notice: Released autonomously per FISS/overrides/skills/fiss-maintain.md (routed via FISS/overrides/INDEX.md); edits left in working tree.
   ```

---

## Example 3: Invocation on Uninitialized Repository

When `fiss-maintain` runs in a repository missing `FISS/INDEX.md` (or `FISS/BOOTSTRAP.md`), halt immediately without mutating files:

```text
Maintenance: blocked
Work classification: n/a
FISS synchronization: n/a
FISS conformance: n/a
FISS change: blocked
Gate release policy: n/a
Evidence: FISS root missing (FISS/INDEX.md not found)
Affected paths:
- none
Notice: Invoke fiss-init to bootstrap a conforming FISS v1.0.0 intellectual space.
```

---

## Example 4: Operational Request vs. Work Item with No FISS-Relevant Outcomes

### 4a. Read-Only / Operational Request (No Gate Transition)
A formatting-only or read-only lookup request that produces no FISS-relevant outcomes and uncovers no unexpected useful context leaves `synchronized` unchanged:

```text
Maintenance: operational_noop
Work classification: operational
FISS synchronization: unchanged
FISS conformance: n/a
FISS change: not_required
Gate release policy: n/a
Evidence: operational no-op (formatting-only change; no durable context or invariant affected)
Affected paths:
- none
Notice: none
```

### 4b. Locked Work Item That Produced No FISS-Relevant Outcomes
A work item transitioned `FISS/state/fiss-handoff.md` to `pending`, then investigation proved no durable knowledge, rules, or state needed updates. Under the default release policy (`human confirmation required`), it still passes through Phase 2 and awaits operator confirmation before opening the gate:

1. **Phase 2 (Prepare):** Run `fiss-lint --strict .` (exit `0`), record explicit `No persistence` rationale while retaining `fiss synchronization: pending`, and halt with `Maintenance: pending_confirmation` presenting the rationale to the operator.
2. **Phase 3 (Release):** After explicit operator confirmation, transition `FISS/state/fiss-handoff.md` from `pending` to `synchronized` in the working tree:

```markdown
# FISS Task Handoff

work item: https://taiga.example.com/project/myproject/us/52
fiss synchronization: synchronized

## Outcomes Summary
- Captured: None
- No persistence: Confirmed existing retry behavior already matches FISS/knowledge/project/architecture.md; no blockers remain
```

```text
Maintenance: synchronized
Work classification: work_item
FISS synchronization: synchronized
FISS conformance: verified (fiss-lint --strict: clean)
FISS change: not_required
Gate release policy: human confirmation required (default)
Evidence: fiss-lint --strict . (exit code 0: clean)
Affected paths:
- FISS/state/fiss-handoff.md
Notice: Work item yielded no FISS-relevant outcomes; after operator confirmation of the explicit No persistence rationale, transitioned from pending to synchronized in working tree.
```

---

## Example 5: Specialized Skill Authoring Integrated as `Captured`

When an architecture decision requires ADR authoring during Phase 2:

1. Invoke the specialized skill (e.g., `adr-maintain`) to author the ADR semantics.
2. **Do not close the gate while the artifact is unintegrated** — keep `fiss synchronization: pending` (or `unresolved` if blocked).
3. Integrate the finished ADR into its canonical location and register it in `FISS/state/adr/INDEX.md`.
4. Verify with `fiss-lint --strict .` (exit `0`).
5. Record the final outcome strictly under `Captured:` in `FISS/state/fiss-handoff.md`:
   ```markdown
   ## Outcomes Summary
   - Captured: Integrated ADR-014 into FISS/state/adr/014-queue-retry.md and FISS/state/adr/INDEX.md (authored via adr-maintain)
   - No persistence: None
   ```

*(Passing authoring to a specialized skill is a Phase 2 execution step, not a final handoff outcome class.)*

---

## Example 6: Single-File to Composite Migration

Before migrating a growing single-file area into a composite area, state the `Preservation-First Record`:

```text
Preserve: old content, all incoming links, read condition, historical meaning, canonicality, reachability
Change: create area/INDEX.md, extract coherent child documents, repoint all incoming links
Acceptable loss: none without explicit project approval
```

Execute strictly in order:
1. **Expand:** create `area/INDEX.md` while keeping the original file intact.
2. **Migrate:** move content into child `.md` files and repoint every incoming link to `area/INDEX.md`.
3. **Contract:** remove or archive the old file only after fresh `fiss-lint --strict .` output confirms reachability and zero broken links.

---

## Example 7: Canonical Conflict (`unresolved` Transition)

When an external tracker and `FISS/state/current.md` disagree and no `source rule` exists, stop the conflicting mutation and set `fiss synchronization: unresolved` (blocking start of other independent work items):

```markdown
# FISS Task Handoff

work item: https://taiga.example.com/project/myproject/us/53
fiss synchronization: unresolved

## Outcomes Summary
- Captured: None
- No persistence: None
```

```text
Maintenance: unresolved
Work classification: work_item
FISS synchronization: unresolved
FISS conformance: not_verified (blocked by unresolved canonical conflict)
FISS change: blocked
Gate release policy: n/a
Evidence: CONFLICT DETECTED between external tracker and FISS/state/current.md (no source rule)
Affected paths:
- FISS/state/fiss-handoff.md
Notice: Do not merge values or select by timestamp. Once resolved by a project source rule or human decision, transition either unresolved → pending (if work continues) or unresolved → synchronized (if synchronization is complete).
```

---

## Example 8: Verification Failure and Repair

When `fiss-lint --strict .` reports a broken index link (`FISS-R006`):

```bash
fiss-lint --strict .
# Output:
# FISS/knowledge/INDEX.md:14: [FISS-R006] (error) Index link 'project/area/missing.md' does not resolve to an existing file
# Exit code: 1
```

`fiss-maintain` keeps the gate locked (`pending`), repairs the broken route or target file, and reruns verification until clean:

```bash
fiss-lint --strict .
# Output: clean
# Exit code: 0
```
