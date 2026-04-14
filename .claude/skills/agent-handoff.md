# Skill: Agent Handoff Protocol

## Purpose
Defines how agents pass context to each other to ensure clean, lossless handoffs.

## Shared Context Object
Every agent receives and updates a shared context. The Orchestrator maintains this and passes the relevant slice to each agent.

```json
{
  "prompt": "<original user prompt>",
  "requirements": {
    "app_type": "",
    "features": [],
    "stack": {},
    "constraints": []
  },
  "plan": {
    "folder_structure": [],
    "api_endpoints": [],
    "database_schema": {},
    "frontend_pages": [],
    "env_vars": []
  },
  "generated_files": [],
  "security_issues": [],
  "status": {
    "planner": "pending|complete",
    "backend": "pending|complete",
    "frontend": "pending|complete",
    "security": "pending|complete",
    "tester": "pending|complete",
    "devops": "pending|complete",
    "documenter": "pending|complete"
  }
}
```

## Handoff Rules
- An agent must not start until its dependencies are marked `complete` in status
- Each agent appends its output files to `generated_files[]`
- If an agent produces an error, it sets its status to `failed` with a reason — Orchestrator retries once
- Agents must not modify files written by other agents unless they are the Security Agent performing a patch

## Completion Signal
Each agent ends its turn with:
```
AGENT_COMPLETE: <agent_name>
FILES_WRITTEN: <comma-separated list>
```
