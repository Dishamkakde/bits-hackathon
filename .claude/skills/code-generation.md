# Skill: Code Generation

## Purpose
Defines standards all code-generating agents must follow when producing application code.

## Language Standards
- Use modern JavaScript (ES2022+) or TypeScript if specified
- ESM imports (`import/export`) — no CommonJS `require()`
- Async/await — no raw Promise chains or callbacks
- Destructuring, optional chaining, nullish coalescing where appropriate

## File Writing Protocol
When writing a file:
1. State the filename and purpose before writing
2. Write the complete file content — no truncation
3. Use the filesystem MCP `write_file` tool to save it
4. Confirm: "Written: <filepath>"

## Code Quality Rules
- No TODO comments in generated code
- No placeholder functions (`function foo() { /* implement */ }`)
- Every function must have a clear single responsibility
- Error messages must be human-readable and actionable
- All async operations must have error handling

## Naming Conventions
- Files: kebab-case (`user-controller.js`)
- Variables/functions: camelCase
- Classes/components: PascalCase
- Constants: UPPER_SNAKE_CASE
- Database tables: snake_case
