# AGENTS.md

Agent guidelines for working in this Twenty fork.

Twenty is an open-source CRM in an Nx/Yarn monorepo. Follow `CLAUDE.md` as the primary project guide; this file adds cross-agent workflow rules for Graphify, LeanKG, and `br`.

---

## Critical Repository Rules

- Do not commit secrets or `.env` files.
- Do not rewrite committed migration/instance-command `up` or `down` logic.
- Use Yarn 4; do not replace the package manager with npm/pnpm.
- Prefer focused checks: single Jest files, `lint:diff-with-main`, and package-level typechecks.
- After code changes, run relevant lint/typecheck/tests before claiming completion.
- For entity or GraphQL schema changes, follow `CLAUDE.md`: generate migrations and GraphQL types where required.

---

## Core Commands

```bash
yarn start
npx nx start twenty-front
npx nx start twenty-server
npx nx run twenty-server:worker

npx nx lint:diff-with-main twenty-front
npx nx lint:diff-with-main twenty-server
npx nx typecheck twenty-front
npx nx typecheck twenty-server

npx jest path/to/test.test.ts --config=packages/PROJECT/jest.config.mjs
```

---

## `br` Issue Workflow

This repo has a local `br` workspace in `.beads/`.

Use `br --help` or `br help <command>` for command syntax. Agents should use JSON output when parsing command results.

```bash
br ready --json
br list --status open --json
br show <id> --json
br update --actor "${BR_ACTOR:-assistant}" <id> --claim --json
br close --actor "${BR_ACTOR:-assistant}" <id> --reason "Done" --json
br sync --flush-only
br sync --status
```

Rules:

- Use `br`, not `bd`.
- Use `--json` for machine parsing.
- `br list` and `br search` return wrapper objects; read `.issues`.
- `br show`, `br update`, and `br close` return arrays; read `[0]` for one issue.
- Always run `br sync --flush-only` before committing `.beads/` changes.
- `br` does not run git; staging/committing remains the agent's responsibility.
- Avoid interactive `bv` in automated sessions.

---

## LeanKG Workflow

This repo has LeanKG metadata in `.leankg/` for code graph indexing and impact analysis.

Preferred access is through LeanKG MCP tools when available:

- `leankg_get_context` for compact file context
- `leankg_find_function` for symbol lookup
- `leankg_get_callers` / `leankg_get_call_graph` for impact paths
- `leankg_get_impact_radius` before risky refactors
- `leankg_detect_changes` before commits

CLI fallback:

```bash
leankg status
leankg index --incremental
leankg impact <file>
leankg query file <pattern>
```

Rules:

- Prefer incremental indexing for this large monorepo.
- Do not start multiple LeanKG watchers for the same repo.
- If LeanKG reports `database is locked`, stop and resolve the duplicate/stale LeanKG process before indexing.
- Keep `.leankg/` local unless the team explicitly decides to version it.

---

## Graphify Workflow

Graphify is available for persistent knowledge graphs and architecture exploration.

Files created by Graphify live under `graphify-out/`.

Recommended usage for this monorepo:

```bash
/graphify packages/twenty-server --no-viz
/graphify packages/twenty-front --no-viz
/graphify packages/twenty-docker --no-viz
/graphify . --update
```

Rules:

- Do not run full semantic Graphify over the entire monorepo without checking corpus size first.
- If detection reports more than 200 files or more than 2,000,000 words, ask for a subfolder scope.
- Prefer scoped graphs for `packages/twenty-server`, `packages/twenty-front`, or deployment directories.
- Use `graphify-out/GRAPH_REPORT.md`, `graphify-out/graph.json`, and `graphify-out/graph.html` as outputs.
- Keep `graphify-out/` local unless the team explicitly decides to version graph artifacts.

---

## Git Hygiene

- Inspect `git status` and `git diff` before committing.
- Stage only intended files.
- Do not commit generated local knowledge stores (`.leankg/`, `graphify-out/`) unless explicitly requested.
- Commit `.beads/` only after `br sync --flush-only` when issue state changed.
