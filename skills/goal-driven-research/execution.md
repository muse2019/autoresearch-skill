# Execution Phase

Guide for the main execution loop of goal-driven research.

## Overview

After brainstorming, the orchestrator enters the main execution loop:
1. Select next node
2. Spawn worker
3. Verify results
4. Update DAG
5. Evolve (add children)
6. Check termination

## Main Loop

```
while not terminated:
    1. Select next node to execute
    2. Spawn worker with clear task
    3. Wait for worker completion (with timeout)
    4. Verify results independently
    5. Update node status and result
    6. If success, generate child experiments
    7. Save DAG to disk
    8. Check termination conditions
```

## Step 1: Select Next Node

Select a node that is:
- Status: `pending`
- All parents have status `success` or `dead_end`

**Selection Priority:**
1. Nodes with all parents `success` (not dead_end)
2. Nodes closer to root (breadth-first)
3. Lower ID number (deterministic)

**Python Logic:**

```python
def get_ready_nodes(dag):
    ready = []
    for node_id, node in dag["nodes"].items():
        if node["status"] != "pending":
            continue
        parents_resolved = all(
            dag["nodes"][pid]["status"] in ["success", "dead_end"]
            for pid in node["parent_ids"]
        )
        if parents_resolved:
            ready.append(node_id)
    return ready
```

## Step 2: Spawn Worker

Create a clear, isolated task for the worker.

**Worker Prompt Template:**

```
Your task is to achieve: [node.hypothesis]

## Action
[node.action]

## Success Criteria
- [success_criteria from DAG metadata]

## Context
Read .autoresearch/experiments_log.md for prior attempts.

## Constraints
- [constraint 1]
- [constraint 2]

## Instructions
1. Work only on the implementation
2. Run verification before reporting back
3. Report ONLY when done or blocked with concrete evidence
4. Do NOT modify files outside the allowed scope

## Output Format
Provide:
1. What you did (concrete changes)
2. Result (pass/fail with evidence)
3. Insights (what you learned)
```

**Update node status to `running` before spawning.**

## Step 3: Verify Results

**CRITICAL: Never trust worker claims without independent verification.**

See [verification.md](./verification.md) for detailed verification standards.

**Quick Verification Checklist:**

| If criteria mentions... | Verify by... |
|-------------------------|--------------|
| Tests passing | Run the tests yourself |
| Script output | Run the script yourself |
| File exists | Check the file exists |
| Metric improved | Read the metric file directly |
| Code compiles | Run compilation command |
| No errors | Check logs for errors |

**MANDATORY: Invoke Superpowers Before Marking Success**

```
Step 3a: Invoke superpowers:verification-before-completion
Step 3b: Record verification evidence in node.verification
Step 3c: Only then mark node as success or dead_end
```

**For code-producing nodes, also invoke:**

```
superpowers:test-driven-development (before implementation)
superpowers:requesting-code-review (after implementation)
```

**Verification Evidence Template:**

```json
{
  "node_id": "exp_001",
  "verification": {
    "skill_used": "superpowers:verification-before-completion",
    "commands_run": [
      {"cmd": "pytest tests/", "exit_code": 0, "summary": "5 passed"},
      {"cmd": "cat results/metric.json", "value": 0.95}
    ],
    "evidence": "metric 0.95 < target 0.96, all tests pass",
    "assumptions_unverified": []
  }
}
```

## Step 4: Update Node

Based on verification result:

**If Success:**
1. Set status to `success`
2. Record result (metric, duration, commit hash)
3. Record insights from worker output
4. Check if this is new best → update `best_node_id`
5. Update statistics

**If Failure:**
1. Set status to `dead_end`
2. Record failure reason in `result.error`
3. Record what NOT to try in insights
4. Update statistics

## Step 5: Evolve DAG

**On Success — Generate Children:**

Create 1-3 child experiments:
- **Exploit**: "What if we push this direction further?"
- **Explore**: "What's an orthogonal direction to try?"
- **Combine**: "Can we merge this with another success?"

**Example:**

```json
// Parent succeeded with LR=0.03
{
  "id": "exp_001",
  "status": "success",
  "insights": ["LR=0.03 works well"]
}

// Generated children
{
  "exp_005": {
    "id": "exp_005",
    "parent_ids": ["exp_001"],
    "hypothesis": "Even higher LR might work",
    "action": "Increase LR to 0.05",
    "status": "pending"
  },
  "exp_006": {
    "id": "exp_006",
    "parent_ids": ["exp_001"],
    "hypothesis": "Combine with architecture change",
    "action": "LR=0.03 + increase depth",
    "status": "pending"
  }
}
```

**On Failure — No Children:**

Do NOT spawn children from `dead_end` nodes.

## Step 6: Save DAG

After each node update, save to disk:

```python
import json
from datetime import datetime

def save_dag(dag, workspace):
    dag["metadata"]["updated_at"] = datetime.now().isoformat()
    path = f"{workspace}/.autoresearch/evolution_dag.json"
    with open(path, 'w') as f:
        json.dump(dag, f, indent=2)
```

## Parallel Execution (Future)

When `parallel_workers > 1`:

1. Select multiple ready nodes (up to `parallel_workers`)
2. Spawn workers in parallel using Agent tool
3. Wait for all to complete
4. Verify each independently
5. Update all nodes
6. Evolve based on combined insights

**Current Status:** `parallel_workers = 1` (sequential only)

## Progress Updates

When updating the user:

```
=== Experiment [N] of [max_experiments] ===

Node: [node_id]
Hypothesis: [hypothesis]
Status: [success/dead_end]

Verification:
- Ran: [verification command]
- Result: [pass/fail]
- Evidence: [brief summary]

Insights:
- [insight 1]
- [insight 2]

Statistics:
- Success: [N]
- Dead ends: [N]
- Remaining: [N]
- Time elapsed: [N] min / [budget] min
```

## Error Handling

**Worker Timeout:**
1. Mark node as `dead_end`
2. Record "Worker timed out after [N] seconds"
3. Continue with next node

**Worker Error:**
1. Mark node as `dead_end`
2. Record error message
3. Continue with next node

**Verification Failure:**
1. Mark node as `dead_end`
2. Record what verification failed
3. Continue with next node
