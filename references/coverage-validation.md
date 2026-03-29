# Coverage Validation (Gate 2)

## Purpose

Verify that generated tests actually execute the code they claim to test. This is proof-of-coverage, not just "test exists."

## How to Run Coverage

```bash
python -m pytest <test_file> \
  --cov=<source_package> \
  --cov-report=json \
  --cov-report=term-missing \
  -q
```

Example:
```bash
python -m pytest tests/tui/test_unit_loop4a.py \
  --cov=note_core \
  --cov-report=json:.test-audit/coverage.json \
  --cov-report=term-missing \
  -q
```

This generates `coverage.json` with per-file, per-line coverage data.

## Coverage Strictness by Test Level

| Level | Strictness | Validation |
|---|---|---|
| Unit | Strict | Must hit the specific function named in JSONL finding |
| Integration | Medium | Must hit the target module referenced in finding |
| Functional | Loose | Coverage delta > 0 on any source module |
| Performance | Loose | Coverage delta > 0 on any source module |
| Smoke | Loose | Coverage delta > 0 on any source module |

## Parsing Coverage Output

### JSON Format

`coverage.json` structure:
```json
{
  "files": {
    "note_core/services/note_service.py": {
      "summary": {"covered_lines": 148, "num_statements": 203},
      "executed_lines": [1, 2, 5, 8, 12, 15, ...],
      "missing_lines": [45, 67, 89, ...],
      "excluded_lines": []
    }
  },
  "totals": {"covered_lines": 3421, "num_statements": 4567}
}
```

### Cross-Reference with Findings JSONL

Each finding has:
```json
{
  "level": "unit",
  "severity": "major",
  "finding": "Function note_core.services.note_service.create_note is untested",
  "file": "note_core/services/note_service.py",
  "line": 45,
  "function": "create_note",
  ...
}
```

**Strict validation (Unit):**
1. Parse finding → extract file path and function name
2. Read source file, parse with `ast` to find function's line range
3. Check `executed_lines` in coverage JSON → must overlap with function's lines
4. If no overlap: **FAIL** (test exists but doesn't hit function)

**Medium validation (Integration):**
1. Parse finding → extract target module
2. Check if module file appears in coverage JSON with `covered_lines > 0`
3. If not: **FAIL**

**Loose validation (Functional/Perf/Smoke):**
1. Run coverage on test file
2. Check `totals.covered_lines > 0` in coverage JSON
3. If 0: **FAIL** (test doesn't execute any source code)

## Validation Script (Optional)

The improve skill can generate `.test-audit/validate_coverage.py`:

```python
#!/usr/bin/env python3
import json, sys, ast
from pathlib import Path

def get_function_lines(source_file, function_name):
    """Return line range for function."""
    with open(source_file) as f:
        tree = ast.parse(f.read())
    for node in ast.walk(tree):
        if isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)) and node.name == function_name:
            return set(range(node.lineno, node.end_lineno + 1))
    return set()

def validate_strict(finding, coverage_data):
    """Unit tests must hit specific function."""
    file_path = finding["file"]
    func_name = finding.get("function")
    if not func_name:
        return {"passed": False, "reason": "No function specified in finding"}

    if file_path not in coverage_data["files"]:
        return {"passed": False, "reason": f"{file_path} not in coverage"}

    func_lines = get_function_lines(file_path, func_name)
    executed = set(coverage_data["files"][file_path]["executed_lines"])

    if func_lines & executed:
        return {"passed": True}
    return {"passed": False, "reason": f"Function {func_name} not executed"}

def validate_medium(finding, coverage_data):
    """Integration tests must hit target module."""
    file_path = finding["file"]
    if file_path not in coverage_data["files"]:
        return {"passed": False, "reason": f"{file_path} not in coverage"}

    covered = coverage_data["files"][file_path]["summary"]["covered_lines"]
    if covered > 0:
        return {"passed": True}
    return {"passed": False, "reason": f"Module {file_path} has 0 coverage"}

def validate_loose(coverage_data):
    """Functional/perf/smoke just need any coverage delta."""
    total_covered = coverage_data["totals"]["covered_lines"]
    if total_covered > 0:
        return {"passed": True}
    return {"passed": False, "reason": "No coverage delta"}

# Main validation: iterate findings, check coverage
```

This is optional — the improve skill can do inline validation instead.

## Failure Handling

If Gate 2 fails:
1. Generate failure report with specific uncovered functions/modules
2. Pass report + test file + findings to Gate 3 (`testing:validate-tests` skill)
3. Gate 3 agent attempts to fix coverage gaps
4. Re-run Gate 2 after fix
5. If still fails: flag and continue (bad tests depress score naturally)

**Do NOT re-dispatch writer agents for coverage failures.** Gate 3 fixes or flags.

## Example Workflow

```
Writer Agent completes tests/tui/test_unit_loop4a.py (20 tests)
  ↓
Gate 1 (mechanical validation)
  ├─→ PASS: all checks OK → proceed to Gate 2
  └─→ FAIL: 3 tests lack assertions → pass to Gate 3 for fix
      ↓
Gate 2 (coverage validation)
  ├─→ PASS: all 20 functions hit → accept tests
  └─→ FAIL: 5 functions not executed → pass to Gate 3 with coverage report
      ↓
Gate 3 (agent review via testing:validate-tests)
  ├─→ Fix attempted: add missing assertions, adjust test logic
  ├─→ Re-run Gates 1 & 2
  └─→ If still fail: flag and continue
```
