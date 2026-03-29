# simplify

The extracted Claude Code internal `/simplify` slash command.

A multi-agent review-and-fix workflow that spawns three parallel subagents to analyze your code from different angles, then aggregates findings and applies fixes directly.

## How it works

1. **Identifies scope** — checks staged/unstaged git changes or recently modified files
2. **Spawns 3 subagents in parallel:**
   - **Reuse & deduplication** — finds existing helpers, shared types, duplicate logic that should be consolidated
   - **Code quality & maintainability** — catches brittle patterns, redundant state, leaky abstractions, weak naming
   - **Efficiency & performance** — flags N+1 queries, duplicate work, missed concurrency, memory leaks
3. **Aggregates findings** — merges overlapping issues, prioritizes by impact
4. **Applies fixes** — minimal, targeted edits that preserve behavior
5. **Validates** — runs tests, type checks, lint on affected scope

## When to use

- Refactor passes and cleanup
- PR polish before merging
- Post-feature code review
- Deduplication of newly written code

## Install

```bash
npx skills add maartenkeizer/skills --skill simplify
```

## Boundaries

This skill will not:
- Invent utilities that don't exist
- Perform repo-wide rewrites
- Convert everything into abstractions
- Optimize code with no realistic payoff
- Change unrelated files

It prioritizes: less code, clearer code, more reuse, fewer moving parts, no behavior regressions.
