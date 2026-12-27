# Cursor / Grok Build for Interview Prep & Building Projects

**Grok Build** (formerly Cursor) is an AI-powered code editor and agentic coding environment. It combines a VS Code-based desktop app (Agents Window + editor) with a terminal UI (TUI) and CLI (`grok`). The Agent can plan, edit across files, run tools, and iterate. You stay in control via review and permissions.

As of November 30, 2026, Cursor was rebranded to Grok Build. The desktop experience remains familiar; the terminal product now runs the same agent harness.

This guide is tailored for interview preparation and practical project building (especially AI/ML/data roles).

**Primary resources**
- Agents Window: https://docs.grok.com/build
- Terminal UI / CLI: https://docs.grok.com/build/overview
- Rules: https://docs.grok.com/build/agents-window/rules
- CLI reference: https://docs.grok.com/build/cli/reference
- Downloads: https://cursor.com/downloads

---

## Table of Contents

- [Overview](#overview)
- [Quickstart](#quickstart)
- [Rules](#rules)
- [Workflows](#workflows)
- [CI/CD & GitHub Actions](#cicd--github-actions)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Project Ideas](#project-ideas)

---

## Overview

| Surface | Access | Best for |
|---------|--------|----------|
| Desktop (Agents Window) | App, `Cmd/Ctrl+Shift+P` → Open Agents Window, or `Cmd/Ctrl+I` | Visual diffs, tab completion, multi-agent |
| CLI / TUI | `grok` (install via official script or `npm i -g @xai-official/grok`) | Terminal, SSH, headless/CI, scripting |
| Voice | Mic (dictation) or waveform (voice chat); `/voice` in TUI | Hands-free prompting |
| Cloud agents | Desktop option or `&` prefix in CLI; `/project` for parallel | Long-running work while laptop is closed |

**Modes** (cycle with `Shift+Tab` in TUI or mode selector in desktop):
- **Agent** — Normal: reads, edits, runs tools (asks for permission as needed).
- **Plan** — Researches and writes an editable plan first; limited edits until approved.
- **Ask** — Read-only questions; no file edits.
- **Auto / Always-approve** — Fewer prompts (use carefully).

**Privacy note**: Code and conversations are processed by the service according to your plan. Team/Enterprise plans typically do not train on your data unless explicitly opted in. Check current policy for your plan. Never commit secrets; use environment variables or secret managers.

---

## Quickstart

1. Install the desktop app from https://cursor.com/downloads.
2. (Optional) Install CLI: `curl -fsSL https://x.ai/cli/install.sh | bash` or `npm i -g @xai-official/grok`. Run `grok` and log in.
3. Open a project folder.
4. Create an `AGENTS.md` (see template below) or a project rule.
5. Start small: ask the Agent to add a simple function or endpoint and review the diff.
6. Use Plan Mode for anything larger.
7. Always run the code and tests yourself before accepting.

**Starter `AGENTS.md`** (plain markdown; loaded by both desktop and TUI):
```markdown
# Project: [Name]

## Overview
[1-2 sentence description]

## Tech Stack
- Backend: FastAPI, SQLAlchemy, Pydantic
- Frontend: React / Vanilla JS
- Testing: pytest / vitest
- Package manager: uv

## Commands
- Run: `uv run uvicorn app.main:app --reload`
- Tests: `uv run pytest`
- Lint: `uv run ruff check .`

## Rules
- Use type hints
- Never commit secrets or .env files
- Write tests for new endpoints
- Prefer explicit error handling
```

**Key CLI commands**
| Command | Purpose |
|---------|---------|
| `grok` | Interactive TUI |
| `grok -p "prompt"` | Headless single prompt |
| `grok -c` / `grok -r <id>` | Continue / resume session |
| `grok inspect` | Show rules, skills, MCP loaded |
| `grok models` | List models |
| `grok mcp list` | List MCP servers |
| `grok login` | Authenticate (`--device-auth` for headless) |

Useful slash commands: `/plan`, `/goal <objective>`, `/new`, `/resume`, `/model`, `/context`, `/voice`.

---

## Rules

Rules inject persistent instructions at the start of the model context. Desktop (Agents Window) and TUI load them differently.

### How each surface loads rules

| Surface | What it loads | Notes |
|---------|---------------|-------|
| **Agents Window** | `.cursor/rules/*.mdc` (with frontmatter), `AGENTS.md`, `CLAUDE.md` | Plain `.md` inside `.cursor/rules/` is **ignored**. Four apply modes. |
| **TUI / `grok`** | `AGENTS.md` / `CLAUDE.md` variants, every `*.md` in `.grok/rules/`, plus compatibility reads of plain `*.md` and some `.mdc` in `.cursor/rules/` | Loads most rules in full every session. `.mdc` with globs/description often become pointers. Manual rules do not load. |

**Practical recommendation**: Put shared conventions in `AGENTS.md` (works for both surfaces and other agents). Use `.mdc` files in `.cursor/rules/` for desktop-specific scoping (globs, intelligent apply). For TUI/CI consistency, also put key rules in `.grok/rules/*.md` or `AGENTS.md`.

### Apply modes (Agents Window `.mdc` only)
- **Always Apply** (`alwaysApply: true`) — Every session. Keep short.
- **Apply to Specific Files** (`globs` set) — When matching files are in context.
- **Apply Intelligently** (`description` set) — Agent decides from the description.
- **Apply Manually** — Only on `@-mention`.

### Example `.mdc` (desktop only)
```markdown
---
description: Core coding standards
alwaysApply: true
---
- Use type hints
- Prefer explicit error handling
- Never commit secrets
```

### Best practices
- Keep rules under 500 lines; split by concern.
- Point to real files with `@path` instead of copying code.
- Add a rule only when the Agent repeats the same mistake.
- Commit rules and `AGENTS.md` to git.
- Run `grok inspect` to verify what the TUI loaded.

Legacy `.cursorrules` is deprecated; migrate to `.mdc` or `AGENTS.md`.

---

## Workflows

### Daily workflow
1. Open project in desktop or run `grok`.
2. Small changes: tab completion or short Agent chat + review.
3. Features: Plan Mode → refine plan → implement → review diffs → run tests.
4. Commit only verified work (“done” by Agent ≠ verified by you).

### Common use cases
| Use case | Approach |
|----------|----------|
| Small bug / one-file change | Tab or short Agent chat + review |
| Multi-file feature | Plan Mode → implement → review → test |
| Explain code | Ask mode (no edits) |
| Scaffold endpoint / component | Agent + rules; review generated code |
| Long-running / parallel | Cloud agent (`&` prefix) or `/project` |
| Consistent style | Strong `AGENTS.md` + focused rules |
| External actions (issues, PRs) | MCP (GitHub) + fine-grained token |

### Combining with Claude Code
- Grok Build / Cursor: fast iteration, visual diffs, tab completion.
- Claude Code: longer multi-file agent loops, terminal-driven tasks.
- Shared rules in `AGENTS.md`. Use git worktrees for parallel work. Save files before delegating.

### Sample `mcp.json` (GitHub example)
```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PAT}"
      }
    }
  }
}
```
Prefer fine-grained tokens with short expiry and minimal scopes. Store the token in an environment variable. Use the readonly endpoint when possible. Verify with `grok inspect` or the UI.

### Cloud agents
Start from the desktop or prefix a CLI prompt with `&`. Work continues on a remote VM and can open PRs. `/project` can run parallel teams. Mention `@Build` in Slack/Teams/GitHub for collaboration.

---

## CI/CD & GitHub Actions

Use the Agent to **author** workflow YAML and, carefully, to **run** narrow headless tasks in CI.

### Authoring a workflow
1. Create or open `.github/workflows/`.
2. Put conventions in `AGENTS.md` (or `.grok/rules/ci.md`) so both desktop and TUI see them. Example points:
   - Use `ubuntu-latest`
   - Cache dependencies
   - Order: lint → typecheck → test → build
   - Never hardcode secrets; use `${{ secrets.NAME }}`
   - Cancel in-progress runs for the same branch
   - Use `uv` for Python projects (lockfile: `uv.lock`)
3. Prompt the Agent with `@pyproject.toml`, `@Dockerfile`, or existing YAML: “Create a CI workflow that installs deps with uv, runs lint and tests, builds, and deploys to Cloud Run only on main.”
4. Review the YAML (permissions, secrets, triggers, concurrency).
5. Commit and let real GitHub Actions validate it.

**Note**: A `.mdc` rule scoped to `.github/workflows/**` applies in the Agents Window but is not reliably loaded by `grok -p` in CI. Prefer `AGENTS.md` or `.grok/rules/*.md` for conventions that must apply in both places.

### Complete example workflow (uv)
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v5
        with:
          enable-cache: true
          cache-dependency-glob: "uv.lock"

      - name: Set up Python
        run: uv python install 3.12

      - name: Install dependencies
        run: uv sync --frozen

      - name: Lint
        run: uv run ruff check .

      - name: Test
        run: uv run pytest -q

      # Optional: deploy only on main (example stub)
      # - name: Deploy
      #   if: github.ref == 'refs/heads/main' && github.event_name == 'push'
      #   run: echo "Add your deploy step here"
      #   env:
      #     DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

### Running the agent in CI (headless)
- Install the CLI in the job.
- Authenticate with `XAI_API_KEY` stored as a repository secret.
- Prefer narrow tasks: summarize a failure, suggest a minimal patch, update docs.
- Example step:
  ```yaml
  - name: Agent summary
    env:
      XAI_API_KEY: ${{ secrets.XAI_API_KEY }}
    run: |
      curl -fsSL https://x.ai/cli/install.sh | bash
      echo "$HOME/.local/bin" >> $GITHUB_PATH
      grok -p "Summarize the test failure from the previous step and propose a minimal fix. Do not edit files." --no-auto-update
  ```
- Avoid `--always-approve` on production paths. Prefer the agent to open a PR that normal CI then validates.

### Patterns
| Pattern | How |
|---------|-----|
| Generate first workflow | Agent + context files + `AGENTS.md` conventions |
| Update when deps change | Reference existing YAML + “update for new package manager / lockfile” |
| Debug red CI | Paste logs or use GitHub MCP; Agent proposes a fix PR |
| Docs automation | Narrow `grok -p` on merge to main |

**Security**: Treat generated YAML as a draft. Review `permissions:`, secret usage, and triggers. Prefer least-privilege tokens. Cloud agents help produce code; they do not replace CI checks.

---

## Troubleshooting

| Problem | Check |
|---------|-------|
| Rule not applying | Desktop: file must be `.mdc` in `.cursor/rules/` with correct frontmatter. TUI: put in `AGENTS.md` or `.grok/rules/*.md`. Run `grok inspect`. Start a new chat/session after changes. |
| Tab completion ignores rules | Expected. Rules apply to Agent chat only. |
| Headless `grok -p` fails auth | Confirm `XAI_API_KEY` is set in the environment / secret. Use `--no-auto-update` in scripts. |
| MCP server not visible | Check config location (`.cursor/mcp.json` or UI). Restart session. Run `grok inspect` or `grok mcp list`. |
| Long session quality drops | Start a new session or use `/context` / compaction if available. |
| Conflicts with another agent | Save files first. Use git worktrees. Keep shared rules in `AGENTS.md`. |
| Voice transcription wrong | Review before sending. Speak file and function names clearly. |

---

## FAQ

**Q: What is the difference between Cursor and Grok Build?**  
A: Cursor was rebranded to Grok Build on November 30, 2026. The desktop IDE is largely continuous; the TUI (`grok`) and multi-agent features were expanded under the new name.

**Q: Do desktop and TUI load the same rules?**  
A: No. Desktop (Agents Window) loads `.cursor/rules/*.mdc` with apply modes and ignores plain `.md` there. The TUI loads `AGENTS.md`, `.grok/rules/*.md`, and has limited compatibility with `.cursor/rules`. Put shared rules in `AGENTS.md`.

**Q: Should I use this or Claude Code?**  
A: Use both. Grok Build for daily IDE work and visual review; Claude Code for longer agent loops. Share conventions via `AGENTS.md`.

**Q: How do I write GitHub Actions with the Agent?**  
A: Put conventions in `AGENTS.md`, reference `@pyproject.toml` or existing YAML, prompt for the workflow, then review the YAML carefully before committing.

**Q: How do I run the agent in CI?**  
A: Use `grok -p "..."` with `XAI_API_KEY` as a secret. Prefer narrow tasks. Avoid broad `--always-approve` on production paths.

**Q: Do rules affect tab completion?**  
A: No. Rules apply only to Agent (chat).

---

## Project Ideas

1. Content Tracker-style full-stack (FastAPI + frontend + Docker) with Plan Mode + review.
2. RAG or ranking API — Agent scaffolds retrieval; you own evaluation.
3. Spec-driven feature — write a short spec, implement with Agent, review.
4. CI/CD workflow — Agent generates a clean GitHub Actions file; you review and explain trade-offs.
5. GitHub MCP demo — Agent reads issues and opens PRs.

### Suggested process
- Write a short problem statement.
- Add `AGENTS.md` with stack and testing rules (use `uv`).
- Use Plan Mode for the first feature.
- Review diffs, run tests, commit verified work.
- Keep a short log of corrections — these become interview stories.

Treat the Agent as a capable junior that needs clear rules, a good plan, and careful review.
