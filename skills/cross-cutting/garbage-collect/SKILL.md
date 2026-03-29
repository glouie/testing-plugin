---
name: garbage-collect
description: "Use when cleaning up stale, redundant, or broken tests — detects imports of deleted modules, dead coverage, duplicate test paths, and stale assertions"
allowed-tools: Bash, Read, Grep, Glob
---

# garbage-collect

**Test Staleness Detection & Cleanup**

Identifies and recommends removal of tests that no longer serve their purpose due to refactoring, code deletions, or redundancy. Runs as a hygiene check after major refactors or before fresh test audits.

## When to Activate

- After major refactors where modules were renamed, moved, or deleted
- Before running a fresh test audit (cleanup noise first)
- Weekly test suite hygiene checks
- When test suite has grown significantly without pruning
- User says "clean up stale tests" or "find broken test imports"

## What It Detects

### 1. Import Errors (Phase 1)
Tests that import deleted or renamed modules and will fail at import time:
- `ModuleNotFoundError` or `ImportError` when importing test file
- Tests importing moved modules (old path no longer exists)
- Tests importing deleted functions or classes

### 2. Dead Coverage (Phase 2)
Tests that contribute zero new coverage to the suite:
- Tests covering code that was deleted
- Tests covering unreachable code paths
- Tests where 100% of covered lines are already hit by other tests

### 3. Redundant Tests (Phase 3)
Multiple tests covering identical execution paths:
- Test pairs where removing one doesn't reduce total coverage
- Duplicate functional tests with different names
- Tests that differ only in setup but exercise same code paths

### 4. Stale Assertions (Phase 4)
Tests passing but asserting on changed behavior:
- Tests asserting old error messages that changed
- Tests checking deprecated return values
- Tests validating behavior that was intentionally modified

## Behavior

### Execution Phases

**Phase 1: Import Validation** (FAST)
```bash
# For each test file, attempt import in isolated subprocess
python -c "import sys; sys.path.insert(0, 'tests'); import test_module"
```
- Catch `ImportError` and `ModuleNotFoundError`
- Log which module is missing and where it was imported from
- Mark tests with import errors as **REMOVE candidates**

**Phase 2: Coverage Analysis** (MEDIUM)
```bash
# Run pytest with coverage, identify zero-contribution tests
pytest --cov=<src> --cov-report=json tests/
```
- Parse coverage.json to find tests contributing 0 new lines
- Cross-check against findings from validate-tests
- Mark zero-coverage tests as **REVIEW candidates** (might be intentionally testing edge cases)

**Phase 3: Redundancy Detection** (SLOW)
```bash
# For each test pair, check if coverage drops when one is excluded
pytest --cov=<src> --cov-report=json tests/ --deselect=tests/test_a.py::test_redundant
```
- Run differential coverage analysis
- Identify tests where removing one doesn't reduce suite coverage
- Mark redundant pairs as **CONSOLIDATE candidates**

**Phase 4: Staleness Check** (SEMANTIC)
- For tests passing in Phase 1-3, examine assertions
- Compare assertion messages/values against current source behavior
- Check for deprecated API usage in test setup
- Leverage validate-tests skill for deeper semantic analysis
- Mark stale-assertion tests as **UPDATE candidates**

### Execution Strategy

By default, run **Phases 1 and 2 only** (fast, high-signal):
```bash
garbage-collect tests/
```

For deep analysis, enable all phases:
```bash
garbage-collect tests/ --deep
```

For specific phase:
```bash
garbage-collect tests/ --phase=redundancy
```

### Output

Generates `.test-audit/garbage-collect-report.md` with four sections:

```markdown
# Test Garbage Collection Report
Generated: 2026-03-26 22:30:15

## Summary
- Import Errors: 8 tests (REMOVE)
- Dead Coverage: 3 tests (REVIEW)
- Redundant Tests: 12 tests in 6 pairs (CONSOLIDATE)
- Stale Assertions: 5 tests (UPDATE)

## Phase 1: Import Errors (REMOVE)

### tests/test_old_parser.py::test_parse_json
**Issue:** ModuleNotFoundError: No module named 'note_core.parser'
**Reason:** Module was renamed to note_core.parsers in commit 7446275
**Recommendation:** REMOVE — module no longer exists

### tests/test_deprecated_api.py::test_legacy_create
**Issue:** ImportError: cannot import name 'LegacyNoteCreator' from 'note_core.api'
**Reason:** LegacyNoteCreator removed in favor of NoteBuilder
**Recommendation:** REMOVE or UPDATE — rewrite to use NoteBuilder

## Phase 2: Dead Coverage (REVIEW)

### tests/test_boundary.py::test_edge_case_empty_note
**Coverage:** 0 new lines (all lines already covered by test_unit.py::test_empty_input)
**Reason:** Identical code path, different test layer
**Recommendation:** REVIEW — might be intentional boundary test, check test intent

## Phase 3: Redundancy (CONSOLIDATE)

### Pair 1: tests/test_integration.py::test_create_note_success ↔ tests/test_integration_loop4.py::test_note_creation_flow
**Overlap:** 47/47 lines identical
**Recommendation:** CONSOLIDATE — merge into single test, prefer test_create_note_success (better name)

## Phase 4: Stale Assertions (UPDATE)

### tests/test_api.py::test_invalid_format_error
**Issue:** Asserts error message "Invalid format: must be JSON" but current code returns "Format validation failed: expected JSON"
**Reason:** Error message updated in commit 2d071c2
**Recommendation:** UPDATE — change assertion to match current error message
```

## Constraints & Safeguards

- **Read-only by default**: Generates report, doesn't delete anything
- **Confirmation required**: If user says "apply recommendations", ask for confirmation per category
- **Conservative**: When uncertain, recommend REVIEW instead of REMOVE
- **Fast-first**: Phases 1+2 run in <30s on typical suite, Phase 3 can take minutes
- **Semantic help**: Defers to validate-tests skill for Phase 4 analysis when needed

## Invocation Patterns

```bash
# Quick scan (Phases 1+2 only, ~30 seconds)
garbage-collect tests/

# Deep analysis (all phases, may take 5-10 minutes)
garbage-collect tests/ --deep

# Specific phase only
garbage-collect tests/ --phase=imports
garbage-collect tests/ --phase=coverage
garbage-collect tests/ --phase=redundancy
garbage-collect tests/ --phase=assertions

# Apply recommendations (interactive)
garbage-collect tests/ --apply
```

## Decision Tree

```
For each test file:
  └─ Can it be imported?
      ├─ No → REMOVE (Phase 1: Import Error)
      └─ Yes → Does it contribute new coverage?
          ├─ No → Check if intentional boundary test
          │   ├─ Yes → KEEP
          │   └─ No → REMOVE (Phase 2: Dead Coverage)
          └─ Yes → Is there a redundant test covering same path?
              ├─ Yes → CONSOLIDATE (Phase 3: Redundancy)
              └─ No → Do assertions match current behavior?
                  ├─ No → UPDATE (Phase 4: Stale Assertions)
                  └─ Yes → KEEP (test is healthy)
```

## Integration with Other Skills

- **validate-tests**: Called during Phase 4 for semantic assertion analysis
- **audit**: Should run garbage-collect BEFORE audit to reduce noise in findings
- **improve**: After improve generates new tests, garbage-collect can identify redundancy

## Performance Notes

- **Phase 1** (imports): Runs in parallel, one subprocess per test file (~5-10s)
- **Phase 2** (coverage): Single pytest run with coverage (~10-20s)
- **Phase 3** (redundancy): O(n²) complexity, can be slow for large suites (skip by default)
- **Phase 4** (assertions): Requires reading test files and source, ~20-30s

Total runtime for Phases 1+2: **~30 seconds** on typical 100-test suite
Total runtime for all phases: **5-10 minutes** on typical 100-test suite

## Example Session

```
User: "Clean up stale tests before I run the audit"

Agent: Running garbage-collect on tests/ (Phases 1+2, fast mode)...

Phase 1: Import Validation
  Scanning 47 test files...
  Found 8 import errors

Phase 2: Coverage Analysis
  Running pytest --cov...
  Identified 3 zero-contribution tests

Report generated: .test-audit/garbage-collect-report.md

Summary:
- 8 tests with import errors → REMOVE
- 3 tests with dead coverage → REVIEW
- Total savings: ~11 test files can be cleaned up

Next steps:
1. Review .test-audit/garbage-collect-report.md
2. Run with --apply to interactively remove/update tests
3. Or run with --deep for redundancy and staleness analysis
```

## Notes

- This skill is deterministic and focused on mechanical cleanup
- Does NOT generate new tests — only identifies what to remove/update
- Phase 3 (redundancy) is expensive — only run when deep analysis is needed
- Complements validate-tests (quality) and audit (gap analysis)
- Always generates a report before making any changes