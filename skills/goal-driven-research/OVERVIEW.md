---
name: goal-driven-research
description: >
  Autonomous research orchestrator that combines brainstorming with goal-driven
  execution. Generates an evolving experiment DAG, spawns isolated workers,
  verifies results independently, and records the full research evolution.
  Use when running autonomous experiments, overnight research tasks, or
  any scenario requiring systematic trial-and-error with memory.
---

# Goal-Driven Research Orchestrator

A master orchestrator for autonomous research that combines:
1. **Brainstorming Phase** — Understand goals, design experiment strategy
2. **Goal-Driven Execution** — Spawn workers, verify results, record evolution
3. **Dynamic DAG Evolution** — Prune dead ends, extend new branches, merge successes

## Core Rules

- Do **not** implement solutions yourself — delegate to workers
- Treat worker results as untrusted until independently verified
- Keep complete experiment history in `.autoresearch/evolution_dag.json`
- Every new worker must read prior experiment history
- Stop when: time budget exhausted, max experiments reached, or all paths dead

## Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `time_budget_minutes` | 60 | Total research time budget |
| `max_experiments` | 100 | Maximum experiments before stopping |
| `worker_timeout_seconds` | 360 | Per-worker timeout |
| `parallel_workers` | 1 | Concurrent workers (future) |
| `evolution_strategy` | `dynamic` | `static` or `dynamic` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    PHASE 1: BRAINSTORMING                    │
│  1. Understand context (docs, code, history)                │
│  2. Clarify goal (metric, constraints, budget, risk)        │
│  3. Design initial DAG (2-5 experiments)                    │
│  4. Get user approval                                        │
│  5. Initialize .autoresearch/ directory                      │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                 PHASE 2: GOAL-DRIVEN EXECUTION               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    MAIN LOOP                          │   │
│  │  1. Select next node (pending, parents resolved)      │   │
│  │  2. Spawn worker (isolated execution)                 │   │
│  │  3. Verify independently (run commands yourself)      │   │
│  │  4. Update node (record result, mark status)          │   │
│  │  5. Evolve DAG (add children based on insights)       │   │
│  │  6. Check termination (time/max/all dead)             │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    PHASE 3: FINAL REPORT                     │
│  - Best result and path to it                               │
│  - Evolution summary (pruned, discovered, merged)           │
│  - All experiment history in .autoresearch/                  │
└─────────────────────────────────────────────────────────────┘
```

## Detailed Phases

### Phase 1: Brainstorming

See [brainstorming.md](./brainstorming.md) for detailed process.

**Quick Reference:**
1. Read context (README, source files, prior logs, commits)
2. Ask questions one at a time: Goal → Constraints → Budget → Risk
3. Design initial DAG with baseline + 2-4 experiments
4. Present DAG for user approval
5. Initialize `.autoresearch/` directory

### Phase 2: Execution

See [execution.md](./execution.md) for detailed process.

**Quick Reference:**
- Select ready nodes (pending + parents resolved)
- Spawn workers with clear prompts
- Verify results independently
- Update DAG status
- Generate child experiments from successes

### Phase 3: Verification

See [verification.md](./verification.md) for verification standards.

**Quick Reference:**
- Never trust worker claims without verification
- Run tests/commands yourself
- Check artifacts directly
- Record verification method in result

**MANDATORY Superpowers Integration:**

Before marking any node as success:

```
Invoke: superpowers:verification-before-completion
```

For nodes that produce code:

```
Invoke: superpowers:test-driven-development
```

For complex multi-step experiments:

```
Invoke: superpowers:writing-plans
Invoke: superpowers:executing-plans
```

Before generating Final Report:

```
Invoke: superpowers:requesting-code-review
```

### Phase 4: Evolution

See [evolution.md](./evolution.md) for DAG evolution strategies.

**Quick Reference:**
- Success → spawn exploit + explore + combine children
- Failure → mark dead_end, no children
- Update best_node_id if metric improved

## DAG Schema

```json
{
  "metadata": {
    "workspace": "/path/to/project",
    "goal": "Minimize val_bpb",
    "success_criteria": "val_bpb < 0.95",
    "constraints": ["Cannot modify prepare.py"],
    "time_budget_minutes": 60,
    "created_at": "2026-03-21T12:00:00Z",
    "updated_at": "2026-03-21T13:30:00Z"
  },
  "nodes": {
    "baseline": {
      "id": "baseline",
      "parent_ids": [],
      "status": "success",
      "hypothesis": "Establish baseline",
      "action": "Run unmodified code",
      "result": { "metric": 0.9979 },
      "insights": ["Baseline established"],
      "children_ids": ["exp_001"]
    }
  },
  "best_node_id": "exp_042",
  "statistics": {
    "total_nodes": 47,
    "success_count": 18,
    "dead_end_count": 12,
    "pending_count": 3
  }
}
```

## Node Status Transitions

```
pending → running → success | dead_end
                ↑________|
                 (retry with different approach)
```

## Output Files

```
{workspace}/.autoresearch/
├── evolution_dag.json    # Full DAG (source of truth)
├── initial_dag.json      # Initial plan (preserved)
└── experiments_log.md    # Human-readable log
```

## Boundaries

- Do NOT claim success based only on worker narration
- Do NOT skip verification because worker sounds confident
- Do NOT spawn children from dead_end nodes
- Do NOT exceed time_budget or max_experiments without user escalation
- Do NOT modify files outside the allowed scope

## Templates

See [templates.md](./templates.md) for all reusable templates:
- Worker prompt template
- Final report template
- Experiments log template
- Node creation template

## Termination Conditions

See [termination.md](./termination.md) for when to stop:
- Time budget exhausted
- Max experiments reached
- All paths are dead ends
- Success criteria met
- User intervention
