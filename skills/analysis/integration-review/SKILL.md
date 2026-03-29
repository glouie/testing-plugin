---
name: integration-review
description: "Use when reviewing integration test coverage — checks service boundaries, database interactions, external API calls, message queues, configuration profiles, and teardown/cleanup"
allowed-tools: Read, Grep, Glob, Bash
---

# Integration Test Review

This skill analyzes integration test coverage by examining service boundaries, database operations, external API interactions, message queues, configuration profiles, and cleanup procedures. It identifies gaps where integration points lack proper testing, detects missing teardown logic, and flags hardcoded test data that could cause flaky tests or environmental dependencies.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read test-source-map.json and source/test files | Built-in Claude Code tool |
| Grep | Search for DB operations, API calls, and integration patterns | Built-in Claude Code tool |
| Glob | Discover test files and integration test directories | Built-in Claude Code tool |
| Bash | Execute language-specific parsers and file operations | `which bash` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Integration Test Review Process                         │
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
                     │  For each source file:         │
                     │  - Database operations         │
                     │  - External API calls          │
                     │  - Message queue usage         │
                     │  - Config profile handling     │
                     └────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
        ┌───────────────────────┐         ┌───────────────────────┐
        │  Check integration    │         │   Verify test setup   │
        │  test coverage        │         │   and teardown        │
        └───────────────────────┘         └───────────────────────┘
                    │                                   │
                    └─────────────────┬─────────────────┘
                                      ▼
                     ┌────────────────────────────────┐
                     │  Detect issues:                │
                     │  - Missing DB rollback tests   │
                     │  - No contract/stub tests      │
                     │  - Hardcoded test data         │
                     │  - Missing cleanup             │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Spawn subagents if needed:    │
                     │  < 20 files: direct review     │
                     │  20-100: split modules         │
                     │  100+: recursive split (max 3) │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Write findings to JSONL       │
                     │  (.test-audit/findings/        │
                     │   integ-{partition}.jsonl)     │
                     └────────────────────────────────┘
```

## When to Activate

- User requests integration test coverage analysis or review of service boundaries
- Need to verify database operations are properly tested with transaction handling
- Checking that external API calls have contract tests or proper stubs/mocks
- Investigating message queue testing (producer/consumer patterns)
- Auditing test configuration profiles and environment-specific settings
- Looking for missing teardown/cleanup logic that could leave test artifacts
- Part of a comprehensive test audit after test-source-map has been generated

## Behavior

### 1. Read Partition Assignment

Read the test-source-map to determine which files are assigned to this partition:

```bash
cat .test-audit/test-source-map.json
```

Extract the partition assignment:
```json
{
  "partition": "services/billing",
  "source_files": ["billing/invoices.py", "billing/payments.py"],
  "test_files": ["tests/integration/test_billing.py"]
}
```

### 2. Identify Integration Points

For each source file in the partition, scan for integration points that require testing:

#### Database Operations

**Python (SQLAlchemy, Django ORM):**
```bash
grep -E "(session\.(add|commit|delete|query)|\.save\(\)|\.delete\(\)|\.filter\(|\.get\()" billing/invoices.py
# Look for: CREATE, READ, UPDATE, DELETE operations
```

**JavaScript/TypeScript (Prisma, Knex, Sequelize):**
```bash
grep -E "(prisma\.|knex\(|\.create\(|\.update\(|\.delete\(|\.findOne\(|\.query\()" billing/invoices.js
```

**Go (database/sql, GORM):**
```bash
grep -E "(db\.Exec|db\.Query|db\.Create|db\.Save|tx\.Commit|tx\.Rollback)" billing/invoices.go
```

**Java (JPA, Hibernate, Spring Data):**
```bash
grep -E "(@Transactional|entityManager\.|repository\.|@Query)" billing/Invoices.java
```

Check for:
- CRUD operations (Create, Read, Update, Delete)
- Transaction boundaries (`begin`, `commit`, `rollback`)
- Batch operations
- Complex queries with joins
- Migration/schema changes

#### External API Calls

**Python (requests, httpx):**
```bash
grep -E "(requests\.(get|post|put|delete)|httpx\.|urllib\.request)" billing/invoices.py
```

**JavaScript/TypeScript (fetch, axios):**
```bash
grep -E "(fetch\(|axios\.|http\.(get|post)|https\.(get|post))" billing/invoices.js
```

**Go (net/http):**
```bash
grep -E "(http\.Get|http\.Post|client\.Do|http\.NewRequest)" billing/invoices.go
```

**Java (HttpClient, RestTemplate):**
```bash
grep -E "(HttpClient|RestTemplate|@FeignClient|WebClient)" billing/Invoices.java
```

Check for:
- HTTP client usage
- API endpoint calls
- Authentication headers
- Response parsing
- Error handling for network failures

#### Message Queues

**Python (Celery, RabbitMQ, Redis):**
```bash
grep -E "(@celery\.task|@shared_task|apply_async|Channel\.|queue_declare)" billing/invoices.py
```

**JavaScript/TypeScript (Bull, RabbitMQ):**
```bash
grep -E "(Queue\(|channel\.|publish\(|consume\(|sendToQueue)" billing/invoices.js
```

**Go (AMQP, Kafka):**
```bash
grep -E "(amqp\.|kafka\.|Publish|Consume|channel\.Deliver)" billing/invoices.go
```

**Java (Spring AMQP, Kafka):**
```bash
grep -E "(@RabbitListener|@KafkaListener|rabbitTemplate|kafkaTemplate)" billing/Invoices.java
```

#### Configuration Profiles

Look for environment-dependent configuration:
```bash
grep -E "(os\.getenv|process\.env|System\.getenv|ENV\[|settings\.|config\.)" billing/invoices.*
```

Check for:
- Database connection strings
- API base URLs
- Feature flags
- Timeout values
- Resource limits

### 3. Analyze Integration Test Coverage

For each integration point found, check if corresponding tests exist:

#### Verify DB Test Coverage

**Python (pytest with fixtures):**
```bash
grep -E "(db_session|@pytest\.fixture|session\.rollback|database_cleaner)" tests/integration/test_billing.py
```

Look for:
- Transaction setup/teardown
- Rollback tests for error paths
- Isolation between tests
- Test data factories or fixtures

**JavaScript (supertest, test containers):**
```bash
grep -E "(beforeEach|afterEach|transaction|rollback|testcontainers)" tests/integration/billing.test.js
```

**Go (testcontainers, sqlmock):**
```bash
grep -E "(BeforeEach|AfterEach|mock\.ExpectExec|testcontainers)" billing_test.go
```

**Java (Spring @DataJpaTest, Testcontainers):**
```bash
grep -E "(@DataJpaTest|@Testcontainers|@Rollback|EntityManager)" BillingTest.java
```

#### Verify API Test Coverage

**Python (responses, httpx mock, VCR):**
```bash
grep -E "(@responses\.activate|httpx_mock|@vcr\.use_cassette)" tests/integration/test_billing.py
```

**JavaScript (nock, msw):**
```bash
grep -E "(nock\(|setupServer|rest\.(get|post)|mockRequest)" tests/integration/billing.test.js
```

**Go (httptest):**
```bash
grep -E "(httptest\.NewServer|httptest\.NewRecorder)" billing_test.go
```

**Java (WireMock, MockRestServiceServer):**
```bash
grep -E "(@WireMockTest|stubFor|mockServer|MockRestServiceServer)" BillingTest.java
```

#### Verify Message Queue Test Coverage

**Python:**
```bash
grep -E "(task\.apply|celery\.worker_pool|broker_connection)" tests/integration/test_billing.py
```

**JavaScript:**
```bash
grep -E "(queue\.process|worker\.on|testQueue)" tests/integration/billing.test.js
```

**Go:**
```bash
grep -E "(mock.*Channel|test.*Consumer|Publish.*test)" billing_test.go
```

**Java:**
```bash
grep -E "(@SpringBootTest.*embedded|RabbitTemplate.*test)" BillingTest.java
```

### 4. Detect Integration Test Issues

Identify specific integration testing gaps and anti-patterns:

#### Missing Rollback Tests

Check if DB operations have error path testing:
```bash
# Source has commit/rollback logic
grep -E "(commit\(\)|rollback\(\))" billing/invoices.py

# Test should have rollback scenario
grep -E "(rollback|IntegrityError|OperationalError)" tests/integration/test_billing.py
```

**Finding example:**
```json
{
  "severity": "high",
  "category": "gap",
  "title": "Database rollback path untested",
  "description": "create_invoice() has transaction rollback on payment failure, but no test verifies rollback behavior"
}
```

#### Missing Contract Tests

Check if external API calls have contract/stub tests:
```bash
# Source calls external API
grep -E "requests\.(get|post).*external-api\.com" billing/invoices.py

# Test should mock or stub the API
grep -E "(responses|mock|stub|nock|httptest)" tests/integration/test_billing.py
```

**Finding example:**
```json
{
  "severity": "high",
  "category": "gap",
  "title": "External API call has no contract test",
  "description": "Payment gateway integration at line 145 calls external API with no stub or contract verification"
}
```

#### Hardcoded Test Data

Detect environment-specific values in test files:
```bash
grep -E "(localhost:[0-9]+|127\.0\.0\.1|api\.example\.com|hardcoded.*password|secret.*key)" tests/integration/test_billing.py
```

**Finding example:**
```json
{
  "severity": "medium",
  "category": "weakness",
  "title": "Hardcoded database connection in test",
  "description": "Test uses hardcoded localhost:5432, should use test fixture or environment variable"
}
```

#### Missing Teardown/Cleanup

Check for proper cleanup after integration tests:

**Python:**
```bash
# Look for setup/teardown fixtures
grep -E "(def teardown|@pytest\.fixture.*autouse|yield)" tests/integration/test_billing.py
```

**JavaScript:**
```bash
grep -E "(afterEach|afterAll|cleanup)" tests/integration/billing.test.js
```

**Go:**
```bash
grep -E "(defer.*Close|t\.Cleanup|AfterEach)" billing_test.go
```

**Java:**
```bash
grep -E "(@After|@AfterEach|@AfterAll)" BillingTest.java
```

**Finding example:**
```json
{
  "severity": "medium",
  "category": "weakness",
  "title": "Missing database cleanup in integration test",
  "description": "Test creates invoice records but has no teardown to remove test data"
}
```

#### Untested Config Profiles

Verify tests cover different configuration scenarios:
```bash
# Source uses environment-dependent config
grep -E "(settings\.DEBUG|config\.ENVIRONMENT|if.*production)" billing/invoices.py

# Tests should verify different configs
grep -E "(@pytest\.mark\.parametrize.*config|test.*_dev|test.*_prod)" tests/integration/test_billing.py
```

**Finding example:**
```json
{
  "severity": "medium",
  "category": "gap",
  "title": "Production config path untested",
  "description": "Invoice formatting differs between dev/prod configs, but only dev path is tested"
}
```

### 5. Nested Parallelism Strategy

Based on partition size, determine if subagents should be spawned:

| File Count | Strategy | Action |
|------------|----------|--------|
| < 20 files | Direct review | Analyze all files directly, no subagents |
| 20-100 files | Split modules | Group by logical module, spawn child agents per module |
| 100+ files | Recursive split | Split into modules, children may split further (max depth 3) |

**Example for 65 files (split_modules):**

```bash
# Group source files by subdirectory
jq -r '.partitions[] | select(.name == "services/billing") | .source_files[] | split("/")[0:2] | join("/")' \
  .test-audit/test-source-map.json | sort -u

# Results: services/billing/core, services/billing/external, services/billing/reports

# Spawn 3 child agents, one per module
```

### 6. Write Findings to JSONL

Write each finding to `.test-audit/findings/integ-{partition}.jsonl`:

```bash
cat >> .test-audit/findings/integ-billing.jsonl << 'EOF'
{"id":"integ-billing-001","skill":"integration-review","partition":"services/billing","language":"python","dimension":"integration_coverage","severity":"critical","effort":"moderate","category":"gap","file":"billing/invoices.py","test_file":null,"line_range":[145,167],"title":"Payment gateway integration has no tests","description":"create_invoice() calls external payment API at line 145 with credit card data. No integration test verifies this interaction, creating risk of undetected API contract changes.","recommendation":"Add integration test using WireMock or responses to stub payment API. Test success path, timeout, and error responses.","evidence":"grep found requests.post('https://payment-api.com/charge') at line 145, no corresponding mock or stub in tests/integration/test_billing.py","related_findings":[],"metadata":{"api":"payment-api.com","method":"POST"}}
{"id":"integ-billing-002","skill":"integration-review","partition":"services/billing","language":"python","dimension":"integration_coverage","severity":"high","effort":"moderate","category":"gap","file":"billing/invoices.py","test_file":"tests/integration/test_billing.py","line_range":[89,102],"title":"Database rollback path untested","description":"Invoice creation wraps DB operations in transaction with explicit rollback on payment failure (line 89-102), but no test verifies rollback behavior.","recommendation":"Add test that triggers payment failure and verifies invoice was not persisted to database.","evidence":"Found session.rollback() in try/except block, no test uses mock to trigger exception path","related_findings":[],"metadata":{"transaction":"explicit_rollback"}}
EOF
```

Each finding follows the schema:
```json
{
  "id": "integ-{partition}-{sequence}",
  "skill": "integration-review",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "integration_coverage",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "gap|weakness|misalignment",
  "file": "path/to/source",
  "test_file": "path/to/test or null",
  "line_range": [start, end] or null,
  "title": "One-line summary",
  "description": "Detailed explanation",
  "recommendation": "What to do",
  "evidence": "How found",
  "related_findings": [],
  "metadata": {}
}
```

### 7. Severity Guidelines for Integration Review

| Severity | Criteria | Examples |
|----------|----------|----------|
| critical | DB operations with no integration tests, untested migration paths, external API with no error handling tests | Payment processing database transaction untested; schema migration has no rollback test |
| high | External API calls with no contract/stub tests, missing transaction rollback tests, message queue without consumer tests | HTTP client calls third-party API with no mock; queue publisher has no test verifying message format |
| medium | Missing teardown/cleanup, hardcoded test data, untested config profiles, incomplete integration coverage | Test leaves temp files; localhost hardcoded in test; prod config path never executed in tests |
| low | Redundant integration tests, minor cleanup improvements, overly broad integration tests | Same API endpoint tested in both unit and integration with no difference; cleanup runs but could be more efficient |

## Examples

### Example 1: Python Flask with SQLAlchemy

**Source file:** `services/billing/invoices.py`

```python
def create_invoice(customer_id, amount):
    try:
        invoice = Invoice(customer_id=customer_id, amount=amount)
        db.session.add(invoice)
        db.session.commit()

        # Call external payment gateway
        response = requests.post('https://payment-api.com/charge',
                                json={'amount': amount})

        if response.status_code != 200:
            db.session.rollback()
            return None

        return invoice
    except Exception as e:
        db.session.rollback()
        raise
```

**Test file:** `tests/unit/test_invoices.py` (only unit tests exist)

```python
def test_create_invoice():
    invoice = create_invoice(customer_id=1, amount=100)
    assert invoice.amount == 100
```

**Issues detected:**

1. **Critical**: Payment API call has no integration test
   - No stub/mock for external API
   - No test for API timeout or failure scenarios

2. **High**: Database rollback path untested
   - Rollback logic exists in except block
   - No integration test triggers this path

3. **Medium**: Unit test doesn't verify DB persistence
   - Test creates invoice but doesn't check session.commit()
   - Should be integration test with DB fixture

**Findings written:**

```jsonl
{"id":"integ-billing-001","skill":"integration-review","partition":"services/billing","language":"python","dimension":"integration_coverage","severity":"critical","effort":"moderate","category":"gap","file":"services/billing/invoices.py","test_file":null,"line_range":[9,12],"title":"Payment gateway API call has no integration test","description":"create_invoice() calls external payment API with no stub or contract test. Risk of undetected API changes.","recommendation":"Add responses.mock or httpx_mock to stub API calls. Test success, timeout, 4xx, and 5xx responses.","evidence":"Found requests.post at line 9, no @responses.activate decorator in test file","related_findings":["integ-billing-002"],"metadata":{"api":"payment-api.com"}}
{"id":"integ-billing-002","skill":"integration-review","partition":"services/billing","language":"python","dimension":"integration_coverage","severity":"high","effort":"moderate","category":"gap","file":"services/billing/invoices.py","test_file":"tests/unit/test_invoices.py","line_range":[13,15],"title":"Database rollback on API failure untested","description":"Rollback logic triggered when payment API returns non-200 status, but no test verifies this behavior.","recommendation":"Add integration test with DB fixture that mocks API failure and verifies invoice was not persisted.","evidence":"session.rollback() at line 14, no test triggers API failure path","related_findings":["integ-billing-001"],"metadata":{"transaction":"conditional_rollback"}}
{"id":"integ-billing-003","skill":"integration-review","partition":"services/billing","language":"python","dimension":"integration_coverage","severity":"medium","effort":"quick","category":"pyramid_violation","file":"tests/unit/test_invoices.py","test_file":"tests/unit/test_invoices.py","line_range":[1,3],"title":"Unit test should be integration test","description":"Test verifies database persistence behavior but is located in unit test directory. Should use DB fixture.","recommendation":"Move test to tests/integration/ and add db_session fixture with proper rollback.","evidence":"Test in unit/ directory but calls db.session.commit() without mocking","related_findings":[],"metadata":{}}
```

### Example 2: Node.js Express with PostgreSQL

**Source file:** `services/auth/sessions.js`

```javascript
async function createSession(userId) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const result = await client.query(
      'INSERT INTO sessions (user_id, token, expires_at) VALUES ($1, $2, $3)',
      [userId, generateToken(), Date.now() + 3600000]
    );

    // Update user last_login
    await client.query('UPDATE users SET last_login = NOW() WHERE id = $1', [userId]);

    await client.query('COMMIT');
    return result.rows[0];
  } catch (e) {
    await client.query('ROLLBACK');
    throw e;
  } finally {
    client.release();
  }
}
```

**Test file:** `tests/integration/sessions.test.js`

```javascript
describe('createSession', () => {
  test('creates session successfully', async () => {
    const session = await createSession(123);
    expect(session).toBeDefined();
  });
});
```

**Issues detected:**

1. **High**: Transaction rollback path untested
   - ROLLBACK logic in catch block never tested
   - No test verifies multi-query transaction atomicity

2. **Medium**: Missing cleanup of test data
   - Test inserts session but has no afterEach to cleanup
   - Could cause test pollution

3. **Medium**: No test for connection pool exhaustion
   - client.release() in finally block, but no test verifies this

**Findings written:**

```jsonl
{"id":"integ-auth-001","skill":"integration-review","partition":"services/auth","language":"javascript","dimension":"integration_coverage","severity":"high","effort":"moderate","category":"gap","file":"services/auth/sessions.js","test_file":"tests/integration/sessions.test.js","line_range":[16,18],"title":"Transaction rollback path untested","description":"Multi-query transaction has rollback in catch block, but no test triggers error condition to verify atomicity.","recommendation":"Add test that forces query failure (e.g., invalid user_id) and verifies neither session nor user.last_login were modified.","evidence":"ROLLBACK in catch block at line 16, but only happy path tested","related_findings":[],"metadata":{"transaction":"explicit_rollback","queries":2}}
{"id":"integ-auth-002","skill":"integration-review","partition":"services/auth","language":"javascript","dimension":"integration_coverage","severity":"medium","effort":"quick","category":"weakness","file":"tests/integration/sessions.test.js","test_file":"tests/integration/sessions.test.js","line_range":[3,6],"title":"Missing database cleanup in integration test","description":"Test creates session record but has no afterEach hook to cleanup test data, risking test pollution.","recommendation":"Add afterEach hook with DELETE FROM sessions WHERE user_id = 123 or use truncate tables approach.","evidence":"No afterEach or afterAll hook found, test inserts to sessions table","related_findings":[],"metadata":{"cleanup":"missing"}}
```

### Example 3: Go Microservice with HTTP Client

**Source file:** `internal/orders/service.go`

```go
func (s *OrderService) PlaceOrder(ctx context.Context, order Order) error {
    // Validate with inventory service
    resp, err := s.httpClient.Get(fmt.Sprintf("%s/inventory/%s", s.inventoryURL, order.ProductID))
    if err != nil {
        return fmt.Errorf("inventory check failed: %w", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        return errors.New("product unavailable")
    }

    // Save to database
    return s.repo.Create(ctx, order)
}
```

**Test file:** `internal/orders/service_test.go`

```go
func TestPlaceOrder(t *testing.T) {
    service := NewOrderService(http.DefaultClient, "http://inventory", mockRepo)
    err := service.PlaceOrder(context.Background(), Order{ProductID: "123"})
    assert.NoError(t, err)
}
```

**Issues detected:**

1. **Critical**: HTTP client not mocked in test
   - Test uses http.DefaultClient making real HTTP calls
   - No httptest.NewServer stub for inventory service

2. **High**: Error path when inventory unavailable not tested
   - StatusCode != 200 branch untested
   - Network timeout scenario not tested

3. **Medium**: Database repository is mocked, should be integration test
   - Test mocks repo but makes real HTTP calls (inconsistent)

**Findings written:**

```jsonl
{"id":"integ-orders-001","skill":"integration-review","partition":"internal/orders","language":"go","dimension":"integration_coverage","severity":"critical","effort":"moderate","category":"gap","file":"internal/orders/service.go","test_file":"internal/orders/service_test.go","line_range":[4,6],"title":"HTTP client makes real requests in test","description":"Test uses http.DefaultClient to call inventory service with no httptest stub, making real network calls.","recommendation":"Use httptest.NewServer to mock inventory service API. Test both 200 and non-200 responses.","evidence":"http.DefaultClient passed to service, no httptest usage found in test file","related_findings":["integ-orders-002"],"metadata":{"client":"http.DefaultClient","external_service":"inventory"}}
{"id":"integ-orders-002","skill":"integration-review","partition":"internal/orders","language":"go","dimension":"integration_coverage","severity":"high","effort":"quick","category":"gap","file":"internal/orders/service.go","test_file":"internal/orders/service_test.go","line_range":[9,11],"title":"Error path for unavailable product untested","description":"Code returns error when StatusCode != 200, but test only verifies happy path with no stub returning error status.","recommendation":"Add test case with httptest server returning 404 or 503, verify proper error handling.","evidence":"assert.NoError only, no test for StatusCode != http.StatusOK branch","related_findings":["integ-orders-001"],"metadata":{"branch":"error_path"}}
```

## Troubleshooting

### Dynamic Configuration Loading

**Problem:** Configuration is loaded dynamically at runtime (e.g., from remote config service), making it hard to detect config profiles in source code.

**Solution:**
- Search for config loading functions: `load_config()`, `get_settings()`, `fetchConfig()`
- Check for conditional logic based on config: `if config.feature_enabled`
- Look for environment variable references even if not directly assigned
- Recommend integration tests that override config loader with test fixtures

### Test Containers vs. Real DB

**Problem:** Hard to determine if tests use testcontainers (real DB) or mocks.

**Solution:**
- Search for testcontainers import: `@Testcontainers`, `testcontainers`, `StartContainer`
- Check test fixtures for DB setup: `db_session`, `@DataJpaTest`, `beforeEach(setupDB)`
- If using mocks (sqlmock, sinon), flag as "unit test in integration directory"
- Real integration tests should use actual DB (even if ephemeral)

### Overly Broad Integration Tests

**Problem:** Integration test covers too many components at once, making failures hard to diagnose.

**Solution:**
- Flag tests that touch 3+ external systems simultaneously
- Recommend splitting into focused tests: DB only, API only, queue only
- Suggest testing integration points pairwise before full end-to-end
- Lower severity since tests exist, but note as "weakness"

### Missing Contract Tests for Third-Party APIs

**Problem:** Source calls external APIs but tests use generic mocks that don't match real API contracts.

**Solution:**
- Look for contract testing frameworks: Pact, Spring Cloud Contract
- Check if mocks use real API schemas or just return `{}`
- Recommend consumer-driven contract tests or VCR cassettes from real API
- Flag as high severity gap if API contract changes could break silently

### Flaky Integration Tests

**Problem:** Tests pass locally but fail in CI due to timing, cleanup, or environment issues.

**Solution:**
- Search for `time.sleep()`, `setTimeout()` as signs of flaky timing
- Look for hardcoded ports or URLs that could conflict
- Check for missing database cleanup or isolation
- Recommend deterministic test patterns: use test fixtures, mock time, explicit waits

### No Test for Migration Rollback

**Problem:** Database migrations are tested forward but not backward (rollback).

**Solution:**
- Search for migration files: `alembic`, `flyway`, `knex migrations`
- Check if tests apply migrations then rollback
- Flag as critical if production uses rolling deployments (requires rollback safety)
- Recommend testing: apply migration, rollback, verify schema unchanged
