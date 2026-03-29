# Design: Garbage-Collect Skill

## Problem

Tests naturally go stale as source code evolves. Common scenarios:

- A module gets refactored and test imports break, but the test suite still passes because other tests cover the same functions
- Functions get deleted but their tests remain, cluttering the suite and confusing future developers
- Redundant tests emerge over time as multiple contributors add overlapping coverage
- Tests pass but assert on old behavior that has since changed, providing false confidence

The existing `validate-tests` skill is **forward-looking** (validates newly written tests), but we need a **backward-looking** skill to clean up the existing test suite periodically.

## Proposed Solution

A new `testing:garbage-collect` skill located in `skills/cross-cutting/` that analyzes the entire test suite for staleness and provides cleanup recommendations.

## What It Detects

### 1. Import Errors (Dead Test References)

Tests that import modules, classes, or functions that no longer exist.

**Detection Method:**
```bash
# Check each test file for import errors without running tests
python -c "import tests.test_foo" 2>&1 | grep ImportError
```

**Output:**
```
tests/test_legacy_parser.py: ImportError: cannot import name 'parse_v1' from 'note_core.parser'
  Recommendation: REMOVE - targets deleted function
```

### 2. Dead Code Coverage (Unreachable Functions)

Tests that cover functions no longer reachable from any entry point.

**Detection Method:**
- Build a call graph from entry points (main, CLI, API routes, etc.)
- Run `pytest --cov` to get coverage map
- Cross-reference: are covered functions in the reachability graph?
- If a test covers only unreachable functions, flag it

**Example:**
```python
# Source: note_core/legacy/v1.py
def old_format():  # Not called anywhere in codebase
    return {"version": 1}

# Test: tests/test_legacy.py
def test_old_format():
    result = old_format()
    assert result["version"] == 1
```

**Output:**
```
tests/test_legacy.py::test_old_format: covers only unreachable code
  Function: note_core.legacy.v1.old_format (no callers)
  Recommendation: REMOVE or ARCHIVE - tests dead code
```

### 3. Redundant Tests (Duplicate Coverage)

Multiple tests that execute the exact same code paths with trivial input variations.

**Detection Method:**
- Run `pytest --cov` with per-test coverage tracking (`--cov-context=test`)
- Compare line coverage between test functions
- If two tests cover identical lines AND have similar names AND are in the same file, flag as potentially redundant
- Review to confirm: are inputs meaningfully different?

**Example:**
```python
def test_parse_empty_string():
    result = parse("")
    assert result == []

def test_parse_empty_input():
    result = parse("")
    assert result == []
```

**Output:**
```
tests/test_parser.py:
  - test_parse_empty_string
  - test_parse_empty_input
  Both cover lines 45-52 in note_core/parser.py with identical inputs
  Recommendation: CONSOLIDATE into one test
```

### 4. Stale Assertions (Behavior Drift)

Tests that pass but assert on behavior that has changed since the test was written.

**Detection Method:**
- Identify tests that haven't been modified in 6+ months (git blame)
- Check if source code they cover has been modified recently (within last month)
- Flag for manual review: "test is old, source is new, verify assertions still valid"
- Use AST diff to detect assertion value changes (e.g., `assert x == 5` but source now returns 6)

**Example:**
```python
# Test written 8 months ago
def test_default_timeout():
    config = Config()
    assert config.timeout == 30  # Old default

# Source changed 2 weeks ago
class Config:
    def __init__(self):
        self.timeout = 60  # New default
```

**Output:**
```
tests/test_config.py::test_default_timeout: assertion may be stale
  Last modified: 8 months ago
  Source modified: 2 weeks ago
  Assertion: config.timeout == 30
  Current value: 60
  Recommendation: UPDATE assertion or revalidate test intent
```

## How It Works

### Phase 1: Import Validation
```bash
for test_file in tests/**/*.py; do
  python -c "import ${test_file//\//.}" 2>&1 | grep ImportError
done
```

Save broken imports to `.test-audit/garbage/import-errors.jsonl`.

### Phase 2: Reachability Analysis
```python
# 1. Build call graph from entry points
entry_points = find_entry_points()  # main(), CLI, routes
call_graph = build_call_graph(entry_points)

# 2. Run coverage
pytest --cov --cov-context=test --cov-report=json

# 3. Cross-reference
for test in coverage_data:
    covered_functions = extract_functions(test)
    if all(f not in call_graph for f in covered_functions):
        flag_as_dead(test)
```

Save unreachable tests to `.test-audit/garbage/dead-code-tests.jsonl`.

### Phase 3: Redundancy Detection
```python
# Group tests by file
# Compare coverage sets within each file
# Flag pairs with >95% overlap + similar names

coverage_map = load_coverage_by_test()
for file in test_files:
    tests = get_tests_in_file(file)
    for t1, t2 in combinations(tests, 2):
        if coverage_overlap(t1, t2) > 0.95 and name_similarity(t1, t2) > 0.7:
            flag_as_redundant(t1, t2)
```

Save redundant pairs to `.test-audit/garbage/redundant-tests.jsonl`.

### Phase 4: Staleness Check
```bash
# Git blame to find test age
# Git log to find source age
# Flag if test old + source new

for test_function in all_tests:
    test_age = git_blame_age(test_function)
    covered_files = get_covered_files(test_function)
    source_age = min(git_log_age(f) for f in covered_files)

    if test_age > 180 days and source_age < 30 days:
        flag_as_potentially_stale(test_function)
```

Save stale tests to `.test-audit/garbage/stale-assertions.jsonl`.

## Output

Generates `.test-audit/garbage-report.md` with three sections:

### Remove Recommendations
- Tests with import errors (broken)
- Tests covering only dead code (unreachable)

### Update Recommendations
- Tests with stale assertions (behavior drift)

### Consolidate Recommendations
- Redundant test pairs (duplicate coverage)

Each recommendation includes:
- Test file and function name
- Reason for flagging
- Suggested action (remove, update, or consolidate)
- Confidence level (high, medium, low)

## When to Run

**Scheduled Hygiene:**
- Weekly or bi-weekly as part of maintenance
- Before starting fresh test audits (clean slate)

**After Refactors:**
- Major module reorganizations
- API version deprecations
- Function signature changes

**Before Release:**
- Ensure test suite is lean and accurate
- Remove cruft that slows CI

## Open Questions

1. **How aggressive should redundancy detection be?**
   - Option A: Flag only 100% identical coverage (conservative)
   - Option B: Flag >95% overlap (catches near-duplicates, more false positives)
   - Option C: Use AI to semantically compare test intent (slow but accurate)

2. **Should it auto-delete or require confirmation?**
   - Option A: Generate report only, human reviews and deletes
   - Option B: Delete with `--dry-run` default, require `--apply` flag
   - Option C: Delete automatically for high-confidence removals, flag others

3. **How to handle flaky reachability analysis?**
   - Call graphs are tricky with dynamic imports, plugin systems, callbacks
   - False positives: flag reachable code as dead
   - False negatives: miss truly dead code
   - Should we integrate with static analysis tools (pyright, mypy)?

4. **Should it handle test dependencies?**
   - Some tests are prerequisites for others (setup fixtures, shared state)
   - Removing one test might break dependent tests
   - Do we track dependencies and warn?

## Relationship to validate-tests

| Skill | Focus | When | Scope |
|-------|-------|------|-------|
| `validate-tests` | Forward-looking | During improvement loop | Newly written tests only |
| `garbage-collect` | Backward-looking | Scheduled maintenance | Entire existing test suite |

**Analogy:**
- `validate-tests` is like code review for new PRs
- `garbage-collect` is like periodic codebase cleanup

Both ensure test quality, but at different lifecycle stages. You'd run `garbage-collect` before starting a fresh `testing:audit` to ensure your baseline is clean.

## Implementation Notes

- Place in `skills/cross-cutting/` alongside `pyramid-check`, `semantic-align`, `doc-review`
- Reuses `.test-audit/` workspace for output
- Can be invoked standalone or integrated into audit workflow
- Should complete in <5 minutes for medium codebases
- Outputs JSONL findings compatible with existing report generation
