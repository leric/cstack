# Compilation Standard

Use this standard in **Build** and **Audit** modes to judge whether an Agent Skill (or multi-skill kit) is non-redundant against strong models, crisp in attitude or non-public criteria, boundary-honest, context-cheap, and coherent.

This standard evaluates whether a skill is fit for reviewed adoption. It does not prove real-world effectiveness; only observed use can test that.

---

## 1. Strong-model absorption gate & two durable skill shapes

Foundation models steadily absorb public textbooks, generic best practices, and verbose tutorials explaining *how* to think. A durable skill supplies **scenario context, attitude, or non-public criteria**—never a lecture on how a capable model should do its job.

Before drafting, classify the skill into one of two model-scaling-proof shapes:
1. **Mode / Attitude Switcher (~20–60 lines):** Overrides the model's polite RLHF default by declaring the exact interaction stance, focus, and stopping rule for this moment (e.g., adversarial design interrogation, Socratic teaching, strict spec-vs-diff code review, fresh-eyes assumption challenge). Stronger models never absorb this because *which attitude you want right now* is unspecified user intent, not an intelligence gap.
2. **Execution Boundary, Non-Public Criteria & Proven Best Practices (~50–120 lines):** Encodes real-world side-effect guardrails, local invariants, `what-level` human gates, genuinely **non-public** frameworks (detailed while absent from public model weights, ready to compress to handles once absorbed), **proven current best practices** that reliably prevent failure modes today (exploit during execution; improve or retire via `Evolve` rather than hoping the model improvises mid-task), and **compact output skeletons** (~15–25 lines) that serve as high-density factor checklists and cross-skill handoff interfaces. *(For cross-agent personal/project memory repositories, use `airic-memory`.)*

Keep origins visibly distinct during drafting and review:
- **External / source doctrine** vs. **executable translation** vs. **non-public personal/project delta** vs. **practice-earned learning**.

---

## 2. Intervention-moment slicing & boundary honesty

A skill must own **one coherent intervention moment** and name the nearest responsibility it must not absorb:
- **Concrete host frame:** Names the working context assumed (e.g., an existing Clean Architecture repo, a live post-change trace).
- **Explicit Non-goals:** States what the skill cannot prove or decide.
- **Explicit Skip conditions:** Frontmatter `description` clearly excludes trivial, mechanical, or open-thinking tasks.
- **No chapter mirroring:** Never split a skill kit by book table of contents. Most methodologies compile into 1–5 intervention-moment skills.

---

## 3. Causal distinctions, Deletion Test & contrasting situations

Flat checklists degrade into floating abstractions or Goodhart-style literalism when reality shifts slightly off script. Keep only distinctions tied to **expected downstream consequences** and **load-bearing details** that flip the next move.

- **The Deletion Test (with two explicit protections):** Walk through prose and ask: *If I delete this, does the agent's observable behavior actually change?* Cut **no-ops**, **sediment** (layered patches), and **redundancy** (rules duplicated across sibling skills). However, do **not** over-prune two high-leverage elements:
  1. **Compact output skeletons / factor checklists:** A short (~15–25 line) structural skeleton is often the highest-density way to specify *which factors must be considered* and stabilize cross-skill handoffs.
  2. **Proven current best practices:** Do not expect an agent to invent a better working procedure mid-task—keep proven practices that prevent real failure modes *today*, and leave improving or retiring them to **Evolve (Reflective Bootstrapping)** once evidence shows newer models no longer need them.
- **Cold-Read & Organic Validation (anti-context-leakage):** Interactive drafting and review revisions leak chat context in two opposite ways—re-check against a **cold reader** with zero memory of the session (especially after incorporating review feedback):
  1. **Unspoken premises / insider shorthand:** Could a cold reader decode every non-public term, rationale, and boundary without guessing? If not, state the load-bearing distinction explicitly or cut the shorthand.
  2. **Phantom rebuttals (revision residue):** Does any negation or disclaimer merely argue against a discarded earlier draft or mid-chat correction that no longer exists in the text? Keep a "not X, do Y" contrast *only* when a fresh agent would otherwise default to X (a plausible shortcut or recurring mistake); if X only existed in an earlier draft, delete the rebuttal and state Y directly.
  When validating a skill live, test it in a **fresh session with an organic task prompt** (no meta cues like "follow this skill" or "eval") so drafting warmth and observer effects do not create false positives.

Before presenting any new or substantially revised skill, run **2–4 concrete contrasting situations**:

| Contrast type | What it tests |
| --- | --- |
| **Trigger vs. Skip** | An execution moment that must activate the skill vs. a nearby trivial or open-thinking task that must skip it |
| **Anti-Default Fork** | A case where a strong base model without the skill takes a plausible shortcut, while this skill's non-public constraint steers it to the right boundary |
| **Consequence Flip** | Two near-identical cases differing in one load-bearing detail that flips the action or verdict |
| **Proceed vs. Human Gate** | Authorized `how-level` execution vs. an unresolved `what-level` decision requiring a pause with concrete options |

Revise or discard the skill if a strong generic agent without it would behave identically.

---

## 4. Skill anatomy, two budgets & progressive disclosure (CMP for skills)

Every skill trades off two finite budgets—choose invocation mode deliberately:
- **Model-invoked** (keeps `description` visible to the model): spends per-turn **context load**; front-load the sharpest trigger words, keep one clear trigger per branch, and avoid synonym padding.
- **User-invoked** (e.g., `disable-model-invocation: true`, invoked explicitly via slash command or a router skill): spends **zero context load** at the cost of human **cognitive load**—often ideal for explicit Mode/Attitude Switchers.

| Surface | What belongs here | What does NOT belong here |
| --- | --- | --- |
| **Frontmatter `description`** | Front-loaded trigger situations, concrete inputs/signals, and explicit skip boundaries (or disabled for user-invoked skills) | Marketing slogans, vague summaries, or synonym padding |
| **`.agents/skills/<name>/SKILL.md`** (~20–60 lines for Mode Switchers; ~50–120 lines for Execution/Non-Public skills; **1-level flat**) | Governing stance/criterion, 2–4 load-bearing distinctions, proven current best practices, compact output skeleton (~15–25 lines when specifying required factors/handoffs), authority boundary, context pointers into `references/`, anti-patterns, final check | No-op paragraphs, multi-page templates, exhaustive rubrics, textbook summaries, or changelogs |
| **`references/`** | Templates, detailed rubrics, domain cases, worked examples loaded on demand via explicit context pointers | Always-required core rules (keep a crisp summary in `SKILL.md`) |
| **`scripts/` (optional)** | Deterministic validators, linters, or formatters that beat LLM guesswork | Orchestration wrappers that belong to the host agent |

---

## 5. Whole-kit coherence, maturity honesty & failure modes

For multi-skill kits (such as `cstack`): ensure non-overlapping triggers, consistent terminology, crisp file/context handoffs, and minimal context closure.

Keep review state and empirical maturity separate: **`drafted`** → **`accepted`** → **`exercised`** → **`refined`**. Never present an accepted or unexercised skill as battle-tested.

**Reject or revise any draft exhibiting:**
- **Scripted thinking bloat:** Prescribes generic thinking steps for open discussion.
- **Shared-context leakage:** Relies on insider terms/premises from the drafting chat that turn hollow when read cold, or retains **phantom rebuttals** arguing against a discarded draft or chat correction rather than a mistake a fresh agent would actually make.
- **Textbook duplication:** Restates public knowledge a capable foundation model already holds.
- **Ceremony bloat:** Forces heavy templates on small local edits or re-asks settled decisions.
- **Unattributed filler / premature runtime invention:** Papers over source gaps with generic advice or invents custom agent infrastructure when open `SKILL.md` + `references/` suffice.
