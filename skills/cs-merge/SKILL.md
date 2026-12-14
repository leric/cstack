---
name: cs-merge
description: Stateless merge-time Living Knowledge governance and Change closeout skill for cstack. Maps a Change file and its Section 4 trace clues onto Living Knowledge targets via .cstack/index.md, reconciles against the final git diff to apply Touched-Slice Local GC (ADD, RESOLVE, COMPRESS, PRUNE, confirm-first REMIND), routes deferred refactors and topics, and closes out completed Change artifacts (marking them merged and removing them from Active Changes while retaining the dated decision log).
---

# `/cs-merge` — Living Knowledge Governance & Change Closeout

Settle a completed Change into canonical **Living Knowledge** (current-state project docs registered in `.cstack/index.md`) while executing **strict Touched-Slice Local Garbage Collection (Local GC)** so docs stay compact, current, and free of stale warnings, contradicted rules, or code restatements.

## Core Stance & Write Authority

- **Stateless & diff-verified:** Requires **no** memory of the coding session—work cleanly from `.cstack/index.md`, the active Change artifact (`YYYYMMDD-<change-slug>.md`, or `YYYYMMDD-<topic-slug>/<NN>-<slice-slug>.md` plus its multi-slice parent `overview.md`), `.cstack/friction.log` (if present), and the **final `git diff`**. Final shipped code and tests are ground truth; verify every Spec claim and Section 4 reflection clue against them before touching docs (never promote unrealized queued-slice concepts into Living Knowledge).
- **Touched-Slice Local GC only:** Inspect **only** Living Knowledge files/sections referenced by the Change (`Related Living Knowledge`, `overview.md`, Section `4.2` Touched Knowledge Slice, Section `4.3` Trace Clues) or mapped from `.cstack/index.md` for touched concepts/modules. Never scan the entire repo.
- **Single owner of Living Knowledge routing:** Map realized domain, behavior, visual, and architecture deltas onto `.cstack/index.md` targets—never restate code structure, signatures, or diff history.
- **Proposal-only by default (zero writes):** Present a compact grouped plan with short IDs (`M-*` merge doc edits, `A-*` advisory reminders, `R-*` deferred Refactor Proposals from Section `4.1`, `DT-*` Deferred Explore Topics from Section 1 / `overview.md`) so the user can approve selectively (`all`, `M-1, M-3`, `confirm A-1`, `DT-1 -> new explore stub`); execute edits and closeout **only after explicit authorization**.

## Governance Actions (see [`references/governance-actions.md`](references/governance-actions.md))

- **`ADD`**: Minimal realized domain/product/architecture truth and hidden *Why* (`4.3 Spec Deviations`) placed in the right Living Knowledge target.
- **`RESOLVE`**: Surface conflicts between Living Knowledge, final code, or concurrent direct human edits (check `git log` / current text) with file/line evidence and a recommended verdict.
- **`COMPRESS`**: Rewrite touched sections with 3+ piecemeal caveats into one cohesive current-state rule/table, and flag fragile prose rules that should sink into static types, tests, or lint (the Context Minimization Principle's `Check` move).
- **`PRUNE`**: Propose direct deletion **only** when verified against final code/tests as *obsolete/dead*, *contradicted/superseded*, or *internalized into code* (prose warnings now enforced by types/tests/encapsulation).
- **`REMIND` (Confirm-first advisory)**: For unverified `4.2 Read & Unused (Zero-Utility)` or coarse-routing observations, surface a brief reminder—never auto-propose deletion without explicit user confirmation.

## Workflow

1. **Load & reconcile:** Read `.cstack/index.md`, the active Change file (gracefully degrading if `/cs-reflect` was skipped), `.cstack/friction.log`, and `git diff <base>...HEAD`. Reconcile Spec/trace clues against final code/tests (for multi-slice topics, only the domain subset realized by this slice), verify every `PRUNE` directly in code/tests, and check touched docs for concurrent direct human edits (`RESOLVE`, never silently overwrite).
2. **Plan Touched-Slice GC & route deferred items:** Draft grouped `ADD / RESOLVE / COMPRESS / PRUNE` edits and `REMIND` advisories strictly within the Touched Slice. Ensure zero silent loss on deferred items:
   - **Deferred Refactors (`[R-*]` in Section `4.1`)**: Route every `pending` or `defer-to-followup` item (or reverted `fixed-in-branch` item) to one of: a new dated follow-up Change stub (`<changes-dir>/YYYYMMDD-<refactor-slug>.md` containing the copied `[R-*]` details, `Status: ready-to-build`—or `exploring` if `what-level` is unresolved—registered under `Active Changes` in `.cstack/index.md`), a row under `Known Boundary Debts` in a registered Architecture Map, an external issue, or `wont-fix`.
   - **Deferred Explore Topics (`[DT-*]` from Section 1 / `overview.md`)** *(on single-file or final-slice closeout)*: Route each parked topic to a new dated Change stub (`<changes-dir>/YYYYMMDD-<topic-slug>.md` with `Status: exploring`, problem summary, why parked, and linked `PS-*` Proposed Solutions, registered under `Active Changes` in `.cstack/index.md`), an external issue, or `wont-do`. On final-slice closeout, also verify every `PS-*` Proposed Solution in `overview.md` was covered, routed, or explicitly dropped.
3. **Human gate → Apply & close:** Present the grouped plan using [`references/merge-report-template.md`](references/merge-report-template.md). After authorization:
   - Apply approved Living Knowledge edits (plus confirmed `REMIND` actions) and deferred `[R-*]` / `[DT-*]` routes;
   - Register any newly created Living Knowledge paths in `.cstack/index.md` and close out Change artifacts while **retaining dated files by default** (delete **only** if the user explicitly asks):
     - *Single-file Change*: set header `Status: merged` (do not rename), remove from `Active Changes` in `index`, retain `<changes-dir>/YYYYMMDD-<change-slug>.md`.
     - *Intermediate multi-slice (`queued` slices remain)*: set slice header `Status: merged`, mark slice `merged` in `overview.md` Slice Map (adding a 1-line note under `Practice Notes from Merged Slices` if `4.3` revised shared assumptions), retain the slice file and remove only its indented slice line under the topic entry in `index` (e.g., `  - \`01-<slice-slug>.md\``), keeping `overview.md` active and noting the next queued slice for `/cs-spec`.
     - *Final multi-slice (no `queued` slices remain, or user closes topic)*: set final slice (and `overview.md` if present) `Status: merged`, remove the topic & slice from `Active Changes` in `index`, retain `<changes-dir>/YYYYMMDD-<topic-slug>/`.
   - Remove consumed `.cstack/friction.log` entries and any disposable `.cstack/sketches/` HTML files belonging to this Change (if present, leaving entries/sketches from other active changes intact).
