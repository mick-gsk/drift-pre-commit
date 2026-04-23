# drift-pre-commit

[pre-commit](https://pre-commit.com) hooks for [drift-analyzer](https://github.com/mick-gsk/drift) —
detect architectural erosion in Python codebases before every commit.

## Quick start

Add to your `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/mick-gsk/drift-pre-commit
    rev: v1.0.0
    hooks:
      - id: drift-check
```

Then install:

```bash
pre-commit install
```

## Available hooks

| ID | Description | Fails on |
|----|-------------|----------|
| `drift-check` | Standard architectural drift check | `high` severity (default) |
| `drift-check-strict` | Strict check for teams with low tolerance | `medium` severity |

## Configuration

The hooks respect your `drift.yaml` in the project root.
To initialise a config: `drift init`

To override the fail threshold per-project:

```yaml
repos:
  - repo: https://github.com/mick-gsk/drift-pre-commit
    rev: v1.0.0
    hooks:
      - id: drift-check
        args: [--fail-on, medium]
```

## Requirements

- Python ≥ 3.11
- pre-commit ≥ 3.0.0

The hooks install `drift-analyzer` automatically via `additional_dependencies`.
No manual installation required.

## Versioning

Tags on this repo mirror `drift-analyzer` releases.
Use `pre-commit autoupdate` to stay current.

## License

MIT — see [drift-analyzer](https://github.com/mick-gsk/drift) for details.
