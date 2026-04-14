# Skill: MCP Tool Usage

## Available MCP Servers

### filesystem
Used by all agents to read and write generated files.
- `read_file` — read an existing file
- `write_file` — create or overwrite a file
- `create_directory` — create a directory
- `list_directory` — list contents of a directory

Usage pattern:
```
create_directory("./output/backend/routes")
write_file("./output/backend/routes/auth.js", <content>)
```

### github (if configured)
Used by the DevOps Agent to push the final output to GitHub.
- `create_repository` — create a new repo
- `push_files` — push multiple files in one commit
- `create_pull_request` — open a PR

### brave-search (if configured)
Used by the Planner Agent to look up latest stable versions of packages.
- `search` — search for current package versions or documentation

## Rules
- Always use filesystem MCP to write files — never output code as chat text and expect it to be saved
- Confirm every file write with the filepath
- If an MCP tool fails, retry once with corrected parameters before escalating to Orchestrator
