# Claude Code for Interview Prep & Building Projects

Claude Code is Anthropic’s agentic coding tool. It runs inside your project folder, reads files, edits code, runs commands, checks results, and iterates until a task is done. You stay in control: you set permissions, review changes, and verify the final result.

This guide is tailored for interview preparation and practical project building (especially AI/ML/data roles). It draws heavily from the practical Telusko Claude Code documentation and the Content Tracker full-stack example.

**Primary resources**
- Official docs: https://code.claude.com/docs/en/overview
- Telusko practical course/docs: https://docs.telusko.com/docs/claude-code/getting-started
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
| Slash commands       | `/init`, `/clear`, `/compact`, `/model`, etc.       |
| Sub-agents           | Isolated helpers that return summaries              |
| Skills               | Reusable workflows invoked as `/skill-name`         |
| Specs                | Written specs that drive implementation             |
| MCP                  | Connect to external tools (GitHub, databases, etc.) |

### Practical Getting-Started Steps
1. Install Claude Code (native installer recommended — see official setup guide).
2. Create a practice project folder and `git init`.
3. Run `claude` in the folder and log in.
4. Create a `CLAUDE.md` with your conventions (language, testing, style, etc.).
5. Start with a small task: “Add a hello-world endpoint and a basic test.”
6. Always read the proposed changes and run the app/tests yourself before accepting.
7. Progress to multi-file features using the Content Tracker style or your own interview projects.

---

## Must-Do’s When Using Claude Code

- **Follow along in a real folder** — Watching is not the same as steering.
- **Read before you accept** — Claude asks for permission before edits and commands. Read the plan.
- **Treat “done” and “verified” as different** — When Claude says it is finished, that is “done.” When you have run the app, tested the endpoints, and reviewed the diff, that is “verified.” Only commit verified work.
- **Write a strong `CLAUDE.md`** — Put coding standards, preferred libraries, architecture decisions, and review checklists here. It is read every session.
- **Manage context** — Use `/clear` and `/compact` deliberately. Long sessions get expensive and less accurate.
- **Choose the right model/effort** — Haiku for simple sub-agent work, Sonnet/Opus for complex multi-file changes.
- **Use specs for larger features** — Write a clear spec first, then implement from it (especially good for interviews and portfolio projects).
- **Keep official docs open** — Features and defaults change frequently.
- **Version control everything** — Commit `CLAUDE.md`, `.claude/settings.json`, skills, and agents. Keep personal notes in `CLAUDE.local.md` (gitignored).
- **Verify security-sensitive work yourself** — Especially auth, database migrations, and deployment configs.

---

## FAQ

**Q: How is Claude Code different from ChatGPT / Claude chat / Copilot / Cursor autocomplete?**  
A: Chat and autocomplete suggest snippets. Claude Code is an agent that lives inside your project: it reads the whole codebase, plans across files, edits, runs tests/commands, and iterates. You approve actions.

**Q: Do I need a paid plan?**  
A: Yes. Claude Code is included with paid Claude plans (Pro and above) or via Anthropic Console API credits. Free claude.ai does not include it. Local models via Ollama are also possible.

**Q: Will Anthropic train on my code?**  
A: Under Team/Enterprise terms, your code and conversations are not used for training (unless your organization explicitly opts in). Check current policy for your plan.

**Q: What is `CLAUDE.md` and do I need one?**  
A: It is a markdown file of project instructions that Claude reads at the start of every session. Highly recommended for any non-trivial project. Put conventions, architecture, testing rules, and “do not” rules here.

**Q: How do I stop Claude from doing something dangerous?**  
A: Use permission modes, carefully review every tool-use request, and keep checkpoints. You can always stop the session.

**Q: Can I use it with VS Code / JetBrains / Desktop?**  
A: Yes. The CLI has the fullest feature set. VS Code and JetBrains have integrations; the Desktop app supports multiple sessions. Core concepts (`CLAUDE.md`, MCP, skills) work across surfaces.

**Q: How much does it cost in practice?**  
A: Depends on plan and model. Pro is a solid starting point for learning and medium projects. Use Haiku for cheap sub-tasks and compact context to stay within limits.

**Q: Is the Content Tracker project useful for interviews?**  
A: Yes. It demonstrates full-stack skills (FastAPI, DB migrations, JWT auth, Docker, cloud deployment) that are relevant for AI Engineer / ML Engineer / backend-leaning roles. The process (spec-driven development with an agent) is also a strong talking point.

---

## Project Implementation Ideas Using Claude Code

Use Claude Code to accelerate the projects already listed in `MUST_DO_PROJECTS.md`, or build the following portfolio pieces:

1. **Content Tracker (Telusko reference)**  
   Full Kanban board for video content: FastAPI + SQLAlchemy + Alembic + JWT roles + vanilla JS frontend + Docker + Cloud Run. Excellent end-to-end example.

2. **RAG Knowledge Assistant over Support Docs**  
   Ingest FAQs / ticket history, chunk + embed, retrieve, generate answers. Add evaluation set and failure analysis. Strong AI Engineer signal.

3. **Ticket Prioritization / Routing API**  
   Classical ML model served with FastAPI. Claude Code can scaffold the API, tests, Dockerfile, and basic monitoring hooks.

4. **Spec-Driven Feature Addition**  
   Write a short spec for a new endpoint or ranking stage, then implement it entirely with Claude Code while you review and verify. Practice the exact workflow you would use in a real job.

5. **GitHub MCP Integration Demo**  
   Connect Claude Code to GitHub via MCP so it can read issues, create PRs, and update status. Great for showing agentic tooling maturity.

6. **Monitoring & Drift Sketch**  
   Extend one of the above projects with simple data-quality checks, logging, and a short design doc on retraining triggers.

### Suggested Workflow for Any Project
- Write a short problem statement and success criteria.
- Create `CLAUDE.md` with stack, style, and testing rules.
- Break work into specs or small tasks.
- Let Claude implement, then you review diffs, run tests, and commit.
- Document trade-offs and limitations in the README (excellent interview material).

---

## Next Steps
1. Install Claude Code and complete first login.
2. Clone or create a practice repo.
3. Write your first `CLAUDE.md`.
4. Pick one project idea above (or from `MUST_DO_PROJECTS.md`) and implement the first feature with Claude Code.
5. Keep a short log of what worked well and what you had to correct — this becomes strong interview stories.

Happy building. Treat Claude Code as a highly capable junior engineer that needs clear direction and careful review.
