---
name: pyramid-check
description: "Use when checking for test pyramid violations — detects contradictions between test levels, push-down opportunities, duplication across levels, missing levels, and inverse push-up issues"
allowed-tools: Read, Grep, Glob, Bash
---

# Pyramid Check

This skill analyzes test pyramid alignment by examining relationships between unit, integration, and functional tests. It detects five types of violations: contradictions between levels (unit says pass, functional says fail), push-down opportunities (functional tests testing pure logic), duplication across levels, missing levels (functional but no unit tests), and inverse push-up issues (unit tests hitting real databases). This is a cross-cutting skill that reads Phase 2 findings from all test levels and also inspects source/test files directly.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read Phase 2 JSONL findings and source/test files | Built-in tool |
| Grep | Search for test patterns across levels | Built-in tool |
| Glob | Find test files at different levels | Built-in tool |
| Bash | Execute cross-file analysis commands | `which bash` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Pyramid Check Process                               │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Read Phase 2 findings:        │
                     │  - unit-*.jsonl                │
                     │  - integ-*.jsonl               │
                     │  - func-*.jsonl                │
                     │  - perf-*.jsonl                │
                     │  - smoke-*.jsonl               │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Read source and test files    │
                     │  for deeper analysis           │
                     └────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
        ┌───────────────────────┐         ┌───────────────────────┐
        │  Detect violations:   │         │  Build relationships: │
        │  - Contradictions     │         │  - Link findings      │
        │  - Push-down          │         │  - Cross-reference    │
        │  - Duplication        │         │  - Map dependencies   │
        │  - Missing levels     │         └───────────────────────┘
        │  - Inverse push-up    │
        └───────────────────────┘
                    │
                    ▼
        ┌───────────────────────────────┐
        │  Generate pyramid findings    │
        │  with related_findings links  │
        └───────────────────────────────┘
                    │
                    ▼
        ┌───────────────────────────────┐
        │  Write to:                    │
        │  .test-audit/findings/        │
        │  pyramid-{partition}.jsonl    │
        └───────────────────────────────┘
```

## When to Activate

- User requests test pyramid analysis or test level alignment review
- Need to identify tests at wrong abstraction levels
- Looking for contradictions between test levels
- Detecting duplication across unit, integration, and functional tests
- Checking if features have appropriate test coverage at all levels
- Identifying unit tests that should be integration tests (hitting real DB)
- Part of Phase 3 of comprehensive test audit after individual level reviews complete

## Behavior

### 1. Read Phase 2 Findings

Read all Phase 2 findings from individual test level reviews:

```bash
cat .test-audit/findings/unit-*.jsonl
cat .test-audit/findings/integ-*.jsonl
cat .test-audit/findings/func-*.jsonl
cat .test-audit/findings/perf-*.jsonl
cat .test-audit/findings/smoke-*.jsonl
```

Parse JSONL into memory, grouping by:
- Source file
- Feature/module
- Test type
- Severity

### 2. Detect Five Violation Types

#### Type 1: Contradictions

**Definition:** Unit test asserts X, functional test asserts not-X for same input/behavior.

**Detection method:**
```bash
# Example: Unit test expects login("", "pass") to raise ValueError
# But functional test expects it to return 401 with error message

# Compare assertions in unit vs functional tests for same function
grep -n "login.*empty" tests/unit/test_auth.py
grep -n "login.*empty" tests/functional/test_auth.py
```

**Analysis:**
- Read both test files
- Extract assertions for same logical operation
- Compare expected outcomes
- Flag if unit says "raises ValueError" but functional says "returns 401 JSON"

**Severity:** critical (contradictory behavior expectations)

#### Type 2: Push-Down Opportunities

**Definition:** Functional/E2E tests testing pure logic that should be unit tests.

**Detection method:**
```bash
# Find functional tests that don't use browser automation or HTTP
grep -l "def test_" tests/functional/*.py | while read f; do
  if ! grep -q "requests\|selenium\|playwright\|cy\." "$f"; then
    echo "Possible push-down: $f"
  fi
done
```

**Heuristics:**
- Functional test doesn't make HTTP calls or interact with UI
- Tests pure data transformation or calculation
- No database, API, or external service interaction
- Could run as unit test with same assertions

Consult `references/push-down-rules.md` for decision tree.

**Severity:** medium (test at wrong level, not broken)

#### Type 3: Duplication Across Levels

**Definition:** Same assertion appears at unit, integration, and functional levels.

**Detection method:**
```bash
# Find duplicate test logic across levels
function extract_assertions() {
  grep -o "assert.*" "$1" | sort -u
}

# Compare assertions between levels
comm -12 <(extract_assertions tests/unit/test_billing.py) \
         <(extract_assertions tests/functional/test_billing.py)
```

**Analysis:**
- If same assertion exists at 2+ levels, flag duplication
- Exception: Testing same behavior at integration boundaries is valid
- Focus on identical logic (e.g., "2+2=4" tested at all levels)

**Severity:** medium (maintenance burden, not critical)

#### Type 4: Missing Levels

**Definition:** Feature has functional tests but no unit tests, or unit tests but no integration tests for code with external dependencies.

**Detection method:**
```bash
# Find features with functional tests but no unit tests
for func_test in tests/functional/*.py; do
  module=$(basename "$func_test" | sed 's/test_//' | sed 's/.py//')
  if [ ! -f "tests/unit/test_$module.py" ]; then
    echo "Missing unit tests for $module"
  fi
done
```

**Patterns:**
- Functional test exists → Check if unit tests exist for core logic
- Source file has DB calls → Check if integration tests exist
- Pure functions only tested in E2E → Should have unit tests

**Severity:** high (inverted pyramid, brittle tests)

#### Type 5: Inverse Push-Up

**Definition:** Unit tests hitting real databases, network, or filesystem.

**Detection method:**
```bash
# Find unit tests with real I/O
grep -l "def test_" tests/unit/*.py | while read f; do
  if grep -q "requests\.\|sql\.\|Database(" "$f"; then
    if ! grep -q "@mock\|@patch\|monkeypatch" "$f"; then
      echo "Inverse push-up: $f (real I/O in unit test)"
    fi
  fi
done
```

**Indicators:**
- Unit test imports `requests`, `psycopg2`, `mysql.connector`
- No mocking decorators or fixtures
- Real database connection strings
- Actual file I/O without temp directory

**Severity:** high (should be integration test)

### 3. Build Related Findings Graph

Link findings across levels using `related_findings` field:

```json
{
  "id": "pyramid-auth-001",
  "related_findings": ["unit-auth-003", "func-auth-007"]
}
```

**Relationship types:**
- Contradiction: Link unit and functional findings
- Push-down: Link functional finding to suggested unit test
- Duplication: Link all duplicate tests
- Missing level: Link functional finding to note missing unit
- Inverse push-up: Link unit finding to suggest integration

### 4. Generate Findings

Create pyramid-specific findings with schema:

```json
{
  "id": "pyramid-{partition}-{sequence}",
  "skill": "pyramid-check",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "pyramid_alignment",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "contradiction|pyramid_violation|weakness",
  "file": "path/to/source",
  "test_file": "path/to/test or null",
  "line_range": null,
  "title": "One-line summary",
  "description": "Detailed explanation of pyramid violation",
  "recommendation": "What level the test should be at and why",
  "evidence": "References to both test levels showing the issue",
  "related_findings": ["unit-auth-003", "func-auth-007"],
  "metadata": {
    "violation_type": "push_down|contradiction|duplication|missing_level|inverse_push_up"
  }
}
```

### 5. Severity Guidelines

| Severity | Criteria |
|----------|----------|
| critical | Contradictions between test levels (unit expects exception, functional expects success) |
| high | Missing levels (functional tests but no unit tests for core logic), inverse push-up for critical paths |
| medium | Push-down opportunities, duplication across levels, missing integration tests |
| low | Minor duplication, inverse push-up for non-critical code |

### 6. Write Output

Write findings to partition-specific JSONL:

```bash
cat > .test-audit/findings/pyramid-auth.jsonl << 'EOF'
{"id":"pyramid-auth-001","skill":"pyramid-check",...}
{"id":"pyramid-auth-002","skill":"pyramid-check",...}
EOF
```

## Examples

### Example 1: Contradiction Between Levels

**Unit test:** `tests/unit/test_auth.py`
```python
def test_login_empty_username():
    with pytest.raises(ValueError, match="Username required"):
        login("", "password")
```

**Functional test:** `tests/functional/test_auth.py`
```python
def test_login_empty_username():
    response = client.post("/login", json={"username": "", "password": "pass"})
    assert response.status_code == 400
    assert response.json()["error"] == "Username required"
```

**Analysis:** Unit test expects `ValueError` exception, functional test expects HTTP 400 response. This is actually correct behavior (exception at code level, HTTP error at API level), so no violation.

**Counter-example (actual contradiction):**

**Unit test:**
```python
def test_calculate_discount():
    assert calculate_discount(100, 0.1) == 10
```

**Functional test:**
```python
def test_checkout_with_discount():
    # ... checkout flow ...
    assert order["discount"] == 9  # Different value!
```

**Finding:**
```json
{
  "id": "pyramid-billing-001",
  "skill": "pyramid-check",
  "partition": "billing",
  "language": "python",
  "dimension": "pyramid_alignment",
  "severity": "critical",
  "effort": "moderate",
  "category": "contradiction",
  "file": "billing/discounts.py",
  "test_file": null,
  "line_range": null,
  "title": "Contradictory discount calculations between test levels",
  "description": "Unit test for calculate_discount(100, 0.1) expects 10, but functional test expects 9. Same inputs produce different expected outputs across test levels.",
  "recommendation": "Investigate which value is correct. Verify calculate_discount logic matches business requirements. Ensure functional test uses same calculation or explains difference.",
  "evidence": "tests/unit/test_discounts.py:45 expects 10, tests/functional/test_checkout.py:123 expects 9",
  "related_findings": ["unit-billing-003", "func-billing-007"],
  "metadata": {
    "violation_type": "contradiction"
  }
}
```

### Example 2: Push-Down Opportunity

**Functional test:** `tests/functional/test_validators.py`
```python
def test_email_validation():
    assert validate_email("user@example.com") == True
    assert validate_email("invalid") == False
    assert validate_email("") == False
```

**Analysis:** This test has no HTTP, no database, no external calls. It's testing a pure function. Should be unit test.

**Finding:**
```json
{
  "id": "pyramid-utils-001",
  "skill": "pyramid-check",
  "partition": "utils",
  "language": "python",
  "dimension": "pyramid_alignment",
  "severity": "medium",
  "effort": "quick",
  "category": "pyramid_violation",
  "file": "utils/validators.py",
  "test_file": "tests/functional/test_validators.py",
  "line_range": [34, 37],
  "title": "Email validation tested at functional level, should be unit",
  "description": "validate_email is a pure function with no side effects, but tested in functional test suite. This makes tests slower and harder to debug than necessary.",
  "recommendation": "Move test_email_validation to tests/unit/test_validators.py. Pure functions should be tested at unit level. Keep functional tests for integration scenarios.",
  "evidence": "Test has no HTTP/DB/external calls, only validates string input. See push-down-rules.md for pure function criteria.",
  "related_findings": [],
  "metadata": {
    "violation_type": "push_down",
    "reason": "pure_function"
  }
}
```

### Example 3: Missing Unit Tests (Inverted Pyramid)

**Functional test exists:** `tests/functional/test_billing.py`
```python
def test_create_invoice_end_to_end():
    response = client.post("/invoices", json={"customer_id": 1, "amount": 100})
    assert response.status_code == 201
    # ... more E2E assertions ...
```

**Unit tests:** None found for `billing/invoices.py`

**Finding:**
```json
{
  "id": "pyramid-billing-002",
  "skill": "pyramid-check",
  "partition": "billing",
  "language": "python",
  "dimension": "pyramid_alignment",
  "severity": "high",
  "effort": "significant",
  "category": "pyramid_violation",
  "file": "billing/invoices.py",
  "test_file": null,
  "line_range": null,
  "title": "Invoice creation has functional tests but no unit tests",
  "description": "create_invoice function has E2E tests but no unit tests for core logic. This creates inverted pyramid: slow E2E tests catching logic bugs that should be caught by fast unit tests.",
  "recommendation": "Add unit tests to tests/unit/test_invoices.py covering: (1) discount calculation logic, (2) tax computation, (3) input validation, (4) business rule enforcement. Keep E2E test for full workflow.",
  "evidence": "Found functional test at tests/functional/test_billing.py:34. No unit tests found in tests/unit/ for billing/invoices.py. Source has 5 public functions with complex logic.",
  "related_findings": ["func-billing-001"],
  "metadata": {
    "violation_type": "missing_level",
    "missing": "unit_tests"
  }
}
```

## Troubleshooting

### False Positives on Contradictions

**Problem:** Flagging valid differences between test levels as contradictions.

**Solution:**
- Exception at code level → HTTP error at API level is valid
- Internal representation → External format differences are expected
- Focus on same abstraction level (e.g., two unit tests contradicting)
- Check if "contradiction" is actually transformation/translation

### Determining Pure Functions

**Problem:** Unclear if function is pure enough to be unit tested.

**Solution:**
- Consult `references/push-down-rules.md`
- Pure = same inputs always produce same outputs, no side effects
- No database, no API calls, no file I/O, no global state mutation
- If function calls external service, needs integration test
- If function has complex logic before calling service, needs both

### Cross-Module Duplication

**Problem:** Duplication detected but tests are for different modules.

**Solution:**
- Same assertion in different contexts may be valid
- Check if modules share code (DRY violation in source)
- Flag only if truly redundant, not just similar
- Consider if tests verify contract vs implementation

### Generated Test Code

**Problem:** Generated tests appear duplicated across levels.

**Solution:**
- Skip test files with generation markers
- Note in findings that generated tests exist
- Focus on hand-written test duplication
