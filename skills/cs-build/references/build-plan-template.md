# Full Build Plan Template

Print inline in conversation (never as a separate design doc). Omit empty rows/sections.

## 1. Intent, Spec Anchor & Active Case(s)
- **Change / Case(s)**: `<.cstack/changes/YYYYMMDD-<slug>.md | Direct request>` · `<clean-architecture | frontend-architecture | full-stack | direct-cmp>`
- **Target & preserved behavior**: <Intended change; invariants to preserve; `Out of Scope` guardrails>
- **Settled decisions & ambiguities**: <Resolved choices; escalate blocking product/UX ambiguity to `/cs-spec`>

## 2. Context Route & Modification Closure
- **Entry & stopping boundaries**: <Natural entry point → routing signals → `trusted` stopping boundaries; excluded regions & why>
- **Routing friction**: <None, or gaps logged to `.cstack/friction.log`>

| Artifact | Role | Change / Verify | Why in Closure |
| :--- | :--- | :--- | :--- |
| | `primary / seam-contract / sibling / downstream / verify` | | |

## 3. CMP Placement & Boundaries
*(Tag concerns using active Case tags plus `cross-end-seam`, `ownership-needed`, or `placement-review` when applicable. For full-stack changes, include the **Cross-Boundary Seam** row.)*

| Concern / Boundary | Tag & Owner / Layer | Trust | CMP Move & Planned Action | Authority |
| :--- | :--- | :--- | :--- | :--- |
| | | `trusted / verify / untrusted` | `Reduce / Relocate / Index / Check` — <action> | `how-level / resolved what / unresolved what` |

- **Unresolved human gates**: `None — proceeding directly to inside-out build` *(or list Decision, Options + CMP trade-offs, and safe independent `how-level` work)*

## 4. Inside-Out Execution & Owning-Level Verification
- **Build sequence**: <Policy/contracts (and Cross-Boundary Contract if full-stack) → outer mechanisms/wiring>
- **Verification (owning level)**: <Unit / fake-port / contract / integration / static checks + **mandatory live browser check** if UI layout, CSS/tokens, stacking, routing, or hydration changed>
- **Semantic comments & later map impact**: <Semantic Contracts / Closure Indexes to add; Architecture Map updates deferred to `/cs-merge`, or `None`>
- **Status**: `building now` | `paused at unresolved What-level gate` | `return to /cs-spec` | `inspect more context`
