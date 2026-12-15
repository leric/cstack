# Starter Patterns & Cross-Agent Wiring

Load this reference in **Setup** or **Refactor** mode when concrete starter layouts or multi-host wiring recipes help. Treat every layout below as a starting suggestion to adapt or replace—never a mandatory standard.

---

## 1. Three lightweight starter layouts (pick or mix freely)

### Pattern A: Primary-Works Index (Best for non-note-takers)
If you rarely take notes and your real thinking lives in finished or evolving artifacts (papers, specs, codebases, essays), do **not** maintain a separate note library. Keep only a tiny routing doc + 1-page briefs pointing to your real works:

```text
my-context/
├── router.md            # ~30–50 lines: topic → brief/repo pointer
├── briefs/              # 1-page compressed briefs of your core theories or projects
│   ├── cmp-brief.md
│   └── project-x.md
└── decisions.md         # Optional single running log of key shifts & why (newest first)
```

### Pattern B: Topic Docs Repo (Best for multi-project builders)
Organize by living topic documents—just like a clean `docs/` folder in a codebase—revising docs in place and archiving overturned ones in Git history or `archive/`:

```text
my-context/
├── router.md            # ~30–60 lines: observable topic → doc path
├── domains/             # One living doc per recurring topic or project
├── archive/             # Superseded docs kept only if needed as negative precedents
└── inbox/               # Rough drafts or periodic review outputs (excluded from router.md)
```

### Pattern C: Atomic Notes + Links (Best for people who enjoy Zettelkasten / evergreen notes)
For thinkers who naturally write and cross-link atomic notes across concepts, findings, decisions, and open questions:

```text
my-context/
├── router.md            # Resident register (~30–60 lines)
├── core/                # Stable 1-page conceptual foundations
├── notes/               # Atomic Markdown notes + notes/index.md (agent maintains links/dates)
└── inbox/               # Unreviewed reflection drafts & periodic red-team notes
```

---

## 2. Minimal routing document (`router.md`)

Keep the resident entry compact (~30–60 lines) so every session starts sharp without wasting context:

```markdown
# Context Router

## Working conventions
- Load only the brief/doc matching the current topic before going deep.
- If a new idea conflicts with an existing active doc, flag the tension explicitly.
- Keep chat-only inferences distinct from externally verified facts; never edit this repo silently.

## Topic routing
| When the conversation touches… | Read first |
| --- | --- |
| <topic / project / theory keywords> | `<relative-or-absolute-path.md>` |
| <recurring decisions / current status> | `<path.md>` |
```

---

## 3. Recommended workspace pattern: The Home Repo (Default)

The cleanest, lowest-friction way to run `airic-memory` and `airic-skill-builder` across multiple agents and multiple codebases is the **Home Repo** pattern: instead of launching agents inside isolated project folders and fighting symlinks, **launch your agent directly inside one private Home Repo** and treat your codebases as external/child resources pointed to from the root `AGENTS.md`.

```text
my-home-repo/                 # Launch Antigravity / Claude Code / Codex / Cursor here
├── AGENTS.md                 # Compact root router (~30–60 lines): briefs/docs + child repos map
├── briefs/  (or docs/)       # Your non-public briefs, ADRs, or notes (whichever layout fits you)
└── .agents/
    └── skills/               # Flat 1-level skills created/evolved via airic-skill-builder
        └── <skill-name>/SKILL.md
```

Example child-repo pointer table inside `AGENTS.md`:

```markdown
## External / Child Repositories
| Repo | Local path / URL | Domain & when to enter |
| --- | --- | --- |
| `airic-work` | `../airic-work` | Organizational OM runtime & research papers |
| `cstack` | `../cstack` | CMP software engineering skills & meta-skills |
```

Why this is the default:
- **Zero symlink ceremony:** Every mature agent natively discovers root `AGENTS.md` and `.agents/skills/<name>/SKILL.md` in the workspace root (add a tiny `CLAUDE.md` pointing to `AGENTS.md` if needed for Claude Code).
- **Cross-repo synthesis by default:** Your briefs, personal skills, and cross-project decisions live once in Git while the agent navigates child repos on demand.
- **No cross-workspace doc prompts:** Your memory docs sit inside the active workspace rather than outside a sandbox.

### Fallback: Global host wiring (when launching strictly inside a single sandboxed repo)

When you prefer launching an agent directly inside one isolated project directory, keep your private Git repo as the Single Source of Truth and wire a lightweight pointer into each host's global instructions:

| Host agent | Global instruction file (reference or include `AGENTS.md` / `router.md`) | Notes for sandboxed workspaces |
| --- | --- | --- |
| **Antigravity** | `~/.gemini/config/GEMINI.md` (or `AGENTS.md`) | Add repo to allowed read paths or multi-root workspace |
| **Claude Code** | `~/.claude/CLAUDE.md` | Reference path directly or include concise routing block |
| **Codex** | `~/.codex/AGENTS.md` | Reference path directly or mirror routing block |
| **Project-local** | `<project>/AGENTS.md` | Local repo docs always take precedence over global memory |

> **Tip:** When embedding routing lines into an existing global config file, wrap them in marker comments (`<!-- airic-memory:start --> ... <!-- airic-memory:end -->`) so future updates never clobber other host settings.

---

## 4. Fresh-Eyes Cross-Model Review prompt (optional)

When running **Review** mode periodically (e.g., monthly) to check for echo chambers, drop your core briefs or key active docs—without chat transcripts—into a **fresh session on a different model family** with external search enabled:

```text
Review these core claims and working documents with fresh eyes (no polite agreement).
1. Which claims rely only on internal reasoning without external or real-world validation?
2. Search external reality (literature, competing designs, failure cases) for the strongest
   counter-evidence against the top 2–3 claims.
3. What hidden assumption do multiple documents silently share?
4. Propose 1–2 concrete, low-cost real-world tests that could falsify these assumptions.
```
