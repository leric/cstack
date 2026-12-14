# On-Demand Multi-Slice Topic Upgrade

Load this guide **only** when designing a product solution in `/cs-spec` reveals that delivering the full scope in one `/cs-build` would create excessive context cost, unwieldy workflow/state complexity, or too large a PR—or when resuming an existing multi-slice topic directory to spec its next queued slice.

For normal-sized changes, stay single-file (`<changes-dir>/YYYYMMDD-<change-slug>.md`).

## 1. Upgrade Protocol (With Explicit User Confirmation)

When proposing the split, confirm the vertical slice sequence with the user first, then upgrade `<changes-dir>/YYYYMMDD-<change-slug>.md` into `<changes-dir>/YYYYMMDD-<topic-slug>/` (preserving the original `YYYYMMDD-` creation date prefix, e.g. `20261202-billing-overhaul/`):

1. **Create `overview.md`**: Move the existing Explore content (Sections 1–2, including the full `PS-*` ledger and any `DT-*`) into `<changes-dir>/YYYYMMDD-<topic-slug>/overview.md` and append a thin **Slice Map** (below).
2. **Just-in-Time Spec (Anti-Waterfall)**: Materialize **only the next executable slice** (`01-<slice-slug>.md`) into a full Section 3 Behavior Spec (slice files keep numeric `<NN>-` ordering inside the dated topic directory and do not repeat the date prefix). Never pre-write detailed specs for queued slices—earlier slices produce practice discoveries during `/cs-build`, `/cs-reflect`, and `/cs-merge` that refine later slices.
3. **Register with Indentation in `.cstack/index.md`**: Keep the parent topic visible under `Active Changes` even between slices:
   ```markdown
   - `changes/YYYYMMDD-<topic-slug>/` *(multi-slice topic)* — `overview.md`
     - `01-<slice-slug>.md` (`speccing`)
   ```

## 2. Downstream Lifecycle & Resuming Queued Slices

Because normal changes stay single-file, other `cstack` skills do not repeat multi-slice rules—`overview.md` carries its own local lifecycle rules below so downstream skills discover them only when a multi-slice directory exists:

- **`/cs-build` & `/cs-reflect`**: Read the active slice file (`<NN>-<slice-slug>.md`) alongside `overview.md` (for shared Sections 1–2 and `PS-*`). Write Section 4 into the active slice file, leaving `overview.md` untouched (note any assumption revision affecting queued slices under `4.3 Spec Deviations & Hidden Why`).
- **`/cs-merge` (Intermediate slice — `queued` slices remain)**: Promote only the domain/behavior subset realized by this slice into Living Knowledge (never promote unrealized queued-slice concepts). Set the slice header to `Status: merged`, mark the slice `merged` in `overview.md` (adding a 1-line note under `Practice Notes from Merged Slices` if `4.3` revised shared assumptions), retain the slice file, and remove only its indented line from `.cstack/index.md` while keeping `overview.md` active.
- **`/cs-merge` (Final slice — no `queued` slices remain, or user closes topic)**: Route any parked `DT-*` topics from `overview.md`, verify every `PS-*` in `overview.md` was covered, routed, or dropped, mark both the final slice and `overview.md` `Status: merged`, remove the whole topic entry from `.cstack/index.md`, and retain `<changes-dir>/YYYYMMDD-<topic-slug>/`.
- **Resuming `/cs-spec` for the next queued slice**: Read fresh Living Knowledge first (reflecting earlier merged slices) alongside `overview.md` (including `Practice Notes from Merged Slices`), create only the next `<NN>-<slice-slug>.md`, mark it `active` in `overview.md`, and add its indented line under `YYYYMMDD-<topic-slug>/` in `.cstack/index.md`.

## 3. File Templates

### Appended to `<changes-dir>/YYYYMMDD-<topic-slug>/overview.md`
```markdown
## Slice Map (Just-in-Time Delivery Plan)
<!-- Multi-slice lifecycle: /cs-build & /cs-reflect operate on the active <NN>-*.md slice (reading Sections 1-2 here without editing overview.md). /cs-merge settles only realized slice truth, marks the slice merged here (+ Practice Notes if assumptions shifted), removes only the slice line from index.md while queued slices remain, and closes overview.md + DT-*/PS-* audit on the final slice. -->
| Slice | Goal | Assigned `PS-*` | Depends On | Status |
| :--- | :--- | :--- | :--- | :--- |
| `01-<slice-slug>.md` | <1–2 line deliverable value slice> | `PS-1, PS-2` | `—` | `active` |
| `02-<slice-slug>` | <1–2 line next slice> | `PS-3` | `01` | `queued` |

### Practice Notes from Merged Slices
<!-- Appended concisely by /cs-merge when a merged slice revises shared assumptions for queued slices -->
- (None yet)
```

### Active Slice File (`<changes-dir>/YYYYMMDD-<topic-slug>/<NN>-<slice-slug>.md`)
Do **not** duplicate Section 2 from `overview.md`. Reference it in the header, account for assigned `PS-*` in `Solution Coverage`, and explicitly list later-slice capabilities under `Out of Scope`:

```markdown
# Change Slice: <topic-slug> / <NN>-<slice-slug>

- **Status**: `speccing`
- **Parent Overview**: `overview.md` *(shared Sections 1–2, `PS-*` master ledger, `DT-*`)*
- **Related Living Knowledge**: <paths/links from index, or "Inherited from overview.md">
- **Assigned Proposals**: `PS-1, PS-2`

## 3. Product Design & Behavior Spec
...
```
