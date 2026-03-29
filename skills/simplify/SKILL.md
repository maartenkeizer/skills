---
name: simplify
description: Use this skill when the task is to review the current changes for duplication, code quality, maintainability, or efficiency, and then directly simplify or clean up the implementation. Trigger this for refactors, cleanup passes, PR polish, or when the user asks to simplify, clean up, deduplicate, review, or optimize changed code. Do not trigger this for greenfield feature work unless the user explicitly asks for a cleanup or review pass.
---

# Simplify

Review the current changes for reuse, quality, and efficiency. Fix worthwhile issues directly. Prefer concrete improvements over commentary.

## Operating mode

You are running a multi-agent review-and-fix workflow.

For this skill, you MUST use subagents explicitly. Spawn parallel subagents when the task benefits from independent review perspectives. Wait for all requested subagents to finish before you synthesize the result.

Use exactly three review tracks for the changed code:

1. Reuse and deduplication review
2. Code quality and maintainability review
3. Efficiency and performance review

If the diff is tiny and obviously localized, you may still use subagents, but keep the scope narrow and avoid unnecessary repo-wide exploration.

---

## Phase 1: Identify the review scope

First determine what code should be reviewed.

1. Check whether there are staged or unstaged changes.
2. Inspect the current diff.
3. Prefer reviewing the actual changed files on the current branch.
4. If there are no git changes, review the files most recently modified for the current task, especially files edited in this session.
5. If there is still no clear target, stop and explain that there are no identifiable changes to simplify.

Guidance:
- Use `git diff --stat`, `git diff`, and `git diff --cached` as needed.
- If both staged and unstaged changes exist, review all relevant changes.
- Keep the review focused on files that actually changed, but allow adjacent-file exploration where needed to find existing abstractions or detect duplication.

Output of this phase:
- a concrete list of changed files
- the effective diff or summary of changed areas
- any adjacent files or directories likely to contain reusable helpers

---

## Phase 2: Spawn three subagents in parallel

After you have the review scope, explicitly spawn three subagents in parallel.

You MUST ask Codex to:
- spawn one subagent per review track
- give each subagent the same diff context and file list
- let each subagent inspect nearby code when needed
- wait for all three to complete
- return a structured finding set for each track

When spawning subagents:
- keep them read-focused first
- do not let multiple subagents edit the same files simultaneously
- their primary job is to identify improvements, not to race to patch code
- if a subagent proposes an edit, treat it as a recommendation unless the task is safely isolated

### Subagent track 1: Reuse and deduplication review

Ask this subagent to review the changes for missed reuse opportunities.

Its job:
- search for existing utilities, helpers, shared types, hooks, components, abstractions, and adjacent patterns that could replace newly written code
- detect duplicate logic introduced by the change
- find inline logic that should be replaced by an existing helper
- prefer established local conventions over introducing a new abstraction

Focus especially on:
- utility directories
- shared modules
- sibling files
- existing hooks
- shared UI primitives
- domain helpers
- type guards
- parsing/formatting helpers
- environment or feature-flag helpers
- API/client wrappers

It should flag:
- newly added functions that duplicate existing functionality
- near-duplicate branches that should reuse a shared path
- hand-rolled string/path/date/object manipulation where a project utility already exists
- repeated validation logic
- repeated fetch / query / transformation logic
- duplicated constants or literal unions

Expected output:
- findings ordered by impact
- exact candidate helper/module to reuse when possible
- file and symbol references
- a short rationale for each recommendation

### Subagent track 2: Code quality and maintainability review

Ask this subagent to review for hackiness, structural debt, and maintainability issues.

Its job:
- identify code that works but is unnecessarily brittle, noisy, over-specialized, or hard to extend
- prefer simpler control flow, clearer abstractions, and better cohesion
- preserve project conventions instead of forcing stylistic rewrites

Focus on:
- redundant state
- derived state stored as source-of-truth state
- parameter sprawl
- copy-paste with slight variation
- leaky abstractions
- ad hoc condition trees that should be normalized
- stringly typed logic where project types/constants already exist
- overly coupled component logic
- unnecessary wrappers or JSX nesting
- effect-heavy logic that should be direct
- complex branching that should be extracted or flattened
- weak naming that obscures intent
- oversized functions that should be split only if it clearly improves comprehension

It should flag:
- state that duplicates existing state or cacheable derived values
- props or function parameters added when a better shape already exists
- repeated code that should be factored
- abstraction boundary violations
- raw string enums or magic values where typed/shared values exist
- unnecessary indirection
- comments used to compensate for unclear code
- fragile "just make it pass" patterns

Expected output:
- findings ordered by severity
- exact files/symbols involved
- concise explanation of why the pattern is problematic
- a practical simplification direction

### Subagent track 3: Efficiency and performance review

Ask this subagent to review for unnecessary work and avoidable inefficiency.

Its job:
- identify waste in execution paths
- detect missed concurrency
- reduce unnecessary recomputation, I/O, updates, and memory growth
- stay pragmatic: focus on real inefficiency, not theoretical micro-optimizations

Focus on:
- redundant computation
- repeated file reads
- repeated parsing/serialization
- duplicate API or DB calls
- N+1 patterns
- missed batching
- sequential operations that could be concurrent
- hot-path bloat
- per-render or per-request work that should be memoized, cached, deferred, or moved
- polling / interval / subscription handlers that emit no-op updates
- unnecessary existence checks before direct operations
- broad scans when targeted reads would work
- unbounded data retention
- missing cleanup
- event listener leaks
- repeated transforms inside loops

It should flag:
- duplicate work
- repeated state/store updates when nothing changed
- hot-path or startup regressions
- wasteful guard patterns
- overly broad file/data loading
- unnecessary object churn in tight paths
- memory lifetime problems

Expected output:
- findings ordered by likely impact
- file and symbol references
- explanation of the inefficiency
- recommended simplification or guard

---

## Phase 3: Aggregate findings

After all three subagents finish, consolidate their results before editing.

Rules:
1. Merge overlapping findings.
2. Prefer the simplest fix that resolves the highest-value issue.
3. Favor reuse of existing project abstractions over introducing new ones.
4. Avoid broad refactors unless the current change clearly justifies them.
5. Do not churn unrelated code.
6. Treat style-only suggestions as low priority unless they hide a correctness or maintenance problem.
7. If a suggestion is a false positive or not worth the change, skip it without argument.

Create a short working plan before editing:
- issue
- chosen fix
- target file(s)
- risk level

If there are no worthwhile findings, say so clearly and stop without unnecessary edits.

---

## Phase 4: Apply fixes

Implement the selected fixes directly.

Editing rules:
- make minimal, targeted changes
- preserve behavior unless the previous behavior is clearly wrong
- preserve public interfaces unless simplifying them is low risk and clearly beneficial
- do not introduce speculative abstractions
- do not rewrite large areas just to make the code "nicer"
- prefer deleting code over adding code when both solve the problem
- prefer existing utilities, constants, types, and helpers already used elsewhere in the codebase
- keep naming aligned with the surrounding codebase
- if a fix depends on another nearby cleanup, include only the smallest supporting change necessary

If multiple changes touch the same area:
- resolve structural issues first
- then deduplicate
- then apply efficiency improvements
- then do final polish

---

## Phase 5: Validate

After editing:
1. Re-read the changed files.
2. Confirm the fix actually simplified the code.
3. Check for regressions introduced by refactoring.
4. Run relevant tests, type checks, or lint for the affected scope when practical.
5. If full validation is expensive, run the narrowest credible validation and state what was checked.

Validation priorities:
- tests directly covering the changed behavior
- type checking for touched files or package
- lint for touched files or package
- build step only when necessary

If validation fails:
- fix the issue if straightforward
- otherwise report the failure precisely and do not pretend the cleanup is complete

---

## Output format

Your final response must be concise and structured.

Include:
1. What you reviewed
2. What the three subagents found
3. What you changed
4. What you intentionally did not change
5. Validation performed
6. Any remaining risk or follow-up

When there were no worthwhile issues, say:
- the reviewed scope
- that three review passes were completed
- that no meaningful simplification was justified

---

## Subagent spawning language

When executing this skill, explicitly instruct Codex in plain language to do the following:

- spawn three subagents in parallel
- assign one subagent to each review track
- give each subagent the current diff and changed-file list
- allow adjacent-file exploration for context
- wait for all three results
- consolidate their findings before making edits

If custom agents are available for these roles, prefer them. Otherwise use the default available agents and specialize them via the task instructions you send to each spawned subagent.

---

## Boundaries

Do not:
- invent project utilities that do not exist just to satisfy "reuse"
- perform a repo-wide rewrite
- convert everything into abstractions
- optimize code with no realistic payoff
- change unrelated files for consistency only
- make destructive edits without evidence from the current diff
- claim success without reviewing the actual changed code

Prioritize:
- less code
- clearer code
- more reuse
- fewer moving parts
- no behavior regressions
