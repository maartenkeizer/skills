# Agent Skills by Maarten Keizer

A collection of agent skills for AI coding assistants. Each skill is a self-contained `SKILL.md` that gives your agent specialized capabilities.

## Install

```bash
npx skills add maartenkeizer/skills
```

Or install a specific skill:

```bash
npx skills add maartenkeizer/skills --skill simplify
```

## Skills

### simplify

**The extracted Claude Code internal `/simplify` slash command.** A multi-agent review-and-fix workflow that spawns three parallel subagents to analyze your code from different angles, then applies fixes directly.

When triggered, it:

1. **Identifies scope** — checks staged/unstaged changes or recently modified files
2. **Spawns 3 subagents in parallel:**
   - **Reuse & deduplication** — finds existing helpers, shared types, duplicate logic that should be consolidated
   - **Code quality & maintainability** — catches brittle patterns, redundant state, leaky abstractions, weak naming
   - **Efficiency & performance** — flags N+1 queries, duplicate work, missed concurrency, memory leaks
3. **Aggregates findings** — merges overlapping issues, prioritizes by impact
4. **Applies fixes** — minimal, targeted edits that preserve behavior
5. **Validates** — runs tests, type checks, lint on affected scope

Use it for:
- Refactor passes and cleanup
- PR polish before merging
- Post-feature code review
- Deduplication of newly written code

Works with any agent that supports subagent spawning (Claude Code, Codex, Cursor, etc.).

## License

MIT
