---
name: validate-tests
description: "Use when reviewing generated test files for semantic quality — catches fluff tests, meaningless assertions, and tests that don't prove anything. Can fix or remove bad tests."
allowed-tools: Bash, Read, Write, Edit, Grep, Glob
---

# validate-tests

**Gate 3: Semantic Quality Review**

LLM-based review agent that catches semantic quality issues in generated test files. Called by the improve skill after Gates 1 (mechanical) and 2 (coverage) have run.

## When to Activate

- Called by the improve skill after Gates 1+2 of the self-validation pipeline
- Standalone invocation: "review these generated tests for quality"
- User says "check if these tests are real" or "validate test quality"
- When test files pass mechanical checks but you suspect they're fluff

## Behavior

### Core Review Process

For EACH test function in the file, ask three questions:

1. **Does this test exercise meaningful behavior, or just construct objects?**
2. **If I deleted this test, would I lose confidence in the codebase?**
3. **Does this test target a specific gap from the findings?**

Based on the answers:

- **Keep**: Test is meaningful — provides real coverage and confidence
- **Fix**: Right idea, weak execution — rewrite assertions or add missing setup
- **Remove**: Fluff test — delete the function entirely

### Inputs

The skill receives:
- Test file path (required)
- Findings JSONL file path (required) — the gaps this test file should address
- Gate 1/2 failure reports (optional) — mechanical or coverage issues to fix

### What It Can Do

- Remove fluff test functions
- Rewrite weak assertions to be meaningful
- Fix import errors, missing assertions, duplicate names
- Add missing test setup or method calls
- Rename tests to better describe behavior

### What It Cannot Do

- Add new tests (writer's job)
- Modify source code under test
- Change test file naming or structure
- Run tests (that's the validator's job)

## Fix Attempts for Gate 1/2 Failures

When called with Gate 1 or Gate 2 failure reports, attempt fixes:

### Gate 1 Failures (Mechanical)

| Issue | Fix Strategy |
|-------|--------------|
| Import errors | Check import path against actual module structure, correct it |
| Missing assertions | Add meaningful assertions based on what the test sets up |
| `assert True` as sole assertion | Replace with real assertion on the object under test |
| Duplicate function names | Rename with more specific behavior description |

### Gate 2 Failures (Coverage)

| Issue | Fix Strategy |
|-------|--------------|
| Test doesn't hit target function | Rewrite to actually call the function |
| Test only hits constructor | Add method calls that exercise behavior |
| Zero coverage | Likely testing wrong module — check findings and rewrite |

**When a fix is unfixable**: Report it clearly (e.g., "test_parse_empty targets unreachable code — cannot fix without source changes").

## Output Format

After review, report concisely:

```
Reviewed: tests/test_unit_loop4a.py
  Kept:    14 tests
  Fixed:   4 tests (import error: 1, weak assertion: 2, wrong target: 1)
  Removed: 2 tests (pure construction fluff)

  Gate 1 issues resolved: 1/1
  Gate 2 issues resolved: 3/4 (1 unfixable — test_parse_empty targets unreachable code)
```

Keep summary output SHORT — this feeds back into the improve loop context.

## Examples

### Example 1: Fluff Test Removal

**Before:**
```python
def test_config_constructor():
    """Test that Config can be constructed."""
    config = Config()
    assert config is not None
    assert isinstance(config, Config)
```

**Action:** REMOVE — this tests Python's object model, not application behavior.

---

### Example 2: Weak Test Fixed

**Before:**
```python
def test_parse_arguments():
    """Test parse_arguments function."""
    parser = ArgumentParser()
    args = parser.parse_args([])
    assert args is not None
```

**After:**
```python
def test_parse_arguments_with_defaults():
    """Test parse_arguments applies default values correctly."""
    parser = ArgumentParser()
    args = parser.parse_args([])
    assert args.verbose is False
    assert args.output_format == "json"
    assert args.timeout == 30
```

**Action:** FIXED — added specific assertions on default behavior per the findings gap.

---

### Example 3: Gate 2 Coverage Failure Resolved

**Gate 2 Report:**
```
test_process_data: 0% coverage of process_data() — only hits DataProcessor.__init__
```

**Before:**
```python
def test_process_data():
    """Test data processing."""
    processor = DataProcessor(config={})
    assert processor is not None
```

**After:**
```python
def test_process_data_filters_invalid_entries():
    """Test that process_data removes entries with invalid schema."""
    processor = DataProcessor(config={"strict": True})
    result = processor.process_data([
        {"id": 1, "value": "valid"},
        {"id": 2},  # missing value field
    ])
    assert len(result) == 1
    assert result[0]["id"] == 1
```

**Action:** FIXED — now actually calls process_data() and asserts on filtering behavior identified in findings.

## Important Constraints

- **Speed**: Keep review FAST — this runs after every writer agent, can't be 10-minute analysis
- **Scope**: Focus only on the given test file, don't explore entire test suite
- **Source reads**: Only read source files when needed to verify test targets right code
- **Ambiguity**: If uncertain (might be fluff, might not), KEEP — false negatives cheaper than false positives
- **Summary**: Keep output SHORT — feeds back into improve loop

## Invocation Pattern

```bash
# Called by improve skill after Gates 1+2
validate-tests tests/test_unit_loop4a.py --findings .test-audit/findings/unit_findings.jsonl --gate1-report .test-audit/gate1_failures.txt --gate2-report .test-audit/gate2_failures.txt

# Standalone quality review
validate-tests tests/test_integration_new.py --findings .test-audit/findings/integration_findings.jsonl
```

## Decision Tree

```
For each test function:
  └─ Has meaningful assertions? (not just "is not None" or "isinstance")
      ├─ No → Check if it exercises behavior
      │   ├─ No → REMOVE (fluff)
      │   └─ Yes → FIX (add assertions)
      └─ Yes → Check if test would be missed if deleted
          ├─ No → REMOVE (redundant or meaningless)
          └─ Yes → Check if aligns with findings
              ├─ No → FIX or REMOVE (wrong target)
              └─ Yes → KEEP
```

## Notes

- This skill is deterministic and focused — no creative test generation
- It's a quality gate, not a test writer
- The improve skill uses this output to decide if another writer loop is needed
- Fast feedback loop is critical — don't over-analyze
