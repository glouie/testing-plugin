---
name: semantic-align
description: "Use when checking if test intent aligns with implementation — detects misleading test names, irrelevant assertions, dead assertions, implementation coupling, and cross-language semantic mismatches"
allowed-tools: Read, Grep, Glob, Bash
---

# Semantic Alignment Review

This skill performs cross-cutting semantic analysis to detect misalignment between test intent and actual implementation. It examines whether test names accurately describe what tests do, whether assertions are meaningful rather than trivially true, whether tests verify behavior rather than implementation details, and whether cross-language interfaces are correctly tested. The output identifies misleading tests that can mask bugs or create false confidence in test coverage.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read test-source-map.json, source files, and test files | Built-in Claude Code tool |
| Grep | Search for test patterns, assertions, and semantic indicators | Built-in Claude Code tool |
| Glob | Find test files and source files by pattern | Built-in Claude Code tool |
| Bash | Execute file counting and language-specific analysis | `which bash` |

## Workflow Overview

```
┌────────────────────────────────────────────────────────────────────────┐
│                    Semantic Alignment Review Process                   │
└────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │  Read test-source-map.json      │
                  │  Extract source-test pairs      │
                  └─────────────────────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │  For each test-source pair in   │
                  │  assigned partition             │
                  └─────────────────────────────────┘
                                   │
                ┌──────────────────┴──────────────────┐
                ▼                                     ▼
    ┌─────────────────────┐              ┌─────────────────────┐
    │  Read source file   │              │  Read test file     │
    │  Extract behavior   │              │  Extract test cases │
    └─────────────────────┘              └─────────────────────┘
                │                                     │
                └──────────────────┬──────────────────┘
                                   ▼
                  ┌─────────────────────────────────┐
                  │  Apply 5 Semantic Checks:       │
                  │  1. Test name vs behavior       │
                  │  2. Assertion relevance         │
                  │  3. Implementation coupling     │
                  │  4. Dead assertions             │
                  │  5. Cross-language alignment    │
                  └─────────────────────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │  Generate findings with:        │
                  │  - Misalignment type            │
                  │  - Severity (critical to low)   │
                  │  - Evidence of mismatch         │
                  │  - Corrective recommendations   │
                  └─────────────────────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │  Write findings to              │
                  │  .test-audit/findings/          │
                  │  semantic-{partition}.jsonl     │
                  └─────────────────────────────────┘
```

## When to Activate

- User requests semantic alignment analysis or test quality review
- Need to identify tests with misleading names that mask bugs
- Investigating test suite that has high coverage but low bug detection
- Checking if tests verify behavior rather than implementation details
- Analyzing cross-language codebases (Python client + Go API) for interface mismatches
- Finding tests with trivial assertions that always pass
- Part of comprehensive test audit to ensure test quality and reliability
- Pre-release review to identify tests that give false confidence

## Instructions

### 1. Read Test-Source Map

Read the test-source mapping to identify which tests cover which source files:

```bash
cat .test-audit/test-source-map.json
```

Extract your assigned partition from the mappings. For each source file with mapped test files:
- Source file path and language
- Associated test files and confidence levels
- Functions/methods already identified

Focus on high and medium confidence mappings where semantic analysis is most valuable.

### 2. Read Source and Test Files

For each source-test pair, read both files to perform semantic analysis:

```bash
# Read source file
cat src/auth/handlers.py

# Read corresponding test file
cat tests/unit/auth/test_handlers.py
```

Extract:
- **From source**: Function names, parameters, return types, behavior patterns, error paths
- **From tests**: Test function names, what they actually test, assertions made, mocking patterns

### 3. Apply Five Semantic Checks

#### Check 1: Test Name vs Actual Behavior

Verify that test names accurately describe what the test actually does.

**Detection patterns:**

Look for keyword mismatches between test name and test body:

```bash
# Extract test function names
grep -E "def test_|it\(|test\(|describe\(" test_file

# For each test, check if name keywords match actual behavior
# Example: test_user_login but test only checks status code 200
```

**Red flags:**
- Test name says "validates authentication" but test only checks `response.status_code == 200`
- Test name says "creates user account" but test only mocks database call without verification
- Test name says "sends email notification" but test never verifies email sending
- Test name says "handles invalid input" but test passes valid input
- Test name contains "integration" but test mocks all external dependencies

**Examples:**

```python
# BAD: Name says login, but only tests HTTP status
def test_user_login():
    response = client.post("/login", json={"user": "test"})
    assert response.status_code == 200  # Doesn't verify auth token, session, or actual login
```

```javascript
// BAD: Name says validates email, but doesn't test validation
it("validates email format", async () => {
    const user = await createUser({ email: "valid@example.com" });
    expect(user).toBeDefined();  // Doesn't test invalid email rejection
});
```

**Severity:**
- **critical**: Test name suggests security check (auth, permission) but test doesn't verify security
- **high**: Test name indicates core business logic but test only checks superficial outcomes
- **medium**: Test name is vague or partially accurate
- **low**: Test name is overly specific or includes implementation details

#### Check 2: Assertion Relevance

Identify assertions that are trivially true or don't verify meaningful behavior.

**Trivial assertion patterns:**

```bash
# Search for trivial assertions
grep -E "assert.*is not None|expect.*toBeDefined|assert.*True|assert 1 == 1" test_file
grep -E "expect.*toExist|assert.*exists|should.*be.*present" test_file
```

**Red flags:**
- `assert result is not None` when function always returns something
- `expect(response).toBeDefined()` without checking response content
- `assert True` or `assert 1 == 1` (dead code)
- Asserting on mocked return values: `mock.return_value = 5; assert func() == 5`
- Assertions in exception handlers that swallow failures:
  ```python
  try:
      risky_operation()
      assert True  # This always passes
  except:
      pass  # Failure is hidden
  ```

**Examples:**

```python
# BAD: Trivial assertion that always passes
def test_get_user():
    user = get_user(123)
    assert user is not None  # Function always returns User object or raises
    # Should check: assert user.id == 123, assert user.name, etc.
```

```go
// BAD: Testing mocked behavior, not real code
func TestProcessPayment(t *testing.T) {
    mockGateway := &MockPaymentGateway{
        ProcessFunc: func() bool { return true },
    }
    result := ProcessPayment(mockGateway)
    assert.True(t, result)  // Just testing the mock returns true
}
```

**Severity:**
- **critical**: Assertion that can never fail, masking bugs (especially in security/payment code)
- **high**: Assertions on existence without verifying correctness
- **medium**: Assertions that test mocks instead of actual logic
- **low**: Overly permissive assertions (checking type but not values)

#### Check 3: Implementation Coupling

Detect tests that verify internal implementation details rather than behavior.

**Coupling patterns:**

```bash
# Look for tests that assert on internal state
grep -E "private|internal|_.*\(|mock.*call_count|verify.*called_with" test_file

# Look for tests that verify call sequences
grep -E "call_args_list|getCall\(|spy\(|verify.*times\(|call_count" test_file
```

**Red flags:**
- Tests that assert on private method calls: `mock_private_method.assert_called_once()`
- Tests that verify exact call sequences when order doesn't matter
- Tests that mock everything except the function under test (testing orchestration, not logic)
- Tests that assert on internal class attributes: `assert obj._internal_cache == {...}`
- Tests that break when you refactor without changing behavior

**Examples:**

```python
# BAD: Tests internal implementation, not behavior
def test_process_order():
    mock_validate = Mock()
    mock_save = Mock()
    process_order(order, validate=mock_validate, save=mock_save)

    mock_validate.assert_called_once_with(order)  # Tests call sequence
    mock_save.assert_called_once()  # Tests implementation detail
    # Should test: Order is valid and saved, not HOW it's validated/saved
```

```java
// BAD: Tests private method behavior
@Test
public void testCalculateDiscount() {
    Order order = new Order();
    order.addItem(new Item(100));

    // Uses reflection to test private method
    Method method = Order.class.getDeclaredMethod("calculateDiscount");
    method.setAccessible(true);
    double discount = (double) method.invoke(order);

    assertEquals(10.0, discount);
    // Should test public behavior: order.getTotal() with discount applied
}
```

**Severity:**
- **high**: Tests on private methods or internal state that prevent refactoring
- **medium**: Tests verify exact call sequences that are implementation details
- **low**: Tests mock too much, making them fragile to changes

#### Check 4: Dead Assertions

Find assertions that can never fail or are in unreachable code.

**Dead assertion patterns:**

```bash
# Look for assertions after early returns
grep -A5 "return" test_file | grep "assert"

# Look for assertions on hardcoded values
grep -E "assert [0-9]+ == [0-9]+|expect\([0-9]+\).toBe\([0-9]+\)" test_file

# Look for exception swallowing
grep -B2 -A2 "except:|catch\(" test_file | grep "pass|continue|return"
```

**Red flags:**
- Assertions after `return` statements (unreachable)
- Assertions on hardcoded constants: `assert 1 + 1 == 2`
- Try-except blocks that pass without verification:
  ```python
  try:
      risky()
  except:
      pass  # Swallows all exceptions, including assertion failures
  ```
- Assertions in branches that are never executed
- Assertions disabled by configuration or comments

**Examples:**

```python
# BAD: Assertion after return (dead code)
def test_validate_input():
    result = validate("test")
    if result:
        return True
    assert result is not None  # Never executed
```

```typescript
// BAD: Exception swallowing hides failures
it("processes payment", async () => {
    try {
        await processPayment(invalidCard);
        expect(true).toBe(true);  // Always passes
    } catch (error) {
        // Exception is swallowed, test passes even on failure
    }
});
```

**Severity:**
- **critical**: Exception swallowing that masks real failures (especially in critical paths)
- **high**: Assertions in unreachable code that give false coverage
- **medium**: Assertions on hardcoded values that don't test anything
- **low**: Commented-out assertions or debug code

#### Check 5: Cross-Language Semantic Alignment

For multi-language codebases, verify that tests in one language correctly test interfaces exposed to another language.

**Detection:**

Identify cross-language boundaries from codebase-map.json:
- Python client library + Go/Java API server
- JavaScript frontend + Python/Ruby backend API
- FFI boundaries (Rust + C, Python + C++)
- RPC/gRPC service boundaries

**Analysis patterns:**

```bash
# Identify API contracts
grep -E "endpoint|route|@app\.|@RestController" server_code
grep -E "class.*Client|def.*request|fetch\(|axios" client_code

# Compare client tests to server implementation
# Example: Client test expects JSON field "user_id" but server returns "userId"
```

**Red flags:**
- Client tests assume API field names that don't match server schema
- Client tests don't handle error codes that server actually returns
- Type mismatches (client expects string, server returns integer)
- Client tests pass with mocked responses that differ from real API
- Missing tests for server features that client should support
- Client tests for endpoints that don't exist on server

**Examples:**

```python
# Python client test
def test_get_user():
    response = client.get_user(123)
    assert response["user_id"] == 123  # Tests for "user_id"
    assert response["email"] is not None
```

```go
// But Go server actually returns different field names
type UserResponse struct {
    UserID string `json:"userId"`  // Camel case, not snake case!
    Email  string `json:"email"`
}
```

**Finding:**
The Python client test expects `user_id` (snake_case) but Go API returns `userId` (camelCase). Test passes with mocked responses but would fail against real API.

**Severity:**
- **critical**: Type mismatches or missing fields that cause runtime errors in production
- **high**: Field name mismatches between client tests and server implementation
- **medium**: Error code mismatches (client doesn't test for errors server actually returns)
- **low**: Optional field mismatches or version skew

### 4. Handle Multi-Language Partitions

For codebases with multiple languages, semantic analysis must span languages:

**Strategy:**
1. Read language-specific patterns from codebase-map.json
2. For each cross-language interface, identify both sides
3. Compare client-side test expectations to server-side implementations
4. Generate cross-reference findings that link both files

**Example partition:**
- Partition "api-client" contains Python client code and tests
- Reference "api-server" partition for Go server implementation
- Findings note mismatches between Python client tests and Go API reality

### 5. Generate Findings

Create findings following the schema for each semantic misalignment:

```json
{
  "id": "semantic-{partition}-{sequence}",
  "skill": "semantic-align",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "semantic_alignment",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "misalignment|weakness",
  "file": "path/to/test_file",
  "test_file": "path/to/test_file",
  "line_range": [start, end] or null,
  "title": "One-line summary of misalignment",
  "description": "What the test name/assertion claims vs what it actually does",
  "recommendation": "How to fix the misalignment",
  "evidence": "The test name, the actual assertions, and why they don't match",
  "related_findings": [],
  "metadata": {
    "misalignment_type": "name_mismatch|trivial_assertion|dead_assertion|implementation_coupling|cross_language"
  }
}
```

**Severity Guidelines:**
- **critical**: Test masks a bug (assertion never fails, exception swallowed) in security/payment code
- **high**: Misleading test name on critical path (says "validates auth" but just checks 200 status)
- **medium**: Implementation coupling (test breaks on refactor), trivial assertions
- **low**: Minor name mismatches, style issues

**Effort Guidelines:**
- **quick** (< 1 hour): Fix test name, add meaningful assertion, fix cross-language field name
- **moderate** (1 hour - 1 day): Refactor test to verify behavior not implementation, add missing assertions
- **significant** (> 1 day): Rewrite test suite, fix cross-language contract mismatches

**Category:**
- **misalignment**: Test intent doesn't match implementation (name mismatch, wrong assertions)
- **weakness**: Test is technically correct but low quality (trivial assertions, coupling)

### 6. Write Output

Write all findings to partition-specific JSONL file:

```bash
cat > .test-audit/findings/semantic-{partition}.jsonl << 'EOF'
{"id":"semantic-auth-001","skill":"semantic-align","partition":"auth",...}
{"id":"semantic-auth-002","skill":"semantic-align","partition":"auth",...}
EOF
```

Each line must be valid JSON. Do not add commas between lines or wrap in array brackets.

### 7. Nested Parallelism for Large Partitions

For partitions with many test files, use subagent spawning:

**Rules:**
- **< 20 files**: Analyze directly in parent agent
- **20-100 files**: Split into modules of ~15 files each, spawn child agents
- **100+ files**: Children split further if needed, max depth 3 levels

**Partition strategy:**
```bash
# Count test files in partition
find tests/partition -type f -name "test_*.py" | wc -l

# If > 20, split by module
for module_dir in tests/partition/*/; do
  file_count=$(find "$module_dir" -type f | wc -l)
  echo "Module $(basename $module_dir): $file_count files"
done

# Spawn subagents for large modules
# Ensure unique finding IDs: semantic-{partition}-{module}-{seq}
```

## Examples

### Example 1: Misleading Test Name

**Test file:** `tests/auth/test_login.py`

```python
def test_user_login_validates_credentials():
    """Test that login validates user credentials."""
    response = client.post("/login", json={"username": "test", "password": "pass"})
    assert response.status_code == 200
```

**Analysis:**
- Test name says "validates credentials"
- Test only checks HTTP 200, doesn't verify:
  - Invalid credentials are rejected
  - Auth token is returned
  - Session is created
  - User can access protected resources with token

**Finding:**
```json
{
  "id": "semantic-auth-001",
  "skill": "semantic-align",
  "partition": "auth",
  "language": "python",
  "dimension": "semantic_alignment",
  "severity": "high",
  "effort": "moderate",
  "category": "misalignment",
  "file": "tests/auth/test_login.py",
  "test_file": "tests/auth/test_login.py",
  "line_range": [12, 15],
  "title": "test_user_login_validates_credentials only checks status code",
  "description": "Test name claims to validate credentials, but test only asserts response.status_code == 200. Test doesn't verify: (1) invalid credentials are rejected, (2) auth token is returned, (3) session is created. Test would pass even if authentication was completely broken as long as endpoint returns 200.",
  "recommendation": "Rename test to test_login_endpoint_returns_200() for accuracy, or expand test to actually validate credentials: (1) add test case with invalid password expecting 401, (2) verify response contains auth token, (3) verify token can access protected resource. Current test gives false confidence about authentication security.",
  "evidence": "Test function name at line 12 contains 'validates_credentials' but body only has 'assert response.status_code == 200' at line 15. No assertions on response body, token, or subsequent authenticated requests. Grep found no negative test cases in file.",
  "related_findings": [],
  "metadata": {
    "misalignment_type": "name_mismatch",
    "claimed_behavior": "validates_credentials",
    "actual_behavior": "checks_http_status"
  }
}
```

### Example 2: Trivial Assertion

**Test file:** `tests/users/test_create.py`

```python
def test_create_user_success():
    user = create_user("john@example.com", "password123")
    assert user is not None
```

**Source file:** `src/users/service.py`

```python
def create_user(email, password):
    """Create user. Always returns User object or raises exception."""
    if not email:
        raise ValueError("Email required")
    return User(email=email, password_hash=hash_password(password))
```

**Analysis:**
- Function either returns User object or raises ValueError
- Assertion `assert user is not None` can never fail
- If function succeeds, user is always a User object (truthy)
- If function fails, exception is raised before assertion

**Finding:**
```json
{
  "id": "semantic-users-001",
  "skill": "semantic-align",
  "partition": "users",
  "language": "python",
  "dimension": "semantic_alignment",
  "severity": "critical",
  "effort": "quick",
  "category": "weakness",
  "file": "tests/users/test_create.py",
  "test_file": "tests/users/test_create.py",
  "line_range": [8, 10],
  "title": "create_user test has assertion that can never fail",
  "description": "Test asserts 'user is not None' but create_user() function always returns User object or raises ValueError exception. Assertion can never fail because: (1) if function succeeds, returns User object (always truthy), (2) if function fails, raises exception before assertion. This assertion provides zero verification and masks lack of real validation.",
  "recommendation": "Replace trivial assertion with meaningful checks: assert user.email == 'john@example.com', assert user.password_hash is not None, assert User.objects.filter(email='john@example.com').exists(). Add negative test cases: test_create_user_invalid_email() expecting ValueError.",
  "evidence": "Source code at src/users/service.py:45-49 shows function signature returns User and raises ValueError on invalid input. No code path returns None. Assertion at tests/users/test_create.py:10 is 'assert user is not None' which is always true if no exception raised.",
  "related_findings": ["semantic-users-002"],
  "metadata": {
    "misalignment_type": "trivial_assertion",
    "assertion": "is not None",
    "why_trivial": "function_never_returns_none"
  }
}
```

### Example 3: Cross-Language Field Mismatch

**Python client test:** `tests/client/test_api.py`

```python
def test_get_order_details():
    response = api_client.get_order(order_id=123)
    assert response["order_id"] == 123
    assert response["total_price"] > 0
    assert response["created_at"] is not None
```

**Go server implementation:** `internal/api/handlers.go`

```go
type OrderResponse struct {
    OrderID   int64   `json:"orderId"`   // camelCase!
    TotalPrice float64 `json:"totalPrice"`  // camelCase!
    CreatedAt string  `json:"createdAt"`   // camelCase!
}
```

**Analysis:**
- Python test expects snake_case: `order_id`, `total_price`, `created_at`
- Go server returns camelCase: `orderId`, `totalPrice`, `createdAt`
- Test passes with mocked responses but fails against real API
- This is a production-breaking bug masked by test mocking

**Finding:**
```json
{
  "id": "semantic-client-001",
  "skill": "semantic-align",
  "partition": "api-client",
  "language": "python",
  "dimension": "semantic_alignment",
  "severity": "critical",
  "effort": "moderate",
  "category": "misalignment",
  "file": "tests/client/test_api.py",
  "test_file": "tests/client/test_api.py",
  "line_range": [15, 18],
  "title": "Client test expects snake_case but Go API returns camelCase",
  "description": "Python client test expects JSON fields in snake_case (order_id, total_price, created_at) but Go server at internal/api/handlers.go:23-27 returns camelCase (orderId, totalPrice, createdAt). Test passes because it uses mocked responses, but real API calls would fail with KeyError. This is a production-breaking bug that tests don't catch.",
  "recommendation": "Fix field name mismatch: (1) Update Python client to expect camelCase fields, or (2) configure Go server to return snake_case via JSON tag overrides, or (3) add transformation layer in client. Add integration test that runs against real Go server instance (not mocked) to catch these mismatches. Run test against staging API to verify contract alignment.",
  "evidence": "Python test at tests/client/test_api.py:16-18 accesses response['order_id'], response['total_price'], response['created_at']. Go server struct at internal/api/handlers.go:23-27 has json tags 'orderId', 'totalPrice', 'createdAt'. Manual curl test confirms API returns camelCase. Test suite uses mocked responses that match Python expectations, masking the mismatch.",
  "related_findings": ["semantic-client-002", "semantic-client-003"],
  "metadata": {
    "misalignment_type": "cross_language",
    "client_language": "python",
    "server_language": "go",
    "field_mismatches": {
      "order_id": "orderId",
      "total_price": "totalPrice",
      "created_at": "createdAt"
    }
  }
}
```

## Troubleshooting

### Test Framework Detection Issues

**Problem:** Skill doesn't recognize test patterns from custom or less common frameworks.

**Solution:**
- Expand test name patterns to include project-specific conventions
- Check test framework documentation for assertion patterns
- Use `grep -r "assert|expect|should"` to find custom assertion helpers
- Document custom patterns in partition metadata

### False Positives on Intentional Test Names

**Problem:** Skill flags intentionally generic test names as misleading.

**Solution:**
- Check for documentation/comments explaining test purpose
- Lower severity if test is clearly labeled as smoke test or sanity check
- Use context from surrounding tests to determine if name is appropriate
- Note in finding metadata if name might be intentional

### Mocking vs Real Implementation

**Problem:** Hard to determine if mocking is appropriate or over-mocking.

**Solution:**
- Unit tests should mock external dependencies (DB, HTTP, file I/O)
- Unit tests should NOT mock business logic in same module
- Integration tests should minimize mocking
- Flag as implementation coupling if test mocks everything except function under test
- Check test file location: `tests/unit/` should have more mocking than `tests/integration/`

### Cross-Language Analysis Complexity

**Problem:** Multi-language codebases are complex to analyze for semantic alignment.

**Solution:**
- Focus on well-defined boundaries: REST APIs, gRPC, FFI interfaces
- Use API documentation or OpenAPI specs as source of truth if available
- Look for integration test suites that span languages
- Flag mismatches with high severity since they cause runtime failures
- Recommend contract testing (Pact, Spring Cloud Contract) in findings

### Generated Test Code

**Problem:** Auto-generated tests (from specs, from code) may have generic names.

**Solution:**
- Identify generated tests by file headers, naming patterns, directory structure
- Lower severity for generated tests (they're procedural, not manually written)
- Check if generated tests are kept in sync with specifications
- Note in metadata that tests are generated and may need manual enhancement

### Nested Test Suites

**Problem:** Tests organized in nested describe/context blocks, hard to extract full test names.

**Solution:**
- Concatenate nested block names to get full test description
- Use indentation or AST parsing to build complete test paths
- Examples: "UserController > login > with valid credentials > returns token"
- Compare full concatenated name to test assertions for semantic alignment
