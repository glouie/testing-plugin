# Performance Test Patterns Reference

This document provides detection patterns for performance testing frameworks, assertion types, and anti-patterns. Use these patterns when analyzing codebases for performance test coverage.

## Performance Test Frameworks

### k6 (JavaScript/TypeScript)

**File Patterns**:
- `*.k6.js`, `*-load.js`, `perf-tests/*.js`
- Files in `performance/`, `load-tests/`, `k6/` directories

**Framework Detection**:
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
```

**Load Configuration**:
```javascript
export let options = {
  vus: 50,                    // Virtual users
  duration: '5m',             // Test duration
  stages: [                   // Ramp pattern
    { duration: '1m', target: 50 },
    { duration: '3m', target: 50 },
    { duration: '1m', target: 0 },
  ],
};
```

**Assertions (Thresholds)**:
```javascript
export let options = {
  thresholds: {
    'http_req_duration': ['p(95)<200', 'p(99)<500'],  // Latency percentiles
    'http_req_failed': ['rate<0.01'],                  // Error rate
    'http_reqs': ['rate>100'],                         // Throughput
  },
};
```

**Check Patterns**:
```javascript
check(response, {
  'status is 200': (r) => r.status === 200,
  'response time < 200ms': (r) => r.timings.duration < 200,
});
```

**Anti-Pattern Detection**:
- Load test with no `thresholds` object → Missing assertions
- `options.vus` and `options.duration` present but no checks → Runs load but doesn't validate

---

### Locust (Python)

**File Patterns**:
- `locustfile.py`, `locust_*.py`
- Files in `locust/`, `load-tests/`, `performance/` directories

**Framework Detection**:
```python
from locust import HttpUser, task, between
from locust import LoadTestShape
```

**User Behavior Class**:
```python
class UserBehavior(HttpUser):
    wait_time = between(1, 3)  # Think time between requests

    @task(3)  # Weight: executes 3x more often than other tasks
    def get_users(self):
        self.client.get("/api/users")
```

**Assertions**:
```python
with self.client.get("/api/users", catch_response=True) as response:
    if response.elapsed.total_seconds() > 0.5:
        response.failure("Request took too long")
    if response.status_code != 200:
        response.failure(f"Got status {response.status_code}")
```

**Load Shape (Ramp Pattern)**:
```python
class StagesShape(LoadTestShape):
    stages = [
        {"duration": 60, "users": 10, "spawn_rate": 1},
        {"duration": 180, "users": 50, "spawn_rate": 5},
    ]
```

**Anti-Pattern Detection**:
- `@task` methods with no `catch_response=True` and no response validation
- Only checking `response.status_code == 200`, no latency checks
- No `response.failure()` calls anywhere in test file

---

### Go Benchmarks

**File Patterns**:
- `*_test.go` files containing `Benchmark` functions
- Typically co-located with source files

**Framework Detection**:
```go
import "testing"

func BenchmarkFunctionName(b *testing.B) {
    // ...
}
```

**Basic Benchmark**:
```go
func BenchmarkRedisGet(b *testing.B) {
    cache := NewCache()
    b.ResetTimer()  // Reset before measurement

    for i := 0; i < b.N; i++ {
        cache.Get("key")
    }
}
```

**Memory Allocation Tracking**:
```go
func BenchmarkProcessData(b *testing.B) {
    b.ReportAllocs()  // Track allocations per operation

    for i := 0; i < b.N; i++ {
        ProcessData(testData)
    }
}
```

**Custom Metrics**:
```go
func BenchmarkThroughput(b *testing.B) {
    ops := 0
    b.ResetTimer()

    for i := 0; i < b.N; i++ {
        processRequest()
        ops++
    }

    b.ReportMetric(float64(ops)/b.Elapsed().Seconds(), "ops/sec")
}
```

**Sub-Benchmarks (Scenarios)**:
```go
func BenchmarkCache(b *testing.B) {
    b.Run("Get", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            cache.Get("key")
        }
    })

    b.Run("Set", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            cache.Set("key", "value")
        }
    })
}
```

**Race Condition Testing**:
```bash
go test -race -bench=. ./...
```

**Anti-Pattern Detection**:
- Benchmark without `b.ResetTimer()` before loop → Includes setup time
- No `b.ReportAllocs()` for memory-sensitive code → Missing memory metrics
- Benchmarks that don't use `b.N` loop → Not using testing framework correctly

---

### pytest-benchmark (Python)

**File Patterns**:
- `test_*.py` or `*_test.py` files with `benchmark` fixture
- Files in `benchmarks/`, `tests/performance/` directories

**Framework Detection**:
```python
import pytest

def test_function(benchmark):
    result = benchmark(function_to_test, arg1, arg2)
```

**Basic Benchmark**:
```python
def test_api_call(benchmark):
    result = benchmark(api_client.get, "/users")
    assert result.status_code == 200
```

**Parametrized Benchmarks**:
```python
@pytest.mark.parametrize("size", [10, 100, 1000])
def test_process_data(benchmark, size):
    data = generate_data(size)
    result = benchmark(process_data, data)
```

**Pedantic Mode (Precise Timing)**:
```python
def test_precise_timing(benchmark):
    @benchmark.pedantic
    def inner():
        expensive_operation()

    inner()
```

**Assertions on Performance**:
```python
def test_performance_threshold(benchmark):
    result = benchmark(function_under_test)
    assert benchmark.stats['mean'] < 0.5  # Must complete in < 500ms
```

**Anti-Pattern Detection**:
- Using `benchmark` fixture but not asserting on results
- No `benchmark.stats` validation (only functional correctness checked)
- Benchmarks without parametrization for different data sizes

---

### Artillery (Node.js)

**File Patterns**:
- `artillery.yml`, `artillery.yaml`, `*.artillery.yml`
- Files in `artillery/`, `load-tests/` directories

**Framework Detection**:
```yaml
config:
  target: "https://api.example.com"
  phases:
    - duration: 60
      arrivalRate: 10
```

**Scenarios**:
```yaml
scenarios:
  - name: "User flow"
    flow:
      - get:
          url: "/api/users"
      - post:
          url: "/api/login"
          json:
            username: "test"
            password: "pass"
```

**Assertions (using expect plugin)**:
```yaml
config:
  plugins:
    expect: {}

scenarios:
  - flow:
      - get:
          url: "/api/users"
          expect:
            - statusCode: 200
            - contentType: json
            - hasProperty: data
            - maxResponseTime: 200  # Latency threshold
```

**Anti-Pattern Detection**:
- `phases` configured but no `expect` plugin → No assertions
- Scenarios with only status code checks, no `maxResponseTime`

---

### JMeter (XML)

**File Patterns**:
- `*.jmx` files (JMeter Test Plan XML)

**Framework Detection**:
```xml
<jmeterTestPlan>
  <hashTree>
    <TestPlan>
```

**Thread Group (Load Pattern)**:
```xml
<ThreadGroup>
  <intProp name="ThreadGroup.num_threads">50</intProp>
  <intProp name="ThreadGroup.ramp_time">30</intProp>
  <longProp name="ThreadGroup.duration">300</longProp>
</ThreadGroup>
```

**Response Assertions**:
```xml
<ResponseAssertion>
  <stringProp name="Assertion.test_field">Assertion.response_code</stringProp>
  <stringProp name="Assertion.test_type">8</stringProp>
  <stringProp>200</stringProp>
</ResponseAssertion>
```

**Duration Assertions (Latency Threshold)**:
```xml
<DurationAssertion>
  <longProp name="DurationAssertion.duration">500</longProp>
</DurationAssertion>
```

**Anti-Pattern Detection**:
- Thread groups with no assertions → Runs load but doesn't validate
- Only response code assertions, no duration assertions

---

### Gatling (Scala)

**File Patterns**:
- `*Simulation.scala` files
- Files in `gatling/`, `src/test/scala/` directories

**Framework Detection**:
```scala
import io.gatling.core.Predef._
import io.gatling.http.Predef._

class UserSimulation extends Simulation {
```

**Scenario Definition**:
```scala
val scn = scenario("User Journey")
  .exec(http("Get Users")
    .get("/api/users")
    .check(status.is(200)))
```

**Load Pattern**:
```scala
setUp(
  scn.inject(
    rampUsers(50) during (30 seconds),
    constantUsersPerSec(20) during (5 minutes)
  )
)
```

**Assertions**:
```scala
setUp(scn.inject(...))
  .assertions(
    global.responseTime.percentile(95).lt(200),
    global.successfulRequests.percent.gt(99)
  )
```

**Anti-Pattern Detection**:
- Simulations with `setUp()` but no `.assertions()` chain
- Only `status.is()` checks, no response time checks

---

### Apache Bench (ab)

**File Patterns**:
- Shell scripts containing `ab` commands
- Makefile targets with `ab` invocations
- CI/CD pipeline scripts

**Framework Detection**:
```bash
ab -n 1000 -c 50 http://api.example.com/users
```

**Common Options**:
- `-n`: Total number of requests
- `-c`: Concurrency level (concurrent requests)
- `-t`: Time limit for test (alternative to `-n`)
- `-p`: POST data file
- `-T`: Content-Type header

**Anti-Pattern Detection**:
- `ab` command with no output parsing or validation
- No follow-up checks on response metrics (time per request, failed requests)
- No baseline comparison (just runs and discards results)

---

## Performance Test Coverage Dimensions

### 1. Load Testing

**What to Look For**:
- Virtual user / thread / concurrency configuration
- Duration or request count specifications
- Ramp-up patterns (gradual load increase)

**Good Examples**:
```javascript
// k6
options: { vus: 50, duration: '5m' }
```

```python
# Locust
class MyUser(HttpUser):
    wait_time = between(1, 3)
```

```bash
# ab
ab -n 10000 -c 100 http://api.example.com/
```

**Missing Indicators**:
- Tests that only run requests sequentially (no concurrency)
- No duration or iteration count specified
- Only manual/ad-hoc load testing (no automated tests)

---

### 2. Latency Assertions

**What to Look For**:
- Percentile thresholds (p50, p95, p99)
- Maximum response time checks
- Response time distribution validation

**Good Examples**:
```javascript
// k6
thresholds: {
  'http_req_duration': ['p(95)<200', 'p(99)<500']
}
```

```python
# Locust
if response.elapsed.total_seconds() > 0.5:
    response.failure("Too slow")
```

```yaml
# Artillery
expect:
  - maxResponseTime: 200
```

**Missing Indicators**:
- Load tests with no timing checks
- Only average response time (no percentiles)
- Tests that check status code but not latency

---

### 3. Throughput Assertions

**What to Look For**:
- Requests per second (RPS) minimums
- Operations per second targets
- Transaction rate validation

**Good Examples**:
```javascript
// k6
thresholds: {
  'http_reqs': ['rate>100']  // Minimum 100 req/s
}
```

```go
// Go benchmark
b.ReportMetric(float64(ops)/b.Elapsed().Seconds(), "ops/sec")
```

**Missing Indicators**:
- No RPS targets defined
- No throughput baselines
- Tests run without rate validation

---

### 4. Payload Size Boundaries

**What to Look For**:
- Tests with maximum allowed payload sizes
- Tests exceeding size limits (expecting errors)
- Empty/minimal payload tests
- Very large payload handling

**Good Examples**:
```python
# Test at exact limit
def test_max_upload():
    file = create_file(size=10*1024*1024)  # 10MB
    response = client.post("/upload", files={"file": file})
    assert response.status_code == 200

# Test exceeding limit
def test_oversized_upload():
    file = create_file(size=10*1024*1024 + 1)  # 10MB + 1 byte
    response = client.post("/upload", files={"file": file})
    assert response.status_code == 413
```

**Missing Indicators**:
- No tests with large payloads
- No boundary tests (exact limit, just over limit)
- Configuration defines max size but tests don't validate it

---

### 5. Resource Consumption

**What to Look For**:
- Memory allocation tracking
- CPU usage monitoring
- Connection pool limit tests
- File descriptor / handle limits

**Good Examples**:
```go
// Memory tracking
func BenchmarkProcess(b *testing.B) {
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        ProcessData(data)
    }
}
```

```python
# Connection pool limit
def test_connection_pool_exhaustion():
    with pytest.raises(PoolTimeout):
        connections = [get_db_connection() for _ in range(101)]  # Pool max = 100
```

**Missing Indicators**:
- No memory profiling in performance tests
- No connection pool limit validation
- No tests for resource exhaustion scenarios

---

### 6. Degradation / Circuit Breaker Testing

**What to Look For**:
- Behavior under overload
- Circuit breaker activation
- Timeout handling
- Graceful degradation
- Fallback mechanisms

**Good Examples**:
```python
# Circuit breaker test
def test_circuit_opens_on_failures():
    for _ in range(5):  # Trigger threshold
        client.get("/failing-endpoint")

    response = client.get("/failing-endpoint")
    assert response.status_code == 503  # Circuit open
```

```go
// Timeout test
func TestAPITimeout(t *testing.T) {
    ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
    defer cancel()

    _, err := client.GetWithContext(ctx, "/slow-endpoint")
    assert.ErrorIs(t, err, context.DeadlineExceeded)
}
```

**Missing Indicators**:
- No overload behavior tests
- No timeout configuration tests
- No circuit breaker validation
- No fallback mechanism tests

---

## Anti-Patterns to Detect

### 1. Tests Without Assertions

**Pattern**:
```javascript
// BAD: Runs load but doesn't check results
export default function() {
  http.get('https://api.example.com/users');
  // No checks, no thresholds
}
```

**Detection**: Load test configuration present but no assertion/threshold/check patterns

**Recommendation**: Add thresholds, checks, or assertions to validate performance characteristics

---

### 2. Only Status Code Checks

**Pattern**:
```python
# BAD: Only checks for success, not performance
@task
def get_users(self):
    response = self.client.get("/api/users")
    assert response.status_code == 200
    # No latency check, no content validation
```

**Detection**: Response validation only checks status codes, no timing or content checks

**Recommendation**: Add latency thresholds, content validation, and response time monitoring

---

### 3. Hardcoded Performance Thresholds

**Pattern**:
```javascript
// BAD: Magic numbers, may be stale
thresholds: {
  'http_req_duration': ['p(95)<50']  // Was this ever actually achievable?
}
```

**Detection**: Extremely tight thresholds that may not reflect current system capabilities

**Recommendation**: Baseline current performance, set realistic thresholds, document rationale

---

### 4. No Concurrent Scenarios

**Pattern**:
```python
# BAD: Only tests single-threaded access
def test_api_performance():
    for i in range(100):
        response = client.get("/api/users")
        assert response.status_code == 200
```

**Detection**: Loop-based tests without actual concurrency (no threads, async, or load test framework)

**Recommendation**: Use proper load testing framework with concurrent virtual users

---

### 5. Missing Ramp-Up

**Pattern**:
```javascript
// BAD: Immediate full load (unrealistic)
options: {
  vus: 1000,
  duration: '10m'
}
```

**Detection**: Load test goes to max users immediately (no stages/ramp)

**Recommendation**: Add gradual ramp-up to simulate realistic traffic patterns

---

### 6. No Baseline Comparison

**Pattern**:
```bash
# BAD: Runs benchmark but doesn't compare to previous results
go test -bench=. ./...
# Output discarded, no regression detection
```

**Detection**: Benchmark tests run but results not saved or compared

**Recommendation**: Store benchmark results, use comparison tools

---

## Language-Specific Detection Commands

### Python Projects
```bash
# Find Locust tests
find . -name "locustfile.py" -o -name "locust_*.py"
grep -r "class.*HttpUser" --include="*.py" tests/

# Find pytest-benchmark
grep -r "@pytest.mark.benchmark" --include="*test*.py"
```

### JavaScript/TypeScript Projects
```bash
# Find k6 tests
find . -name "*.k6.js" -o -path "*/perf-tests/*.js"
grep -r "import.*from 'k6'" --include="*.js"

# Find Artillery tests
find . -name "*.artillery.yml"
```

### Go Projects
```bash
# Find benchmark tests
grep -r "func Benchmark" --include="*_test.go"
grep -r "b.ReportAllocs" --include="*_test.go"

# Check for race testing
grep -r "go test.*-race" Makefile .github/ scripts/
```

### Java Projects
```bash
# Find JMeter test plans
find . -name "*.jmx"

# Find Gatling simulations
find . -name "*Simulation.scala"
```

### Shell Scripts
```bash
# Find Apache Bench usage
grep -r "ab -n" --include="*.sh" Makefile
```

---

## Detection Confidence Levels

**High Confidence**:
- Framework-specific files present (locustfile.py, *.jmx, etc.)
- Import statements from performance testing libraries
- Explicit load configuration (vus, duration, threads)

**Medium Confidence**:
- Test files with "perf", "load", "bench" in name
- Performance-related assertions in regular test files
- Shell scripts with load testing commands

**Low Confidence**:
- Comments mentioning performance testing
- Manual testing documentation
- Performance monitoring in production (not tests)

**Not Performance Tests**:
- Unit tests that happen to measure time
- Profiling during development (not automated tests)
- Monitoring dashboards (observability, not testing)
