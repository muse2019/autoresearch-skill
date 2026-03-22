# Templates

Reusable templates for goal-driven research.

## Worker Prompt Template

```
Your task is to achieve: [HYPOTHESIS]

## Action
[ACTION]

## Success Criteria
- [SUCCESS_CRITERIA]

## Context
Read .autoresearch/experiments_log.md for prior attempts.

## Constraints
- [CONSTRAINT_1]
- [CONSTRAINT_2]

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

## Experiments Log Template

```markdown
# Experiments Log

## Goal
[GOAL]

## Success Criteria
[SUCCESS_CRITERIA]

## Constraints
- [CONSTRAINT_1]
- [CONSTRAINT_2]

## Time Budget
[TIME_BUDGET] minutes

---

## Experiments

### baseline
- **Hypothesis**: Establish baseline performance
- **Action**: Run unmodified code
- **Status**: pending
- **Result**: (to be filled)

### exp_001
- **Hypothesis**: [HYPOTHESIS]
- **Action**: [ACTION]
- **Parent**: baseline
- **Status**: pending
- **Result**: (to be filled)
```

## Node JSON Template

```json
{
  "id": "exp_001",
  "parent_ids": ["baseline"],
  "status": "pending",
  "hypothesis": "[What we're testing]",
  "action": "[Concrete change to make]",
  "result": null,
  "insights": [],
  "children_ids": [],
  "created_at": "[ISO timestamp]",
  "started_at": null,
  "completed_at": null
}
```

## DAG JSON Template

```json
{
  "metadata": {
    "workspace": "[WORKSPACE_PATH]",
    "goal": "[GOAL]",
    "success_criteria": "[SUCCESS_CRITERIA]",
    "constraints": ["[CONSTRAINT_1]", "[CONSTRAINT_2]"],
    "time_budget_minutes": [TIME_BUDGET],
    "created_at": "[ISO_TIMESTAMP]",
    "updated_at": "[ISO_TIMESTAMP]"
  },
  "nodes": {
    "baseline": {
      "id": "baseline",
      "parent_ids": [],
      "status": "pending",
      "hypothesis": "Establish baseline performance",
      "action": "Run unmodified code",
      "result": null,
      "insights": [],
      "children_ids": []
    }
  },
  "best_node_id": null,
  "statistics": {
    "total_nodes": 1,
    "success_count": 0,
    "dead_end_count": 0,
    "pending_count": 1,
    "running_count": 0,
    "total_time_minutes": 0
  }
}
```

## Progress Update Template

```markdown
=== Experiment [N] of [MAX] ===

**Node**: [node_id]
**Hypothesis**: [hypothesis]
**Action**: [action]

**Status**: ✅ success / ❌ dead_end

**Verification**:
- Command: `[command]`
- Result: [pass/fail]
- Evidence: [summary]

**Insights**:
- [insight_1]
- [insight_2]

**Statistics**:
- Success: [N]
- Dead ends: [N]
- Pending: [N]
- Time: [elapsed] / [budget] min
```

## Final Report Template

```markdown
=== Autoresearch Complete ===

## Goal
[GOAL]

## Summary
- **Time**: [elapsed] minutes
- **Experiments**: [total] ([success] success, [dead] dead ends)
- **Best Result**: [best_node_id]

## Best Result
- **Node**: [best_node_id]
- **Hypothesis**: [hypothesis]
- **Action**: [action]
- **Metric**: [value] (improved [delta] from baseline)

## Path to Best
[baseline] → [exp_001] → ... → [best_node_id]

## Evolution Summary
- Dead ends pruned: [N]
- New branches discovered: [N]
- Branches merged: [N]

## Key Insights
- [insight_1]
- [insight_2]
- [insight_3]

## All Experiments

| ID | Hypothesis | Status | Result |
|----|------------|--------|--------|
| baseline | ... | ✅ | ... |
| exp_001 | ... | ✅ | ... |
| exp_002 | ... | ❌ | ... |

## Files
- Full DAG: `.autoresearch/evolution_dag.json`
- Initial Plan: `.autoresearch/initial_dag.json`
- This Log: `.autoresearch/experiments_log.md`
```

## Verification Report Template

```markdown
## Verification Report

### Node: [node_id]

**Claimed Result**: [what worker reported]

**Verification Method**:
- Command: `[command]`
- Expected: [expected outcome]

**Actual Result**:
- Exit code: [code]
- Output:
  ```
  [relevant output]
  ```

**Conclusion**: ✅ PASS / ❌ FAIL

**Notes**: [observations]
```

## Status Icons

| Status | Icon |
|--------|------|
| pending | ⏳ |
| running | 🔄 |
| success | ✅ |
| dead_end | ❌ |

## Questions Template

Use during brainstorming, one at a time:

### Goal Question
> What metric should we optimize, and what's the target value?
>
> Example: "Minimize val_bpb, target is under 0.95"

### Constraints Question
> What constraints must we respect?
>
> Examples:
> - "Cannot modify prepare.py"
> - "Training must complete in 5 minutes"
> - "Single GPU only"

### Budget Question
> What's our total time budget for this research session?
>
> Example: "60 minutes" or "overnight (8 hours)"

### Risk Tolerance Question
> Should we prefer conservative incremental changes or bold experiments?
>
> Options:
> - **Conservative** — small changes, each experiment builds on last success
> - **Aggressive** — try radical changes, accept higher failure rate
> - **Balanced** — mix of both
