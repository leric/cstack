---
name: cs-spec
description: Product Design and Behavior Specification skill for cstack. Creatively designs target product models, responsibilities, external behaviors, Solution Coverage, and Out of Scope guardrails into a single-file Change spec ready for development.
---

# `/cs-spec` — Product Design & Behavior Specification

Design how the target system *should* work based on domain reality and product goals—defining responsibilities, workflows, external observable behaviors, and explicit boundaries.

## Core Stance & Guardrails

- **Design the product, not a mirror of legacy reality:** Unlike `/cs-explore`, `Spec` is creative design—reshape workflows, redistribute responsibilities across Users, Software, AI Agents, and External Systems, and introduce cleaner product abstractions.
- **External observable behavior only:** Specify observable outcomes, state transitions, permissions, failure semantics, and acceptance scenarios—**never** internal code structure, fragile file paths, or implementation mechanics (those belong to `/cs-build`).
- **Facts first & Brownfield fast-path:** Read `.cstack/index.md`, relevant Living Knowledge, and any existing Change file first *(if resuming a multi-slice `YYYYMMDD-<topic-slug>/overview.md` for its next queued slice, read [`references/multi-slice.md`](references/multi-slice.md))*. On a small, well-understood Brownfield change invoked directly without `/cs-explore`, inspect the repo, create `<changes-dir>/YYYYMMDD-<change-slug>.md`, register it in `index`, and fill concise Sections 1–2 inline (`## 1. Problem & Proposed Solutions`: Problem/Goal, Stakeholders/Constraints, `PS-*` Proposed Solutions; `## 2. Domain Delta`: Concepts, Business Rules, Confirmed Facts vs. Open Assumptions); if unfamiliar domain rules or major terminology conflicts surface, pause and recommend `/cs-explore`.
- **Frontier grilling & inline persistence:** Ask only the current decision frontier—unresolved questions whose upstream prerequisites are already settled—numbered with concise Recommended Answers and trade-offs. Clearly separate Confirmed Facts, Product Design Choices, and Unvalidated Hypotheses. Persist settled choices into Section 3 after every round. *Oversized-solution escape hatch*: only if the designed solution is too large for a single `/cs-build`, read [`references/multi-slice.md`](references/multi-slice.md) to propose upgrading to a `YYYYMMDD-<topic-slug>/` directory (`overview.md` + just-in-time active slice).
- **Mandatory `PS-*` Solution Coverage & `Out of Scope`:** Account for **every** `PS-*` (**Proposed Solution** captured in Section 1, or assigned to this slice in `overview.md`) using one of five dispositions (`Fulfilled as proposed`, `Met via alternative`, `Adjusted / Dropped (agreed)`, `Deferred (Slice N / DT-*)` where `DT-*` is a Deferred Explore Topic, or `Unresolved`)—**never silently drop a user proposal**. Explicitly list excluded features, edge cases, and later-slice items under `Out of Scope`.

## CStack Knowledge Contract (Living Knowledge + Delta + Merge)

- **Routing Index (`.cstack/index.md`)**: Thin context router listing (1) **Living Knowledge** locations (user-defined layout), (2) **Changes Directory** (default: `.cstack/changes/`), and (3) **Active Changes** (`exploring` | `speccing` | `ready-to-build` | `reflected`; removed from `Active Changes` by `/cs-merge` while the dated file is retained with `Status: merged`).
- **Dated Single-File Change (`<changes-dir>/YYYYMMDD-<change-slug>.md`)**: Hold ALL in-flight exploration, product spec, and reflection clues in **one Markdown file** (Sections 1–4), prefixed with `YYYYMMDD-` *(upgraded to `YYYYMMDD-<topic-slug>/` only per `references/multi-slice.md`)*. Do **not** scan retained `Status: merged` files as current truth. Set status to `speccing` on entry and `ready-to-build` on confirmation (mirroring status in `index`).
- **Strict Delta + Merge**: Living Knowledge describes **current realized reality** only. Never edit Living Knowledge directly or pre-plan doc updates during `Spec`; keep all deltas in the Change file until `/cs-merge`.
- **Lazy Bootstrap** *(when invoked directly)*: If `.cstack/index.md` is missing, create it on first write with `# Knowledge Index` (`## Living Knowledge`, `## Changes Directory` → `.cstack/changes/`, `## Active Changes`)—no extra empty folders or template docs.

## On-Demand UI Cases

- **Interactive UX & Clickable Prototyping** → Load [`references/cases/interactive-ux.md`](references/cases/interactive-ux.md) **whenever the Change adds or modifies any user-facing screen, layout, form, table, navigation, or interactive workflow** (Web, Desktop, Mobile, or rich TUI—both Greenfield and Brownfield). Use it routinely to give the user something directly visible and clickable (disposable HTML wireframe under `.cstack/sketches/`) so they can verify whether it is actually what they want and articulate requirements clearly, while covering existing UI primitives, spatial continuity, non-happy-path UI/URL states, and UX-driven cross-end expectations.
- **Visual Direction & Style System** → Also load [`references/cases/visual-design.md`](references/cases/visual-design.md) for 0→1 Greenfield UI or visual redesigns without a mature Design System (aligning via a disposable HTML Style Tile under `.cstack/sketches/`). Skip on routine Brownfield UI features.
- **Headless Backend / API / CLI** → Skip both UI cases.

## Exit Gate

Close only when behaviors, edge cases, `PS-*` coverage, Product Decisions, and `Out of Scope` are unambiguous and the user **explicitly confirms** the spec. Set status to `ready-to-build` (in the Change file and `.cstack/index.md`), summarize the spec, and ask whether to proceed to `/cs-build`.

## Output Skeleton (Section 3 of `<changes-dir>/YYYYMMDD-<change-slug>.md`)

Preserve Section 4 if re-entering an existing Change *(for multi-slice topics, follow [`references/multi-slice.md`](references/multi-slice.md))*:

```markdown
## 3. Product Design & Behavior Spec

### Product Model & Responsibilities
- **Product Abstractions**: <Concepts introduced or reshaped>
- **Role Division**: <What Users, Software (Client vs. Server), AI Agents, and External Systems own>

### Target Workflows
1. <Target flow, decision points, and authority boundaries>

### Behavior Specification & Acceptance Scenarios
- **<Capability / Behavior Name>**:
  - *Behavior & Rules*: <Observable outcomes, state transitions, permissions, error semantics>
  - *Concrete Scenarios*: Given <context>, when <action>, then <observable outcome> (+ edge/failure cases)

### Solution Coverage
| Proposal ID | Summary | Disposition | Rationale / Mapped Behavior |
| :--- | :--- | :--- | :--- |
| `PS-1` | <Original proposal> | `Fulfilled as proposed` / `Met via alternative` / `Adjusted or dropped` / `Deferred (Slice N / DT-*)` / `Unresolved` | <Why & where addressed> |

### Product Decisions
- **Decision**: <Choice> — *Alternatives*: <...> — *Rationale*: <...>
- **Open Question** *(if any)*: <Unresolved choice & agreed validation/deferral>

### Out of Scope
- <Explicitly refused feature, edge case, legacy behavior, or later-slice capability>
```
