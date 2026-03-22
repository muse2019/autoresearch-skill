# Verification Standards

Guide for independently verifying worker results.

## Core Principle

**Never trust worker claims without independent verification.**

Workers may:
- Report success prematurely
- Miss edge cases
- Have different understanding of "done"
- Be overconfident in their work

## Verification Matrix

| Success Criteria | Verification Method |
|------------------|---------------------|
| Tests pass | Run test command yourself |
| Script completes | Run the script, check exit code |
| Metric improves | Read metric file/artifact directly |
| File exists | Check file path with Read or Bash |
| No errors | Check logs for error patterns |
| Code compiles | Run compilation command |
| Performance target | Run benchmark, read results |
| Coverage threshold | Run coverage tool, read report |

## Verification Process

### Step 1: Identify What to Verify

From the node's `action` and DAG's `success_criteria`, determine:
- What command to run?
- What file to check?
- What metric to read?

### Step 2: Run Verification

**Do it yourself, don't ask the worker.**

```python
# BAD: Trust worker
if worker_said_success:
    mark_success()

# GOOD: Verify independently
result = run_command(verification_command)
if result.exit_code == 0 and expected_output in result.stdout:
    mark_success()
```

### Step 3: Check Evidence

Look for concrete evidence:
- Exit code 0
- Expected string in output
- File exists and has content
- Metric value matches criteria

### Step 4: Record Verification Method

In the node's result, record:

```json
{
  "verification": {
    "method": "ran pytest tests/",
    "command": "pytest tests/ -v",
    "exit_code": 0,
    "passed": 15,
    "failed": 0
  }
}
```

## Common Verification Patterns

### Tests

```bash
# Run tests
pytest tests/ -v

# Check exit code
echo $?  # Should be 0
```

### Build/Compile

```bash
# Build
npm run build

# Check output
ls -la dist/
```

### Metrics

```bash
# Read metric file
cat results/metric.json

# Parse and check
python -c "import json; m=json.load(open('results/metric.json')); print(m['val_loss'])"
```

### File Existence

```bash
# Check file exists
test -f output.txt && echo "exists" || echo "missing"
```

### No Errors in Logs

```bash
# Check for errors
grep -i "error" logs/output.log
# Should return nothing
```

## Verification Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Trust "I'm done" | Run the verification yourself |
| Accept vague claims | Ask for specific evidence |
| Skip verification to save time | Always verify |
| Only check success cases | Also verify edge cases |
| Assume tests cover everything | Check the actual artifact |

## Verification Report Template

```markdown
## Verification Report

### Node: [node_id]

**Claimed Result:** [what worker reported]

**Verification Method:**
- Command: `[command]`
- Expected: [expected outcome]

**Actual Result:**
- Exit code: [code]
- Output: [relevant output]
- Evidence: [screenshot/file excerpt]

**Conclusion:** ✅ PASS / ❌ FAIL

**Notes:** [any observations]
```

## When Verification Fails

1. Mark node as `dead_end`
2. Record exact failure reason
3. Record what the worker got wrong
4. Do NOT spawn children
5. Continue with next node

## Special Cases

### Non-Deterministic Results

If results vary between runs:
1. Run verification multiple times
2. Record variance
3. Use statistical criteria (e.g., "average over 3 runs")

### Long-Running Verifications

If verification takes > 1 minute:
1. Use timeout
2. Check intermediate results
3. Consider simplified verification

### Subjective Criteria

If success is subjective (e.g., "looks good"):
1. Define objective proxy metrics
2. Ask user to review
3. Record user decision as verification

## Verification Tools

| Tool | Use Case |
|------|----------|
| `Bash` | Run commands, check exit codes |
| `Read` | Check file contents |
| `Grep` | Search for patterns in output |
| `Glob` | Check file existence patterns |

## Superpowers Integration (MANDATORY)

**Before marking any node as success, you MUST:**

### Per-Node Verification
```
Invoke: superpowers:verification-before-completion
```

This ensures:
- Evidence-based claims, not worker narration
- Actual command execution with exit codes
- Metric validation against targets

### For Code-Producing Nodes
```
Invoke: superpowers:test-driven-development
```

Before writing implementation, ensure tests define success criteria.

### For Complex Multi-Step Nodes
```
Invoke: superpowers:writing-plans
Invoke: superpowers:executing-plans
```

Break down complex experiments into verifiable steps.

### Final Report Verification
```
Invoke: superpowers:requesting-code-review
```

Review all outputs before generating EVOLUTION_REPORT.md.

## Verification Evidence Template

After running superpowers:verification-before-completion, record:

```json
{
  "verification": {
    "skill_used": "superpowers:verification-before-completion",
    "commands_executed": [
      {"cmd": "pytest tests/", "exit_code": 0, "output_summary": "5 passed"},
      {"cmd": "cat metric.json", "result": {"val_loss": 0.95}}
    ],
    "evidence_links": [".autoresearch/verification_exp_001.log"],
    "assumptions_unverified": ["Polymarket has heartbeat mechanism"]
  }
}
```
