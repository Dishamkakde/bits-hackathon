# Autonomous Software Factory — Master Configuration

## What This Is
A multi-agent blueprint that generates a complete, production-ready application from a single prompt. No code is pre-written. Every file in the output is created autonomously by specialized AI agents at runtime.

---

## How to Trigger the System
Provide a single high-level prompt describing the application you want built. Example:

> "Build a task management web app with user authentication, project boards, task assignment, and due date tracking."

That is all. The system handles everything from architecture to deployment config.

---

## Agent Roster

| Agent | File | Responsibility |
|-------|------|----------------|
| Orchestrator | `.claude/agents/orchestrator.md` | Parses prompt, coordinates all agents, assembles final output |
| Planner | `.claude/agents/planner.md` | Designs architecture, API spec, DB schema, folder structure |
| Backend | `.claude/agents/backend.md` | Generates all server-side code |
| Frontend | `.claude/agents/frontend.md` | Generates all client-side code |
| Security | `.claude/agents/security.md` | Audits and patches generated code |
| Tester | `.claude/agents/tester.md` | Generates full test suite |
| DevOps | `.claude/agents/devops.md` | Generates Docker, CI/CD configs |
| Documenter | `.claude/agents/documenter.md` | Generates README and API docs |

---

## Execution Pipeline

```
User Prompt
    │
    ▼
[Orchestrator] — reads this file, loads all agents
    │
    ▼
[Planner] — produces architecture plan + API spec
    │
    ▼
[Backend] ──────────────── [Frontend]   ← parallel
    │                           │
    └───────────┬───────────────┘
                ▼
          [Security] — audits + patches all code
                │
                ▼
          [Tester] — generates test suite
                │
                ▼
          [DevOps] — generates Docker + CI config
                │
                ▼
        [Documenter] — generates README + API docs
                │
                ▼
        ./output/ — complete application
```

---

## MCP Tools in Use

### filesystem
All agents use the filesystem MCP server to write generated files to `./output/`.
No agent outputs code as chat text — every file is written via `write_file`.

### github
The DevOps Agent uses the GitHub MCP server to push the completed `./output/` directory to a new repository after generation is complete.

---

## Skills Applied to All Agents
- **code-generation** — enforces code quality, naming conventions, no placeholders
- **mcp-tools** — defines how agents interact with MCP servers
- **agent-handoff** — defines the shared context object and completion protocol

---

## Output Structure
After a successful run, `./output/` will contain:

```
output/
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   └── package.json
├── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
├── tests/
├── .github/workflows/ci.yml
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── README.md
└── ARCHITECTURE.md
```

---

## Orchestrator Instructions
When you (Claude) read this file, you are acting as the Orchestrator. Follow these steps exactly:

1. Read the user's prompt carefully. Extract: app type, core features, any tech preferences, any constraints.
2. Load and follow `.claude/agents/planner.md` — produce the architecture plan before writing any code.
3. Load and follow `.claude/agents/backend.md` — generate backend using the plan.
4. Load and follow `.claude/agents/frontend.md` — generate frontend using the plan and backend API spec.
5. Load and follow `.claude/agents/security.md` — audit and patch all generated code.
6. Load and follow `.claude/agents/tester.md` — generate tests for all generated code.
7. Load and follow `.claude/agents/devops.md` — generate deployment configuration.
8. Load and follow `.claude/agents/documenter.md` — generate README and architecture docs.
9. Confirm completion: list every file written to `./output/`.

Apply the skills in `.claude/skills/` throughout all steps.

Do not skip steps. Do not write application code yourself — invoke the specialist agents.
Do not stop until all 8 agents have completed and `./output/` contains a runnable application.

---

## Initial Prompt (for submission)
> Build a full-stack project management web application with user authentication, multiple project workspaces, task boards with drag-and-drop, task assignment to team members, due dates, priority levels, and a dashboard showing personal task summary — using Node.js/Express backend, React frontend, and PostgreSQL database.
