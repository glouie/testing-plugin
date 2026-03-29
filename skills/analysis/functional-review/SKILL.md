---
name: functional-review
description: "Use when reviewing functional and end-to-end test coverage — checks user workflows, happy paths, error scenarios, cross-feature interactions, and data flow"
allowed-tools: Read, Grep, Glob, Bash
---

# Functional Review

This skill analyzes functional and end-to-end (E2E) test coverage for a codebase. It evaluates whether user workflows,
happy paths, error scenarios, cross-feature interactions, and full-stack data flows are properly tested. The skill
identifies gaps in user journey coverage, missing error flow tests, and incomplete data flow verification. Findings are
written to partition-specific JSONL files for aggregation into the final scorecard.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read test-source-map.json, codebase-map.json, and test files | Built-in Claude Code tool |
| Grep | Search for E2E test patterns, user workflow tests, and assertions | Built-in Claude Code tool |
| Glob | Find functional test files and E2E test directories | Built-in Claude Code tool |
| Bash | Execute file counting and run language-specific test framework commands | `which bash` |

## Workflow Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        Functional Review Process                         │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                   ┌─────────────────────────────────┐
                   │  Read context from:             │
                   │  - test-source-map.json         │
                   │  - codebase-map.json            │
                   └─────────────────────────────────┘
                                    │
                                    ▼
                   ┌─────────────────────────────────┐
                   │  Identify functional tests:     │
                   │  - E2E test directories         │
                   │  - Integration test suites      │
                   │  - Functional test patterns     │
                   └─────────────────────────────────┘
                                    │
                ┌───────────────────┴────────────────────┐
                ▼                                        ▼
    ┌────────────────────────┐              ┌────────────────────────┐
    │  Analyze user journeys │              │  Analyze data flows    │
    │  - Login->Action->Out  │              │  - UI to DB            │
    │  - Multi-step flows    │              │  - API round-trips     │
    └────────────────────────┘              └────────────────────────┘
                │                                        │
                └───────────────────┬────────────────────┘
                                    ▼
                   ┌─────────────────────────────────┐
                   │  Check coverage:                │
                   │  - Happy paths per feature      │
                   │  - Error scenarios              │
                   │  - Cross-feature interactions   │
                   │  - Intermediate state checks    │
                   └─────────────────────────────────┘
                                    │
                                    ▼
                   ┌─────────────────────────────────┐
                   │  Generate findings with:        │
                   │  - Missing workflows            │
                   │  - Incomplete error testing     │
                   │  - Weak data flow verification  │
                   │  - Cross-feature gaps           │
                   └─────────────────────────────────┘
                                    │
                                    ▼
                   ┌─────────────────────────────────┐
                   │  Write findings to:             │
                   │  .test-audit/findings/          │
                   │    func-{partition}.jsonl       │
                   └─────────────────────────────────┘
```

## When to Activate

- User requests functional test coverage analysis or E2E test review
- Need to evaluate whether user workflows are adequately tested
- Investigating test coverage for complete user journeys (login to logout)
- Checking if happy paths and error scenarios are tested for each feature
- Analyzing cross-feature interaction test coverage
- Verifying full-stack data flow testing (UI to database, API round-trips)
- Part of a comprehensive test audit after test-source mapping is complete

## Behavior

### 1. Read Context Data

Read the test audit context files to understand the codebase structure:

```bash
cat .test-audit/test-source-map.json
cat .test-audit/codebase-map.json
```

Extract:
- Partition boundaries and languages
- Test directories and frameworks
- Functional/E2E test locations
- Architecture pattern (monolith, microservices, etc.)
- Web frameworks and API patterns

### 2. Identify Functional Tests

Use Glob and Grep to find functional and E2E test files:

**E2E test directories:**
- `tests/e2e/`, `tests/functional/`, `e2e/`, `integration/`
- `cypress/`, `playwright/`, `tests/acceptance/`
- `__tests__/e2e/`, `spec/features/`, `features/`

**E2E test patterns:**
- Playwright: `*.spec.ts` in `tests/` with `import { test, expect } from '@playwright/test'`
- Cypress: `*.cy.js`, `*.cy.ts` in `cypress/e2e/` with `cy.visit(`, `cy.get(`
- Selenium: `*Test.java` with WebDriver patterns
- Capybara: `*_spec.rb` in `spec/features/` with `visit`, `fill_in`, `click_button`
- Request/API testing: Supertest, httpx, RestAssured patterns

```bash
# Find E2E test files
find tests -type d -name "e2e" -o -name "functional" -o -name "acceptance"
glob "tests/**/*.spec.ts"
grep -l "cy.visit\|cy.get" "cypress/**/*.js"

# Find API integration tests
grep -l "supertest\|request(" "tests/**/*.js"
grep -l "from httpx import\|httpx.AsyncClient" "tests/**/*.py"
```

### 3. Analyze User Workflow Coverage

Evaluate whether complete user journeys are tested:

**User Journey Patterns:**
- **Login → Action → Logout**: Authentication through to cleanup
- **Multi-step workflows**: Create account → Verify email → Complete profile → Use feature
- **Transaction flows**: Add to cart → Checkout → Payment → Confirmation → Receipt
- **CRUD workflows**: Create resource → Read details → Update → Delete → Verify deletion

**Detection:**
```bash
# Look for workflow test descriptions
grep -E "describe|context|scenario|feature" tests/e2e/*.{js,ts,rb,py}

# Example patterns:
# describe("User checkout flow", ...)
# scenario "User completes purchase" do
# test("end-to-end order processing", ...)
```

**Critical workflow coverage:**
- Every major feature has at least one complete user journey test
- Authentication flows are tested end-to-end
- Primary business workflows have happy path tests
- Multi-page flows verify state persistence between steps

**Severity:**
- **critical**: Major user workflow (checkout, signup, core feature) has zero E2E tests
- **high**: Workflow has E2E test but stops after initial action (doesn't test full journey)
- **medium**: Workflow tested but skips important intermediate steps

### 4. Check Happy Path Coverage

Verify that each feature has at least one successful execution test:

**Happy path indicators:**
- Test creates resource successfully and verifies it exists
- Test performs action and checks expected outcome
- Test flows through entire feature without errors
- Assertions verify success states, not just absence of errors

**Missing happy path detection:**
```bash
# Find features in source code
grep -E "class.*Controller|def.*handler|@app.route|@RequestMapping" src/**/*

# Check if corresponding E2E tests exist
grep -l "feature_name" tests/e2e/**/*

# Verify success assertions
grep -E "expect.*toBe|assert.*==|should.*eq|expect.*status.*200" tests/e2e/**/*
```

**Severity:**
- **high**: Feature has E2E tests but none verify successful completion
- **medium**: Feature has one happy path but it's incomplete (doesn't verify all outcomes)
- **low**: Happy path exists but doesn't check all success indicators

### 5. Verify Error Scenario Testing

Check whether error conditions are tested at the user/workflow level:

**Error scenarios to check:**
- Invalid input validation (form errors, API 4xx responses)
- Authentication failures (wrong password, expired token, unauthorized access)
- Business rule violations (insufficient balance, duplicate email, quota exceeded)
- External service failures (payment gateway down, email service timeout)
- State conflicts (resource already deleted, race conditions)

**Detection patterns:**
```bash
# Look for error scenario tests
grep -E "error|invalid|fail|unauthorized|forbidden|conflict" tests/e2e/**/*.{js,ts,py,rb}

# Check for negative test assertions
grep -E "expect.*toThrow|assert.*raises|should.*raise|expect.*4[0-9]{2}|expect.*5[0-9]{2}" tests/e2e/**/*

# Look for error message validation
grep -E "error.*message|toContain.*error|expect.*text.*error" tests/e2e/**/*
```

**Severity:**
- **critical**: No error scenario tests exist for critical workflows (authentication, payment)
- **high**: Feature has happy path test but zero error scenario tests
- **medium**: Some error scenarios tested but major ones missing (e.g., no unauthorized access test)
- **low**: Error scenarios tested but error messages not validated

### 6. Evaluate Cross-Feature Interactions

Identify whether tests verify how features affect each other:

**Cross-feature patterns:**
- User creates resource in feature A, then accesses it from feature B
- Action in feature A triggers notification/update in feature B
- Deleting resource in feature A removes dependencies in feature B
- Permission changes in feature A affect access in feature B

**Detection:**
```bash
# Look for tests that span multiple features/modules
grep -E "and then|after.*should|create.*then.*access" tests/e2e/**/*

# Check for multi-service/multi-module tests
grep -l "import.*service.*import.*another_service" tests/integration/**/*
```

**Severity:**
- **high**: Features with clear dependencies have no cross-feature interaction tests
- **medium**: Cross-feature test exists but doesn't verify state propagation
- **low**: Interaction tested but only in one direction (A→B but not B→A)

### 7. Verify Full-Stack Data Flow

Check whether tests verify data flows through the entire stack:

**Data flow patterns:**
- **UI to Database**: User enters data in form → Verify data stored in database
- **API round-trip**: POST data via API → GET same data via API → Verify match
- **Background processing**: User triggers action → Job enqueued → Job processes → Result visible
- **Cache consistency**: Create/update via API → Verify cache updated → Read from cache

**Detection:**
```bash
# Look for database verification in E2E tests
grep -E "database|db\.|query|SELECT|INSERT" tests/e2e/**/*

# Check for API + DB verification
grep -E "post.*get|create.*fetch|assert.*database" tests/integration/**/*

# Look for intermediate state checks
grep -E "pending|processing|in_progress|status.*check" tests/e2e/**/*
```

**Severity:**
- **critical**: No tests verify data persistence (tests only check UI state, not database)
- **high**: Tests verify final state but skip intermediate steps (no pending→processing→complete)
- **medium**: Data flow tested but doesn't verify cache consistency or async job completion
- **low**: Tests check final state without verifying intermediate data transformations

### 8. Apply Nested Parallelism Rules

For large partitions, use subagent spawning with depth limits:

**Rules:**
- **< 20 files**: Process directly in parent agent
- **20-100 files**: Split into logical modules (by feature, by service)
- **100+ files**: Spawn children agents, each may further split if needed
- **Max depth**: 3 levels of subagents

**Partition strategy:**
```bash
# Count functional test files per module
find tests/e2e -type f -name "*.spec.ts" | wc -l

# If > 100 files, split by feature directory
for feature_dir in tests/e2e/*/; do
  file_count=$(find "$feature_dir" -type f | wc -l)
  if [ $file_count -gt 20 ]; then
    # Spawn subagent for this feature
    echo "Spawning agent for $feature_dir with $file_count files"
  fi
done
```

### 9. Generate Findings

Create findings following the standard schema for each issue identified:

**Finding structure:**
```json
{
  "id": "func-auth-001",
  "skill": "functional-review",
  "partition": "auth",
  "language": "typescript",
  "dimension": "functional_coverage",
  "severity": "critical",
  "effort": "moderate",
  "category": "gap",
  "file": "src/auth/handlers.ts",
  "test_file": null,
  "line_range": null,
  "title": "Login workflow has no E2E tests",
  "description": "The authentication system (login, token refresh, logout) has no end-to-end tests. Users can log in via the /login endpoint and receive tokens, but no test verifies the complete flow including token usage and session management.",
  "recommendation": "Add E2E tests covering: (1) successful login with valid credentials, (2) using auth token to access protected resources, (3) token refresh workflow, (4) logout and token invalidation. Use Playwright to test the full browser-based flow.",
  "evidence": "Found 3 auth handlers in src/auth/handlers.ts:45-120. Searched tests/e2e/ and found no tests matching 'login|auth|session'. Integration tests exist but only test API endpoints in isolation.",
  "related_findings": [],
  "metadata": {
    "framework": "express",
    "test_framework": "playwright",
    "missing_workflows": ["login_to_protected_resource", "token_refresh", "logout"]
  }
}
```

**Write findings to partition-specific JSONL:**
```bash
# One finding per line
echo '{"id":"func-auth-001",...}' >> .test-audit/findings/func-auth.jsonl
echo '{"id":"func-auth-002",...}' >> .test-audit/findings/func-auth.jsonl
```

### 10. Output Format

Findings must be written to `.test-audit/findings/func-{partition}.jsonl`:
- One JSON object per line (JSONL format)
- Each finding includes all required schema fields
- IDs follow pattern: `func-{partition}-{sequence}`
- File created even if no findings (empty file)

## Examples

### Example 1: Missing E2E Tests for Checkout Flow

**Scenario:** E-commerce application with checkout feature but no E2E tests.

**Source files:**
- `src/cart/checkout.py` (handles checkout logic)
- `src/payment/processor.py` (processes payments)
- `src/orders/orders.py` (creates orders)

**Test analysis:**
```bash
# Search for checkout E2E tests
grep -r "checkout" tests/e2e/
# No results

# Check for integration tests
grep -r "checkout" tests/integration/
# Found: tests/integration/test_checkout_api.py (only tests API endpoint)
```

**Finding:**
```json
{
  "id": "func-cart-001",
  "skill": "functional-review",
  "partition": "cart",
  "language": "python",
  "dimension": "functional_coverage",
  "severity": "critical",
  "effort": "significant",
  "category": "gap",
  "file": "src/cart/checkout.py",
  "test_file": null,
  "line_range": null,
  "title": "Checkout workflow has no E2E tests",
  "description": "The checkout flow (add items to cart → enter shipping info → enter payment → confirm order → receive confirmation) has zero end-to-end tests. Integration tests verify the API endpoint works, but no test validates the complete user journey through the UI.",
  "recommendation": "Add E2E test using Playwright or Selenium that: (1) adds items to cart, (2) proceeds to checkout, (3) fills shipping form, (4) enters payment details, (5) confirms order, (6) verifies order appears in user's order history. Test should verify database state after completion.",
  "evidence": "Found checkout handler at src/cart/checkout.py. Searched tests/e2e/ directory and found 0 files matching 'checkout|cart|order'. Integration test exists at tests/integration/test_checkout_api.py but only tests POST /checkout endpoint, doesn't verify full workflow or UI.",
  "related_findings": [],
  "metadata": {
    "framework": "flask",
    "test_framework": "pytest",
    "missing_workflows": ["add_to_cart_checkout_confirm"]
  }
}
```

### Example 2: Happy Path Exists But No Error Testing

**Scenario:** User registration feature with happy path test but no error scenario tests.

**Test file:** `tests/e2e/test_registration.spec.ts`
```typescript
test("user can register successfully", async ({ page }) => {
  await page.goto("/register");
  await page.fill("#email", "test@example.com");
  await page.fill("#password", "StrongPass123!");
  await page.click("button[type=submit]");
  await expect(page).toHaveURL("/dashboard");
});
```

**Finding:**
```json
{
  "id": "func-auth-002",
  "skill": "functional-review",
  "partition": "auth",
  "language": "typescript",
  "dimension": "functional_coverage",
  "severity": "high",
  "effort": "moderate",
  "category": "gap",
  "file": "src/auth/registration.ts",
  "test_file": "tests/e2e/test_registration.spec.ts",
  "line_range": null,
  "title": "Registration has no error scenario tests",
  "description": "The user registration feature has an E2E test for successful registration but zero tests for error scenarios. Missing tests for: (1) duplicate email address, (2) weak password validation, (3) invalid email format, (4) required fields validation.",
  "recommendation": "Add E2E tests for error scenarios: (1) test registering with existing email shows 'Email already in use' error, (2) test weak password rejected with validation message, (3) test invalid email format rejected, (4) test submitting empty form shows field-level errors. Each test should verify error message is displayed to user.",
  "evidence": "Found happy path test in tests/e2e/test_registration.spec.ts. Searched same file for error keywords (error|invalid|fail|duplicate) and found 0 matches. Source code at src/auth/registration.ts:23-45 has validation logic for weak passwords and duplicate emails, but no E2E tests verify these work from user perspective.",
  "related_findings": [],
  "metadata": {
    "framework": "express",
    "test_framework": "playwright",
    "missing_error_scenarios": ["duplicate_email", "weak_password", "invalid_email", "required_fields"]
  }
}
```

### Example 3: Incomplete Data Flow Verification

**Scenario:** API test creates user but doesn't verify database persistence.

**Test file:** `tests/integration/test_users.py`
```python
def test_create_user():
    response = client.post("/users", json={"name": "John", "email": "john@example.com"})
    assert response.status_code == 201
    assert response.json()["name"] == "John"
    # Test ends here - doesn't verify database
```

**Finding:**
```json
{
  "id": "func-users-003",
  "skill": "functional-review",
  "partition": "users",
  "language": "python",
  "dimension": "functional_coverage",
  "severity": "high",
  "effort": "quick",
  "category": "weakness",
  "file": "src/users/handlers.py",
  "test_file": "tests/integration/test_users.py",
  "line_range": [12, 15],
  "title": "User creation test doesn't verify database persistence",
  "description": "The test_create_user() integration test verifies the API response when creating a user but doesn't verify the user was actually persisted to the database. Test only checks HTTP 201 status and response JSON, then ends. No verification that data can be retrieved later or that database state is correct.",
  "recommendation": "Add database verification: (1) after POST, query database directly to verify user exists with correct data, (2) add GET request to fetch the user and verify fields match, (3) consider testing that user can be updated and deleted (full CRUD). This ensures data flows through entire stack, not just the API layer.",
  "evidence": "Test at tests/integration/test_users.py:12-15 creates user via POST /users and asserts response. No database query follows. No GET request to verify persistence. Source at src/users/handlers.py:34-56 saves to database, but test doesn't verify this step succeeded.",
  "related_findings": [],
  "metadata": {
    "framework": "flask",
    "test_framework": "pytest",
    "missing_verifications": ["database_persistence", "api_retrieval"]
  }
}
```

## Troubleshooting

### E2E Tests Not Recognized

**Issue:** E2E tests exist but aren't identified by the skill.

**Solution:** Check for non-standard test directory names. Expand search patterns to include project-specific directories:
```bash
# Look for custom E2E directories
find tests -type d | grep -i "functional\|e2e\|acceptance\|feature\|scenario"

# Search for E2E framework imports across all test files
grep -r "playwright\|cypress\|selenium\|capybara" tests/
```

Document custom patterns in the partition-specific findings metadata.

### Tests Only Check Final State

**Issue:** E2E tests exist but only verify final outcome, skip intermediate steps.

**Solution:** Flag as weakness with medium severity. Recommendation should suggest adding intermediate state checks:
- Verify async jobs are enqueued (not just completed)
- Check database state after each workflow step
- Verify UI state updates (loading → processing → complete)

### API Tests Misclassified as Functional

**Issue:** Integration tests that only test API endpoints are counted as functional tests.

**Solution:** Apply stricter criteria for functional tests:
- Must test multi-step workflows (not single endpoint)
- Must verify data flow through multiple layers
- Must include user-facing aspects (UI, error messages, complete journeys)

API-only tests should be reviewed by integration-review skill, not functional-review.

### Monorepo with Mixed Test Types

**Issue:** Monorepo has E2E tests at root level testing multiple services, hard to partition.

**Solution:**
- Assign cross-service E2E tests to a special "e2e-shared" partition
- Include references to all services covered in metadata
- When analyzing service-specific partitions, note that shared E2E tests exist
- Prevent double-counting by marking findings with shared test coverage

### Generated UI Tests

**Issue:** UI tests are generated from specifications (Gherkin, Cucumber) and stored separately from test code.

**Solution:**
- Search for feature files: `*.feature`, `*.gherkin`, `scenarios/*.txt`
- Parse feature files to extract scenario descriptions
- Map scenarios to source code using semantic analysis
- Note in metadata that tests are spec-driven

### No Database Access in Tests

**Issue:** Tests run against in-memory database or mocked data layer, can't verify real persistence.

**Solution:**
- Lower severity if project uses in-memory test database consistently
- Flag as medium severity if production uses different database
- Recommendation should note testing against production-like database is best practice
- Check if integration tests verify ORM/query logic separately
