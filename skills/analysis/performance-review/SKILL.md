---
name: performance-review
description: "Use when reviewing performance test coverage — checks load tests, latency assertions, throughput testing, payload size limits, resource consumption, and degradation behavior"
allowed-tools: Read, Grep, Glob, Bash
---

# Performance Review

This skill analyzes a codebase to assess performance test coverage across multiple dimensions including load testing, latency thresholds, throughput assertions, payload size boundaries, resource consumption limits, and degradation behavior under stress. It detects performance test frameworks, evaluates test comprehensiveness, and identifies critical gaps where performance characteristics are not validated.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read codebase-map.json and performance test files | Built-in Claude Code tool |
| Grep | Search for performance test patterns and assertions | Built-in Claude Code tool |
| Glob | Find performance test files by pattern | Built-in Claude Code tool |
| Bash | Execute file analysis and framework detection | `which bash` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       Performance Review Process                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Read codebase-map.json input  │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │   Detect performance test      │
                     │   frameworks & patterns        │
                     └────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
        ┌───────────────────────┐         ┌───────────────────────┐
        │  Scan source files    │         │  Scan perf test files │
        │  for test candidates  │         │  for coverage patterns│
        └───────────────────────┘         └───────────────────────┘
                    │                                   │
                    └─────────────────┬─────────────────┘
                                      ▼
                     ┌────────────────────────────────┐
                     │   Check for:                   │
                     │   - Load tests                 │
                     │   - Latency thresholds         │
                     │   - Throughput assertions      │
                     │   - Payload size limits        │
                     │   - Resource consumption       │
                     │   - Degradation/circuit tests  │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │   Generate findings JSONL      │
                     │   per partition                │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │ Write findings to              │
                     │ .test-audit/findings/          │
                     │   perf-{partition}.jsonl       │
                     └────────────────────────────────┘
```

## When to Activate

- User requests performance test coverage analysis or test audit
- Need to identify gaps in load testing, stress testing, or latency validation
- Investigating whether APIs have throughput or payload size assertions
- Checking for circuit breaker, timeout, or degradation behavior tests
- Evaluating performance testing maturity across microservices
- Part of comprehensive test audit after codebase-map and test-source-map generation
- Assessing whether production-critical services have adequate performance safeguards

## Behavior

### 1. Read Codebase Map

Read `.test-audit/codebase-map.json` to understand project structure:

```bash
cat .test-audit/codebase-map.json
```

Extract relevant information:
- Languages and frameworks detected
- Partitions for parallel analysis
- Test framework information
- Architecture patterns (microservices, monolith, etc.)

### 2. Detect Performance Test Frameworks

Search for performance testing tools and frameworks:

**k6**: Check for k6 scripts with load test patterns:
```bash
grep -rl "import.*from 'k6'" --include="*.js" .
grep -rl "export default function()" --include="*.js" . | xargs grep -l "http.get\|http.post"
```

**Locust**: Search for Python Locust files:
```bash
grep -rl "class.*HttpUser\|class.*User" --include="*.py" . | xargs grep -l "@task"
```

**Go benchmarks**: Find Go benchmark tests:
```bash
grep -rl "func Benchmark" --include="*_test.go" .
```

**pytest-benchmark**: Check for Python benchmark tests:
```bash
grep -r "@pytest.mark.benchmark\|def test.*benchmark" --include="*_test.py"
grep -r "benchmark.pedantic\|benchmark(" tests/
```

**Artillery**: Look for Artillery config files:
```bash
find . -name "artillery.yml" -o -name "artillery.yaml" -o -name "*.artillery.yml"
```

**JMeter**: Search for JMeter test plans:
```bash
find . -name "*.jmx"
```

**Gatling**: Find Gatling simulation files:
```bash
find . -name "*Simulation.scala" -o -path "*/gatling/*"
grep -r "class.*Simulation" --include="*.scala"
```

**Apache Bench (ab)**: Check for shell scripts using ab:
```bash
grep -r "ab -n\|ab -c" --include="*.sh" --include="Makefile"
```

### 3. Analyze Performance Test Coverage

For each detected performance test, evaluate coverage across key dimensions:

#### Load Testing Coverage

Check for tests that simulate concurrent users or sustained load:

**Patterns to detect**:
- Virtual user/thread configuration (k6 `vus`, Locust `users`, JMeter Thread Groups)
- Duration specifications (run for N seconds/minutes)
- Ramp-up patterns (gradual user increase)

**Example k6 check**:
```bash
grep -A 10 "export let options" perf-tests/*.js | grep -E "vus:|duration:|stages:"
```

**Missing indicators**: No VU configuration, tests run only once, no duration specs

#### Latency Threshold Assertions

Check for p95, p99 latency thresholds:

**k6 thresholds**:
```bash
grep -A 5 "thresholds:" perf-tests/*.js | grep "http_req_duration"
```

**Locust assertions**:
```bash
grep -r "response_time\|percentile" --include="locust*.py"
```

**Go benchmarks**:
```bash
grep -A 3 "func Benchmark" *_test.go | grep -E "b.ReportMetric|b.ReportAllocs"
```

**Missing indicators**: Tests run load but have no assertions, only check for HTTP 200, no percentile thresholds

#### Concurrent Request Scenarios

Check for race condition and thread safety testing:

**Go race detector**:
```bash
grep -r "go test.*-race" Makefile scripts/ .github/
```

**Load test concurrent scenarios**:
```bash
grep -E "scenario.*concurrent|parallel.*requests" perf-tests/
```

**Missing indicators**: No concurrent execution patterns, single-threaded load tests only

#### Large Payload Tests

Check for boundary testing of request/response sizes:

**Pattern search**:
```bash
grep -ri "large.*payload\|max.*size\|payload.*limit" tests/ perf-tests/
grep -r "Content-Length.*MB\|size.*exceed" tests/
```

**Missing indicators**: No payload size tests, no boundary validation for large inputs

#### Resource Limit Tests

Check for memory, CPU, and connection pool testing:

**Memory limit tests**:
```bash
grep -ri "memory.*limit\|OOM\|heap.*size" tests/ perf-tests/
```

**Connection pool tests**:
```bash
grep -ri "connection.*pool\|max.*connections" tests/ perf-tests/
grep -r "db.*pool\|thread.*pool" tests/
```

**Missing indicators**: No resource consumption monitoring, no limit validation

#### Degradation and Circuit Breaker Tests

Check for behavior under failure conditions:

**Circuit breaker patterns**:
```bash
grep -ri "circuit.*breaker\|fallback\|hystrix" tests/ src/
```

**Timeout tests**:
```bash
grep -ri "timeout.*test\|deadline.*exceed\|context\.WithTimeout" tests/
```

**Degradation patterns**:
```bash
grep -ri "degraded.*mode\|graceful.*degradation\|backpressure" tests/
```

**Missing indicators**: No overload behavior tests, no timeout validation, no circuit breaker tests

#### Throughput Assertions

Check for minimum requests/second requirements:

**k6 throughput checks**:
```bash
grep "http_reqs" perf-tests/*.js | grep -E "rate>|/s'"
```

**Locust RPS assertions**:
```bash
grep -r "requests.*per.*second\|RPS\|req/s" perf-tests/
```

**Missing indicators**: No throughput targets, no requests/second baselines

### 4. Identify Production-Critical Services

Prioritize findings for services that handle production traffic:

**Detection signals**:
- Services with Dockerfile or deployment configs
- API endpoints (routes defined in web frameworks)
- Services mentioned in architecture docs
- High file count or complexity in partition
- Database connections or external API calls

**Severity elevation**: Services in production without performance tests = **critical**

### 5. Generate Findings

For each gap or weakness discovered, create a finding in JSONL format:

```json
{
  "id": "perf-{partition}-{sequence}",
  "skill": "performance-review",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "performance_coverage",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "gap|weakness|missing_smoke",
  "file": "path/to/source or perf test file",
  "test_file": "path/to/perf test or null",
  "line_range": null,
  "title": "One-line summary",
  "description": "Detailed explanation of the gap or weakness",
  "recommendation": "Specific actionable steps to address the finding",
  "evidence": "How this was detected (patterns searched, files examined)",
  "related_findings": [],
  "metadata": {"framework": "k6|locust|go-bench|etc"}
}
```

**Severity Guidelines**:

- **critical**: No performance tests exist for a production service handling user traffic
- **high**: Load tests exist but have no assertions (only verify "runs without crashing"), missing latency thresholds
- **medium**: No payload size boundary tests, no degradation/circuit breaker tests, missing resource limit validation
- **low**: Missing throughput assertions, no resource consumption monitoring in tests, incomplete scenarios

**Category Guidelines**:

- **gap**: Complete absence of performance tests for a service or endpoint
- **weakness**: Performance tests exist but lack critical assertions or coverage
- **missing_smoke**: No basic smoke test for performance-critical paths

### 6. Write Output

Write findings to partition-specific JSONL files:

```bash
# For each partition, create findings file
cat > .test-audit/findings/perf-{partition}.jsonl << 'EOF'
{"id":"perf-auth-001","skill":"performance-review",...}
{"id":"perf-auth-002","skill":"performance-review",...}
EOF
```

Ensure `.test-audit/findings/` directory exists:
```bash
mkdir -p .test-audit/findings
```

### 7. Nested Parallelism Strategy

Apply nested parallelism for large codebases:

**Direct Analysis (< 20 files)**:
- Analyze all files directly in current context
- Write single JSONL output file

**Module-Level Split (20-100 files)**:
- Split by modules/directories within partition
- Spawn child agent per module
- Merge module findings into partition JSONL

**Deep Nesting (100+ files, max depth 3)**:
- Split large modules into sub-modules
- Create hierarchy of analysis tasks
- Merge results up the tree

**Example subagent spawn**:
```bash
# Spawn for large partition
claude-code-agent --task "performance-review for partition: services/billing" \
  --input ".test-audit/codebase-map.json" \
  --output ".test-audit/findings/perf-billing.jsonl"
```

## Examples

### Example 1: k6 Load Test Without Assertions

**Detected k6 test**:
```javascript
// perf-tests/api-load.js
import http from 'k6/http';

export let options = {
  vus: 50,
  duration: '5m',
};

export default function() {
  http.get('https://api.example.com/users');
}
```

**Finding**:
```json
{
  "id": "perf-api-001",
  "skill": "performance-review",
  "partition": "services/api",
  "language": "javascript",
  "dimension": "performance_coverage",
  "severity": "high",
  "effort": "quick",
  "category": "weakness",
  "file": "perf-tests/api-load.js",
  "test_file": "perf-tests/api-load.js",
  "line_range": null,
  "title": "k6 load test has no latency or throughput assertions",
  "description": "The load test simulates 50 concurrent users for 5 minutes but does not validate response times, error rates, or throughput. Test only verifies that requests complete without checking performance characteristics.",
  "recommendation": "Add thresholds to options: http_req_duration: ['p(95)<200', 'p(99)<500'], http_req_failed: ['rate<0.01'], http_reqs: ['rate>100']",
  "evidence": "Found k6 test with options.vus and options.duration but no options.thresholds configuration in perf-tests/api-load.js",
  "related_findings": [],
  "metadata": {"framework": "k6"}
}
```

### Example 2: Missing Performance Tests for Production API

**Source file**: `services/checkout/api.py` (Flask API with payment processing)

**Detection**: Service has Dockerfile, production config, but no performance tests found

**Finding**:
```json
{
  "id": "perf-checkout-001",
  "skill": "performance-review",
  "partition": "services/checkout",
  "language": "python",
  "dimension": "performance_coverage",
  "severity": "critical",
  "effort": "significant",
  "category": "gap",
  "file": "services/checkout/api.py",
  "test_file": null,
  "line_range": null,
  "title": "No performance tests for production checkout service",
  "description": "The checkout service processes payments and handles production traffic but has no load tests, latency validation, or throughput assertions. No tests verify behavior under concurrent checkouts or high load.",
  "recommendation": "Create load tests using k6 or Locust covering: 1) Concurrent checkout scenarios (50+ users), 2) Latency thresholds (p95<500ms), 3) Payment timeout behavior, 4) Database connection pool limits, 5) Circuit breaker activation under load",
  "evidence": "Found Flask routes in services/checkout/api.py, Dockerfile indicates production deployment, no performance test files detected in any framework (k6, Locust, Artillery, pytest-benchmark)",
  "related_findings": [],
  "metadata": {"framework": "flask", "production": true}
}
```

### Example 3: Go Service Missing Benchmark Tests

**Source file**: `pkg/cache/redis.go` (Redis caching layer)

**Detection**: Critical performance-sensitive code with no benchmarks

**Finding**:
```json
{
  "id": "perf-cache-001",
  "skill": "performance-review",
  "partition": "pkg/cache",
  "language": "go",
  "dimension": "performance_coverage",
  "severity": "high",
  "effort": "moderate",
  "category": "gap",
  "file": "pkg/cache/redis.go",
  "test_file": null,
  "line_range": null,
  "title": "No benchmark tests for Redis caching layer",
  "description": "The cache package provides critical read/write operations used across all services but has no benchmark tests validating throughput, latency, or memory allocation patterns.",
  "recommendation": "Add Go benchmark functions in pkg/cache/redis_test.go: BenchmarkGet, BenchmarkSet, BenchmarkGetMulti with b.ReportAllocs() and b.ReportMetric() for tracking ops/sec and allocations per operation",
  "evidence": "Found redis.go with public Get/Set/Delete methods, unit tests exist in redis_test.go but no Benchmark* functions found",
  "related_findings": [],
  "metadata": {"framework": "go-testing"}
}
```

### Example 4: Missing Payload Size Boundary Tests

**Source file**: `api/upload.py` (File upload endpoint)

**Finding**:
```json
{
  "id": "perf-upload-002",
  "skill": "performance-review",
  "partition": "api",
  "language": "python",
  "dimension": "performance_coverage",
  "severity": "medium",
  "effort": "moderate",
  "category": "weakness",
  "file": "api/upload.py",
  "test_file": "tests/test_upload.py",
  "line_range": null,
  "title": "No payload size boundary tests for file upload endpoint",
  "description": "Upload endpoint accepts files but tests only cover small sample files (< 1MB). No tests verify behavior with maximum allowed size (10MB config limit), oversized files (> 10MB), or empty files (0 bytes).",
  "recommendation": "Add boundary tests: 1) File exactly at 10MB limit, 2) File exceeding limit (10MB + 1 byte) expecting 413 error, 3) Empty file (0 bytes), 4) Very large file (100MB) for proper rejection",
  "evidence": "Found MAX_UPLOAD_SIZE=10MB in config.py, tests/test_upload.py contains only small file tests with fixtures < 1MB, no boundary or oversize tests",
  "related_findings": [],
  "metadata": {"max_size": "10MB"}
}
```

## Troubleshooting

### No Performance Test Framework Detected

**Issue**: Codebase has no k6, Locust, JMeter, or other performance test framework.

**Solution**: Report all production services as critical findings with recommendation to add performance testing framework. Include severity justification based on architecture (microservices with external traffic = higher severity).

### Performance Tests in Non-Standard Locations

**Issue**: Performance tests exist but are not in typical directories (tests/, perf/, benchmarks/).

**Solution**: Use Glob with broader patterns: `find . -name "*load*" -o -name "*perf*" -o -name "*bench*"`. Check CI/CD configs (.github/workflows, .gitlab-ci.yml) for test execution commands that reveal non-standard paths.

### Tests Only Check for HTTP 200

**Issue**: Load tests execute requests but only verify status codes, no latency/throughput assertions.

**Solution**: Flag as "high severity weakness" — tests exist but provide false confidence. Recommendation should include specific threshold values (p95, p99, error rate targets).

### Legacy/Deprecated Performance Tests

**Issue**: Old performance test files that reference deleted services or outdated endpoints.

**Solution**: Use test-source-map.json if available to verify test-to-source relationships. Flag orphaned performance tests separately from missing tests. Lower severity if service is deprecated.

### Framework Detection False Positives

**Issue**: k6 or Locust installed but not actually used for load testing (dev dependency only).

**Solution**: Verify actual test file existence, not just package dependency. Require both framework detection and test file patterns to match.

### Performance Tests in Separate Repository

**Issue**: Company policy is to keep performance tests in dedicated repo.

**Solution**: Document this in finding metadata. Check for references in main repo (links in README, CI/CD external test triggers). If evidence exists of external testing, reduce severity and note in description.

### Microservices with Shared Load Tests

**Issue**: Multiple services tested by single load test suite (one k6 script tests API gateway covering all backend services).

**Solution**: Count as partial coverage. Flag individual services as "medium" severity if only covered by gateway-level tests (no service-specific load tests). Recommend service-level performance tests for critical paths.

### No Production-Like Environment for Performance Testing

**Issue**: Service has performance tests but they run against localhost or mock data.

**Solution**: Note in finding that tests exist but may not reflect production behavior. Recommendation should include production-like environment setup or production traffic shadowing.
