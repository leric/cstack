# Worked Case Study: From CMP Theory to Canon Brief & Execution-Boundary Skills

This case study shows how an original, multi-chapter software design theory—the **Context Minimization Principle (CMP)**—cleanly splits across the two durable roles that survive strong-model scaling:
1. a **1-page Canon Brief** for unconstrained open-ended discussion across any agent; and
2. focused **execution-boundary skills** (`clean-architecture-planner` and `post-change-design-reflection`, later evolved into `cstack`) strictly for moments when an agent edits real codebases.

---

## The raw source (Non-public original theory)

**CMP** is a multi-chapter software-design theory covering:
- Core thesis & five connected claims
- Depth & Breadth of context cost
- Context Transformation (Reduce, Relocate, Index, Check)
- Context Routing & Boundaries
- Architecture styles, testing, and trade-offs

**What naive compilation gets wrong:**
- Turning CMP into a 400-line textbook summary wastes context and changes nothing.
- Turning CMP into a scripted "thinking methodology" for brainstorming fights frontier models' unconstrained reasoning.

---

## Separating Open Thinking from Execution Boundaries

### 1. For open discussion → `canon/cmp-brief.md` (~1 page, zero workflow scripting)
Because CMP is a **non-public original theory**, future discussions should start fluent in its core claim and exact vocabulary (`modification closure`, `depth vs. breadth`, `policy vs. mechanism`) without re-reading the full book.
- Put those distinctions and a pointer to the full text into a compact **1-page Canon Brief** linked from `router.md`.
- Do **not** attach rigid brainstorming steps or "thinking templates"—once the frontier model has the 1-page Canon Brief, unconstrained intelligence applies CMP naturally in architecture, product, or paper discussions.

### 2. For real codebase modification → Execution-Boundary Skills
When an agent actually **modifies a real repository**, unconstrained chat alone tends to skip verification, blur policy with infrastructure, or silently make `what-level` product changes. Here, execution-boundary skills earn their context cost:

- **Slice by intervention moment (not book chapters):**
  - **Before coding → `clean-architecture-planner`:** Context acquisition, concern classification, dependency-direction checks, and inside-out planning.
  - **Right after coding → `post-change-design-reflection`:** Hot-trace maintainability audit while searches, dead ends, and shortcuts remain in live context.
- **Bind to a concrete host frame + explicit Non-goals & Skip conditions:**
  - `clean-architecture-planner` narrows CMP to repositories *already using Clean Architecture / Hexagonal / Ports & Adapters* ("Do not use this skill to decide whether to adopt Clean Architecture") and skips formatting-only, comment-only, or generated-only edits.
  - `post-change-design-reflection` audits future changeability and routing friction, explicitly disclaiming product-model optimality.
- **Compress into causal consequences + hard execution distinctions:**
  - *Governing criterion:* For realistic modifications, prefer the design whose sufficient context is cheaper to acquire.
  - *Load-bearing distinctions:* **Policy (inward)** vs. **Mechanism (outward)**; **Outside-in discovery** vs. **Inside-out implementation**; **What-level (human gate)** vs. **How-level (agent proceeds)**.
  - *Post-change diagnostics:* Observe live trace first (never reconstruct routes from `git diff` alone); check **Missing Path**, **Boundary Bypass**, and **Unowned Capability**.
- **Adaptive ceremony & progressive disclosure:**
  - `Quick plan` vs. `Full plan`; `Report mode (default)` vs. `Repair mode (explicit authorization)`.
  - Both `SKILL.md` files stayed ~70–90 lines; templates and rubrics moved into `references/` loaded on demand; missing trace spans marked `unknown`.

### 3. Evolve through real practice (Reflective Bootstrapping)
- `post-change-design-reflection` fed repeated routing failures back into project overlays (`architecture-map.md`, `AGENTS.md`) or skill revisions behind human review.
- Real project friction later drove those two execution skills to compound into **`cstack`** (5 coordinated coding skills: `/cs-explore`, `/cs-spec`, `/cs-build`, `/cs-reflect`, `/cs-merge`) with lightweight file handoffs and merge-time local garbage collection—still with zero custom agent runtime.

---

## Contrasting situations (verifying behavioral difference)

1. **Open thinking vs. Execution skill:** Discussing how CMP relates to organizational operating models → load `canon/cmp-brief.md` and think freely (*skip* `clean-architecture-planner`). Adding a new payment provider touching use-case ports and webhook adapters → *trigger* `clean-architecture-planner`.
2. **Proceed vs. Human Gate:** Implementing a repository adapter behind an approved port → *`how-level`, proceed*. Changing whether a use case allows partial refunds → *unresolved `what-level`, pause with concrete options*.
3. **Hot trace vs. Diff reconstruction:** Remembered taking 8 searches to locate a hidden event handler → reports `Missing Path = found` with that exact route as evidence. In a fresh session after compaction → marks route coverage incomplete and affected checks `unknown` instead of inventing evidence from `git diff`.
