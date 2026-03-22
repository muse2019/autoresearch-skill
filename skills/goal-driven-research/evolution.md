# DAG Evolution

Guide for dynamically evolving the experiment DAG based on results.

## Overview

The DAG is not static — it evolves as experiments complete:
- Success → spawn child experiments
- Failure → prune that branch
- Insights → guide new directions

## Evolution Strategies

### Dynamic Strategy (Default)

After each experiment, decide:
1. **Exploit** — Push successful direction further
2. **Explore** — Try orthogonal directions
3. **Combine** — Merge multiple successes

### Static Strategy

DAG is fixed after initial design. No new nodes are added.

Use when:
- Initial plan is comprehensive
- Time budget is tight
- User wants predictable scope

## Success-Based Evolution

When a node succeeds, generate 1-3 child experiments.

### Exploit Children

Push the successful direction further.

**Example:**
```
Parent: LR=0.03 improved performance
Child: Try LR=0.05 (push further)
```

**Template:**
```json
{
  "id": "exp_N",
  "parent_ids": ["successful_node"],
  "hypothesis": "Increasing [parameter] further might help",
  "action": "[specific change]",
  "status": "pending"
}
```

### Explore Children

Try an orthogonal direction.

**Example:**
```
Parent: LR tuning helped
Child: Also try batch size tuning (orthogonal)
```

**Template:**
```json
{
  "id": "exp_N",
  "parent_ids": ["successful_node"],
  "hypothesis": "Combining with [other_approach] might help",
  "action": "[specific change]",
  "status": "pending"
}
```

### Combine Children

Merge with another successful path.

**Example:**
```
Parent: exp_001 (LR=0.03) succeeded
Sibling: exp_002 (new architecture) succeeded
Child: Combine LR=0.03 + new architecture
```

**Template:**
```json
{
  "id": "exp_N",
  "parent_ids": ["exp_001", "exp_002"],
  "hypothesis": "Combining [approach1] with [approach2] might compound benefits",
  "action": "[specific combined change]",
  "status": "pending"
}
```

## Failure-Based Evolution

When a node fails:
1. Mark as `dead_end`
2. Record failure reason
3. Do NOT spawn children
4. Record insight about what NOT to try

**Dead End Record:**
```json
{
  "id": "exp_007",
  "status": "dead_end",
  "result": {
    "error": "Training diverged, NaN loss at step 42"
  },
  "insights": ["LR=0.1 is too high for this architecture"]
}
```

## Evolution Limits

Prevent uncontrolled growth:

| Limit | Default | Description |
|-------|---------|-------------|
| `max_children_per_success` | 3 | Max children from one success |
| `max_dag_depth` | 10 | Max depth of DAG tree |
| `max_total_nodes` | 100 | Total nodes in DAG |
| `max_parallel_branches` | 5 | Max branches at same depth |

## Node ID Generation

Generate sequential IDs:

```python
def generate_node_id(dag):
    existing = [n["id"] for n in dag["nodes"].values()]
    num = 1
    while f"exp_{num:03d}" in existing:
        num += 1
    return f"exp_{num:03d}"
```

## DAG Pruning

Periodically prune to reduce search space:

### Prune Dead Ends

Remove dead_end nodes from active consideration:
- Already excluded from ready nodes
- Can be hidden in visualizations

### Prune Redundant Paths

If two nodes have same hypothesis and action:
- Keep the one with better result
- Mark other as redundant

### Prune Low-Value Branches

If time budget is tight:
- Focus on branches with higher success rate
- Pause exploration branches

## Evolution Triggers

When to evolve the DAG:

| Trigger | Action |
|---------|--------|
| Node succeeds | Generate children |
| Node fails | Mark dead_end, no children |
| All paths dead | Generate new root hypotheses |
| Success criteria met | Stop, generate final report |
| Time > 75% budget | Focus on best branches |

## Evolution Best Practices

1. **Don't over-generate** — 1-3 children per success is enough
2. **Learn from failures** — Record what NOT to try
3. **Track lineage** — Keep parent-child relationships clear
4. **Balance breadth/depth** — Don't go too deep without exploring breadth
5. **Check before adding** — Avoid duplicate hypotheses

## Evolution Example

```
Initial DAG:
baseline
├── exp_001: increase LR
└── exp_002: change architecture

After exp_001 succeeds (LR=0.03 helped):
baseline
├── exp_001: increase LR ✅
│   ├── exp_003: LR=0.05 (exploit)
│   └── exp_004: LR=0.03 + batch_size (explore)
└── exp_002: change architecture (pending)

After exp_002 succeeds (new arch helped):
baseline
├── exp_001: increase LR ✅
│   ├── exp_003: LR=0.05 (pending)
│   └── exp_004: LR=0.03 + batch_size (pending)
└── exp_002: change architecture ✅
    └── exp_005: combine LR=0.03 + new arch (combine)

After exp_003 fails (LR=0.05 too high):
baseline
├── exp_001: increase LR ✅
│   ├── exp_003: LR=0.05 ❌ dead_end
│   └── exp_004: LR=0.03 + batch_size (pending)
└── exp_002: change architecture ✅
    └── exp_005: combine LR=0.03 + new arch (pending)
```
