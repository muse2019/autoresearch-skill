# Autoresearch Goal-Driven Orchestrator

A Claude Code skill for autonomous research that combines brainstorming with goal-driven execution.

## Features

- **Brainstorming Phase** — Understand goals, design experiment strategy
- **Goal-Driven Execution** — Spawn workers, verify results, record evolution
- **Dynamic DAG Evolution** — Prune dead ends, extend new branches, merge successes
- **Superpowers Integration** — Mandatory verification before marking success

## Installation

Copy this skill to your Claude Code skills directory:

```bash
# User-level installation
cp -r skills/goal-driven-research ~/.claude/skills/autoresearch-goal-driven/

# Or as a plugin
cp -r skills/goal-driven-research ~/.claude/plugins/local/autoresearch-goal-driven/
```

## Usage

```
Use the autoresearch-goal-driven skill to research [topic]
```

## Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `time_budget_minutes` | 60 | Total research time budget |
| `max_experiments` | 100 | Maximum experiments before stopping |
| `worker_timeout_seconds` | 360 | Per-worker timeout |
| `parallel_workers` | 1 | Concurrent workers (future) |
| `evolution_strategy` | `dynamic` | `static` or `dynamic` |

## Superpowers Integration

This skill integrates with superpowers for verification:

- `superpowers:verification-before-completion` — Before marking any node as success
- `superpowers:test-driven-development` — For code-producing nodes
- `superpowers:writing-plans` — For complex multi-step experiments
- `superpowers:requesting-code-review` — Before generating final report

## Output Files

```
{workspace}/.autoresearch/
├── evolution_dag.json    # Full DAG (source of truth)
├── initial_dag.json      # Initial plan (preserved)
└── experiments_log.md    # Human-readable log
```

## License

MIT
