# Termination Conditions

Guide for determining when to stop the research session.

## Overview

The orchestrator should stop when:
1. Success criteria are met
2. Time budget exhausted
3. Max experiments reached
4. All paths are dead ends
5. User intervention

## Termination Conditions

### 1. Success Criteria Met

**Condition:** Any node's result meets the success criteria.

**Action:**
1. Mark that node as best
2. Generate final report
3. Stop execution

**Example:**
```
Success Criteria: val_loss < 0.95
Node exp_042: val_loss = 0.94
→ TERMINATE: Success!
```

### 2. Time Budget Exhausted

**Condition:** Elapsed time ≥ time_budget_minutes.

**Action:**
1. Complete any running workers
2. Update their nodes
3. Generate final report with best found
4. Stop execution

**Example:**
```
Time Budget: 60 minutes
Elapsed: 62 minutes
→ TERMINATE: Time budget exhausted
```

**Implementation:**
```python
def check_time_budget(start_time, budget_minutes):
    elapsed = (datetime.now() - start_time).total_seconds() / 60
    return elapsed >= budget_minutes
```

### 3. Max Experiments Reached

**Condition:** total_nodes ≥ max_experiments.

**Action:**
1. Complete any running workers
2. Generate final report
3. Stop execution

**Example:**
```
Max Experiments: 100
Current Nodes: 101
→ TERMINATE: Max experiments reached
```

### 4. All Paths Dead

**Condition:** All nodes have status `success` or `dead_end`, and no pending nodes.

**Action:**
1. Generate final report (may show partial success)
2. Stop execution

**Example:**
```
Total Nodes: 15
Success: 3
Dead Ends: 12
Pending: 0
→ TERMINATE: All paths explored
```

**Implementation:**
```python
def all_paths_dead(dag):
    pending = sum(1 for n in dag["nodes"].values() if n["status"] == "pending")
    running = sum(1 for n in dag["nodes"].values() if n["status"] == "running")
    return pending == 0 and running == 0
```

### 5. User Intervention

**Condition:** User says to stop.

**Action:**
1. Cancel any running workers
2. Save current state
3. Generate partial report
4. Stop execution

**Triggers:**
- User says "stop", "pause", "abort"
- User provides new instructions
- User answers a question differently

## Termination Priority

When multiple conditions are met, use this priority:

1. **User intervention** — Always highest priority
2. **Success criteria met** — Goal achieved
3. **Time budget exhausted** — Hard limit
4. **Max experiments** — Hard limit
5. **All paths dead** — No more work to do

## Pre-Termination Checklist

Before terminating:

- [ ] Complete any running workers (or cancel cleanly)
- [ ] Save DAG to disk
- [ ] Update experiments log
- [ ] Update statistics
- [ ] Identify best_node_id
- [ ] Generate final report

## Termination Messages

### Success
```
=== Autoresearch Complete: SUCCESS ===

Goal: [GOAL]
Best Result: [best_node_id] achieved success criteria
Metric: [value] (target: [target])

Path: [baseline] → [exp_001] → ... → [best]
```

### Time Budget
```
=== Autoresearch Complete: TIME BUDGET EXHAUSTED ===

Goal: [GOAL]
Time: [elapsed] / [budget] minutes
Best Result: [best_node_id]
Metric: [value] (target: [target]) - NOT MET

Partial progress made. See .autoresearch/ for full history.
```

### Max Experiments
```
=== Autoresearch Complete: MAX EXPERIMENTS REACHED ===

Goal: [GOAL]
Experiments: [N] / [max]
Best Result: [best_node_id]
Metric: [value] (target: [target])

Consider increasing max_experiments or refining hypotheses.
```

### All Paths Dead
```
=== Autoresearch Complete: ALL PATHS EXPLORED ===

Goal: [GOAL]
Experiments: [N] total
Success: [N] | Dead Ends: [N]
Best Result: [best_node_id or "none"]

All attempted directions led to dead ends.
Consider:
1. Relaxing constraints
2. Changing approach
3. Adjusting success criteria
```

### User Abort
```
=== Autoresearch Aborted ===

Last completed node: [node_id]
Partial results saved to .autoresearch/

To resume:
1. Review .autoresearch/evolution_dag.json
2. Start new session with same goal
```

## Resume After Termination

If terminated early (time, user abort):

1. DAG is preserved in `.autoresearch/evolution_dag.json`
2. On resume, read existing DAG
3. Reset `running` nodes to `pending`
4. Continue with ready nodes

See recovery process in execution.md.
