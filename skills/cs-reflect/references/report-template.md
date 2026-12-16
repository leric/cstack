# Post-Change Design Reflection

Keep concise; use `—` where a field does not apply. Perform **zero writes** until the user approves at the Human Review Gate.

## Trace Coverage & Route
- **Coverage**: Live route `<available | partial>`, `.cstack/friction.log` `<used | None>`, `.cstack/boundary-history.md` `<N lines for touched boundaries | None>`, gaps `<None | ...>`
- **Route & Closure**: Entry point & signals → misleading paths/corrections → final co-change closure & verification used

## CMP Checks

| Check | Result | Evidence | Future Risk | Level |
| :--- | :--- | :--- | :--- | :--- |
| Missing Path | `found \| not-found \| unknown` | | | `how \| what \| —` |
| Boundary Bypass | `found \| not-found \| unknown` | | | `how \| what \| —` |
| Unowned Capability | `found \| not-found \| unknown` | | | `how \| what \| —` |
| Costly Compliance | `found \| not-found \| unknown` | | — | — |

## Refactor Proposals (`[R-*]`)
*(Write `None — no actionable structural friction found` when the three fidelity checks are `not-found`.)*
- **`[R-1]` `<Check>`** — `<file/module>` (`<how-level | what-level>`): <Symptom & CMP root cause> *(+ earlier boundary-history lines, if any)* → **Proposal** *(+ options/trade-offs if `what-level`)* → **Recommended**: `fix now` | `defer-to-followup` | `reopen /cs-spec or /cs-explore`

## Fit Observations (`[F-*]`)
*(Costly Compliance only; at most two; write `None` when `not-found`. Observation and question only—no drift diagnosis, no proposed shape.)*
- **`[F-1]`** — `<boundary | unit set>`: **Observed**: <what following the design cost, as trace facts> · **History**: <`first sighting` | N earlier lines: date, evidence, disposition> · **Question**: <open question in domain language>

## Practice Discoveries (Human Sync)
*(Non-obvious surprises invisible in `git diff` alone; write `None` otherwise.)*
- **Expected vs. actual**: <...> — **Evidence & scope**: <...>

## Section 4 Handoff Preview (for `/cs-merge`)
- **Target**: `<changes-dir>/YYYYMMDD-<change-slug>.md` *(or `Fast Path — compact Change file` / `None — zero-overhead Fast Path`)*
- **4.2 Touched Knowledge Slice**: *Read & Used*: <...> · *Contradicted / Stale*: <...> · *Read & Unused*: <...>
- **4.3 Trace Clues**: *Spec Deviations & Hidden Why*: <...> · *Contradicted / Code-Internalized*: <...> · *Exception Hotspots & Structural Routes*: <...>
- **Boundary history lines to append** (`.cstack/boundary-history.md`): <one per `[F-*]` and per `found` Boundary Bypass / Unowned Capability, or `None`>

## Human Review Gate
1. **Refactors**: Which `[R-*]` items to execute now (and which option if `what-level`), vs. `defer-to-followup` or `wont-fix`?
2. **Fit Observations**: For each `[F-*]`—`noise` (one-off), `watch` (keep recording), or `redesign` (deferred to `/cs-explore` through Section 4.1)? Every answer is recorded in `.cstack/boundary-history.md`.
3. **Merge Handoff**: Confirm writing Section 4 (`4.1–4.3`) to the Change file *(Living Knowledge remains untouched until `/cs-merge`)*.
