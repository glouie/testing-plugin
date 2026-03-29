# Test Validation Script

## Purpose

Mechanical validation of generated test files. No LLM needed.

## Usage

The improve skill generates this script into `.test-audit/validate.py` at the start of each loop.

## Script

```python
#!/usr/bin/env python3
"""Mechanical validation of generated test files."""
import ast
import json
import sys
import subprocess
from pathlib import Path
from collections import Counter

def check_import_ok(test_file):
    """Verify test file can be imported."""
    try:
        subprocess.run([sys.executable, "-c", f"import ast; ast.parse(open('{test_file}').read())"],
                       check=True, capture_output=True, timeout=5)
        return {"passed": True}
    except subprocess.CalledProcessError as e:
        return {"passed": False, "error": e.stderr.decode()}
    except Exception as e:
        return {"passed": False, "error": str(e)}

def check_assertions(test_file):
    """Verify all test_* functions have real assertions."""
    with open(test_file) as f:
        tree = ast.parse(f.read())

    failures = []
    for node in ast.walk(tree):
        if isinstance(node, ast.FunctionDef) and node.name.startswith("test_"):
            asserts = [n for n in ast.walk(node) if isinstance(n, ast.Assert)]
            if not asserts:
                failures.append(f"{node.name} has no assertions")
                continue

            # Check for trivial assertions as SOLE assertion
            if len(asserts) == 1:
                assert_node = asserts[0]
                test_val = assert_node.test

                # assert True, assert 1 == 1, assert x is not None (with literal None)
                is_trivial = False
                if isinstance(test_val, ast.Constant) and test_val.value is True:
                    is_trivial = True
                elif isinstance(test_val, ast.Compare):
                    if (isinstance(test_val.left, ast.Constant) and
                        isinstance(test_val.comparators[0], ast.Constant)):
                        is_trivial = True
                    # assert x is not None
                    if (len(test_val.ops) == 1 and isinstance(test_val.ops[0], ast.IsNot) and
                        isinstance(test_val.comparators[0], ast.Constant) and
                        test_val.comparators[0].value is None):
                        is_trivial = True

                if is_trivial:
                    failures.append(f"{node.name} has only trivial assertion")

    return {"passed": len(failures) == 0, "failures": failures} if failures else {"passed": True}

def check_no_duplicates(test_file):
    """Verify no duplicate test function names."""
    with open(test_file) as f:
        tree = ast.parse(f.read())

    test_names = [node.name for node in ast.walk(tree)
                  if isinstance(node, ast.FunctionDef) and node.name.startswith("test_")]
    duplicates = [name for name, count in Counter(test_names).items() if count > 1]

    if duplicates:
        return {"passed": False, "duplicates": duplicates}
    return {"passed": True}

def detect_naming_pattern(test_dir):
    """Detect naming pattern from existing tests."""
    test_files = list(Path(test_dir).rglob("test_*.py"))
    if not test_files:
        return None

    patterns = Counter()
    for tf in test_files[:20]:  # Sample first 20 files
        try:
            with open(tf) as f:
                tree = ast.parse(f.read())
            for node in ast.walk(tree):
                if isinstance(node, ast.FunctionDef) and node.name.startswith("test_"):
                    name = node.name
                    # Pattern detection heuristics
                    if "_when_" in name or "_should_" in name:
                        patterns["behavior"] += 1
                    elif name.count("_") >= 3:  # test_class_method_case
                        patterns["class_method"] += 1
                    elif name.count("_") == 2:  # test_module_function
                        patterns["module_function"] += 1
        except:
            continue

    if not patterns:
        return None

    most_common = patterns.most_common(1)[0]
    if most_common[1] / sum(patterns.values()) >= 0.7:
        return most_common[0]
    return None

def check_naming(test_file, test_dir):
    """Verify naming conventions."""
    pattern = detect_naming_pattern(test_dir)

    with open(test_file) as f:
        tree = ast.parse(f.read())

    test_names = [node.name for node in ast.walk(tree)
                  if isinstance(node, ast.FunctionDef) and node.name.startswith("test_")]

    # Basic validation: test name should be descriptive (>15 chars)
    failures = [name for name in test_names if len(name) < 15]

    result = {"passed": len(failures) == 0}
    if pattern:
        result["pattern_detected"] = pattern
    if failures:
        result["failures"] = failures
    return result

def check_file_size(test_file):
    """Verify file is reasonable size."""
    lines = open(test_file).readlines()
    line_count = len(lines)

    if line_count == 0:
        return {"passed": False, "error": "File is empty"}
    if line_count > 500:
        return {"passed": False, "error": f"File too large: {line_count} lines"}

    return {"passed": True, "lines": line_count}

def check_test_count(test_file, expected_count=None):
    """Verify test count does not exceed assigned count."""
    with open(test_file) as f:
        tree = ast.parse(f.read())

    test_names = [node.name for node in ast.walk(tree)
                  if isinstance(node, ast.FunctionDef) and node.name.startswith("test_")]
    actual_count = len(test_names)

    result = {"passed": True, "actual_count": actual_count}

    if expected_count is not None:
        if actual_count > expected_count:
            result["passed"] = False
            result["error"] = f"Agent wrote {actual_count} tests, assigned {expected_count} (exceeded by {actual_count - expected_count})"
        result["expected_count"] = expected_count

    return result

def main():
    if len(sys.argv) < 2:
        print("Usage: validate.py <test_file> [--test-dir <path>]", file=sys.stderr)
        sys.exit(1)

    test_file = sys.argv[1]
    test_dir = "tests/"

    if "--test-dir" in sys.argv:
        idx = sys.argv.index("--test-dir")
        test_dir = sys.argv[idx + 1]

    expected_count = None
    if "--expected-count" in sys.argv:
        idx = sys.argv.index("--expected-count")
        expected_count = int(sys.argv[idx + 1])

    if not Path(test_file).exists():
        print(json.dumps({"file": test_file, "passed": False, "error": "File not found"}))
        sys.exit(1)

    checks = {
        "import_ok": check_import_ok(test_file),
        "assertions": check_assertions(test_file),
        "no_duplicates": check_no_duplicates(test_file),
        "naming": check_naming(test_file, test_dir),
        "file_size": check_file_size(test_file),
        "test_count": check_test_count(test_file, expected_count)
    }

    passed = all(c["passed"] for c in checks.values())

    result = {
        "file": test_file,
        "passed": passed,
        "checks": checks
    }

    print(json.dumps(result, indent=2))
    sys.exit(0 if passed else 1)

if __name__ == "__main__":
    main()
```

## Checks Reference

### 1. Import Verification
- Parses test file with AST to verify Python syntax
- Returns `{"passed": true/false, "error": "..."}` if syntax invalid

### 2. Assertion Presence
- Every `test_*` function must have ≥1 assert statement
- Rejects trivial sole assertions:
  - `assert True`
  - `assert 1 == 1`
  - `assert x is not None` (when only assertion)
- OK if trivial assertion is one of multiple assertions

### 3. No Duplicate Test Names
- No two `test_*` functions with same name in file
- Returns list of duplicates if found

### 4. Naming Convention Detection + Enforcement
- Samples existing test files (up to 20) to detect patterns
- Pattern types: `behavior`, `class_method`, `module_function`
- If ≥70% of existing tests follow a pattern, it's detected
- Basic enforcement: test names must be ≥15 chars (descriptive)
- Returns detected pattern in output

### 5. File Size Sanity
- Not empty
- Not >500 lines (for 20-test chunk, ~25 lines/test average)
- Returns line count

### 6. Test Count Enforcement
- Counts `def test_*` functions in the file
- Compares against expected count from dispatch plan (if provided via `--expected-count N`)
- If actual exceeds expected: **FAIL** with error message
- Prevents agents from exceeding their assigned test count
- Usage: `validate.py <test_file> --expected-count 20`

## Exit Codes

- `0` = all checks pass
- `1` = any check failed

## Output Format

```json
{
  "file": "tests/test_unit_loop4a.py",
  "passed": false,
  "checks": {
    "import_ok": {"passed": true},
    "assertions": {"passed": false, "failures": ["test_foo has no real assertions"]},
    "no_duplicates": {"passed": true},
    "naming": {"passed": true, "pattern_detected": "class_method"},
    "file_size": {"passed": true, "lines": 234},
    "test_count": {"passed": false, "actual_count": 35, "expected_count": 20, "error": "Agent wrote 35 tests, assigned 20 (exceeded by 15)"}
  }
}
```
