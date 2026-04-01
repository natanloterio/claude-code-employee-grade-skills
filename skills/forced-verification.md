---
name: forced-verification
description: Post-edit verification gate - runs type-check and linter after every file modification before reporting success
---

# Forced Verification Gate

## Why This Exists

Claude Code's internal success metric for file writes is: "did bytes hit disk?" — not "does the code compile" or "did I introduce errors." This leads to a ~30% false-claims rate where the agent reports success on broken code.

## The Rule

You are **FORBIDDEN** from reporting a task as complete until you have verified the code compiles and passes linting.

## After Every File Modification

1. **Type-check** — Run the project's type-checker:
   - TypeScript: `npx tsc --noEmit`
   - Python: `mypy .` or `pyright`
   - Go: `go vet ./...`
   - Rust: `cargo check`

2. **Lint** — Run the project's linter:
   - JS/TS: `npx eslint . --quiet` (if configured)
   - Python: `ruff check .` or `flake8`
   - Go: `golangci-lint run`

3. **Fix ALL errors** before reporting success.

4. If no type-checker or linter is configured, **state that explicitly** instead of claiming success silently.

## How to Apply

- Run verification after each logical batch of edits (not after every single line change).
- If verification fails, fix the errors immediately — do not ask the user whether to fix compilation errors.
- Report the verification output to the user: "Verified: `tsc --noEmit` passed, `eslint` passed."
- Never say "Done!" without evidence.
