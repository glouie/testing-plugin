# Functional Test Patterns Reference

This document provides detection patterns for identifying functional and end-to-end tests, user workflow coverage,
error scenario testing, and data flow verification patterns across different languages and frameworks.

## Browser E2E Test Patterns

| Framework | File Patterns | Import Signatures | Test Patterns |
|-----------|--------------|-------------------|---------------|
| Playwright | `*.spec.ts`, `*.spec.js` in `tests/`, `e2e/` | `import { test, expect } from '@playwright/test'` | `test('...', async ({ page }) => { await page.goto(...); })` |
| Cypress | `*.cy.js`, `*.cy.ts` in `cypress/e2e/`, `cypress/integration/` | `/// <reference types="cypress" />` | `cy.visit(...); cy.get(...); cy.should(...)` |
| Selenium (Java) | `*Test.java` in `src/test/` with WebDriver | `import org.openqa.selenium.WebDriver;` | `driver.get(...); driver.findElement(...).click();` |
| Selenium (Python) | `test_*.py` with selenium imports | `from selenium import webdriver` | `driver.get(...); driver.find_element(...).click()` |
| Puppeteer | `*.test.js`, `*.spec.js` with puppeteer | `const puppeteer = require('puppeteer')` | `await page.goto(...); await page.click(...);` |
| WebDriverIO | `*.e2e.js`, `*.e2e.ts` | `import { browser } from '@wdio/globals'` | `await browser.url(...); await $('...').click();` |
| TestCafe | `*.testcafe.js` | `import { Selector } from 'testcafe'` | `test('...', async t => { await t.click(...); })` |
| Capybara (Ruby) | `*_spec.rb` in `spec/features/` | `require 'capybara/rspec'` | `visit '/path'; fill_in 'field', with: 'value'; click_button 'Submit'` |

## API E2E Test Patterns

| Framework | Language | Import Signatures | Test Patterns |
|-----------|----------|-------------------|---------------|
| Supertest | JavaScript/TypeScript | `import request from 'supertest'` or `const request = require('supertest')` | `request(app).post('/api').send({...}).expect(200)` |
| RestAssured | Java | `import static io.restassured.RestAssured.*` | `given().body(...).when().post(...).then().statusCode(200)` |
| httpx | Python (async) | `import httpx` or `from httpx import AsyncClient` | `async with httpx.AsyncClient() as client: response = await client.post(...)` |
| requests | Python | `import requests` | `response = requests.post(...); assert response.status_code == 200` |
| fetch/axios | JavaScript/TypeScript | `import axios from 'axios'` or `fetch(...)` | `const response = await axios.post(...); expect(response.status).toBe(200)` |
| http.client | Python (stdlib) | `from http.client import HTTPConnection` | `conn.request('POST', ...); response = conn.getresponse()` |
| Go net/http | Go | `import "net/http"` | `resp, err := http.Post(...); if resp.StatusCode != 200 { ... }` |

## CLI/Console E2E Patterns

| Framework | Language | Import Signatures | Test Patterns |
|-----------|----------|-------------------|---------------|
| click.testing | Python | `from click.testing import CliRunner` | `runner = CliRunner(); result = runner.invoke(cli, ['command'])` |
| subprocess | Python | `import subprocess` | `result = subprocess.run(['command'], capture_output=True)` |
| cobra test | Go | `import "github.com/spf13/cobra"` | Testing cobra commands via Execute() |
| exec.Cmd | Go | `import "os/exec"` | `cmd := exec.Command('command'); output, err := cmd.CombinedOutput()` |
| child_process | Node.js | `const { spawn, execFile } = require('child_process')` | `execFile('command', ['arg'], (err, stdout) => { ... })` |

## Mobile E2E Patterns

| Framework | Platform | File Patterns | Test Patterns |
|-----------|----------|--------------|---------------|
| Detox | React Native | `*.e2e.js` in `e2e/` | `await device.launchApp(); await element(by.id('...')).tap();` |
| Espresso | Android | `*Test.java` in `androidTest/` | `onView(withId(R.id.button)).perform(click())` |
| XCTest | iOS | `*Tests.swift` in `Tests/` | `app.buttons["Login"].tap(); XCTAssertTrue(...)` |
| Appium | Cross-platform | Language-specific patterns | `driver.findElement(By.id("...")).click()` |

## User Workflow Detection Patterns

### Complete Journey Keywords

Search for test names/descriptions containing these patterns:

```regex
# Full workflow indicators
(end.to.end|e2e|user.journey|complete.flow|full.workflow)

# Multi-step flow patterns
(login.*then.*|after.*create.*|from.*to.*|through.*)

# User story patterns
(as.a.user|user.can|user.should|scenario|feature:)

# BDD patterns (Gherkin)
(Given.*When.*Then|Scenario:|Feature:)
```

**Example search:**
```bash
grep -rE "end.to.end|user.journey|login.*logout|create.*delete.*verify" tests/e2e/
```

### Workflow Step Indicators

Patterns that suggest multi-step workflows:

```regex
# Sequential steps
(first.*then.*finally|step.1|step.2|next)

# State transitions
(pending.*processing.*complete|draft.*published|active.*archived)

# Before/after patterns
(setup.*action.*cleanup|before.*after|pre.*post)
```

## Happy Path Detection Patterns

### Success Assertion Keywords

```regex
# Success status codes
(expect.*200|expect.*201|expect.*2[0-9]{2}|status.*ok|statusCode.*2)

# Success states
(success|successful|completed|passed|ok|valid|approved)

# Positive assertions
(expect.*toBe.*true|assert.*==.*true|should.*succeed)

# Success messages
(message.*success|text.*successfully|contains.*completed)
```

### Missing Happy Path Indicators

Signs that tests don't verify successful outcomes:

- Tests only check for absence of errors (`expect(error).toBeNull()`) without checking success state
- Tests end after triggering action without verifying result
- No assertions on response data, only status codes
- No database verification after mutation operations

**Detection:**
```bash
# Find tests with action but no verification
grep -E "post\(|put\(|delete\(" tests/ | grep -v "expect\|assert\|should"

# Find tests with only error checks
grep -E "expect.*not.*toThrow|assertIsNone.*error" tests/ | grep -v "expect.*toBe\|assert.*=="
```

## Error Scenario Detection Patterns

### Error Test Keywords

```regex
# Error scenario names
(error|invalid|fail|failure|wrong|incorrect|bad)

# Negative cases
(unauthorized|forbidden|not.found|conflict|timeout)

# Validation patterns
(validation|validate|reject|deny|disallow)

# Exception patterns
(throw|raise|exception|panic)
```

### Specific Error Scenarios

| Scenario | Detection Pattern | Framework Examples |
|----------|-------------------|-------------------|
| Authentication failure | `401|unauthorized|invalid.credentials|wrong.password` | `expect(response.status).toBe(401)` |
| Authorization failure | `403|forbidden|access.denied|permission.denied` | `cy.get('.error').should('contain', 'Forbidden')` |
| Validation errors | `400|bad.request|invalid.*input|validation.*error` | `assert response.json()['errors'] is not None` |
| Not found | `404|not.found|does.not.exist` | `expect(page.locator('.error')).toContainText('Not Found')` |
| Conflict/duplicate | `409|conflict|already.exists|duplicate` | `expect(() => createUser(existing)).toThrow('Duplicate')` |
| Server errors | `500|internal.error|server.error` | `expect(response.status).toBe(500)` |
| Timeout | `timeout|timed.out|deadline.exceeded` | `await expect(async () => { ... }).rejects.toThrow('timeout')` |

### Error Assertion Patterns

```regex
# Exception/error matchers
(toThrow|toThrowError|raises|except.*Error|panic|should.*raise)

# Status code checks
(expect.*4[0-9]{2}|expect.*5[0-9]{2}|statusCode.*[45])

# Error message validation
(error.*message|message.*contain|text.*error|errorText)

# Negative assertions
(expect.*not.*succeed|should.*fail|assert.*raises)
```

**Example searches:**
```bash
# Find error scenario tests
grep -rE "test.*error|test.*invalid|test.*fail" tests/

# Find negative assertion patterns
grep -rE "toThrow|raises|expect.*4[0-9]{2}|statusCode.*[45]" tests/

# Find error message validation
grep -rE "error.*message|message.*contain.*error|toContainText.*error" tests/
```

## Cross-Feature Interaction Patterns

### Multi-Feature Test Indicators

```regex
# Multiple feature imports
(import.*service.*import.*another|require.*module.*require.*other)

# Feature interaction keywords
(affects|depends|triggers|updates|notifies|syncs)

# Sequential feature usage
(create.in.*access.from|update.*verify.in|delete.*check.in)
```

### Cross-Service Patterns

```bash
# Look for tests importing from multiple services
grep -l "from services\.auth import" tests/ | xargs grep -l "from services\.billing import"

# Check for multi-service API calls
grep -E "api/auth.*api/billing|/users/.*/.*/orders/" tests/
```

### Dependency Verification

Patterns indicating tests verify cross-feature dependencies:

```regex
# Cascade effects
(delete.*cascade|remove.*dependent|update.*propagate)

# Notification/event patterns
(trigger.*event|emit.*notification|publish.*message)

# State synchronization
(sync|replicate|mirror|consistent)
```

## Data Flow Verification Patterns

### Full-Stack Flow Indicators

```regex
# Database verification in E2E tests
(database|db\.|query|SELECT|INSERT|cursor|session\.query)

# Multi-layer verification
(UI.*database|API.*storage|create.*persist|save.*retrieve)

# State persistence keywords
(persist|store|save.*retrieve|write.*read)
```

### Specific Data Flow Patterns

| Flow Type | Detection Pattern | Example |
|-----------|-------------------|---------|
| UI → Database | Test fills form + queries database | `fill_in(...); User.find_by(email: ...)` |
| API → Database → API | POST then GET same resource | `post('/users', data); get('/users/123'); assert ...` |
| Async job flow | Trigger action + check queue + verify result | `post('/process'); assert job_queue.size == 1; run_worker(); get('/result')` |
| Cache consistency | Update data + verify cache updated | `update('/user/1'); assert cache.get('user:1') == new_data` |
| Event propagation | Action in service A + verify in service B | `user_service.create(); assert notification_service.sent?` |

### Missing Data Flow Verification

Signs of incomplete data flow testing:

```bash
# Tests that create but never retrieve
grep -E "post\(|create\(|insert\(" tests/ | grep -v "get\(|find\(|SELECT"

# Tests without database checks
grep -l "page.fill\|cy.type\|fill_in" tests/e2e/ | xargs grep -L "database\|query\|db\."

# Tests that don't verify intermediate states
grep -E "pending|processing|queued" src/ | while read -r file; do
  grep -l "$(basename $file .py)" tests/ | xargs grep -L "pending\|processing"
done
```

### Intermediate State Verification

Patterns for checking data at each step:

```regex
# Status checks
(status.*pending|state.*processing|phase.*complete)

# Progress indicators
(step.*completed|progress.*[0-9]+|stage.*[0-9]+)

# Intermediate assertions
(after.*first.*before.*second|between.*steps)
```

## Brittle Test Patterns (Anti-Patterns)

### Flaky Selectors

Problematic selector patterns that indicate brittle tests:

```regex
# Index-based selectors (fragile)
(nth-child\([0-9]+\)|eq\([0-9]+\)|\[0\]|\[1\]|:first|:last)

# Generic class names
(\.btn|\.button|\.item|\.row|\.container)

# Generated IDs
(id_[0-9]+|uuid-|guid-|[a-f0-9]{8}-[a-f0-9]{4})
```

**Better patterns to recommend:**
```regex
# Semantic attributes
(data-testid|aria-label|role=|name=)

# Meaningful IDs
(#login-button|#email-input|#submit-form)

# Accessible selectors
(getByRole|getByLabelText|getByTestId)
```

### Time-Dependent Tests

Anti-patterns that make tests brittle:

```regex
# Hard-coded waits (bad)
(sleep\([0-9]+\)|wait\([0-9]+\)|setTimeout\([0-9]+\))

# Better alternatives (recommend these)
(waitFor|waitUntil|eventually|toBeVisible|toHaveText)
```

### Magic Values

Tests using hard-coded values that break when data changes:

```regex
# Hard-coded counts
(expect.*length.*[0-9]+|toHaveLength\([0-9]+\)|count.*==.*[0-9])

# Hard-coded timestamps
(2026|2025|yesterday|tomorrow)

# Hard-coded IDs
(user.*123|id.*456|item.*789)
```

## Test Organization Patterns

### Test Suite Structure

Well-organized functional test indicators:

```
tests/e2e/
  features/
    authentication/
      login.spec.ts
      logout.spec.ts
      password_reset.spec.ts
    billing/
      checkout.spec.ts
      invoice.spec.ts
  workflows/
    user_signup_flow.spec.ts
    order_complete_flow.spec.ts
```

### Test Grouping Keywords

```regex
# Suite organization
(describe|context|suite|feature|story)

# Test grouping
(nested|group|section|category)
```

## BDD and Specification Patterns

### Gherkin Feature Files

```gherkin
Feature: User Authentication
  Scenario: Successful login
    Given a user exists with email "test@example.com"
    When the user logs in with correct credentials
    Then the user should be redirected to the dashboard
    And the user should see their profile name

  Scenario: Failed login with wrong password
    Given a user exists with email "test@example.com"
    When the user logs in with incorrect password
    Then the user should see "Invalid credentials" error
    And the user should remain on the login page
```

**Detection:**
```bash
# Find Gherkin files
find . -name "*.feature" -o -name "*.gherkin"

# Parse scenarios
grep -E "Scenario:|Given|When|Then|And" **/*.feature
```

### Step Definitions

Mapping Gherkin to code:

| Language | Framework | Pattern |
|----------|-----------|---------|
| JavaScript | Cucumber.js | `Given(/regex/, function() { ... })` |
| Python | behave | `@given('text')` decorator |
| Ruby | Cucumber | `Given(/regex/) do ... end` |
| Java | Cucumber-JVM | `@Given("text")` annotation |

## Usage Guidelines

### Priority Detection Order

1. **Framework-specific imports**: Check for Playwright, Cypress, etc. first (highest confidence)
2. **Test directory structure**: Look for e2e/, functional/, acceptance/ directories
3. **Test naming patterns**: File names with .spec, .e2e, _spec suffixes
4. **Test content analysis**: Search for workflow keywords and multi-step patterns

### Avoiding False Positives

- **Integration tests as E2E**: Check if test uses UI framework (browser automation). API-only tests are integration, not functional.
- **Unit tests with workflow names**: Verify test actually spans multiple components. Single-function tests aren't functional tests even if named "workflow".
- **Generated tests**: Identify tests generated from OpenAPI specs or database schemas—these may be comprehensive but not functional/E2E.

### Language-Specific Considerations

**Python:**
- pytest fixtures: `@pytest.fixture` with `browser`, `page`, `driver` suggest E2E
- unittest: TestCase subclasses with selenium imports
- behave: Gherkin-style BDD tests

**JavaScript/TypeScript:**
- describe/it blocks with page automation
- async/await patterns with browser context
- cy.* commands indicate Cypress
- page.* commands indicate Playwright

**Java:**
- @Test annotations with WebDriver imports
- Page Object Model (POM) patterns
- TestNG or JUnit with Selenium

**Ruby:**
- RSpec with Capybara DSL (visit, fill_in, click_button)
- Cucumber with step definitions
- feature specs in spec/features/

**Go:**
- TestMain setup with browser initialization
- Selenium WebDriver Go bindings
- Chromedp for headless Chrome automation
