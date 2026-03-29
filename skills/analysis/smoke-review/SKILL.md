---
name: smoke-review
description: "Use when reviewing smoke and sanity test coverage — checks health endpoints, critical path coverage, startup validation, and dependency checks"
allowed-tools: Read, Grep, Glob, Bash
---

# Smoke Test Review

This skill performs a focused review of smoke and sanity test coverage in a codebase. It identifies whether basic "is the system alive?" tests exist for critical functionality: health endpoints, startup validation, dependency connectivity, and top-feature smoke tests. This is a lighter-weight check compared to full unit or integration reviews — the goal is to verify that essential sanity checks are in place.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read codebase-map.json and test files | Built-in tool |
| Grep | Search for test patterns and endpoint definitions | Built-in tool |
| Glob | Find test files and source files | Built-in tool |
| Bash | Execute file operations and write findings | `which bash` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Smoke Test Review Process                      │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 1: Read .test-audit/codebase-map.json                         │
│  - Identify critical paths (entry points, health endpoints)         │
│  - Extract main features and key modules                            │
│  - Determine external dependencies (DB, cache, services)            │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 2: Check Health/Readiness Endpoint Tests                      │
│  - Search for /health, /ready, /status, /ping endpoints            │
│  - Verify tests exist that check 200 OK responses                   │
│  - Flag missing health endpoint tests (critical severity)           │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 3: Check Startup/Boot Tests                                   │
│  - Look for application initialization tests                        │
│  - Check for "app starts without errors" tests                      │
│  - Verify configuration loading tests                               │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 4: Check Top Feature Smoke Tests                              │
│  - Identify 3-5 most important features from codebase map           │
│  - Check for basic "feature works" tests                            │
│  - Flag features with no smoke tests (high severity)                │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 5: Check Dependency Connectivity Tests                        │
│  - Identify external dependencies (DB, Redis, message queues)       │
│  - Look for connection/reachability tests                           │
│  - Check for "can connect" tests at startup                         │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 6: Check Basic Authentication Tests                           │
│  - Look for login/authentication flow tests                         │
│  - Check at least one user type has auth test                       │
│  - Verify token validation tests                                    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 7: Check Critical API Endpoint Tests                          │
│  - Identify main CRUD endpoints                                     │
│  - Verify basic status code tests (200, 404, 400)                   │
│  - Flag endpoints with no smoke tests                               │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 8: Write findings to .test-audit/findings/smoke-{partition}.jsonl │
└─────────────────────────────────────────────────────────────────────┘
```

## When to Activate

- User requests "check smoke tests" or "review sanity test coverage"
- Part of a comprehensive test audit workflow
- Investigating whether basic health checks are in place
- Validating minimum test coverage before deployment
- Need to identify missing basic functionality tests
- Checking if critical paths have at least minimal test coverage

## Behavior

### 1. Read Codebase Map

Read the codebase structure analysis to identify critical components:

```bash
cat .test-audit/codebase-map.json
```

Extract critical paths:
- **Entry points**: main.py, index.js, cmd/main.go, Application.java
- **Route handlers**: Routes, controllers, API endpoints (especially /health, /status)
- **Core modules**: Most-imported modules, central business logic
- **Dependencies**: Database configs, cache connections, external service clients
- **Key features**: Main feature directories, primary API resources

### 2. Health/Readiness Endpoint Check

Search for health/readiness endpoints in source code:

```bash
# Look for health endpoint definitions
grep -r "health\|ready\|status\|ping" src/ app/ api/ --include="*.py" --include="*.js" --include="*.go" --include="*.java"
```

Common patterns:
- **Flask/FastAPI**: `@app.route('/health')`, `@app.get('/health')`
- **Express**: `app.get('/health', ...)`, `router.get('/health')`
- **Spring**: `@GetMapping("/health")`, `@RequestMapping("/actuator/health")`
- **Go**: `http.HandleFunc("/health", ...)`, `router.GET("/health", ...)`

Then check if tests exist:

```bash
# Search for health endpoint tests
grep -r "health\|ready\|status" tests/ --include="*test*.py" --include="*test*.js" --include="*_test.go" --include="*Test.java"
```

**Severity guidelines:**
- **critical**: No health endpoint test found, or endpoint exists but has no test
- **high**: Health endpoint test exists but only checks status code, not response body
- **medium**: Test exists but doesn't cover error scenarios

### 3. Startup/Boot Test Check

Look for application initialization tests:

**Python (pytest, unittest):**
```bash
grep -r "test.*start\|test.*init\|test.*boot\|test.*app.*create" tests/ --include="*.py"
```

**JavaScript (Jest, Mocha):**
```bash
grep -r "test.*start\|describe.*app\|it.*boots\|it.*initializes" tests/ --include="*.js" --include="*.ts"
```

**Go:**
```bash
grep -r "TestMain\|Test.*Init\|Test.*Start" . --include="*_test.go"
```

**Java (JUnit):**
```bash
grep -r "@Test.*init\|@Test.*start\|@BeforeAll" tests/ --include="*.java"
```

**Severity:**
- **critical**: No startup test exists for an application with complex initialization
- **high**: Startup test exists but doesn't verify critical config loading
- **medium**: Boot test doesn't check all initialization steps

### 4. Top Feature Smoke Tests

Identify top 3-5 features from codebase map:
- Most frequently accessed API endpoints
- Largest feature modules by LOC
- Core business logic domains

For each feature, check if basic smoke test exists:

```bash
# Example: For an auth feature
grep -r "test.*login\|test.*auth" tests/ --include="*test*"

# Example: For a user management feature
grep -r "test.*user.*create\|test.*user.*get" tests/ --include="*test*"
```

Look for:
- **Positive path test**: Feature works with valid input
- **Basic error handling**: Returns appropriate error for invalid input
- **Integration smoke**: Feature works end-to-end at a basic level

**Severity:**
- **high**: Top feature has no smoke test at all
- **medium**: Smoke test exists but doesn't cover happy path
- **low**: Secondary feature missing smoke test

### 5. Dependency Connectivity Tests

Identify external dependencies from config files and imports:

**Database connections:**
```bash
# Look for DB config
grep -r "DATABASE_URL\|db.*connect\|pool.*connect" . --include="*.py" --include="*.js" --include="*.go" --include="*.java" --include="config.*"

# Check for DB connection tests
grep -r "test.*connect\|test.*database.*up\|test.*db.*health" tests/
```

**Cache (Redis, Memcached):**
```bash
grep -r "REDIS_URL\|redis.*connect\|cache.*connect" .
grep -r "test.*redis\|test.*cache.*connect" tests/
```

**Message queues (Kafka, RabbitMQ, SQS):**
```bash
grep -r "KAFKA\|RABBITMQ\|SQS.*URL\|queue.*connect" .
grep -r "test.*queue\|test.*kafka\|test.*rabbit" tests/
```

**External APIs:**
```bash
grep -r "API_KEY\|http.*client\|requests.*get\|fetch" .
grep -r "test.*api.*client\|test.*external" tests/
```

**Severity:**
- **high**: Critical dependency (database, auth service) has no connectivity test
- **medium**: Non-critical dependency (cache, analytics) has no reachability test
- **low**: Optional service has no connection check

### 6. Authentication Flow Tests

Check for basic authentication tests:

```bash
# Look for auth-related tests
grep -r "test.*login\|test.*auth\|test.*token\|test.*session" tests/ --include="*test*"

# Check for specific patterns
grep -r "assert.*200\|expect.*ok\|assert.*token\|expect.*authenticated" tests/
```

Look for:
- **Login test**: At least one user type can authenticate
- **Token validation**: Auth tokens are validated correctly
- **Logout test**: Sessions can be terminated
- **Basic security**: Invalid credentials are rejected

**Severity:**
- **high**: No authentication test exists for an app with auth
- **medium**: Auth test exists but only covers happy path
- **low**: Missing tests for secondary auth methods (OAuth, SSO)

### 7. Critical API Endpoint Tests

Identify main CRUD endpoints:
- User management: GET/POST/PUT/DELETE /users
- Resource management: GET/POST /items, /products, /orders
- Core business operations

Check for basic endpoint tests:

```bash
# Search for endpoint test patterns
grep -r "test.*get.*users\|test.*post.*users\|test.*api.*users" tests/

# Check for status code assertions
grep -r "assert.*200\|expect.*200\|assert.*404\|expect.*404" tests/
```

Look for:
- **GET tests**: Basic retrieval returns 200
- **POST tests**: Creation returns 201 or 200
- **Error tests**: Invalid request returns 400 or 404
- **Auth tests**: Unauthorized access returns 401

**Severity:**
- **high**: Critical endpoint has no test at all
- **medium**: Endpoint test only checks one HTTP method
- **low**: Missing error case tests (only happy path covered)

### 8. Generate Findings

Write findings to partition-specific JSONL files:

```bash
cat > .test-audit/findings/smoke-auth.jsonl << 'EOF'
{"id":"smoke-auth-001","skill":"smoke-review","partition":"auth","language":"python","dimension":"smoke_coverage","severity":"critical","effort":"quick","category":"missing_smoke","file":"api/health.py","test_file":null,"line_range":null,"title":"No health endpoint test exists","description":"The application defines a /health endpoint at api/health.py but no tests verify it returns 200 OK. Health checks are essential for deployment monitoring.","recommendation":"Add a simple test: def test_health_endpoint(): response = client.get('/health'); assert response.status_code == 200","evidence":"Found @app.route('/health') at api/health.py:15, but no test files contain 'health' test cases.","related_findings":[],"metadata":{"framework":"flask","test_framework":"pytest"}}
{"id":"smoke-auth-002","skill":"smoke-review","partition":"auth","language":"python","dimension":"smoke_coverage","severity":"high","effort":"quick","category":"missing_smoke","file":"services/auth/handlers.py","test_file":null,"line_range":[23,45],"title":"Login feature has no smoke test","description":"The login() function is a critical authentication feature but has no basic 'login works' smoke test. Only detailed unit tests exist.","recommendation":"Add a smoke test that verifies login with valid credentials returns a token: def test_login_basic(): token = login('user', 'pass'); assert token is not None","evidence":"login() function at handlers.py:23-45. Grep for 'test.*login' found only detailed unit tests, no basic smoke test.","related_findings":[],"metadata":{"framework":"flask","functions":["login","validate_credentials"]}}
EOF
```

Finding schema:
```json
{
  "id": "smoke-{partition}-{sequence}",
  "skill": "smoke-review",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "smoke_coverage",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "missing_smoke|gap|weakness",
  "file": "path/to/source",
  "test_file": "path/to/test or null",
  "line_range": null,
  "title": "One-line summary",
  "description": "Detailed explanation",
  "recommendation": "What to do",
  "evidence": "How found",
  "related_findings": [],
  "metadata": {}
}
```

### 9. Partition-Based Execution

This skill supports partition-based execution for consistency with other skills:

```bash
# Run for specific partition
cat .test-audit/codebase-map.json | jq -r '.partitions[] | select(.name == "auth") | @json'

# Process partition
# ... run smoke review logic for auth partition only ...

# Write partition-specific findings
cat > .test-audit/findings/smoke-auth.jsonl << 'EOF'
...
EOF
```

For most codebases, smoke review is fast enough to run directly without splitting, but partition support enables:
- Parallel execution across partitions in large repos
- Consistent workflow with other review skills
- Easier merging of findings from subagents

## Examples

### Example 1: Flask App with Missing Health Endpoint Test

**Source file:** `api/health.py`
```python
@app.route('/health')
def health():
    return {'status': 'ok'}, 200
```

**Test search:**
```bash
grep -r "health" tests/
# No results found
```

**Finding:**
```json
{
  "id": "smoke-api-001",
  "skill": "smoke-review",
  "partition": "api",
  "language": "python",
  "dimension": "smoke_coverage",
  "severity": "critical",
  "effort": "quick",
  "category": "missing_smoke",
  "file": "api/health.py",
  "test_file": null,
  "line_range": [3, 5],
  "title": "No health endpoint test exists",
  "description": "The application defines a /health endpoint at api/health.py:3-5 but no tests verify it returns 200 OK. Health checks are essential for deployment and monitoring systems to verify service availability.",
  "recommendation": "Add a simple smoke test: def test_health_endpoint(): response = client.get('/health'); assert response.status_code == 200; assert response.json()['status'] == 'ok'",
  "evidence": "Found @app.route('/health') at api/health.py:3, searched all test files for 'health' keyword, no matches found.",
  "related_findings": [],
  "metadata": {
    "framework": "flask",
    "endpoint": "/health",
    "test_framework": "pytest"
  }
}
```

### Example 2: Express API with Health Test But Missing Content Check

**Source file:** `routes/health.js`
```javascript
router.get('/health', (req, res) => {
  res.status(200).json({ status: 'healthy', uptime: process.uptime() });
});
```

**Test file:** `tests/health.test.js`
```javascript
describe('Health endpoint', () => {
  it('returns 200', async () => {
    const response = await request(app).get('/health');
    expect(response.status).toBe(200);
  });
});
```

**Finding:**
```json
{
  "id": "smoke-api-002",
  "skill": "smoke-review",
  "partition": "api",
  "language": "javascript",
  "dimension": "smoke_coverage",
  "severity": "medium",
  "effort": "quick",
  "category": "weakness",
  "file": "routes/health.js",
  "test_file": "tests/health.test.js",
  "line_range": [5, 7],
  "title": "Health endpoint test only checks status code",
  "description": "The /health endpoint test verifies 200 status but doesn't check response body. The endpoint returns {status: 'healthy', uptime: N} but test doesn't validate these fields. Health checks should verify both status and response content.",
  "recommendation": "Enhance test to check response body: expect(response.body.status).toBe('healthy'); expect(response.body.uptime).toBeGreaterThan(0);",
  "evidence": "Health test at tests/health.test.js:10-14 only asserts response.status === 200, no assertions on response.body fields.",
  "related_findings": [],
  "metadata": {
    "framework": "express",
    "test_framework": "jest",
    "endpoint": "/health"
  }
}
```

### Example 3: Go Service with Startup Test But No Dependency Checks

**Source file:** `main.go`
```go
func main() {
    db := connectDB()
    cache := connectRedis()
    app := createApp(db, cache)
    app.Run()
}
```

**Test file:** `main_test.go`
```go
func TestMain(t *testing.T) {
    app := createApp(nil, nil)
    assert.NotNil(t, app)
}
```

**Finding:**
```json
{
  "id": "smoke-main-001",
  "skill": "smoke-review",
  "partition": "main",
  "language": "go",
  "dimension": "smoke_coverage",
  "severity": "high",
  "effort": "moderate",
  "category": "gap",
  "file": "main.go",
  "test_file": "main_test.go",
  "line_range": [8, 12],
  "title": "No dependency connectivity tests for DB and Redis",
  "description": "Application depends on database and Redis connections at startup (main.go:8-9: connectDB(), connectRedis()) but no tests verify these connections work. The existing TestMain passes nil for both dependencies, bypassing connectivity checks. If DB or cache is unreachable, app will fail at runtime with no test coverage.",
  "recommendation": "Add connectivity smoke tests: TestDBConnection verifies connectDB() succeeds with test DB, TestRedisConnection verifies connectRedis() succeeds with test cache. Use docker-compose or test containers for integration environment.",
  "evidence": "Found connectDB() and connectRedis() calls in main.go:8-9. TestMain in main_test.go:15 passes nil for both, no separate connectivity tests found.",
  "related_findings": ["integ-main-005"],
  "metadata": {
    "framework": "none",
    "test_framework": "go-testing",
    "dependencies": ["database", "redis"]
  }
}
```

## Troubleshooting

### Issue: Health Endpoint Not Found

**Symptoms:**
- Grep finds no health/status endpoint definitions
- Application appears to have no standardized health check

**Solution:**
1. Check for alternative patterns: `/ping`, `/status`, `/api/health`, `/actuator/health` (Spring)
2. Look in framework-specific locations: middleware, plugins, admin routes
3. Check if health check is provided by infrastructure: Load balancer health check, Kubernetes liveness probe
4. If truly missing, flag as **critical** finding: "No health endpoint defined"

### Issue: Tests Exist But Use Generic Names

**Symptoms:**
- Found test file `test_smoke.py` but unclear what it tests
- Generic test names like `test_basic()`, `test_sanity()`

**Solution:**
1. Read test file contents to understand what's tested
2. Use Read tool to parse test function bodies
3. Look for specific assertions or endpoint calls
4. If genuinely smoke tests, validate they cover critical paths
5. If unclear, note in finding: "Ambiguous test coverage, recommend clearer test names"

### Issue: Monorepo with Multiple Services

**Symptoms:**
- Multiple independent services, each needs separate smoke tests
- Unclear which service the health endpoint belongs to

**Solution:**
1. Process each partition/service independently
2. Generate separate findings files: `smoke-service-auth.jsonl`, `smoke-service-api.jsonl`
3. Check each service for its own health endpoint
4. Don't assume shared smoke tests cover all services
5. Use partition metadata to track service boundaries

### Issue: Generated or Third-Party Code

**Symptoms:**
- Found endpoints in generated code (OpenAPI codegen, gRPC)
- Unclear if smoke tests are needed for generated code

**Solution:**
1. Identify generated code patterns: `*_pb2.py`, `*.generated.js`, `@generated` comments
2. For generated code: Look for integration tests that exercise generated endpoints
3. Don't require unit tests for generated code, but verify integration smoke tests exist
4. Flag as **low** severity if only generated endpoints lack smoke tests

### Issue: Tests in Non-Standard Locations

**Symptoms:**
- Health tests might be in integration/, e2e/, or smoke/ directories
- Standard test/ or tests/ search doesn't find them

**Solution:**
1. Expand search to all common test directories:
   ```bash
   find . -type d -name "*test*" -o -name "*spec*" -o -name "smoke" -o -name "e2e"
   ```
2. Check codebase-map.json for test_directories list
3. Search within each identified test directory
4. Use broader file patterns: `**/*test*`, `**/*spec*`

### Issue: Docker/Container-Based Health Checks

**Symptoms:**
- Health checks defined in Dockerfile HEALTHCHECK directive
- No application-level health endpoint code

**Solution:**
1. Check for Dockerfile: `grep -r "HEALTHCHECK" Dockerfile*`
2. If container health check exists but no app endpoint:
   - Flag as **medium** severity: "Health check in container only, no endpoint test"
   - Recommend adding application-level endpoint for better observability
3. Container health checks are good, but application tests are better

### Issue: Framework-Provided Health Endpoints

**Symptoms:**
- Spring Boot Actuator provides /actuator/health automatically
- Django health check plugin provides health without custom code

**Solution:**
1. Verify framework provides health endpoint:
   - Spring Boot: Check for `spring-boot-actuator` dependency
   - Django: Check for `django-health-check` in INSTALLED_APPS
2. Search for tests of framework health endpoint
3. If framework provides endpoint but no tests exist:
   - Flag as **high** severity: "Framework health endpoint not tested"
   - Recommend smoke test even for framework-provided endpoints

## Related Skills

- **codebase-map** - Prerequisite; provides critical paths and feature identification
- **unit-review** - Detailed unit test analysis (smoke-review is lighter, focused on sanity)
- **integration-review** - End-to-end flow testing (smoke tests are subset)
- **api-review** - Comprehensive API contract testing (smoke focuses on basic connectivity)
