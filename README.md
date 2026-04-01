# Claude Code Employee-Grade Skills

Production-grade skills and overrides for Claude Code that close the gap between default agent behavior and what you actually need for reliable code generation.

## The Problem

Out of the box, Claude Code:

- Reports "Done!" when bytes hit disk — not when code compiles
- Silently truncates file reads at 2,000 lines
- Silently truncates tool results at 50,000 characters
- Uses text grep, not AST — misses dynamic imports, re-exports, string references
- Auto-compacts context at ~167K tokens, destroying reasoning chains
- Defaults to "minimum viable patch" instead of proper fixes

These skills fix all of that.

## Skills

| Skill | What It Fixes |
|-------|--------------|
| [`forced-verification`](skills/forced-verification.md) | Agent claims success on broken code. Forces type-check + lint after every edit. |
| [`context-decay-prevention`](skills/context-decay-prevention.md) | Context amnesia after 15+ messages. Enforces phased work, Step 0 cleanup, and re-reads. |
| [`senior-dev-override`](skills/senior-dev-override.md) | Band-aid fixes instead of architectural fixes. Overrides the brevity mandate. |
| [`subagent-swarming`](skills/subagent-swarming.md) | Context decay on large tasks. Forces parallel sub-agents for 5+ file operations. |
| [`file-read-budget`](skills/file-read-budget.md) | Silent truncation of large files. Enforces chunked reading with offset/limit. |
| [`tool-result-truncation`](skills/tool-result-truncation.md) | Missing grep/search results. Detects and works around 50K char truncation. |
| [`semantic-search-safety`](skills/semantic-search-safety.md) | Missed references during renames. Forces multi-pass search across all reference types. |
| [`edit-integrity`](skills/edit-integrity.md) | Silent edit failures. Enforces read-before-edit and read-after-edit patterns. |

## Installation

### Option 1: Copy the CLAUDE.md (Quickest)

Copy [`CLAUDE.md`](CLAUDE.md) to your project root. It contains all 10 overrides as a single file that Claude Code reads automatically.

### Option 2: Install Individual Skills

Copy the skills you want from the `skills/` directory into your Claude Code skills folder:

```bash
# Copy all skills
cp skills/*.md ~/.claude/skills/

# Or copy specific ones
cp skills/forced-verification.md ~/.claude/skills/
cp skills/edit-integrity.md ~/.claude/skills/
```

### Option 3: Use as a Git Submodule

```bash
cd your-project
git submodule add https://github.com/YOUR_USERNAME/claude-code-employee-grade-skills .claude/skills/employee-grade
```

## How Skills Work

Claude Code skills are markdown files with YAML frontmatter. When placed in `~/.claude/skills/` or referenced in your project, Claude Code loads them as behavioral directives that override default system prompts.

Each skill has:
- **`name`** — identifier used to invoke or reference the skill
- **`description`** — one-line summary that helps Claude decide when the skill is relevant
- **Why This Exists** — the underlying Claude Code limitation
- **The Rule** — the non-negotiable behavioral override
- **How to Apply** — concrete steps for the agent to follow

## Contributing

Found another Claude Code limitation worth overriding? Open a PR with a new skill following the format in the existing files.

## License

MIT
