# Brainstorming Phase

Guide for brainstorming experiment strategies before goal-driven execution.

## Purpose

Transform a research goal into a structured experiment DAG that the orchestrator
can execute. This phase happens ONCE, before execution begins.

## Process

### Step 1: Understand the Research Context

Read in order:
1. **Project documentation** — README, docs, CLAUDE.md
2. **Key source files** — the file(s) that will be modified
3. **Prior experiment logs** — `.autoresearch/experiments_log.md` if exists
4. **Recent commits** — understand what's been tried recently

### Step 2: Clarify the Goal

Ask one question at a time. Wait for answer before next question.

**Question Order:**

| # | Question | Example Answer |
|---|----------|----------------|
| 1 | What metric should we optimize, and what's the target value? | "Minimize val_bpb, target is under 0.95" |
| 2 | What constraints must we respect? | "Cannot modify prepare.py, single GPU only" |
| 3 | What's our total time budget for this session? | "60 minutes" or "overnight (8 hours)" |
| 4 | Should we prefer conservative or bold experiments? | "Balanced" or "Aggressive" |

**Risk Tolerance Options:**
- **Conservative** — small changes, each experiment builds on last success
- **Aggressive** — try radical changes, accept higher failure rate
- **Balanced** — mix of both

### Step 3: Design the Initial DAG

Generate 2-5 initial experiments as a DAG.

**Node Template:**

```
ID: [unique identifier, e.g., baseline, exp_001]
Parent IDs: [node IDs this depends on, or [] for root]
Hypothesis: [what we're testing, one sentence]
Action: [concrete change to make]
Expected: [predicted outcome, optional]
```

**DAG Design Principles:**

1. **Always start with baseline** — unmodified code run to establish ground truth
2. **Create parallel branches** for independent hypotheses
3. **Create sequential chains** for incremental improvements
4. **Balance exploration vs exploitation** based on risk tolerance

**Example DAG Structure:**

```
baseline (run unmodified)
├── exp_001: increase LR (parallel)
├── exp_002: change architecture (parallel)
│   └── exp_003: combine with LR change (sequential)
└── exp_004: add regularization (parallel)
```

### Step 4: Present DAG for Approval

Show the DAG structure and ask:

> "This is my initial experiment plan:
>
> [Show DAG structure or table]
>
> Should I proceed, or would you like to modify any experiments?"

### Step 5: Iterate Until Approved

Incorporate user feedback, regenerate DAG, repeat approval step.

### Step 6: Initialize Storage

Create the working directory:

```bash
mkdir -p .autoresearch
```

**Files to create:**

1. `evolution_dag.json` — Full DAG structure
2. `initial_dag.json` — Initial plan (preserved for reference)
3. `experiments_log.md` — Human-readable log

## DAG JSON Template

```json
{
  "metadata": {
    "workspace": "{workspace_path}",
    "goal": "[goal from user]",
    "success_criteria": "[criteria from user]",
    "constraints": ["constraint 1", "constraint 2"],
    "time_budget_minutes": [budget],
    "created_at": "[ISO timestamp]",
    "updated_at": "[ISO timestamp]"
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

## Experiments Log Template

```markdown
# Experiments Log

## Goal
[goal]

## Success Criteria
[criteria]

## Constraints
- [constraint 1]
- [constraint 2]

## Time Budget
[budget] minutes

---

## Experiments

### baseline
- **Hypothesis**: Establish baseline performance
- **Action**: Run unmodified code
- **Status**: pending
- **Result**: (to be filled)
```

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Skip the baseline | Always run unmodified code first |
| Create huge DAGs upfront | Start small, let it evolve |
| Assume all experiments succeed | Design experiments that fail informatively |
| Ask multiple questions at once | One question per message |
| Proceed without approval | Always get explicit user buy-in |
| Ignore existing logs | Read prior experiments to avoid repetition |
