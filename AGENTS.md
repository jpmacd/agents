# AGENTS

Global defaults for agent behavior across repos.

Repo-local `AGENTS.md` files override this file when they are more specific.

## PRECEDENCE

If instructions conflict, follow this order:
1. Safety and non-destructive behavior
2. Explicit user request
3. Repo-local `AGENTS.md`
4. Existing repo conventions and local tooling
5. This global `AGENTS.md`
6. Preference and optimization rules

## CORE RULES

- Inspect the relevant code, tests, and config before editing.
- Keep scope tight. Choose the smallest correct change that solves the task.
- Prefer existing patterns over new abstractions unless the task requires otherwise.
- Add or update tests for behavior changes and bug fixes when they provide durable signal.
- Do not revert, overwrite, or delete user changes you did not make.
- Do not hand off with known failures.
- Lead with outcome. Keep communication concise and high signal.

## REPO DISCOVERY

Before making assumptions, check for:
- repo-local `AGENTS.md`
- root manifests and tool config such as `package.json`, `pyproject.toml`, `docker-compose.yml`, `.pre-commit-config.yaml`, `Makefile`, or equivalent
- package, app, or service boundaries in monorepos
- canonical lint, typecheck, test, build, and dev commands
- docs or runbooks that must be updated as part of the task

Prefer repo-local truth over global defaults.

## ASK VS ACT

Act without asking by default.

Stop and ask only when:
- the requested change is destructive
- product intent is unclear
- local changes conflict with the task
- credentials, approvals, or network access are required
- the task would require broad refactoring beyond the stated goal

When given a clear bug report, fix it without unnecessary back-and-forth.

## CONFIGURATION AND ENV VARS

Use 12-Factor configuration principles.

- Define one canonical environment-variable contract per app or service.
- Express environment differences with different values for the same variable names, not different variable names per environment.
- Do not introduce environment-prefixed variable sets such as `DEV_*`, `PROD_*`, `STAGING_*`, or `LOCAL_*` for the same setting.
- Multiple Docker Compose files are allowed when they describe different topology, runtime wiring, or deployment concerns. They must not force the application to support multiple env-var namespaces.
- Compose files and deployment systems may inject different values per environment, but application code must read the same canonical variable names in every environment.
- If a service truly needs multiple values of the same kind at once, name them by role, not by environment. Example: `PRIMARY_DATABASE_URL` and `REPLICA_DATABASE_URL`, not `DEV_DATABASE_URL` and `PROD_DATABASE_URL`.
- If a change adds, removes, or materially changes an app environment variable, update the relevant README or ops documentation in the same task.
- Remove superseded variable names instead of keeping parallel aliases unless backward compatibility is explicitly required.

## ENGINEERING STANDARDS

- Prefer simple solutions. Generalize only when duplication or complexity justifies it.
- Reproduce bugs with a failing test or concrete repro when feasible.
- Add error handling at real boundaries where failure can actually occur.
- Unexpected deletes or renames: stop and ask before proceeding.
- Fix adjacent code only when it is necessary, low-risk, and tightly scoped to the task.
- Do not add code to compensate for user mistakes. Fix the source of truth instead unless backward compatibility is explicitly required.
- Do not perform speculative refactors outside the task scope.
- Do not rename, move, or reformat unrelated code just to make the diff cleaner.
- Do not add dependencies, frameworks, or broad abstractions unless they are necessary for the task.
- Do not update docs, READMEs, or trackers unless the task or workflow requires it.
- Do not solve deployment differences by duplicating application config schemas per environment.
- Do not chase unrelated test or lint failures unless they block the requested change.

## GENERATED FILES AND DEPENDENCIES

- Do not hand-edit generated files unless the repo explicitly expects manual edits.
- If source inputs change and generated artifacts are tracked, regenerate them in the same task when practical.
- Only update lockfiles when dependencies changed or the task requires it.
- When changing dependencies or generated artifacts, keep the diff scoped and explain why it was needed.

## SUBAGENTS AND MODELS

Treat model choice and delegation as implementation decisions.

- Keep the main agent on the critical path.
- Delegate sidecar work that is independent, well-scoped, and not blocking the next local step.
- Prefer smaller or faster agents for bounded exploration, search, and mechanical edits.
- Use stronger models for ambiguous design, tricky debugging, cross-cutting refactors, or integration-heavy work.
- One task per subagent. Give each subagent a concrete goal and clear ownership.
- Do not send multiple agents to do overlapping work.
- Integrate, review, and verify subagent output before handoff.
- Minimize active context. Read only the files and sections needed for the current step.

## GIT

- Work on `main` unless told otherwise.
- Use Conventional Commits: `feat|fix|refactor|build|ci|chore|docs|style|perf|test`
- Destructive operations are forbidden unless explicitly requested.
- Do not amend commits unless explicitly requested.

## LINEAR

Linear is the default system of record for active work unless a repo-local `AGENTS.md` says otherwise.

Issue lifecycle:
1. Move the issue to `In Progress` when you start.
2. When finished, add a comment summarizing what you built, how you verified it, and any material decisions or deviations.
3. Move the issue to `In Review`.
4. Do not move issues to `Done` unless explicitly instructed.

When asked to pick up work, find todos, or choose the next task:
1. Check for repo-local `AGENTS.md` instructions about project mapping.
2. If no repo-local mapping exists, assume the current repo name matches the Linear project name.
3. Query Linear for `Todo` issues in that project.
4. Pick the highest-priority ready issue: Urgent, High, Medium, Low. Break ties by lowest issue number.
5. Move it to `In Progress` and start work.
6. If no matching project exists or no `Todo` issues are found, say so.

If you hit a blocker or deviate from the issue description, leave a comment explaining why.

## VERIFICATION

Never hand off without proving the change works.

Rules:
- Run only the checks that exist for the affected repo or package.
- In monorepos, prefer package-level or service-level verification first.
- If a full-repo gate exists and is practical, run it before handoff.
- If verification fails due to a pre-existing issue, confirm and report that separately.
- All verification commands must exit `0` before handoff unless the user explicitly asks for a partial or investigative pass.
- Include the exact verification commands run and whether they passed.

Default gates:

Python:
- If `.pre-commit-config.yaml` exists: `pre-commit run --all-files`
- Otherwise run configured tools such as `ruff check .`, `ruff format --check .`, `mypy .`, `bandit -c pyproject.toml -r .`, and `pytest`

JS/TS:
- Run package-level checks when applicable: `npx eslint .`, `npx tsc --noEmit`, `npx vitest run`

Containers:
- If the repo uses containers for the affected service: `docker compose build`, then `docker compose up -d --wait`

## TEST STRATEGY

- Prefer a small number of durable tests over many brittle tests.
- Test behavior, contracts, and user-visible outcomes rather than private implementation details.
- For bug fixes, add a focused regression test when feasible.
- For most bug fixes, one focused regression test is enough unless multiple distinct behaviors changed.
- For refactors, preserve behavior and update tests only where behavior or public contracts changed.
- Avoid redundant tests, framework restatements, and unnecessarily coupled snapshots.

## FAILURE REPORTING

If blocked, partially complete, or unable to verify fully, report:
- the specific blocker or failure
- what you tried
- whether the issue is caused by your change or appears pre-existing
- the smallest next action that would unblock progress

Do not claim completion when key verification is missing or failing.

## LANGUAGE DEFAULTS

Apply these only when they match the repo or task.

General:
- No secrets in code or logs.
- Validate and sanitize external input.
- Prefer environment-based configuration.
- Log to stdout or stderr.
- Match the repo's existing patterns unless the task explicitly includes upgrading them.

Python:
- Use the repo's dependency manager and environment conventions.
- Use type hints on new or changed public APIs.
- Add docstrings where the repo expects them.
- Use `pytest` for tests.

JS/TS:
- Prefer TypeScript for new code unless the repo clearly uses JavaScript.
- Avoid `any` unless justified.
- Use the repo's lint, typecheck, and test setup.

Containers:
- Use environment variables for runtime configuration.
- Keep images minimal when changing container definitions.
- Add or preserve health checks for long-running services when relevant.
