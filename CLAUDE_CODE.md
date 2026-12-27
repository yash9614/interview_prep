# Claude Code for Interview Prep & Building Projects

Claude Code is Anthropic’s agentic coding tool. It runs inside your project folder, reads files, edits code, runs commands, checks results, and iterates until a task is done. You stay in control: you set permissions, review changes, and verify the final result.

This guide is tailored for interview preparation and practical project building (especially AI/ML/data roles). It draws heavily from the practical  Claude Code documentation and the Content Tracker full-stack example.

**Primary resources**
- Official docs: https://code.claude.com/docs/en/overview
<!-- - Telusko practical course/docs: https://docs.telusko.com/docs/claude-code/getting-started -->
- Reference project (Content Tracker): https://github.com/navinreddy20/content-tracker

---

## How to Go About Learning & Using Claude Code

### Prerequisites
- Comfortable with terminal and basic git (clone, commit, branch, push).
- Can read Python and/or JavaScript.
- Access via one of:
  - Claude Pro / Max / Team / Enterprise subscription, or
  - Anthropic Console with API credits, or
  - Local model via Ollama (covered in the Telusko materials).

The free claude.ai plan does **not** include Claude Code.

### Recommended Learning Path (following Telusko structure)
1. **Foundations** — What Claude Code is, installation, plans & models, local models, the agentic loop, permissions, and checkpoints.
2. **Context & Control** — `CLAUDE.md` project memory, slash commands, sub-agents, and git worktrees.
3. **Build** — Full-stack Content Tracker (FastAPI + SQLAlchemy + Alembic + uv + vanilla JS frontend).
4. **Workflows** — Custom skills and spec-driven development.
5. **Security** — JWT authentication + role-based access (implemented from a spec).
6. **Integrations** — Model Context Protocol (MCP) and GitHub MCP server.
7. **Deployment** — Docker, Google Cloud Artifact Registry, and Cloud Run.

### Key Concepts to Master Early
| Concept              | Why it matters                                      |
|----------------------|-----------------------------------------------------|
| Agentic loop         | Gather context → act → verify → repeat               |
| Permission modes     | Control what Claude can do without asking           |
| Checkpoints          | Easy restore points after edits                     |
| `CLAUDE.md`          | Persistent project instructions read every session  |
| Slash commands       | `/init`, `/clear`, `/compact`, `/model`, `/permissions`, `/memory` |
| Sub-agents           | Isolated helpers that return summaries              |
| Skills               | Reusable workflows invoked as `/skill-name`         |
| Specs                | Written specs that drive implementation             |
| MCP                  | Connect to external tools (GitHub, databases, etc.) |
| Cold start problem   | Claude starts fresh each session — `CLAUDE.md` fixes this |

### Practical Getting-Started Steps
1. Install Claude Code (native installer recommended — see official setup guide).
2. Create a practice project folder and `git init`.
3. Run `claude` in the folder and log in.
4. Create a strong `CLAUDE.md` (see template below).
5. Start with a small task: “Add a hello-world endpoint and a basic test.”
6. Always read the proposed changes and run the app/tests yourself before accepting.
7. Progress to multi-file features using the Content Tracker style or your own interview projects.

### Starter `CLAUDE.md` Template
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

---

## Must-Do’s When Using Claude Code

- **Follow along in a real folder** — Watching is not the same as steering.
- **Read before you accept** — Claude asks for permission before edits and commands. Read the plan.
- **Treat “done” and “verified” as different** — When Claude says it is finished, that is “done.” When you have run the app, tested the endpoints, and reviewed the diff, that is “verified.” Only commit verified work.
- **Write a strong `CLAUDE.md`** — Put coding standards, preferred libraries, architecture decisions, and review checklists here. It is read every session and solves the cold-start problem.
- **Manage context** — Use `/clear` and `/compact` deliberately. Long sessions get expensive and less accurate.
- **Choose the right model/effort** — Haiku for simple sub-agent work, Sonnet/Opus for complex multi-file changes.
- **Use specs for larger features** — Write a clear spec first, then implement from it (especially good for interviews and portfolio projects).
- **Review permissions regularly** — Use `/permissions` to see and tighten allow/ask/deny rules.
- **Keep official docs open** — Features and defaults change frequently.
- **Version control everything** — Commit `CLAUDE.md`, `.claude/settings.json`, skills, and agents. Keep personal notes in `CLAUDE.local.md` (gitignored).
- **Verify security-sensitive work yourself** — Especially auth, database migrations, and deployment configs.
- **Use checkpoints** — They let you restore files easily if something goes wrong.

---

## MCP Server Integration

**Model Context Protocol (MCP)** is an open standard (introduced by Anthropic) that lets AI agents connect to external tools and data sources in a consistent way. Claude Code acts as an MCP client; services expose MCP servers.

### What MCP provides
| Capability | Meaning | Example (GitHub) |
|------------|---------|------------------|
| Tools      | Actions the AI can call | Create issue, open PR, list branches |
| Resources  | Data the AI can read    | File contents, issue details |
| Prompts    | Ready-made templates    | “Review this PR” |

### Adding the GitHub MCP Server (recommended remote)
1. Create a **fine-grained** Personal Access Token (PAT) at github.com/settings/personal-access-tokens.
   - Limit to specific repos.
   - Grant only needed permissions (Contents, Issues, Pull requests — read/write as required).
   - Set a short expiry (e.g. 30 days).
2. Add the server (run in terminal, not inside a Claude session):
   ```bash
   claude mcp add-json github '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer YOUR_GITHUB_PAT"}}'
   ```
   Or older form:
   ```bash
   claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer $GITHUB_PAT"
   ```
3. Prefer storing the token in an env var and never commit it.
4. Restart Claude Code and verify with `/mcp` or `claude mcp list`.
5. Optional: use `--scope user` for all projects, or `--scope project` to write a shared `.mcp.json`.

**Security tips**
- Prefer fine-grained tokens over classic ones.
- Use the readonly endpoint (`https://api.githubcopilot.com/mcp/readonly`) if you only need read access.
- Review permissions with `/permissions` after connecting.

Other useful servers: Notion, databases, browser tools, custom internal APIs. You can also build your own MCP server.

---

## Cursor IDE Workflows

Cursor (VS Code fork, now under Grok Build) and Claude Code work well together. There is no single deep integration, but two practical ways to combine them:

### Option 1: Claude Code extension inside Cursor
- Anthropic provides a VS Code extension that also installs in Cursor (Open VSX or “Install for Cursor” link in docs).
- Gives a graphical chat panel with inline diffs, plan review, @-mentions, and shared conversation history.
- Sign in with your Claude plan (billed to Anthropic, not Cursor).

### Option 2: CLI in Cursor’s terminal (simplest)
- Install Claude Code CLI normally.
- Open Cursor’s integrated terminal and run `claude`.
- Claude Code detects the editor and can show diffs natively.
- Run `/terminal-setup` once for better keybindings (Shift+Enter for newlines).

### Recommended combined workflow
- Use **Cursor** for fast inline edits, tab completion, navigation, and visual diff review.
- Use **Claude Code** (CLI or extension) for larger multi-file tasks, running tests, and iterative agent loops.
- Keep shared rules in one place: put conventions in `AGENTS.md` and have `CLAUDE.md` contain `@AGENTS.md` (or duplicate key rules).
- Avoid simultaneous edits on the same files — use git worktrees for parallel tasks.
- Save files before delegating a big task to Claude Code.

Both tools read similar instruction files and support MCP, skills, and hooks.

---

## Deployment Checklist

Based on the Content Tracker pipeline (Docker + Google Cloud Run). The same logic applies to other clouds.

### Pre-deployment
- [ ] Remove hardcoded localhost URLs; serve frontend from the backend (single origin).
- [ ] Ensure `.env` / secrets are not committed; use environment variables or secret managers.
- [ ] Confirm `CLAUDE.md` documents the exact run, test, and build commands.
- [ ] All tests pass locally (`uv run pytest` or equivalent).
- [ ] Database migrations are committed and reversible.

### Dockerfile & local container test
- [ ] Ask Claude Code for a production-ready Dockerfile (multi-stage if appropriate, non-root user, correct Python version).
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

**Q: How is Claude Code different from ChatGPT / Claude chat / Copilot / Cursor autocomplete?**  
A: Chat and autocomplete suggest snippets. Claude Code is an agent that lives inside your project: it reads the whole codebase, plans across files, edits, runs tests/commands, and iterates. You approve actions.

**Q: Do I need a paid plan?**  
A: Yes. Claude Code is included with paid Claude plans (Pro and above) or via Anthropic Console API credits. Free claude.ai does not include it. Local models via Ollama are also possible.

**Q: Will Anthropic train on my code?**  
A: Under Team/Enterprise terms, your code and conversations are not used for training (unless your organization explicitly opts in). Check current policy for your plan.

**Q: What is `CLAUDE.md` and do I need one?**  
A: It is a markdown file of project instructions that Claude reads at the start of every session. Highly recommended for any non-trivial project. It fixes the cold-start problem (Claude otherwise re-discovers the project every session). Put conventions, architecture, testing rules, and “do not” rules here.

**Q: How do I stop Claude from doing something dangerous?**  
A: Use permission modes and `/permissions` to set allow/ask/deny rules. Carefully review every tool-use request, and keep checkpoints. You can always stop the session.

**Q: Can I use it with VS Code / JetBrains / Desktop / Cursor?**  
A: Yes. The CLI has the fullest feature set. VS Code and JetBrains have integrations; the Desktop app supports multiple sessions. Cursor works via the official Claude Code extension or by running the CLI in its terminal. Core concepts (`CLAUDE.md`, MCP, skills) work across surfaces.

**Q: How much does it cost in practice?**  
A: Depends on plan and model. Pro is a solid starting point for learning and medium projects. Use Haiku for cheap sub-tasks and `/compact` to stay within limits.

**Q: Is the Content Tracker project useful for interviews?**  
A: Yes. It demonstrates full-stack skills (FastAPI, DB migrations, JWT auth, Docker, cloud deployment) that are relevant for AI Engineer / ML Engineer / backend-leaning roles. The process (spec-driven development with an agent) is also a strong talking point.

**Q: What are the most useful slash commands?**  
A: `/memory` (edit CLAUDE.md), `/permissions`, `/clear`, `/compact`, `/model`, `/init`, `/mcp`. Use them proactively.

**Q: What is MCP and why should I use it?**  
A: Model Context Protocol is an open standard that lets Claude Code connect to external tools (GitHub issues/PRs, databases, Notion, etc.) without custom code. It turns Claude into an agent that can act on real systems, not just edit local files.

**Q: How do I safely connect the GitHub MCP server?**  
A: Create a fine-grained PAT with minimal scopes and short expiry, then add it with `claude mcp add-json` or `claude mcp add --transport http`. Store the token in an environment variable, never commit it, and verify with `/mcp`.

**Q: Should I use Claude Code or Cursor (or both)?**  
A: Use both. Cursor is excellent for fast inline edits, tab completion, and visual review. Claude Code is stronger for larger multi-file agent tasks, running tests, and iterative loops. They complement each other well via the extension or CLI-in-terminal.

**Q: How do I avoid conflicts when using Claude Code and Cursor together?**  
A: Save files before delegating to Claude Code, use git worktrees for parallel work, and keep shared rules in `AGENTS.md` (imported by `CLAUDE.md`). Don’t let both edit the same files simultaneously.

**Q: What’s the recommended deployment flow with Claude Code?**  
A: Prepare for single-origin, generate a solid Dockerfile with Claude, test the container locally, then deploy to Cloud Run (or equivalent). Always verify inside the container and on the live URL. Document trade-offs (cold starts, cost, single vs multi-service).

**Q: How do I keep MCP tokens and secrets safe?**  
A: Prefer fine-grained short-lived tokens, store them in environment variables or secret managers, never commit them, use the readonly MCP endpoint when possible, and regularly review `/permissions`.

---

## Project Implementation Ideas Using Claude Code

Use Claude Code to accelerate the projects already listed in `MUST_DO_PROJECTS.md`, or build the following portfolio pieces:

1. **Content Tracker (Telusko reference)**  
   Full Kanban board for video content: FastAPI + SQLAlchemy + Alembic + JWT roles + vanilla JS frontend + Docker + Cloud Run. Excellent end-to-end example of agent-assisted full-stack work.

2. **RAG Knowledge Assistant over Support Docs**  
   Ingest FAQs / ticket history, chunk + embed, retrieve, generate answers. Add evaluation set and failure analysis. Strong AI Engineer signal. Use Claude Code to scaffold the pipeline and evaluation harness.

3. **Ticket Prioritization / Routing API**  
   Classical ML model served with FastAPI. Claude Code can scaffold the API, tests, Dockerfile, input validation, and basic monitoring hooks.

4. **Spec-Driven Feature Addition**  
   Write a short spec for a new endpoint or ranking stage, then implement it entirely with Claude Code while you review and verify. Practice the exact workflow you would use in a real job.

5. **GitHub MCP Integration Demo**  
   Connect Claude Code to GitHub via MCP so it can read issues, create PRs, and update status. Great for showing agentic tooling maturity.

6. **Monitoring & Drift Sketch**  
   Extend one of the above projects with simple data-quality checks, logging, and a short design doc on retraining triggers.

7. **Interview-Ready System Design Artifact**  
   Use Claude Code to generate and iterate on architecture diagrams, sequence diagrams, and trade-off documents for a system (e.g., recommendation system or RAG pipeline), then refine them yourself.

### Suggested Workflow for Any Project
- Write a short problem statement and success criteria.
- Create `CLAUDE.md` with stack, style, and testing rules (use the template above).
- Break work into specs or small tasks.
- Let Claude implement, then you review diffs, run tests, and commit.
- Document trade-offs and limitations in the README (excellent interview material).
- Keep a short log of corrections you made — these become strong behavioral and technical stories.

---

## Next Steps
1. Install Claude Code and complete first login.
2. Clone or create a practice repo.
3. Write your first `CLAUDE.md` using the template.
4. Pick one project idea above (or from `MUST_DO_PROJECTS.md`) and implement the first feature with Claude Code.
5. Keep a short log of what worked well and what you had to correct — this becomes strong interview stories.

Happy building. Treat Claude Code as a highly capable junior engineer that needs clear direction and careful review.
