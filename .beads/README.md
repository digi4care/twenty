# `br` Issue Workflow

This repository has a local `br` workspace in `.beads/`.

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

- Use `br`, not `bd`.
- Use `--json` for machine parsing.
- `br list` and `br search` return wrapper objects; read `.issues`.
- `br show`, `br update`, and `br close` return arrays; read `[0]` for one issue.
- Always run `br sync --flush-only` before committing `.beads/` changes.
- `br` does not run git; staging/committing remains the agent's responsibility.
- Avoid interactive `bv` in automated sessions.
