---
name: airic-memory
description: Treat persistent cross-agent memory like a Git codebase—plain Markdown documents plus a compact routing entry so any agent finds relevant context without bloating prompts or forcing a rigid note-taking system. Use when setting up a personal or project memory repository, co-designing a document layout and routing strategy, updating documents while keeping claims logically consistent, refactoring or pruning a cluttered memory repo, or running a fresh-eyes review to counter confirmation bias. Skip casual one-off chat trivia, execution-boundary workflow skills (use airic-skill-builder), and shared organizational Operating Models (use Airic Work / OME).
---

# Airic Memory (Memory as a Codebase)

Treat cross-agent memory the way experienced builders treat a **codebase**: important non-public information lives in plain Markdown documents under Git, and a compact **routing document** lets any agent quickly locate what matters to the current conversation.

Grounded in the **Context Minimization Principle (CMP)** and **Reflective Bootstrapping**—built to work cleanly across mature agents (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `SKILL.md`) with zero custom database or runtime.

## Mental model

Apply four simple principles whenever you set up, update, or maintain a memory repository:

1. **No one-size-fits-all taxonomy:** How people think varies wildly—some write atomic notes, others never take notes and work directly through finished artifacts (papers, specs, code) and dialogue. Never force a Zettelkasten or rigid schema onto the user. Co-design a layout and routing strategy that fits how *this* person works (or adapt a starter pattern), and refactor it whenever real use outgrows it.
2. **Routing over dumping (CMP):** Only a tiny routing entry (~30–60 lines) stays resident in context. Everything else loads on demand through clear topic/situation pointers. If a document is unreachable from the routing entry (or its linked indexes), it is dead code.
3. **Non-public signal & logical consistency:** Store only information strong foundation models cannot infer from public weights (your original theories, design choices, empirical findings, active constraints). When a new insight overturns an earlier document, reconcile or supersede the old claim—recording *why* it changed—so contradictory versions do not linger side by side.
4. **Keep thinking free & values live:** Never script how frontier models should think in open discussion, and never build a static "user psychological profile." Keep humans in plain prose while the agent handles mechanical linking, dates, and routing upkeep—marking chat-only conclusions honestly as unverified until tested against external reality.

## Operating modes

Pick the mode that matches the user's current need:

- **Setup (Co-design):** Design or adopt a repository structure, routing strategy, and cross-agent wiring tailored to how the user actually works. Consult [references/patterns.md](references/patterns.md) for optional starter layouts and host wiring recipes.
- **Update (Commit & Reconcile):** Distill non-public insights or artifact updates from a session into the repo, check for contradictions with existing docs, and update routing cleanly.
- **Refactor (Prune & Reorganize):** Clean up a growing repo like refactoring code—slim down bloated routing files, fix broken links, remove orphan or model-absorbed docs, and reshape folders when structure stops fitting.
- **Review (Fresh-Eyes Challenge):** Run an adversarial, fresh-eyes pass (ideally in a clean session or a different model family with external search) on core unverified claims to counter echo chambers and suggest concrete reality checks.

## Workflows

### 1. Setup — Co-design layout & routing
1. **Understand the user's natural style first:** Ask 2–3 brief questions (or infer from existing files): Do they take notes or mainly produce primary artifacts (papers, specs, code)? Do they want the default **Home Repo** setup (launching agents from one personal hub repo that routes to docs, `.agents/skills/`, and external/child codebases) or a single-project / global-pointer setup?
2. **Propose the smallest viable structure:** Sketch a minimal folder layout (often just 3–5 files to start) and a ~30–60 line root routing entry (`AGENTS.md` or `router.md`) pointing to both core docs and external/child repos. Offer optional starter patterns from [references/patterns.md](references/patterns.md) without forcing any of them.
3. **Wire cleanly:** Once approved, initialize the files (including `.agents/skills/` for personal skills if using a Home Repo) and explain or apply any host pointers without overwriting existing configs.

### 2. Update — Record changes & maintain consistency
1. **Filter ruthlessly:** Propose updating the repo *only* for non-public context that future sessions genuinely need (new/revised theories, key decisions, empirical findings, or major shifts). Skip routine chatter and generic knowledge base models already know.
2. **Check consistency before writing:** Inspect relevant existing docs via the routing entry. State explicitly whether the update **adds**, **narrows**, **revises**, or **supersedes** an existing document. When overturning an earlier decision or premise, check linked docs that depend on it and note *why* the change happened.
3. **Keep human burden low, provenance honest:** Draft crisp prose diffs, update routing links and absolute dates automatically, and keep chat-derived conclusions clearly distinguished from externally verified facts. Apply edits **only after explicit human approval**.

### 3. Refactor — Keep the repo lean like healthy code
1. **Audit reachability & bloat:** Check the routing entry's length, verify links resolve, flag unreachable orphan docs, spot overlapping or contradictory files, and flag generic advice newer models have already absorbed.
2. **Propose structural improvements:** Recommend concrete `PRUNE`, `MERGE`, `RELOCATE`, or layout-redesign moves—just like a code refactoring plan—and apply only what the user approves.

### 4. Review — Counter echo chambers with fresh eyes
1. **Surface unverified core bets:** Identify the repo's most load-bearing claims that rest only on internal reasoning (`self-reasoning` / untested assumptions) or have gone unchallenged for a long time.
2. **Challenge from outside the frame:** Either run a stripped, cold review directly (ignoring conversational warmth) or prepare a compact dossier for the user to drop into a **different model family** with web search enabled—asking for the strongest external counter-evidence, hidden shared assumptions, and 1–2 concrete real-world tests.

## Anti-patterns

Reject any proposal that:
- forces a rigid note-taking methodology or hand-filled metadata schema onto a user who does not work that way;
- appends conflicting claims without reconciling or superseding the outdated document;
- dumps full papers or raw transcripts into the resident routing file;
- scripts step-by-step generic thinking procedures or builds a static personality profile;
- silently edits persistent memory files without explicit human approval.

## Final check

Before finishing any Setup, Update, Refactor, or Review action, verify:
1. The layout and routing strategy match how the user actually works—zero unnecessary ceremony.
2. The resident routing document stays compact (~30–60 lines) and every active document is reachable from it.
3. Contradictions or overturned premises were explicitly surfaced and reconciled, with provenance kept honest.
4. No persistent file was modified without explicit human acceptance.
