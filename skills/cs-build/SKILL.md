---
name: cs-build
description: Use when architecting, implementing, and verifying non-trivial backend, frontend, or full-stack code changes under the Context Minimization Principle (CMP)—planning structure inline, gating only unresolved What-level decisions, and building inside-out. Skip for trivial formatting, comment-only tweaks, mechanical dependency bumps, or pure exploration/design discussions.
---

# `/cs-build` — CMP-Driven Software Construction & Verification

Plan software structure cleanly in conversation using CMP, pause **only** on genuinely unresolved human-owned `What-level` gates, and execute inside-out implementation + owning-level verification so future modifications stay cheap to understand and route.

## Core Stance

- **Code is the primary design artifact:** Print a concise Quick or Full CMP build plan in conversation—do **not** write disposable design docs that duplicate code structure.
- **Gate on `What`, execute immediately on `How`:**
  - Unresolved `What-level` gate exists (or user asked for plan-only review) → present options with CMP trade-offs and **pause** on the gated decision; execute immediately once resolved.
  - Zero unresolved `What-level` gates → print the CMP plan inline and **proceed directly** into inside-out implementation and owning-level verification without waiting for rubber-stamping.
- **Non-goal:** Passing tests and checks verify contract conformance, not product-market fit, domain completeness, or uninspected non-functional attributes (security, load, concurrency).
- Skip full CMP planning on trivial formatting-only, comment-only, or mechanical dependency-bump edits.

## CMP Kernel & Domain Architecture Cases

Apply the **Context Minimization Principle (CMP)** as the governing engineering criterion:

> For the modifications a system must realistically support, prefer the design whose sufficient context is cheaper to acquire.

- **Two context-cost axes:**
  - **Depth**: How much context must be read—and how many untrustworthy boundaries crossed—to reason locally about a behavior.
  - **Breadth**: Whether a modifier can reliably discover the complete **Modification Closure** (every artifact that must change or be verified together).
- **Four Context Transformations:**
  - **Reduce**: Consolidate a scattered decision or duplicated state into one clear owner to shrink Modification Closure.
  - **Relocate**: Place volatile mechanism details behind a trustworthy contract so traversal stops at the boundary.
  - **Index**: Establish a discoverable route (naming, registry, key factory, or explicit closure index) when co-changing locations cannot be merged.
  - **Check**: Turn implicit assumptions into static types, exhaustive unions, contract/unit tests, or lint/dependency guards.
- **Boundary & abstraction trade-offs:** Every boundary adds **Boundary Cost** (learning its interface and edge behavior), **Carrying Depth** (extra hops that degrade into nominal indirection whenever the boundary fails to stop traversal), and **Conceptual Surface** (repo-wide vocabulary unrelated work must carry); only pay these when saved context cost exceeds them.
- **Wrong-shape vs. Unindexed-closure risk:** Balance **Wrong-shape Risk** (drawing the wrong seam early so later work must pierce or route around it) against **Unindexed-closure Risk** (letting an unnamed assumption spread so future modifiers cannot tell when their search is complete).
- **Policy vs. Mechanism:** Separate stable **Policy & Contracts** (invariants, rules, state transitions, client-owned boundaries) from volatile **Mechanism** (delivery, persistence, external SDKs, transport DTOs, UI primitives), keeping dependencies pointing inward toward stable policy and contracts.
- **Two distinct routes:** Discover **outside-in** from the natural entry point (spec, failing test, route, endpoint, rule) following local routing signals (imports, names, tests, comments, Architecture Map pointers) until ownership, coordinates, closure, and trustworthy stopping boundaries are clear; implement **inside-out** (policy and contracts before volatile mechanisms).
- **Boundary trust & semantic comments:**
  - Rate touched boundaries as **`trusted`** (carries a reliable semantic contract backed by types/tests/dependency rules—stop traversing here), **`verify`** (unverified trust—spot-check internals before relying on it), or **`untrusted`** (porous/bypassed boundary that can lie, forcing traversal through internals—read through and fix or flag).
  - Use **Semantic Comments** sparingly for only two purposes: **Semantic Contracts** (behavioral obligations at a boundary that types cannot express—e.g., error/retryability, side-effect guarantees, CSS stacking preconditions—so readers can stop at the boundary) and **Modification Closure Indexes** (lightweight textual pointers at an entry point mapping non-local co-changing sites/keys/schemas). Never write restatement comments (paraphrasing code) or excuse comments (justifying shortcuts).

### On-Demand Architecture Cases & Cross-Boundary Seam Rules

Load **only** the Case(s) matching the touched scope (honor established repo conventions in `.cstack/index.md` / Architecture Maps; skip heavy layering on small scripts or thin glue modules):
- **Backend, Services, APIs, Workers & Domain Modules** → [`references/cases/clean-architecture.md`](references/cases/clean-architecture.md)
- **Frontend & Interactive Client UI** → [`references/cases/frontend-architecture.md`](references/cases/frontend-architecture.md)
- **Full-Stack (Backend + Frontend together)** → Load **both** and enforce the **Cross-Boundary Seam**:
  1. Anchor both ends on one canonical contract (`packages/contracts`, OpenAPI/Protobuf/GraphQL/tRPC, or explicit cross-repo `Modification Closure Index`).
  2. Keep invariants and authorization authoritative on the server; project capability affordances and structured field/domain error codes (`UI hiding ≠ authorization`).
  3. Shape read/write contracts for the Spec's UX semantics (avoid request waterfalls; support idempotency, versioning, or undo for optimistic UI/autosave).
  4. Lock core domain policy + cross-end contract first, then build backend and frontend inside-out and verify end-to-end.

## Authority Boundary & Plan Modes

- **What-level (human gate if unresolved):** Product behavior, capability/use-case boundaries, state ownership host (URL vs. cache vs. store vs. local), port or cross-end contract semantics, shared Design System primitives/tokens, cross-module policy placement, dependency direction, or Greenfield topology. Already resolved when supplied by the user request, approved Change Spec (`changes/YYYYMMDD-<change-slug>.md`), or established repo rule.
- **How-level (proceed):** Working inside an authorized behavior, owner, boundary, contract, state host, token system, or placement rule.
- **Quick plan:** Clear intent & ownership, mechanism-only or policy-local, boundaries/contracts intact, no unresolved gate → state intent, active Case(s), placement, and inside-out steps inline, then build immediately.
- **Full plan:** Policy/state/contract/boundary changes, cross-layer or full-stack closure, Greenfield topology, unclear ownership, or unresolved gate → fill [`references/build-plan-template.md`](references/build-plan-template.md) inline (omitting empty rows); pause if gated, else build immediately.

## Operating Workflow

1. **Orient & plan:**
   - Check `.cstack/index.md` (routing index for canonical **Living Knowledge**—domain/behavior docs, `DESIGN.md`, and any **Architecture Map**, a compact context-routing index of owners, boundaries, and closures rather than an implementation mirror—plus **Active Changes**) and the active Change file (`<changes-dir>/YYYYMMDD-<change-slug>.md`, including any deferred `[R-*]` Refactor Proposal; ignore retained `Status: merged` files not listed under `Active Changes`).
   - Respect `Out of Scope` and escalate blocking product/UX ambiguity to `/cs-spec`. Read relevant Architecture Map entries (or inspect the codebase directly when none exists), stop at `trusted` boundaries, plan **Reduce / Relocate / Index / Check** and **Semantic Comments**, and print the Quick or Full plan.
2. **Build inside-out & log friction:** Implement policy/contracts before mechanisms per the active Case(s). If friction occurs when `.cstack/index.md` lists an Active Change, silently append a 1-line note (<50 words) to `.cstack/friction.log` so compaction never erases the signal:
   - `<ISO-timestamp> [MISSING_PATH] <concept> -> <detour> -> <actual location>` (>3 detours to find a concept or co-change site)
   - `<ISO-timestamp> [BOUNDARY_BYPASS] <source> -> <target>: <why boundary felt obstructive>` (bypassing a layer, port, primitive, or contract)
   - `<ISO-timestamp> [UNOWNED_CAPABILITY] <symbol@file>: <capability without clear canonical owner>`
3. **Verify at owning levels:** Run proportionate verification—pure unit tests (invariants/state machines), fake-port/hook/contract tests, adapter/integration tests, static type/lint/dependency checks, and **mandatory live browser verification** (Playwright / browser subagent / DevTools) whenever UI layout, CSS/tokens, stacking context, responsive behavior, routing, or hydration changed.
4. **Close out:** Do **not** mutate Living Knowledge or Architecture Maps as a side effect of building (unless explicitly bootstrapping an Architecture Map via [`references/architecture-map-template.md`](references/architecture-map-template.md)). Report changes, verification evidence, and durable routes added, then suggest running **`/cs-reflect`** while the execution trace is hot.
