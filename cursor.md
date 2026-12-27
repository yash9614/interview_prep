# Cursor / Grok Build for Interview Prep & Building Projects

**Grok Build** (formerly Cursor) is an AI-powered code editor and agentic coding environment. It combines a VS Code-based IDE with strong tab completion, inline edits, and a powerful Agent that can plan, edit across files, run tools, and iterate. As of November 30, 2026, Cursor was rebranded to Grok Build; the core desktop experience (editor + Agents Window) remains familiar while new terminal (TUI) and multi-agent features were added.<grok type="render_inline_citation" citation_id="13" />

This guide is tailored for interview preparation and practical project building (especially AI/ML/data roles). It focuses on using the Agent effectively with Rules, Plan Mode, and review workflows.

**Primary resources**
- Official docs (Agents Window): https://docs.grok.com/build
- Rules: https://docs.grok.com/build/agents-window/rules
- Downloads: https://cursor.com/downloads
- Grok API overview: https://docs.grok.com/overview

---

## How to Go About Learning & Using Grok Build (Cursor)

### Prerequisites
- Comfortable with VS Code / basic IDE navigation and git.
- Can read Python and/or JavaScript/TypeScript.
- A Grok Build / Cursor plan (free tier exists; paid plans unlock more models and cloud agents).

### Recommended Learning Path
1. **Foundations** — Install, open a project, understand Agents Window vs editor, tab completion, and basic Agent chat.
2. **Rules & Context** — Project rules (`.mdc`), `AGENTS.md`, user rules, and how context is injected.
3. **Agent Workflows** — Plan Mode, multi-file edits, review diffs, and verifying changes yourself.
4. **Advanced** — Skills, MCP, subagents, worktrees, cloud agents, and combining with other tools (e.g. Claude Code).
5. **Practical Builds** — Use it on the projects in `MUST_DO_PROJECTS.md` or your own portfolio pieces.

### Key Concepts to Master Early
| Concept              | Why it matters                                      |
|----------------------|-----------------------------------------------------|
| Agents Window        | Main interface for multi-agent tasks and review     |
| Plan Mode            | Agent researches and writes an editable plan first  |
| Rules (`.mdc`)       | Persistent instructions injected into Agent context |
| `AGENTS.md`          | Simple plain-markdown project instructions          |
| Apply modes          | Always / Intelligent / File globs / Manual (@)      |
| Tab completion       | Fast multi-line predictions (rules do not affect it)|
| Diff review          | Always inspect and verify changes before accepting  |
| Cold start           | Rules / `AGENTS.md` give consistent context each session |

### Practical Getting-Started Steps
1. Download and install from https://cursor.com/downloads (or the current Grok Build app).
2. Open a practice project folder.
3. Open the Agents Window (`Cmd/Ctrl+Shift+P` → Open Agents Window) or use the side chat.
4. Create a basic `AGENTS.md` or a project rule (see templates below).
5. Start small: ask the Agent to add a simple endpoint or function and review the diff.
6. Use Plan Mode (Shift+Tab or the Plan option) for anything larger than a small edit.
7. Always run the code and tests yourself before accepting changes.

### Starter Templates

**Simple `AGENTS.md` (plain markdown, always loaded):**
```markdown
# Project: [Name]

## Overview
[1-2 sentence description]

## Tech Stack
- Backend: FastAPI, SQLAlchemy, Pydantic
- Frontend: React / Vanilla JS
- Testing: pytest / vitest

## Commands
- Run: `uv run uvicorn app.main:app --reload`
- Tests: `uv run pytest`
- Lint: `uv run ruff check .`

## Rules
- Use type hints
- Prefer async where appropriate
- Write tests for new endpoints
- Never commit secrets
- Ask before large architectural changes
```

**Example Project Rule (`.cursor/rules/general.mdc`):**
```markdown
---
description: Core coding standards for this project
alwaysApply: true
---

- Use type hints on all functions
- Prefer explicit error handling
- Keep functions focused and under ~50 lines when practical
- Reference existing patterns in the codebase instead of inventing new ones
```

**File-scoped rule example (`.cursor/rules/react.mdc`):**
```markdown
---
globs: src/**/*.tsx, src/**/*.ts
alwaysApply: false
---

- Use functional components and named exports
- Prefer composition over prop drilling
- Co-locate styles or use Tailwind consistently
```

---

## Must-Do’s When Using Grok Build / Cursor

- **Review every diff** — Agent proposes changes; you accept, edit, or reject. Never blindly accept large changes.
- **Use Plan Mode for non-trivial work** — Let it research and propose steps you can edit before it writes code.
- **Write focused rules** — Keep under 500 lines. Split by concern. Add a rule only when the Agent repeats the same mistake.<grok type="render_inline_citation" citation_id="1" />
- **Prefer `AGENTS.md` for shared conventions** — It works across many agents (Cursor, Claude Code, others). Use `.mdc` rules for Cursor-specific scoping (globs, intelligent apply).
- **Verify yourself** — Run the app, tests, and linter after changes. “Done” by the Agent ≠ “verified” by you.
- **Manage context** — Long chats degrade quality. Start fresh sessions or use compaction when available.
- **Commit rules** — Put `.cursor/rules/` and `AGENTS.md` in git so the team (and future you) benefits.
- **Combine tools** — Use Cursor for fast navigation, tab completion, and visual review; use Claude Code (or the TUI) for longer autonomous agent loops when helpful.
- **Check official docs regularly** — Features, apply modes, and the Agents Window continue to evolve.

---

## Rules in Depth

Rules give the Agent persistent instructions without repeating them in every chat. They are injected at the start of the model context.<grok type="render_inline_citation" citation_id="1" />

### Types of Rules
| Type            | Location                          | Scope                  | Notes                                      |
|-----------------|-----------------------------------|------------------------|--------------------------------------------|
| Project Rules   | `.cursor/rules/*.mdc`             | This repo (git)        | Version-controlled; four apply modes       |
| User Rules      | Customize → Rules                 | All your projects      | Personal preferences                       |
| Team Rules      | Grok Dashboard (Team/Enterprise)  | Organization           | Can be enforced                            |
| `AGENTS.md`     | Project root or subfolders        | This repo              | Plain markdown, no frontmatter; simple     |

### Apply Modes (for `.mdc` Project Rules)
- **Always Apply** (`alwaysApply: true`) — Every session. Keep these short.
- **Apply to Specific Files** (`globs` set) — When a matching file is in context (e.g. `src/**/*.tsx`).
- **Apply Intelligently** (`description` set, no globs) — Agent decides based on the description.
- **Apply Manually** — Only when you `@-mention` the rule.

Plain `.md` files inside `.cursor/rules/` are ignored by the Agents Window (they lack frontmatter). Use `AGENTS.md` for plain markdown.

### Best Practices
- One concern per rule. Split large ones.
- Point to real files with `@path` instead of copying code (Agent reads on demand).
- Put must-always-follow content in the rule body itself.
- Start with `AGENTS.md` or a single always-apply rule; add more only when needed.
- Flat `.cursor/rules/` folder is simplest (subfolders work but less necessary).

Legacy single `.cursorrules` file is deprecated; migrate to `.mdc` or `AGENTS.md`.

---

## Workflows

### Recommended Daily Workflow
1. Open project in Grok Build / Cursor.
2. For small changes: use tab completion or short Agent chat + review.
3. For features: switch to Plan Mode, refine the plan, then let Agent implement and review diffs.
4. Run tests and the app yourself.
5. Commit only verified work.

### Combining with Claude Code
- Cursor/Grok Build excels at fast iteration, visual diffs, and tab completion.
- Claude Code (CLI or extension) is strong for longer multi-file agent loops and terminal-driven tasks.
- Shared rules: put common conventions in `AGENTS.md` (or import via rules). Avoid simultaneous edits on the same files (use git worktrees for parallel work).
- Both support MCP for external tools (GitHub, etc.).

### Cloud Agents & Multi-Agent
- Cloud agents can continue work while your laptop is closed and open PRs.
- The rewritten Agents Window supports managing many agents in parallel.
- Mention `@Build` (post-rebrand) in Slack/Teams/GitHub for team collaboration on agent sessions.

---

## FAQ

**Q: What is the difference between Cursor and Grok Build?**  
A: Cursor was rebranded to Grok Build on November 30, 2026. The desktop IDE experience is largely continuous; new Agents Window, TUI, and multi-agent features were introduced under the new name. Plans and models largely carried over.<grok type="render_inline_citation" citation_id="13" />

**Q: Do rules affect tab completion?**  
A: No. Rules apply to Agent (chat). Tab completion is separate.

**Q: `AGENTS.md` vs `.mdc` project rules?**  
A: `AGENTS.md` is plain markdown and works with many agents. `.mdc` rules give fine-grained control (globs, intelligent apply, manual @). Use both: shared conventions in `AGENTS.md`, Cursor-specific scoping in `.mdc`.

**Q: How do I stop the Agent from making the same mistake?**  
A: Add a focused rule describing the correct pattern. Keep it short and concrete.

**Q: Is the free plan usable for learning?**  
A: Yes for basics. Paid plans unlock more models (including third-party), higher limits, and cloud agent features.

**Q: Should I use this or Claude Code?**  
A: Use both. Grok Build / Cursor for daily IDE work and visual review; Claude Code for deep agent loops and terminal-driven development. They complement each other well.

**Q: How do I migrate old `.cursorrules`?**  
A: Convert the content into one or more `.mdc` files with appropriate frontmatter, or move key points into `AGENTS.md`.

---

## Project Implementation Ideas

Use Grok Build the same way as the Claude Code ideas in `CLAUDE_CODE.md`:

1. Content Tracker or similar full-stack projects — scaffold endpoints, frontend wiring, tests, and Docker with Agent + Plan Mode, then review.
2. RAG or ranking APIs — let the Agent implement retrieval pipelines while you focus on evaluation and architecture decisions.
3. Spec-driven features — write a short spec, have the Agent implement it, and practice reviewing agent-generated code (great interview story).
4. Rule-driven consistency — create project rules for your stack and watch how they improve consistency across sessions.

### Suggested Workflow
- Write a short problem statement.
- Add `AGENTS.md` or basic rules with stack and testing conventions.
- Use Plan Mode for the first feature.
- Review diffs, run tests, refine rules based on mistakes.
- Document trade-offs in the README.

---

## Next Steps
1. Install Grok Build / Cursor and open a practice repo.
2. Create an `AGENTS.md` or a simple always-apply rule using the templates above.
3. Implement one small feature with Plan Mode and full review.
4. Add one more focused rule after you notice a repeated pattern.
5. Apply the same process to a project from `MUST_DO_PROJECTS.md`.

Treat the Agent as a capable junior that needs clear rules, a good plan, and careful review. The quality of the output is largely determined by the context and constraints you provide.
