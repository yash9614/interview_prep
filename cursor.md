# Cursor / Grok Build for Interview Prep & Building Projects

**Grok Build** (formerly Cursor) is an AI-powered code editor and agentic coding environment. It combines a VS Code-based desktop app (Agents Window + editor) with a terminal UI (TUI) and CLI. The Agent can plan, edit across files, run tools, and iterate while you stay in control via review and permissions.

As of November 30, 2026, Cursor was rebranded to Grok Build. The desktop experience remains familiar; the terminal product (`grok`) now runs the same agent harness with added multi-agent, cloud, and scripting capabilities.

This guide is tailored for interview preparation and practical project building (especially AI/ML/data roles). It focuses on using the Agent effectively with Rules, Plan Mode, the CLI, and review workflows.

**Primary resources**
- Official docs (Agents Window): https://docs.grok.com/build
- Terminal UI / CLI: https://docs.grok.com/build/overview
- Rules: https://docs.grok.com/build/agents-window/rules
- CLI reference: https://docs.grok.com/build/cli/reference
- Downloads: https://cursor.com/downloads

---

## Surfaces: Desktop, CLI/TUI, and Voice

| Surface | How to access | Best for |
|---------|---------------|----------|
| **Desktop (Agents Window)** | Cursor/Grok Build app, `Cmd/Ctrl+Shift+P` → Open Agents Window, or side chat (`Cmd/Ctrl+I`) | Visual review, diffs, tab completion, multi-agent management |
| **CLI / TUI** | Run `grok` in the terminal (install via official script or `npm i -g @xai-official/grok`) | Terminal-first work, SSH, scripting, headless/CI, remote control |
| **Voice** | Microphone icon (dictation) or waveform button (voice chat) in chat input; also `/voice` in TUI | Hands-free prompting, faster input while coding |
| **Cloud agents** | Start from desktop or prefix prompt with `&` in CLI; `/project` for parallel teams | Long-running work while laptop is closed, parallel tasks |

### Key CLI commands
| Command | Purpose |
|---------|---------|
| `grok` | Launch interactive TUI |
| `grok -p "prompt"` | Headless single prompt (scripts / CI) |
| `grok -c` / `grok -r <id>` | Continue or resume a session |
| `grok inspect` | Show discovered rules, skills, MCP, hooks |
| `grok models` | List available models |
| `grok mcp list` / `add` | Manage MCP servers |
| `grok sessions list` | List past sessions |
| `grok login` | Authenticate (supports `--device-auth` for headless) |

In the TUI, `Shift+Tab` cycles modes: **Agent** → **Plan** → **Ask** → **Auto** / **Always-approve** (when available).

Useful slash commands: `/plan`, `/goal <objective>`, `/new`, `/resume`, `/model`, `/context`, `/voice`, `/btw <question>`.

### Voice features
- **Dictation**: Click the mic or use `Cmd/Ctrl+Shift+Space` (desktop) / `Ctrl+Space` or `/voice` (TUI). Speech becomes text; review before sending. Does not talk back.
- **Voice chat**: Waveform button starts a two-way spoken conversation with the agent (powered by Grok Voice). Available in desktop, web, and mobile.
- Best for quick prompts, explaining architecture out loud, or working hands-free. Always review transcriptions for technical accuracy (file names, function names, etc.).

---

## How to Go About Learning & Using Grok Build (Cursor)

### Prerequisites
- Comfortable with VS Code / basic IDE navigation and git.
- Can read Python and/or JavaScript/TypeScript.
- A Grok Build / Cursor plan (free tier exists; paid plans unlock more models and cloud agents).

### Recommended Learning Path
1. **Foundations** — Install desktop app, open a project, understand Agents Window vs editor, tab completion, and basic Agent chat.
2. **Rules & Context** — Project rules (`.mdc`), `AGENTS.md`, user rules, and how context is injected.
3. **Agent Workflows** — Plan Mode, multi-file edits, review diffs, and verifying changes yourself.
4. **CLI & Advanced** — Install `grok` TUI, try headless mode, skills, MCP, subagents, worktrees, cloud agents.
5. **Practical Builds** — Use it on the projects in `MUST_DO_PROJECTS.md` or your own portfolio pieces.

### Key Concepts to Master Early
| Concept | Why it matters |
|---------|----------------|
| Agents Window | Main interface for multi-agent tasks and visual review |
| Plan Mode | Agent researches and writes an editable plan first |
| Rules (`.mdc`) | Persistent instructions injected into Agent context |
| `AGENTS.md` | Simple plain-markdown project instructions (works across tools) |
| Apply modes | Always / Intelligent / File globs / Manual (@) |
| Tab completion | Fast multi-line predictions (rules do not affect it) |
| Diff review | Always inspect and verify changes before accepting |
| Cold start | Rules / `AGENTS.md` give consistent context each session |
| Skills | On-demand workflows invoked with `/` or `@` |
| MCP | Connect Agent to external tools (GitHub, etc.) |
| Modes (Agent / Plan / Ask) | Control how much the agent can change vs just answer |
| CLI / TUI | Terminal-native agent with same harness as desktop |

### Practical Getting-Started Steps
1. Download and install the desktop app from https://cursor.com/downloads.
2. (Optional) Install the CLI: `curl -fsSL https://x.ai/cli/install.sh | bash` or `npm i -g @xai-official/grok`, then run `grok` and log in.
3. Open a practice project folder.
4. Open the Agents Window (`Cmd/Ctrl+Shift+P` → Open Agents Window) or side chat (`Cmd/Ctrl+I`).
5. Create a basic `AGENTS.md` or a project rule (see templates below).
6. Start small: ask the Agent to add a simple endpoint or function and review the diff.
7. Use Plan Mode (`Shift+Tab` or `/plan`) for anything larger than a small edit.
8. Always run the code and tests yourself before accepting changes.

### Starter Templates

**Simple `AGENTS.md` (plain markdown, always loaded):**
```markdown
# Project: [Name]

## Overview
[1-2 sentence description of what this project does]

## Tech Stack
- Backend: FastAPI, SQLAlchemy 2.0 (async), Pydantic v2, Alembic
- Frontend: Vanilla JS / React (specify)
- Testing: pytest / vitest
- Other: Docker, uv

## Commands
- Run backend: `uv run uvicorn app.main:app --reload`
- Run tests: `uv run pytest`
- Lint: `uv run ruff check .`

## Coding Style
- Always use type hints
- snake_case for Python functions/variables
- Prefer async where appropriate
- Write tests for new endpoints

## Rules
- NEVER commit secrets or .env files
- Always create an Alembic migration when changing models
- Prefer explicit error handling over bare excepts
- Ask before making large architectural changes

## Architecture Notes
[Key modules, data flow, auth strategy, etc.]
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
- Never commit secrets or .env files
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
- Keep components under 200 lines; extract subcomponents when larger
```

---

## Must-Do’s When Using Grok Build / Cursor

- **Review every diff** — Agent proposes changes; you accept, edit, or reject. Never blindly accept large changes.
- **Use Plan Mode for non-trivial work** — Let it research and propose steps you can edit before it writes code.
- **Write focused rules** — Keep under 500 lines. Split by concern. Add a rule only when the Agent repeats the same mistake.
- **Prefer `AGENTS.md` for shared conventions** — It works across many agents (Cursor, Claude Code, others). Use `.mdc` rules for Cursor-specific scoping (globs, intelligent apply).
- **Verify yourself** — Run the app, tests, and linter after changes. “Done” by the Agent ≠ “verified” by you. Only commit verified work.
- **Manage context** — Long chats degrade quality. Start fresh sessions or use compaction when available.
- **Commit rules** — Put `.cursor/rules/` and `AGENTS.md` in git so the team (and future you) benefits.
- **Combine tools** — Use desktop for fast navigation, tab completion, and visual review; use the CLI/TUI for longer autonomous loops, SSH, or scripting.
- **Check official docs regularly** — Features, apply modes, and the Agents Window continue to evolve.
- **Version control everything** — Commit rules, skills, and MCP config. Keep personal notes out of the shared files.
- **Verify security-sensitive work yourself** — Especially auth, database migrations, and deployment configs.
- **Choose the right surface** — Desktop for visual diffs and tab completion; CLI for terminal workflows, headless, or remote; voice for speed when typing is slower.

---

## Common Use Cases

| Use case | Recommended approach |
|----------|----------------------|
| Small bug fix or one-file change | Tab completion or short Agent chat + quick review |
| New feature across multiple files | Plan Mode → refine plan → implement → review diffs → run tests |
| Explain or understand existing code | Ask mode (or short chat) so nothing is edited |
| Scaffold a new endpoint / component | Agent with a clear prompt + existing rules; review generated code |
| Write or update tests | Agent + explicit “write tests first” or TDD-style skill/rule |
| Long-running or parallel work | Cloud agent (`&` prefix in CLI or cloud option) or `/project` |
| Scripted / CI task | `grok -p "..."` (or equivalent CLI); use carefully with `--always-approve` |
| Generate or update CI/CD config | Agent + `@package.json` / `@Dockerfile` + rules scoped to `.github/workflows/**` |
| Fix failing CI on a PR | Cloud agent or desktop Agent with CI logs + GitHub MCP; open a fix PR |
| Hands-free or faster input | Voice dictation or voice chat |
| Consistent style across sessions | Strong `AGENTS.md` + focused `.mdc` rules |
| External system actions (issues, PRs) | MCP server (GitHub, etc.) + fine-grained token |

---

## Rules in Depth

Rules give the Agent persistent instructions without repeating them in every chat. They are injected at the start of the model context.

### Types of Rules
| Type | Location | Scope | Notes |
|------|----------|-------|-------|
| Project Rules | `.cursor/rules/*.mdc` | This repo (git) | Version-controlled; four apply modes |
| User Rules | Customize → Rules | All your projects | Personal preferences |
| Team Rules | Grok Dashboard (Team/Enterprise) | Organization | Can be enforced |
| `AGENTS.md` | Project root or subfolders | This repo | Plain markdown, no frontmatter; simple |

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
- Keep each rule under 500 lines.

Legacy single `.cursorrules` file is deprecated; migrate to `.mdc` or `AGENTS.md`.

---

## MCP Server Integration

**Model Context Protocol (MCP)** lets the Agent connect to external tools and data sources (GitHub issues/PRs, databases, Notion, browser, etc.) in a consistent way.

### What MCP provides
| Capability | Meaning | Example (GitHub) |
|------------|---------|------------------|
| Tools | Actions the AI can call | Create issue, open PR, list branches |
| Resources | Data the AI can read | File contents, issue details |
| Prompts | Ready-made templates | “Review this PR” |

### Adding MCP servers
1. Prefer fine-grained Personal Access Tokens with minimal scopes and short expiry.
2. Store tokens in environment variables or the UI; never commit them.
3. Add servers via the Customize / MCP UI, `grok mcp add`, or by writing config under `.cursor/mcp.json` (or the equivalent location).
4. Restart the Agent session and verify the server appears and tools are available (`grok inspect` or UI).
5. Use readonly endpoints when you only need read access.

**Security tips**
- Prefer fine-grained tokens over classic ones.
- Review what the Agent is allowed to call after connecting.
- Other useful servers: Notion, databases, browser tools, custom internal APIs.

Both Grok Build and Claude Code support MCP, so the same servers can often be reused.

---

## Workflows

### Recommended Daily Workflow
1. Open project in Grok Build / Cursor (desktop) or run `grok` (CLI).
2. For small changes: use tab completion or short Agent chat + review.
3. For features: switch to Plan Mode, refine the plan, then let Agent implement and review diffs.
4. Run tests and the app yourself.
5. Commit only verified work.

### Combining with Claude Code
- Cursor/Grok Build excels at fast iteration, visual diffs, and tab completion.
- Claude Code (CLI or extension) is strong for longer multi-file agent loops and terminal-driven tasks.
- Shared rules: put common conventions in `AGENTS.md` (or import via rules). Avoid simultaneous edits on the same files (use git worktrees for parallel work).
- Both support MCP for external tools (GitHub, etc.).
- Save files before delegating a big task to either agent.

### Cloud Agents & Multi-Agent
- Cloud agents can continue work while your laptop is closed and open PRs.
- The rewritten Agents Window supports managing many agents in parallel.
- In the CLI, prefix a prompt with `&` to run it in the cloud, or use `/project` for parallel teams.
- Mention `@Build` (post-rebrand) in Slack/Teams/GitHub for team collaboration on agent sessions.

---

## CI/CD Pipelines & GitHub Actions

Grok Build / Cursor is effective for both **authoring** CI/CD configuration and **running agents inside** pipelines.

### Authoring workflows (local / desktop)
1. Open the project and create or open `.github/workflows/`.
2. Add a focused rule (optional but recommended):
   ```markdown
   ---
   description: GitHub Actions conventions for this repo
   globs: .github/workflows/**
   alwaysApply: false
   ---
   - Use ubuntu-latest unless specified otherwise
   - Cache dependencies
   - Run lint → typecheck → test → build
   - Never hardcode secrets; use ${{ secrets.NAME }}
   - Cancel in-progress runs for the same branch
   - Add brief comments for non-obvious steps
   ```
3. Prompt the Agent (with `@package.json`, `@Dockerfile`, or existing workflow files) to generate or update a workflow. Example: “Create a CI workflow that installs deps, runs lint/tests, builds, and deploys to Cloud Run only on main.”
4. Review the YAML carefully (permissions, secrets, triggers, concurrency).
5. Commit and let the real GitHub Actions run validate it.

### Running the agent in CI (headless)
- Install the CLI in the job (`curl -fsSL https://x.ai/cli/install.sh | bash` or equivalent).
- Authenticate with an API key stored as a secret (`XAI_API_KEY` or `CURSOR_API_KEY`).
- Run a focused prompt: `grok -p "Analyze the failing test and propose a minimal fix"` (add `--no-auto-update` in scripts).
- Prefer narrow tasks (summarize failure, suggest a patch, update docs) over full autonomy.
- Use `--always-approve` only for low-risk, well-scoped jobs.

### Practical patterns
| Pattern | How to do it with Grok Build |
|---------|------------------------------|
| Generate first workflow | Agent + project context files + rules |
| Update workflow when deps change | `@.github/workflows/ci.yml` + “update for new package manager / Node version” |
| Debug red CI | Paste logs or use GitHub MCP; Agent investigates and proposes a fix PR |
| Docs / changelog automation | Headless `grok -p` in a workflow on merge to main |
| Parallel cloud agents | `/project` or cloud agents for large refactors that later open PRs |

### Security & accuracy notes
- Treat generated YAML as a draft. Always review permissions (`permissions:` block), secret usage, and trigger conditions.
- Prefer least-privilege tokens for any MCP or `gh` usage inside the agent.
- Cloud agents can open PRs; they do not replace your normal CI checks—they help produce the code that CI then validates.
- For interview projects, a clean, commented GitHub Actions workflow that the Agent helped write is a strong talking point (you still own the final review).

---

## Deployment Checklist

Based on the same logic as the Content Tracker pipeline (Docker + Google Cloud Run). The same steps apply when using the Agent to help with deployment.

### Pre-deployment
- [ ] Remove hardcoded localhost URLs; serve frontend from the backend (single origin).
- [ ] Ensure `.env` / secrets are not committed; use environment variables or secret managers.
- [ ] Confirm `AGENTS.md` or rules document the exact run, test, and build commands.
- [ ] All tests pass locally (`uv run pytest` or equivalent).
- [ ] Database migrations are committed and reversible.

### Dockerfile & local container test
- [ ] Ask the Agent for a production-ready Dockerfile (multi-stage if appropriate, non-root user, correct Python version).
- [ ] Build: `docker build -t content-tracker .`
- [ ] Run locally: `docker run -p 8080:8080 content-tracker`
- [ ] Verify health endpoint and key user flows work inside the container.
- [ ] Check image size and that no secrets are baked in.

### Cloud setup (Google Cloud example)
- [ ] Create / select GCP project and enable billing.
- [ ] Install and authenticate `gcloud` CLI.
- [ ] Enable required APIs (Cloud Run, Artifact Registry, Cloud Build).
- [ ] Create Artifact Registry repository.

### Build & deploy
- [ ] Push image via Cloud Build or `gcloud builds submit`.
- [ ] Deploy to Cloud Run with appropriate memory/CPU, min instances = 0 (or 1 for warm starts), and environment variables / secrets.
- [ ] Confirm the service URL is HTTPS and publicly reachable (or behind auth if needed).
- [ ] Test the live URL end-to-end.

### Post-deployment
- [ ] Set up basic monitoring / logging (Cloud Run logs, or custom health checks).
- [ ] Document the deploy command and rollback steps in the README.
- [ ] Verify database connection and migrations ran correctly.
- [ ] Remove or rotate any temporary tokens used during setup.

**Interview tip**: Be ready to explain trade-offs (single vs multi-origin, container vs serverless, cold starts, cost controls).

---

## FAQ

**Q: What is the difference between Cursor and Grok Build?**  
A: Cursor was rebranded to Grok Build on November 30, 2026. The desktop IDE experience is largely continuous; new Agents Window, TUI (`grok` CLI), voice features, and multi-agent capabilities were introduced or expanded under the new name. Plans and models largely carried over.

**Q: What is the difference between the desktop app and the CLI/TUI?**  
A: The desktop app (Agents Window) is best for visual diffs, tab completion, and managing multiple agents. The CLI (`grok`) is the same agent harness in the terminal — ideal for SSH, scripting (`grok -p`), headless/CI, and remote control. Both read similar rules and support MCP/skills.

**Q: Do rules affect tab completion?**  
A: No. Rules apply to Agent (chat). Tab completion is separate.

**Q: `AGENTS.md` vs `.mdc` project rules?**  
A: `AGENTS.md` is plain markdown and works with many agents. `.mdc` rules give fine-grained control (globs, intelligent apply, manual @). Use both: shared conventions in `AGENTS.md`, Cursor-specific scoping in `.mdc`.

**Q: How do I stop the Agent from making the same mistake?**  
A: Add a focused rule describing the correct pattern. Keep it short and concrete. Add rules only when you notice the same mistake repeating.

**Q: Is the free plan usable for learning?**  
A: Yes for basics. Paid plans unlock more models (including third-party), higher limits, and cloud agent features.

**Q: Should I use this or Claude Code?**  
A: Use both. Grok Build / Cursor for daily IDE work, tab completion, and visual review; Claude Code for deep agent loops and terminal-driven development. They complement each other well. Shared rules via `AGENTS.md` work across both.

**Q: How do I migrate old `.cursorrules`?**  
A: Convert the content into one or more `.mdc` files with appropriate frontmatter, or move key points into `AGENTS.md`.

**Q: How is the Agent different from ChatGPT / Copilot / tab completion?**  
A: Tab completion and chat suggest snippets. The Agent lives inside your project: it reads the codebase, plans across files, edits, can run tools, and iterates. You review and approve changes.

**Q: What are Skills?**  
A: Skills are longer, on-demand workflows (often in `.cursor/skills/` or `.grok/skills/` with a `SKILL.md`). Rules are short always-or-conditionally included guidelines; skills are pulled in when relevant or explicitly invoked with `/`.

**Q: How do I use voice?**  
A: Use the microphone icon or keyboard shortcut for dictation (speech → text). Use the waveform button for two-way voice chat. In the TUI, `/voice` toggles dictation. Always review transcriptions, especially for file and function names.

**Q: What modes are available?**  
A: Agent (normal edit + tools), Plan (research and write plan first; limited edits until approved), Ask (read-only questions, no edits), and Auto / Always-approve (fewer prompts, use carefully). Cycle with `Shift+Tab` in the TUI or the mode selector in the desktop app.

**Q: How do I run the agent headlessly or in CI?**  
A: Use `grok -p "your prompt"` (or the equivalent CLI binary). Add `--always-approve` only for fully trusted, narrow tasks. Pass `--no-auto-update` in scripts. Store the API key as a secret. Sessions are still saved.

**Q: How do I use Grok Build / Cursor to write GitHub Actions workflows?**  
A: Open the repo, optionally add a rule scoped to `.github/workflows/**`, then prompt the Agent while referencing `@package.json`, `@Dockerfile`, or existing YAML. Always review the generated file for secrets, permissions, and triggers before committing.

**Q: Can the agent fix failing CI automatically?**  
A: Yes. Give it the failure logs (or connect GitHub via MCP), ask it to investigate and open a fix PR. Cloud agents or desktop Agent both work. You still review the PR and let the real CI re-run.

**Q: Should I put the agent inside GitHub Actions?**  
A: Useful for narrow, low-risk jobs (summarize a failure, update docs, suggest a patch). Avoid giving it broad write access or `--always-approve` on production paths. Prefer the agent to produce a PR that normal CI validates.

**Q: How do I avoid conflicts when using Grok Build and Claude Code together?**  
A: Save files before delegating, use git worktrees for parallel work, and keep shared rules in `AGENTS.md`. Don’t let both edit the same files simultaneously.

**Q: How do I keep MCP tokens and secrets safe?**  
A: Prefer fine-grained short-lived tokens, store them in environment variables or secret managers, never commit them, use readonly endpoints when possible, and review what the Agent can call.

**Q: Can I use cloud agents while my laptop is closed?**  
A: Yes. Start a cloud agent from the desktop or prefix a CLI prompt with `&`. Work continues on a remote VM and can open PRs. `/project` can spin up parallel teams.

---

## Project Implementation Ideas

Use Grok Build the same way as the Claude Code ideas in `CLAUDE_CODE.md`:

1. **Content Tracker (or similar full-stack)**  
   Scaffold endpoints, frontend wiring, tests, and Docker with Agent + Plan Mode, then review. Excellent end-to-end practice.

2. **RAG Knowledge Assistant over Support Docs**  
   Let the Agent implement retrieval pipelines while you focus on evaluation, failure analysis, and architecture decisions. Strong AI Engineer signal.

3. **Ticket Prioritization / Routing API**  
   Scaffold the FastAPI service, tests, Dockerfile, and input validation. You refine the model logic and monitoring.

4. **Spec-Driven Feature Addition**  
   Write a short spec for a new endpoint or ranking stage, then implement it with the Agent while you review and verify. Practice the exact workflow used in real jobs.

5. **Rule-Driven Consistency Demo**  
   Create project rules for your stack and show how they improve consistency across sessions. Good talking point for process maturity.

6. **GitHub MCP Integration**  
   Connect the Agent to GitHub so it can read issues, create PRs, and update status. Demonstrates agentic tooling maturity.

7. **Interview-Ready System Design Artifact**  
   Use the Agent to generate and iterate on architecture diagrams, sequence diagrams, and trade-off documents, then refine them yourself.

8. **CLI / Headless Automation**  
   Script a small verification or scaffolding task with `grok -p` and show how it fits into a CI or local workflow.

9. **CI/CD Workflow Authoring**  
   Use the Agent to generate and refine a GitHub Actions workflow (lint, test, build, deploy). Review and explain the choices in an interview.

### Suggested Workflow for Any Project
- Write a short problem statement and success criteria.
- Create `AGENTS.md` (and optional `.mdc` rules) with stack, style, and testing rules (use the templates above).
- Break work into small tasks or a short plan.
- Use Plan Mode, let the Agent implement, then you review diffs, run tests, and commit.
- Document trade-offs and limitations in the README (excellent interview material).
- Keep a short log of corrections you made — these become strong behavioral and technical stories.

---

## Next Steps
1. Install Grok Build / Cursor (desktop) and optionally the CLI (`grok`).
2. Create an `AGENTS.md` or a simple always-apply rule using the templates above.
3. Implement one small feature with Plan Mode and full review.
4. Try the CLI (`grok`) and voice dictation on a second small task.
5. Add one more focused rule after you notice a repeated pattern.
6. Apply the same process to a project from `MUST_DO_PROJECTS.md`.
7. Keep a short log of what worked well and what you had to correct — this becomes strong interview stories.

Treat the Agent as a capable junior that needs clear rules, a good plan, and careful review. The quality of the output is largely determined by the context and constraints you provide.
