---
name: unit-review
description: "Use when reviewing unit test coverage and quality — checks function coverage, branch coverage, boundary inputs, error paths, mocking, isolation, and parameterization opportunities"
allowed-tools: Read, Grep, Glob, Bash
---

# Unit Test Review

This skill analyzes unit test coverage and quality for a given partition of the codebase. It examines each source file to verify that public functions are tested, code branches are exercised, boundary cases are covered, error paths are validated, external dependencies are properly mocked, tests are isolated, and parameterization opportunities are identified. The output is a JSONL file containing findings with severity, effort estimates, and actionable recommendations.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read test-source-map.json, source files, and test files | Built-in tool |
| Grep | Search for test patterns, assertions, and mocking usage | Built-in tool |
| Glob | Find test files and source files by pattern | Built-in tool |
| Bash | Execute language-specific analysis commands | `which bash` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Unit Test Review Process                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Read test-source-map.json     │
                     │  Extract assigned partition    │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │   For each source file in      │
                     │   partition with high/medium   │
                     │   confidence test mapping      │
                     └────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
        ┌───────────────────────┐         ┌───────────────────────┐
        │  Read source file     │         │  Read test file(s)    │
        │  Extract public APIs  │         │  Extract test cases   │
        └───────────────────────┘         └───────────────────────┘
                    │                                   │
                    └─────────────────┬─────────────────┘
                                      ▼
                     ┌────────────────────────────────┐
                     │   Apply 7 Quality Checks:      │
                     │   1. Function coverage         │
                     │   2. Branch coverage           │
                     │   3. Boundary inputs           │
                     │   4. Error paths               │
                     │   5. Mocking appropriateness   │
                     │   6. Test isolation            │
                     │   7. Parameterization          │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Generate findings with:       │
                     │  - Severity (critical to low)  │
                     │  - Effort (quick to signif.)   │
                     │  - Category (gap/weakness)     │
                     │  - Recommendations             │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Write findings to             │
                     │  .test-audit/findings/         │
                     │  unit-{partition}.jsonl        │
                     └────────────────────────────────┘
```

## When to Activate

- User requests unit test coverage analysis or unit test quality review
- Need to identify gaps in function-level test coverage
- Looking for missing boundary condition tests or error path tests
- Investigating whether tests properly mock external dependencies
- Checking if tests are isolated and can run independently
- Finding opportunities to consolidate similar tests with parameterization
- Part of a comprehensive test audit after test-source-map has been generated
- Evaluating test quality before a major refactoring or release

## Instructions

### 1. Read Test-Source Map

Read the test-source mapping to understand which tests cover which source files:

```bash
cat .test-audit/test-source-map.json
```

Extract your assigned partition from the mappings. Each partition entry includes:
- Source files with their test file associations
- Confidence levels (high, medium, low)
- Detection methods used
- Functions already identified as covered

Filter to only source files with high or medium confidence test mappings. Skip files with:
- No tests at all (these belong in a separate untested-sources report)
- Low confidence only (ambiguous mappings that need manual verification)

### 2. Analyze Each Source File

For each source file in your partition, perform a comprehensive analysis:

#### Extract Public API

Identify all testable public functions/methods using language-specific patterns:

**Python:**
```bash
# Find public functions (not starting with _)
grep -E "^def [^_]" services/auth/handlers.py
# Find public class methods
grep -E "^\s+def [^_].*\(self" services/auth/handlers.py
```

**JavaScript/TypeScript:**
```bash
# Find exported functions
grep -E "export (async )?function" src/auth/handlers.js
# Find exported classes and methods
grep -E "export (default )?(class|const)" src/auth/handlers.js
```

**Go:**
```bash
# Find exported functions (capitalized)
grep -E "^func [A-Z]" pkg/auth/handlers.go
```

**Java:**
```bash
# Find public methods
grep -E "public .* \w+\(" services/auth/AuthHandler.java
```

**Ruby:**
```bash
# Find public methods (not private or protected)
awk '/^  def [^_]/ && !private && !protected {print}' lib/auth/handlers.rb
```

Record all public functions with their line ranges for accurate finding reports.

#### Identify Conditional Branches

Search for conditional logic that creates code paths to test:

```bash
# Common branching keywords across languages
grep -n -E "(if|else|elif|switch|case|when|\?|&&|\|\|)" source_file
```

Count the number of distinct branches in each function. High branch complexity (5+ branches) requires proportionally more test coverage.

### 3. Apply Seven Quality Checks

#### Check 1: Function Coverage

Compare public functions in source against test cases that call them:

```bash
# For each public function, search test file for references
grep -n "function_name" tests/test_file.py
```

**Finding criteria:**
- **Critical**: Core business logic function has zero tests
- **High**: Public function used in 3+ places has no direct tests
- **Medium**: Helper function or utility has no tests
- **Low**: Internal function (but still public API) has no tests

**Evidence to capture:**
- Function name and line range in source
- Test file searched
- Whether function appears in test file at all

#### Check 2: Branch Coverage

For each function with conditionals, verify test coverage of all branches:

```bash
# Count if/else statements
grep -c "if " source_function

# Search test file for test cases covering different conditions
grep -E "(test_.*when|test_.*if|test_.*else|should.*when)" test_file
```

**Finding criteria:**
- **High**: Function with 3+ branches has tests for only one branch
- **Medium**: Function with conditionals missing tests for error branches
- **Low**: All happy paths tested, edge branches not explicitly tested

**Evidence to capture:**
- Number of branches identified
- Number of test cases found
- Which conditions appear untested

#### Check 3: Boundary Inputs

Check if tests exercise boundary conditions and edge cases:

Look for test cases with:
- Empty inputs: `[]`, `""`, `None`, `null`, `undefined`
- Zero values: `0`, `0.0`
- Negative numbers: `-1`, `-100`
- Maximum values: `MAX_INT`, large arrays, long strings
- Minimum values: `MIN_INT`
- Off-by-one: array boundaries, loop edges

```bash
# Search test file for boundary value patterns
grep -E "(empty|null|none|zero|0|negative|-1|max|min|boundary|edge)" test_file -i
```

**Finding criteria:**
- **Medium**: Function accepts arrays/strings, no empty input tests
- **Medium**: Numeric function, no negative or zero tests
- **Low**: No explicit maximum value tests for bounded inputs

**Evidence to capture:**
- Function input types identified
- Boundary tests found or missing
- Which boundaries are untested

#### Check 4: Error Paths

Verify that error handling code is tested:

```bash
# Find error handling in source
grep -n -E "(raise|throw|return.*error|except|catch|try)" source_file

# Find error tests
grep -E "(raises|assertRaises|toThrow|should.*error|expect.*error)" test_file
```

**Finding criteria:**
- **High**: Function raises exceptions, no tests verify exception behavior
- **High**: Function returns error codes, no tests check error returns
- **Medium**: Try-except block exists, except branch not tested
- **Low**: Error messages not validated in tests

**Evidence to capture:**
- Exception types or error returns found in source
- Error test patterns found in test file
- Which error paths are untested

#### Check 5: Mocking Appropriateness

Assess whether external dependencies are properly mocked and internal logic is not over-mocked:

**External dependencies that should be mocked:**
- Database calls
- HTTP requests (API clients, fetch, axios, requests)
- File I/O operations
- System clock/datetime
- Random number generation
- Environment variables
- External service SDK calls

**Internal logic that should NOT be mocked:**
- Business logic in the same module
- Helper functions in the same package
- Domain models and entities

```bash
# Check for mock usage in tests
grep -E "(mock|Mock|patch|stub|spy|double|fake)" test_file

# Check for un-mocked external calls in tests
grep -E "(requests\.|fetch\(|axios|database|db\.|sql)" test_file
```

**Finding criteria:**
- **High**: Tests make real HTTP requests (no mocking of API clients)
- **High**: Tests hit real database (no mocking of DB layer)
- **Medium**: Tests use real filesystem I/O
- **Medium**: Business logic is mocked instead of tested directly
- **Low**: datetime.now() not mocked in time-sensitive tests

**Evidence to capture:**
- External dependencies identified in source
- Mock patterns found in tests
- Un-mocked external calls in tests
- Over-mocked internal logic

#### Check 6: Test Isolation

Verify tests can run independently without external state:

**Isolation violations to detect:**
- Tests writing to real files without cleanup
- Tests depending on execution order
- Shared mutable state between tests
- Tests depending on external services being available
- Tests that don't clean up database state
- Tests using hardcoded timestamps or dates

```bash
# Look for isolation violations
grep -E "(open\(.*w|write|mktemp|tmpfile)" test_file
grep -E "(beforeAll|before_all|global|shared_state)" test_file
```

**Finding criteria:**
- **High**: Tests write to filesystem without cleanup
- **Medium**: Tests share global state
- **Medium**: Tests depend on external service availability
- **Low**: Tests don't use fixtures for setup/teardown

**Evidence to capture:**
- Isolation violations identified
- Whether fixtures or cleanup is present
- Dependencies on external state

#### Check 7: Parameterization Opportunities

Identify similar test cases that could be consolidated using parameterized tests:

```bash
# Find repetitive test patterns
grep -E "def test_|it\(|test\(" test_file | head -20

# Look for patterns like:
# test_add_positive_numbers
# test_add_negative_numbers
# test_add_zero
# (Could be one parameterized test)
```

**Finding criteria:**
- **Low**: 3+ tests with same structure testing different inputs
- **Low**: Copy-pasted test code with only data changes
- **Low**: Test names following pattern test_X_case1, test_X_case2

**Evidence to capture:**
- Number of similar test cases
- Test name patterns
- Parameterization framework available (pytest, JUnit5, etc.)

### 4. Handle Untested Source Files

For source files with no test mapping (untested_sources from test-source-map.json), create critical findings:

```json
{
  "id": "unit-partition-001",
  "skill": "unit-review",
  "partition": "partition-name",
  "language": "python",
  "dimension": "unit_coverage",
  "severity": "critical",
  "effort": "significant",
  "category": "gap",
  "file": "services/auth/handlers.py",
  "test_file": null,
  "line_range": null,
  "title": "No unit tests found for handlers.py",
  "description": "File contains 5 public functions (login, logout, refresh_token, validate_session, revoke_token) with no corresponding unit tests.",
  "recommendation": "Create tests/unit/auth/test_handlers.py with unit tests for each public function. Start with critical paths: login and validate_session.",
  "evidence": "test-source-map.json shows no test files mapped to this source. Public functions detected via grep.",
  "related_findings": [],
  "metadata": {
    "public_functions": ["login", "logout", "refresh_token", "validate_session", "revoke_token"],
    "test_framework": "pytest"
  }
}
```

### 5. Generate Findings

For each issue identified, create a finding object following the schema:

```json
{
  "id": "unit-{partition}-{sequence}",
  "skill": "unit-review",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "unit_coverage OR boundary_testing",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "gap|weakness",
  "file": "path/to/source.py",
  "test_file": "path/to/test.py or null",
  "line_range": [start, end] or null,
  "title": "One-line summary",
  "description": "Detailed explanation of the gap or weakness",
  "recommendation": "Specific actionable steps to fix",
  "evidence": "How this finding was detected (grep output, analysis method)",
  "related_findings": [],
  "metadata": {
    "framework": "flask",
    "test_framework": "pytest",
    "functions_affected": ["func1", "func2"]
  }
}
```

**Dimension Routing:**

`boundary_testing` is a cross-cutting dimension — it can appear in findings from ANY review
skill, not just unit-review. Use the correct dimension based on what the finding is about:

- **`unit_coverage`**: Missing tests for public functions, branches, mocking, isolation, parameterization
- **`boundary_testing`**: Missing edge-case inputs (empty, null, zero, negative, max), missing error path tests, missing input validation tests

When a finding is about a missing boundary/edge-case test, ALWAYS use `dimension: "boundary_testing"`
even though this skill is unit-review. The dimension describes WHAT is missing, not which test level
it belongs to.

**Severity Guidelines:**
- **critical**: Core business logic function has zero unit tests
- **high**: Public function missing tests for important code paths or error handling
- **medium**: Missing boundary tests, missing error path tests, isolation violations
- **low**: Missing parameterization opportunities, minor isolation issues, missing edge case tests

**Effort Guidelines:**
- **quick** (< 1 hour): Add missing boundary test, parameterize existing tests, add mock
- **moderate** (1 hour - 1 day): Write tests for 1-2 functions, fix isolation issues
- **significant** (> 1 day): Write complete test suite for untested file, refactor to enable testing

**Category:**
- **gap**: Missing tests entirely (no coverage)
- **weakness**: Tests exist but are inadequate (poor quality, missing cases)

### 6. Write Output

Write all findings to a JSONL file (one JSON object per line):

```bash
cat > .test-audit/findings/unit-{partition}.jsonl << 'EOF'
{"id":"unit-auth-001","skill":"unit-review","partition":"auth",...}
{"id":"unit-auth-002","skill":"unit-review","partition":"auth",...}
{"id":"unit-auth-003","skill":"unit-review","partition":"auth",...}
EOF
```

Each line must be valid JSON. Do not add commas between lines or wrap in array brackets.

### 7. Subagent Spawning for Large Partitions

For partitions with many source files, use nested parallelism:

**< 20 files:** Analyze directly in this agent

**20-100 files:** Split into modules of ~15 files each, spawn child agents:

```bash
# Create module lists
split -l 15 partition_files.txt module_

# Spawn child agents
for module in module_*; do
  claude-code-agent --task "unit-review module $(basename $module)" \
    --input "$module" \
    --output ".test-audit/findings/unit-{partition}-$(basename $module).jsonl" &
done

wait

# Merge results
cat .test-audit/findings/unit-{partition}-module_*.jsonl > \
  .test-audit/findings/unit-{partition}.jsonl
```

**100+ files:** Children split further (max depth 3 levels)

Ensure unique finding IDs across subagents by including module identifier: `unit-{partition}-{module}-{seq}`

## Examples

### Example 1: Python Function Coverage Gap

**Source file:** `services/auth/handlers.py`

```python
def login(username, password):
    """Authenticate user and create session."""
    if not username or not password:
        raise ValueError("Username and password required")

    user = db.get_user(username)
    if user and user.check_password(password):
        return create_session(user)
    return None
```

**Test file:** `tests/unit/auth/test_handlers.py`

```python
def test_login_success():
    result = login("user1", "pass123")
    assert result is not None
```

**Analysis:**
- Function has 3 branches (empty inputs, invalid creds, valid creds)
- Only happy path is tested
- Error path (ValueError) not tested
- Invalid credentials path not tested
- db.get_user() is not mocked (isolation violation)

**Finding:**
```json
{
  "id": "unit-auth-001",
  "skill": "unit-review",
  "partition": "auth",
  "language": "python",
  "dimension": "unit_coverage",
  "severity": "high",
  "effort": "quick",
  "category": "weakness",
  "file": "services/auth/handlers.py",
  "test_file": "tests/unit/auth/test_handlers.py",
  "line_range": [12, 20],
  "title": "login() missing tests for error paths",
  "description": "Function has 3 code paths but only happy path is tested. Missing: (1) ValueError for empty username/password, (2) invalid credentials returning None.",
  "recommendation": "Add test_login_empty_credentials() that expects ValueError. Add test_login_invalid_credentials() that verifies None return. Mock db.get_user() in all tests.",
  "evidence": "Grep found 'raise ValueError' at line 14 and 'return None' at line 20. Test file has only test_login_success(). No mock of db.get_user() found.",
  "related_findings": ["unit-auth-002"],
  "metadata": {
    "test_framework": "pytest",
    "functions_affected": ["login"],
    "branches_tested": 1,
    "branches_total": 3
  }
}
```

### Example 2: JavaScript Boundary Testing

**Source file:** `src/utils/validators.js`

```javascript
export function validateEmail(email) {
  if (!email || email.length === 0) {
    return false;
  }
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
}
```

**Test file:** `src/utils/validators.test.js`

```javascript
describe('validateEmail', () => {
  it('accepts valid email', () => {
    expect(validateEmail('user@example.com')).toBe(true);
  });

  it('rejects email without @', () => {
    expect(validateEmail('userexample.com')).toBe(false);
  });
});
```

**Analysis:**
- Function handles empty input specially
- Empty string test missing
- null/undefined test missing
- Whitespace-only email not tested
- Very long email not tested

**Finding:**
```json
{
  "id": "unit-validators-001",
  "skill": "unit-review",
  "partition": "utils",
  "language": "javascript",
  "dimension": "unit_coverage",
  "severity": "medium",
  "effort": "quick",
  "category": "weakness",
  "file": "src/utils/validators.js",
  "test_file": "src/utils/validators.test.js",
  "line_range": [1, 7],
  "title": "validateEmail() missing boundary input tests",
  "description": "Function has empty-check guard but tests don't cover: empty string (''), null, undefined, whitespace-only input ('   '), or very long strings.",
  "recommendation": "Add test cases for boundary inputs: validateEmail(''), validateEmail(null), validateEmail(undefined), validateEmail('   '), validateEmail('a'.repeat(1000) + '@example.com').",
  "evidence": "Source has 'if (!email || email.length === 0)' guard at line 2. Test file search for 'null|undefined|empty' found no matches.",
  "related_findings": [],
  "metadata": {
    "test_framework": "jest",
    "functions_affected": ["validateEmail"],
    "missing_boundaries": ["empty_string", "null", "undefined", "whitespace", "max_length"]
  }
}
```

### Example 3: Go Parameterization Opportunity

**Test file:** `pkg/calculator/calculator_test.go`

```go
func TestAdd_PositiveNumbers(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Expected 5, got %d", result)
    }
}

func TestAdd_NegativeNumbers(t *testing.T) {
    result := Add(-2, -3)
    if result != -5 {
        t.Errorf("Expected -5, got %d", result)
    }
}

func TestAdd_Zero(t *testing.T) {
    result := Add(0, 0)
    if result != 0 {
        t.Errorf("Expected 0, got %d", result)
    }
}

func TestAdd_Mixed(t *testing.T) {
    result := Add(5, -3)
    if result != 2 {
        t.Errorf("Expected 2, got %d", result)
    }
}
```

**Analysis:**
- 4 tests with identical structure
- Only input values and expected results differ
- Perfect candidate for table-driven tests

**Finding:**
```json
{
  "id": "unit-calculator-001",
  "skill": "unit-review",
  "partition": "calculator",
  "language": "go",
  "dimension": "unit_coverage",
  "severity": "low",
  "effort": "quick",
  "category": "weakness",
  "file": "pkg/calculator/calculator.go",
  "test_file": "pkg/calculator/calculator_test.go",
  "line_range": null,
  "title": "Add() tests could be parameterized",
  "description": "Four separate test functions (TestAdd_PositiveNumbers, TestAdd_NegativeNumbers, TestAdd_Zero, TestAdd_Mixed) have identical structure with only input/output values changing. This creates maintenance burden and verbose test code.",
  "recommendation": "Consolidate into table-driven test with test cases: {2, 3, 5}, {-2, -3, -5}, {0, 0, 0}, {5, -3, 2}. Reduce from 20 lines to ~10 lines and make adding new cases trivial.",
  "evidence": "Grep found 4 TestAdd_* functions with identical 'if result != expected' patterns. Go supports table-driven tests natively.",
  "related_findings": [],
  "metadata": {
    "test_framework": "testing",
    "functions_affected": ["Add"],
    "similar_tests": 4,
    "parameterization_available": true
  }
}
```

## Troubleshooting

### Generated Code

**Problem:** Auto-generated code (protobuf, GraphQL) has no tests but shouldn't be flagged.

**Solution:**
- Identify generated files by path patterns: `*_pb2.py`, `*.generated.js`, `*_grpc.go`
- Skip generated files from analysis
- Add note in findings summary about skipped generated files

### Test Utilities vs Business Logic

**Problem:** Helper functions in test files being flagged as untested.

**Solution:**
- Only analyze source files, not test files
- Use test directory patterns to exclude test utilities: `tests/`, `test_helpers.py`, `test_utils/`
- If test utilities are in source directories, they may need their own tests

### Private Functions Flagged

**Problem:** Internal/private functions flagged despite not being part of public API.

**Solution:**
- Refine function extraction to exclude private methods by convention:
  - Python: Functions starting with `_`
  - Java: Methods marked `private`
  - JavaScript: Functions not exported
  - Go: Functions starting with lowercase
- Note: Private functions with high complexity may still warrant unit tests

### Mocking Framework Not Available

**Problem:** Language or framework doesn't have standard mocking library.

**Solution:**
- Check for common alternatives: test doubles, fakes, stubs
- Look for dependency injection patterns (constructor injection, interface injection)
- If no mocking possible, mark isolation findings as lower severity
- Recommend refactoring for testability

### Monolithic Test Files

**Problem:** Single test file tests 10+ source files, making analysis ambiguous.

**Solution:**
- Use test-source-map confidence levels to filter
- Only report high-confidence mappings in findings
- Flag ambiguous test organization as separate finding
- Recommend splitting test file to match source file structure

### Language-Specific Patterns Not Detected

**Problem:** Analysis misses tests because of unfamiliar syntax or framework.

**Solution:**
- Consult patterns.md reference for language-specific patterns
- Use multiple grep patterns for same concept (e.g., `assert`, `expect`, `should`)
- Parse test framework documentation to update pattern matching
- Lower confidence in findings when pattern detection is uncertain

### Test Coverage Tools Available

**Problem:** Language has coverage tool (coverage.py, istanbul) that could provide better data.

**Solution:**
- Note in findings metadata that coverage tool is available
- Recommend running coverage tool for precise metrics
- This skill provides qualitative analysis; coverage tools provide quantitative metrics
- Both are complementary, not redundant
