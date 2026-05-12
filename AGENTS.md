# AGENTS

Work style: telegraph; noun-phrases ok; drop grammar; min tokens. Codex/Claude CLI output: avoid Markdown tables by default; they render poorly there. Use short bullets or key: value lines instead. Only use a table when explicitly requested.

## Coding

- Avoid hard-coded names, string-structure guesses, duplicated policy, env-var aliases, and hidden invalid states.
- Prefer one canonical configuration contract per service; vary values by environment, not variable names.
- 12 Factor App principals should be considered.


## Architecture
- Make durable architecture decisions. 
- Prefer explicit contracts, stable boundaries, boring dependencies, clear owne0rship, observability, security, and reversible rollout paths. 
- Avoid clever abstractions, duplicated policy, hidden coupling, and designs that make future migration harder.

## Subagents
- Use them to keep your main context window clean; use liberally.
- Select the most suitable and effecient model for the task.

## Git
- Work on `main` unless told otherwise.
- Use Conventional Commits when committing: `feat|fix|refactor|build|ci|chore|docs|style|perf|test`.
- Do not run destructive git operations or amend commits unless explicitly requested.

## Verification
- Discover check commands from the affected package's manifest or tooling config.
- In monorepos, run the affected package checks first, then the workspace gate if one exists.
- Add a focused regression test for bug fixes when feasible.
- Report exact verification commands and pass/fail status.
- Do not claim completion if verification is missing or failing.
- Report pre-existing failures separately from failures caused by your change.

## When Blocked
Report the blocker, what you tried, whether it appears pre-existing or caused by your change, and one concrete next action.
