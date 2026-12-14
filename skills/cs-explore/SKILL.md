---
name: cs-explore
description: Use when starting a fuzzy requirement, unfamiliar business domain, legacy overhaul, or user-proposed solution that needs real-world domain rules, terminology conflicts, and concrete examples clarified before product design (captures into a dated Change file). Skip when domain rules are already clear on a small Brownfield change (go straight to /cs-spec or /cs-build), or during open-ended brainstorming with no intent to build.
---

# `/cs-explore` — Problem & Domain Discovery

Understand the real-world problem and business domain faithfully **before** designing the software product.

## Core Stance & Guardrails

- **Model reality, not the product yet:** Uncover stakeholders, domain concepts, business rules, constraints, and existing workflows. Do **not** design UI, features, or internal code architecture here (that belongs to `/cs-spec` and `/cs-build`).
- **Facts first (minimal context slice):** Read `.cstack/index.md` (if present), relevant Living Knowledge, and the codebase selectively before questioning the user—extract only key domain concepts, rules, interfaces, and co-change hazards without dumping raw files into discussion, and never ask what code or docs already answer. If locating an existing domain concept or rule takes >3 failed or unrelated searches when `.cstack/index.md` lists an Active Change, silently append a 1-line `<ISO-timestamp> [MISSING_PATH] <concept> -> <detour> -> <actual location>` entry to `.cstack/friction.log`.
- **Capture proposed solutions faithfully (`PS-*`):** Record every user-proposed feature or mechanism verbatim with its underlying motivation (`PS-1`, `PS-2`, …). Never force abstract reframing or run condescending "why?" chains—probe concrete scenarios, exceptions, and failure modes instead.
- **Frontier grilling + anti-rubber-stamping:** Model open questions as a dependency tree; ask **only the current frontier** (settled upstream prerequisites), numbered with a concise **Recommended Answer**. Never ask leading yes/no confirmation questions or dump monolithic proposals that invite passive "LGTM"—frame high-impact choices with concrete trade-offs and stress-test them with counterexamples.
- **Inline persistence & confirmation gate:** Separate **Confirmed Facts** from **Open Assumptions**, flag terminology conflicts against Living Knowledge immediately, persist settled facts into the Change file **after every round** (never waiting until session end), and never auto-advance without explicit user confirmation.

## CStack Knowledge Contract (Living Knowledge + Delta + Merge)

- **Routing Index (`.cstack/index.md`)**: Thin context router listing (1) where **Living Knowledge** lives (user-defined layout—`docs/`, `GLOSSARY.md`, ADRs, etc.; never force a rigid folder structure), (2) **Changes Directory** (default: `.cstack/changes/`), and (3) **Active Changes** (`exploring` | `speccing` | `ready-to-build` | `reflected`; removed from `Active Changes` by `/cs-merge` while the dated Change file is retained with `Status: merged`).
- **Dated Single-File Change (`<changes-dir>/YYYYMMDD-<change-slug>.md`)**: Hold ALL in-flight exploration, product spec, and reflection clues for one change in **one Markdown file** (Sections 1–4), prefixed with its creation date (`YYYYMMDD-`). Do **not** scan retained `Status: merged` files as current truth—rely on `index` for `Living Knowledge` and `Active Changes` (consult merged files only when explicitly investigating past rationale).
- **Strict Delta + Merge**: Living Knowledge describes **current realized reality** only. Never write unimplemented plans or speculative domain changes into Living Knowledge during `Explore` or `Spec`; keep all deltas in the Change file until `/cs-build` → `/cs-reflect` → `/cs-merge` settles realized truth.
- **Lazy Bootstrap**: If `.cstack/index.md` is missing, create it on first write with this minimal skeleton (no extra empty folders or template docs):
  ```markdown
  # Knowledge Index

  ## Living Knowledge
  - (None registered yet — Greenfield or add pointers to existing docs/code)

  ## Changes Directory
  - Path: `.cstack/changes/`

  ## Active Changes
  - (None yet)
  ```

## Operating Procedure

1. **Orient:** Read `.cstack/index.md` (lazily bootstrap on first write if missing), relevant Living Knowledge, and the codebase. Resume an existing `<changes-dir>/YYYYMMDD-<change-slug>.md`, or create a concise dated kebab-case file (e.g., `20261202-auto-recommend-standards.md`) with `Status: exploring` and register it under `Active Changes` in `index`.
2. **Capture input & detect conflicts:** Record incoming `PS-*` proposals verbatim and check new terms against Living Knowledge for synonym drift, contradictions, or hidden constraints. *Multi-problem escape hatch*: only if the discussion spans multiple loosely-coupled problem areas, focus this session on one sub-domain and park the rest under `Deferred Topics` (`DT-*`) in Section 1 (noting linked `PS-*`) for `/cs-merge` to route—leaving vertical delivery slicing of a cohesive domain to `/cs-spec`.
3. **Grill the frontier in rounds:** Ask numbered frontier questions with recommended answers; stress-test rules via concrete counterexamples (*"Suppose `<scenario X>` happens—does rule Y hold?"*); update Sections 1–2 inline after each round.
4. **Exit gate:** Close only when domain rules, constraints, `PS-*` proposals, and remaining open assumptions are clear and the user **explicitly confirms** shared understanding. Summarize confirmed vs. open items and ask whether to proceed to `/cs-spec`, keep exploring, or stop.

## Output Skeleton (Sections 1 & 2 of `<changes-dir>/YYYYMMDD-<change-slug>.md`)

Preserve downstream Sections 3–4 if re-entering an existing Change:

```markdown
# Change: <change-slug>

- **Status**: `exploring`
- **Related Living Knowledge**: <paths/links from index, or "None (Greenfield)">

## 1. Problem & Proposed Solutions
- **Problem & Goal**: <Real-world problem, desired outcome, business context>
- **Stakeholders & Constraints**: <Key actors, responsibilities, hard constraints>
- **Proposed Solutions (Captured)**:
  - **PS-1**: <Faithful proposal> — *Underlying motivation*: <Why proposed>
- **Deferred Topics (Parked for Future Explore)** *(omit if none)*:
  - **DT-1**: <Parked sub-problem> — *Why parked*: <Out of focus / loosely coupled> — *Associated proposals*: `PS-*` *(or `None`)*

## 2. Domain Delta
### Concepts & Relationships
- **<CanonicalTerm>** *(new | refined | conflicts-with `<ExistingTerm>`)*: <Unambiguous meaning & links>

### Business Rules, Events & States
- <Rule, invariant, lifecycle state, or boundary condition verified via concrete examples>

### Existing Workflows & Practices
- <How work happens today, including pain points and exceptions>

### Confirmed Facts vs. Open Assumptions
- **Confirmed Facts**: <Verified domain truth>
- **Open Questions & Assumptions**: <Unresolved uncertainty, explicitly tagged unconfirmed>
```
