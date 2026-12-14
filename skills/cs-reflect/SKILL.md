---
name: cs-reflect
description: Post-change design reflection, refactoring, and trace-capture skill for cstack. Reflects directly on the hot live execution trace after implementation to diagnose Missing Path, Boundary Bypass, and Unowned Capability, draft and execute user-approved refactors, sync practice discoveries with the human, and record Section 4 clues for /cs-merge.
---

# `/cs-reflect` — Post-Change Design Reflection, Refactoring & Trace Capture

Audit how a completed change affected future changeability **while the live execution trace is still hot**, synchronize non-obvious practice discoveries with the human, execute approved refactors in-branch, and record ephemeral trace clues (`Section 4`) for `/cs-merge`.

## Core Stance & Write Authority

- **Live trace is the primary observation surface:** Searches, files opened, misleading docs, dead ends, corrections, and placement uncertainty already sit in live context. Do **not** reconstruct the task from `git diff` alone or rerun broad searches; use diff/files only to verify specific uncertain facts. Read `.cstack/friction.log` if present; if neither covers part of the route, state the gap explicitly and mark affected checks `unknown`.
- **Report-only by default (zero writes):** Diagnose, draft concrete `[R-*]` Refactor Proposals, preview Section 4 clues, and **pause** at the Human Review Gate. Execute approved refactors and write Section 4 **only after explicit authorization**.
- **Stay out of the Architect's Chair:** Never introduce a new concept, owner, boundary, or placement rule without human approval, and **never edit Living Knowledge** (canonical current-state docs such as `docs/`, `GLOSSARY.md`, `DESIGN.md`, or Architecture Maps) or close out the Change file here—doc routing, Touched-Slice Local GC (updating/pruning touched docs), and closeout belong strictly to `/cs-merge`.
- Skip trivial formatting-only, generated-only, or routine test-summary tasks.

## CMP Diagnostics & Evidence Contract

Evaluate changeability via the **Context Minimization Principle (CMP)**: good design minimizes the context a future modifier must acquire—both **Depth** (how much context and how many untrustworthy boundaries must be read to reason locally) and **Breadth** (how reliably one can discover the full **Modification Closure**, i.e., every artifact that must change or be verified together).

Run the three CMP checks (**Missing Path**, **Boundary Bypass**, **Unowned Capability**) using [`references/checks.md`](references/checks.md) and [`references/principles.md`](references/principles.md), reporting for each:
- `result`: `found` | `not-found` | `unknown`
- `evidence`: concrete events from live trace / `.cstack/friction.log` (separate facts from inference; wide search or many changed files alone do not fire a check)
- `future-risk`: plausible way a later modifier could omit, bypass, or duplicate behavior
- `confidence`: `high` | `medium` | `low`
- `level`: `how-level` | `what-level` (when action is proposed)

## Workflow

1. **Observe route & modification closure:** Recall entry point, docs opened, misleading paths, corrections, and the complete co-change closure. Check `.cstack/friction.log` and the active Change file from `.cstack/index.md` (`YYYYMMDD-<change-slug>.md`, or active slice `YYYYMMDD-<topic-slug>/<NN>-<slice-slug>.md` plus its multi-slice parent `overview.md`).
2. **Diagnose & draft `[R-*]` Refactor Proposals:** For each actionable issue, state symptom, CMP root cause (Depth/Breadth), concrete refactor route, authority level (`how-level` vs. `what-level` with options), and recommended disposition (`fix now` vs. `defer-to-followup`). Flag product/domain flaws for `/cs-spec` or `/cs-explore` rather than hiding them behind code abstractions.
3. **Sync non-obvious practice discoveries:** Surface surprises the human would miss from `git diff` alone (hidden tool/runtime constraints, invalidated assumptions, expectation gaps)—or report `None`.
4. **Capture ephemeral clues for `/cs-merge`:** Extract only what `Sections 1–3` (Problem/Domain/Spec) + `git diff` cannot see (`4.2` & `4.3` below—including any practice discovery that revises a shared assumption in `overview.md` for multi-slice topics), without pre-planning Living Knowledge file layouts.
5. **Human review gate → Execute approved actions:** Present the concise report using [`references/report-template.md`](references/report-template.md). Once authorized:
   - Execute `fix now` refactors, rerun owning-level verification (including live browser check if UI changed), and mark them `fixed-in-branch`;
   - Write `## 4. Reflection & Merge Handoff` into the active Change file (`<changes-dir>/YYYYMMDD-<change-slug>.md` or `<changes-dir>/YYYYMMDD-<topic-slug>/<NN>-<slice-slug>.md`, leaving `overview.md` untouched) and set `Status: reflected` in both the Change file and `.cstack/index.md`.
   - *Fast-path (no prior Change file)*: Lazily create a compact `<changes-dir>/YYYYMMDD-<change-slug>.md` (`Status: reflected`, 2-line context summary, Section 4) and register it in `index` **only** when `defer-to-followup` refactors or non-empty `4.2`/`4.3` clues remain; otherwise keep zero file overhead and remove only this task's consumed `.cstack/friction.log` entries (leaving entries from other active changes intact).

## Output Skeleton (Section 4 of active Change file)

```markdown
## 4. Reflection & Merge Handoff

### 4.1 Design Friction & Refactor Proposals
- **[R-1] `<Missing Path | Boundary Bypass | Unowned Capability>`** — `<file/module>` (`<how-level | what-level>`)
  - **Symptom & Evidence**: <Concrete friction observed in live trace / friction.log>
  - **CMP Root Cause & Future Risk**: <Elevated context cost & how a future modifier could fail>
  - **Refactor Proposal**: <Target owner, boundary/contract change, co-change closure>
  - **Disposition**: `pending` | `fixed-in-branch` | `defer-to-followup` | `wont-fix`

### 4.2 Touched Knowledge Slice
- **Read & Used**: `<doc/path#section>` *(or `None`)*
- **Contradicted / Stale**: `<doc/path#section>` — <what conflicted> *(or `None`)*
- **Read & Unused (Zero-Utility)**: `<doc/path#section>` — <why loaded & likely obsolete vs. coarse index> *(or `None`)*

### 4.3 Trace Clues for `/cs-merge`
- **Spec Deviations & Hidden Why**: <Intentional mid-coding changes to Sections 2–3, non-obvious constraints, or multi-slice `overview.md` assumption revisions, or `None`>
- **Contradicted Claims**: <Doc claim X vs. realized code/truth Y (`<file#L..>`), or `None`>
- **Code-Internalized Guardrails**: <Prose rules now enforced by types/tests/encapsulation (`<evidence>`), or `None`>
- **Exception Hotspots & Structural Routes**: <Doc sections with 3+ caveats or durable new ports/boundaries/owners, or `None`>
```
