---
name: environment-review
description: "Use when reviewing deployment environment compatibility test coverage — checks hardcoded paths, cloud SDK coupling, instance metadata, K8s service discovery, container assumptions, environment variables, resource constraints, health checks, and graceful shutdown for environment-specific test gaps"
allowed-tools: Read, Grep, Glob, Bash
---

# Environment Compatibility Review

This skill analyzes deployment environment compatibility test coverage for a given partition of the codebase. It examines each source file to identify environment-sensitive code patterns (hardcoded paths, cloud SDK coupling, instance metadata, Kubernetes service discovery, container assumptions, environment variables, resource constraints, health checks, and graceful shutdown), then verifies whether tests validate behavior across all target deployment environments. The output is a JSONL file containing findings with severity, effort estimates, and actionable recommendations.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read codebase-map.json, test-source-map.json, source files, and test files | Built-in tool |
| Grep | Search for environment signals, test patterns, and infrastructure files | Built-in tool |
| Glob | Find infrastructure files (Dockerfiles, K8s manifests, IaC) | Built-in tool |
| Bash | Execute environment detection commands | `which bash` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   Environment Compatibility Review Process                  │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Read codebase-map.json        │
                     │  Read test-source-map.json     │
                     │  Extract assigned partition    │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Infrastructure detection:     │
                     │  - Dockerfiles?                │
                     │  - K8s manifests?              │
                     │  - Cloud IaC?                  │
                     │  - Cloud SDK imports?          │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Catalog target environments   │
                     │  based on detected signals     │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Early exit if zero            │
                     │  environment signals found     │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  For each source file:         │
                     │  Grep for environment signals  │
                     │  from references/*.md          │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  For each signal found:        │
                     │  Check test file for coverage  │
                     │  of environment variants       │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Generate findings (JSONL)     │
                     │  dimension: environment_       │
                     │  compatibility                 │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Write to .test-audit/         │
                     │  findings/environment-         │
                     │  {partition}.jsonl             │
                     └────────────────────────────────┘
```

## When to Activate

- User requests environment compatibility test analysis or deployment portability review
- Need to identify gaps in environment-variant test coverage for containerized applications
- Looking for missing tests that validate behavior across Kubernetes, bare-metal, and cloud deployments
- Investigating whether tests validate environment variable handling and resource constraints
- Checking if Kubernetes health checks and graceful shutdown are properly tested
- Part of a comprehensive test audit for multi-environment deployments
- Evaluating test quality before deploying to new environments (cloud migration, K8s adoption)

## Instructions

### 1. Read Codebase and Test-Source Maps

Read both mapping files to understand the codebase structure and test relationships:

```bash
cat .test-audit/codebase-map.json
cat .test-audit/test-source-map.json
```

Extract your assigned partition from the mappings. Each partition entry includes:
- Source files with their test file associations
- Confidence levels (high, medium, low)
- Detection methods used
- Functions already identified as covered

### 2. Infrastructure Detection

Before scanning individual source files, perform a project-level infrastructure scan to identify target deployment environments:

#### Container Signals

```bash
# Docker
find . -name "Dockerfile*" -o -name "docker-compose*.yml" -o -name ".dockerignore" 2>/dev/null

# OCI/Buildah
find . -name "Containerfile" -o -name "*.containerfile" 2>/dev/null
```

#### Kubernetes Signals

```bash
# K8s manifests
find . -name "*.yaml" -path "*/k8s/*" -o -name "*.yaml" -path "*/kubernetes/*" 2>/dev/null
find . -name "*.yaml" -path "*/helm/*" -o -name "*.yaml" -path "*/deploy/*" 2>/dev/null

# K8s config files
find . -name "kustomization.yaml" -o -name "skaffold.yaml" 2>/dev/null
```

#### Cloud Infrastructure-as-Code Signals

```bash
# Terraform
find . -name "*.tf" -o -name "*.tfvars" 2>/dev/null

# CloudFormation
find . -name "template.yaml" -o -name "*.template.json" -path "*/cloudformation/*" 2>/dev/null

# Serverless
find . -name "serverless.yml" -o -name "serverless.yaml" 2>/dev/null

# Pulumi
find . -name "Pulumi.yaml" -o -name "Pulumi.*.yaml" 2>/dev/null
```

#### Cloud SDK Imports

```bash
# AWS SDK
grep -rn -l -E "(import boto3|from boto3|@aws-sdk/|github\.com/aws/aws-sdk)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" 2>/dev/null

# GCP SDK
grep -rn -l -E "(from google\.cloud|@google-cloud/|cloud\.google\.com/go)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" 2>/dev/null

# Azure SDK
grep -rn -l -E "(from azure\.|@azure/|github\.com/Azure/azure-sdk)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" 2>/dev/null
```

### 3. Catalog Target Environments

Based on detected infrastructure signals, catalog which environments the project targets:

**Environment taxonomy:**
- `kubernetes` — K8s manifests or Helm charts found
- `aws` — AWS SDK imports or AWS IaC found
- `gcp` — GCP SDK imports or GCP IaC found
- `azure` — Azure SDK imports or Azure IaC found
- `bare-metal` — No cloud SDK, traditional deployment scripts
- `vm` — No container files, traditional VMs
- `serverless` — Serverless framework or Lambda/Cloud Functions

Record all detected environments. This informs severity assessment:
- Single environment (1 detected) → lower priority
- Multi-environment (2+ detected) → higher priority for compatibility testing

### 4. Early Exit If Zero Signals

If infrastructure detection finds no environment signals:
1. Create a single informational finding noting zero environment sensitivity detected
2. Write to output file
3. Exit early

This prevents wasting time on projects with no deployment environment concerns.

### 5. Analyze Each Source File

For each source file in your partition, scan for environment-specific code patterns using the grep patterns from `references/environment-signals.md`:

#### Signal Type 1: Hardcoded Paths

Paths that assume specific filesystem structure or write locations:

```bash
# Search for hardcoded system paths
grep -n -E '(open|write|mkdir|Path)\(.*["'"'"'](/etc/|/var/run/|/var/lib/|/proc/|/sys/)' source_file
```

**Risk:** Breaks in read-only containers, ephemeral K8s pods, serverless functions.

#### Signal Type 2: Cloud SDK Coupling

Direct use of cloud provider SDKs without abstraction:

```bash
# AWS SDK usage
grep -n -E "(boto3\.|s3_client|dynamodb|lambda_client)" source_file

# GCP SDK usage
grep -n -E "(google\.cloud|storage\.Client|bigquery\.Client)" source_file

# Azure SDK usage
grep -n -E "(azure\.|BlobServiceClient|CosmosClient)" source_file
```

**Risk:** Code cannot run in different cloud providers or bare-metal without changes.

#### Signal Type 3: Instance Metadata

Code that queries cloud instance metadata services:

```bash
# Instance metadata IPs and hostnames
grep -n -E "(169\.254\.169\.254|metadata\.google\.internal|instance-identity/document)" source_file
```

**Risk:** Fails when running outside that specific cloud provider.

#### Signal Type 4: Kubernetes Service Discovery

Code that assumes K8s-specific service discovery mechanisms:

```bash
# K8s DNS and env vars
grep -n -E "(svc\.cluster\.local|_SERVICE_HOST|_SERVICE_PORT|KUBERNETES_SERVICE_HOST)" source_file
```

**Risk:** Cannot resolve services when running outside Kubernetes.

#### Signal Type 5: Container Assumptions

Code that assumes running as PID 1 or reads container-specific system files:

```bash
# Container detection and cgroup reads
grep -n -E "(getpid\(\).*==.*1|/proc/self/cgroup|\.dockerenv|cgroup)" source_file
```

**Risk:** Behavior differs between containerized and non-containerized deployments.

#### Signal Type 6: Environment Variables

Environment variables used without defaults or validation:

```bash
# Python env vars without defaults
grep -n -E "os\.(environ\[|getenv\()[\"'][A-Z_]+[\"']\]?\s*$" --include="*.py" source_file

# JavaScript env vars without defaults
grep -n -E "process\.env\.[A-Z_]+[^|?:]" --include="*.js" --include="*.ts" source_file

# Go env vars without defaults
grep -n -E "os\.Getenv\([\"'][A-Z_]+[\"']\)" --include="*.go" source_file
```

**Risk:** Silent failures or crashes when env vars are missing in different deployment environments.

#### Signal Type 7: Resource Constraints

Hardcoded pool sizes, memory limits, or timeout values:

```bash
# Hardcoded resource values
grep -n -E "(pool_size|max_connections|max_workers|thread_pool|POOL_SIZE)\s*=\s*[0-9]+" source_file
grep -n -E "(max_memory|memory_limit|heap_size)\s*=\s*[0-9]+" source_file
grep -n -E "(timeout|deadline|TTL)\s*=\s*[0-9]+" source_file
```

**Risk:** Values appropriate for one environment may exceed limits in constrained environments (K8s limits, serverless).

#### Signal Type 8: Health Checks

When K8s manifests are present, verify health check endpoints exist:

```bash
# Search for health endpoints in source
grep -n -E "(/health|/ready|/livez|/readyz|/healthz|/ping)" source_file

# Search for health probes in K8s manifests
grep -rn -E "(livenessProbe|readinessProbe|startupProbe)" k8s/ helm/ deploy/ 2>/dev/null
```

**Risk:** K8s cannot determine if pods are healthy, leading to traffic sent to unhealthy pods.

#### Signal Type 9: Graceful Shutdown

Signal handlers for graceful termination:

```bash
# Python SIGTERM handler
grep -n -E "(signal\.signal\(signal\.SIGTERM|atexit\.register)" --include="*.py" source_file

# JavaScript SIGTERM handler
grep -n -E "process\.on\([\"']SIGTERM" --include="*.js" --include="*.ts" source_file

# Go SIGTERM handler
grep -n -E "signal\.Notify.*syscall\.SIGTERM" --include="*.go" source_file

# Java shutdown hook
grep -n -E "Runtime.*addShutdownHook" --include="*.java" source_file
```

**Risk:** When K8s terminates pods, connections are not drained, leading to dropped requests.

### 6. Check Test Coverage for Environment Variants

For each environment signal found in source code, examine the corresponding test file to verify coverage of environment-specific scenarios:

#### Environment Variable Testing

```bash
# Look for mocked/patched env vars in tests
grep -n -E "(monkeypatch.*environ|mock.*env|os\.environ.*test|process\.env.*mock|t\.Setenv)" test_file

# Look for missing env var test cases
grep -n -E "(getenv|process\.env|os\.Getenv).*test" test_file
```

**Coverage criteria:**
- Tests verify behavior when required env vars are missing
- Tests verify behavior when env vars have invalid values
- Tests use different env var values to simulate different environments

#### Filesystem Path Testing

```bash
# Look for filesystem mocking in tests
grep -n -E "(tmp_path|tmpdir|tempfile|mock_open|fakefs)" test_file

# Look for path assumption tests
grep -n -E "(mkdir|write|open.*w)" test_file
```

**Coverage criteria:**
- Tests use temporary directories instead of hardcoded paths
- Tests clean up created files/directories
- Tests verify behavior when paths are read-only

#### Cloud SDK Testing

```bash
# Look for mocked cloud SDK calls
grep -n -E "(mock.*boto3|mock.*storage|mock.*BlobService|patch.*s3|fake.*gcs)" test_file

# Look for tests without cloud mocking
grep -n -E "(boto3\.|google\.cloud|azure\.)" test_file
```

**Coverage criteria:**
- Tests mock all cloud SDK calls (no real AWS/GCP/Azure calls)
- Tests verify behavior when cloud services are unavailable
- Tests verify behavior across different cloud provider responses

#### Container/K8s Environment Testing

```bash
# Look for environment-specific test markers
grep -n -E "(skipIf.*docker|skipUnless.*k8s|requires_docker|requires_k8s|container_test)" test_file

# Look for K8s health check tests
grep -n -E "(test.*health|test.*ready|test.*liveness)" test_file
```

**Coverage criteria:**
- Tests verify health check endpoints return correct status codes
- Tests verify graceful shutdown behavior (SIGTERM handling)
- Tests verify service discovery works (or is properly mocked)

### 7. Generate Findings

For each environment sensitivity gap identified, create a finding object following the schema:

```json
{
  "id": "env-{partition}-{sequence}",
  "skill": "environment-review",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "environment_compatibility",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "gap|weakness",
  "file": "path/to/source.py",
  "test_file": "path/to/test.py or null",
  "line_range": [start, end] or null,
  "title": "One-line summary",
  "description": "Detailed explanation of the environment sensitivity and missing test coverage",
  "recommendation": "Specific actionable steps to add environment-variant test coverage",
  "evidence": "Grep patterns matched, infrastructure files found, test file analysis results",
  "related_findings": [],
  "metadata": {
    "environments_affected": ["kubernetes", "aws", "gcp", "azure", "bare-metal", "vm", "serverless"],
    "signal_type": "hardcoded_path|cloud_sdk|instance_metadata|k8s_discovery|container_assumption|persistent_storage|env_var|resource_constraint|health_check|graceful_shutdown",
    "test_framework": "pytest"
  }
}
```

**Severity Guidelines:**
- **critical**: Cloud SDK used with no abstraction and no environment-specific tests; missing graceful shutdown with K8s manifests present
- **high**: Hardcoded paths that break in containers; persistent storage assumed where ephemeral expected; missing health checks when K8s manifests exist
- **medium**: Environment variables required but not validated/tested for missing values; resource constraints hardcoded; instance metadata queries not tested
- **low**: Resource pool sizes not configurable; minor path assumptions; container detection code not tested

**Effort Guidelines:**
- **quick** (< 1 hour): Add env var validation test, mock single cloud SDK call, add health endpoint test
- **moderate** (1 hour - 1 day): Mock multiple cloud SDK operations, refactor hardcoded paths to use env vars, add graceful shutdown tests
- **significant** (> 1 day): Add abstraction layer for cloud SDK, refactor filesystem assumptions, comprehensive multi-environment test suite

**Category:**
- **gap**: No environment-variant tests exist for environment-sensitive code
- **weakness**: Some tests exist but don't cover all target environments or edge cases

### 8. Write Output

Write all findings to a JSONL file (one JSON object per line):

```bash
cat > .test-audit/findings/environment-{partition}.jsonl << 'EOF'
{"id":"env-auth-001","skill":"environment-review","partition":"auth",...}
{"id":"env-auth-002","skill":"environment-review","partition":"auth",...}
{"id":"env-auth-003","skill":"environment-review","partition":"auth",...}
EOF
```

Each line must be valid JSON. Do not add commas between lines or wrap in array brackets.

## Examples

### Example 1: Hardcoded Path in Container Environment

**Source file:** `services/storage/cache.py`

```python
class DiskCache:
    def __init__(self):
        self.cache_dir = "/var/lib/app/cache"
        os.makedirs(self.cache_dir, exist_ok=True)

    def set(self, key, value):
        path = os.path.join(self.cache_dir, key)
        with open(path, 'w') as f:
            f.write(value)
```

**Infrastructure detected:** Dockerfile, k8s/deployment.yaml

**Test file:** `tests/unit/storage/test_cache.py`

```python
def test_cache_set():
    cache = DiskCache()
    cache.set("key1", "value1")
    assert cache.get("key1") == "value1"
```

**Analysis:**
- Hardcoded path `/var/lib/app/cache` assumes writable filesystem
- K8s deployment detected, but no volume mount in manifest
- Test creates real cache directory in `/var/lib/app/cache` (no mocking)
- No test for read-only filesystem scenario
- No test for missing directory permissions

**Finding:**
```json
{
  "id": "env-storage-001",
  "skill": "environment-review",
  "partition": "storage",
  "language": "python",
  "dimension": "environment_compatibility",
  "severity": "high",
  "effort": "moderate",
  "category": "gap",
  "file": "services/storage/cache.py",
  "test_file": "tests/unit/storage/test_cache.py",
  "line_range": [3, 4],
  "title": "DiskCache uses hardcoded path incompatible with K8s ephemeral storage",
  "description": "Cache directory is hardcoded to /var/lib/app/cache with no configuration option. K8s deployment.yaml detected but no PersistentVolumeClaim found. In K8s, this path will be ephemeral and data will be lost on pod restart. Tests create real directories at hardcoded path instead of using tmpdir, missing the read-only filesystem scenario common in container deployments.",
  "recommendation": "1. Make cache_dir configurable via CACHE_DIR env var with default. 2. Update tests to use pytest tmp_path fixture instead of hardcoded path. 3. Add test case that verifies graceful fallback when directory creation fails (read-only filesystem). 4. Either add PersistentVolumeClaim to K8s manifest or document that cache is ephemeral.",
  "evidence": "Grep found hardcoded '/var/lib/app/cache' at line 3. Infrastructure detection found Dockerfile and k8s/deployment.yaml but no PVC definition. Test file uses DiskCache() without mocking filesystem, no tmp_path fixture usage found.",
  "related_findings": ["env-storage-002"],
  "metadata": {
    "environments_affected": ["kubernetes", "bare-metal"],
    "signal_type": "hardcoded_path",
    "test_framework": "pytest"
  }
}
```

### Example 2: AWS SDK Coupling Without Abstraction

**Source file:** `services/notifications/sender.py`

```python
import boto3

class NotificationSender:
    def __init__(self):
        self.sns = boto3.client('sns')
        self.topic_arn = os.environ['SNS_TOPIC_ARN']

    def send(self, message):
        self.sns.publish(
            TopicArn=self.topic_arn,
            Message=message
        )
```

**Infrastructure detected:** terraform/sns.tf (AWS), docker-compose.yml

**Test file:** `tests/unit/notifications/test_sender.py`

```python
def test_send_notification():
    sender = NotificationSender()
    sender.send("Test message")
    # No assertions, just checks it doesn't crash
```

**Analysis:**
- Direct boto3 usage with no abstraction layer
- Terraform shows AWS deployment, but docker-compose suggests local dev too
- Test file makes real AWS SNS calls (no mocking)
- No test for missing SNS_TOPIC_ARN env var
- No test for SNS publish failures

**Finding:**
```json
{
  "id": "env-notifications-001",
  "skill": "environment-review",
  "partition": "notifications",
  "language": "python",
  "dimension": "environment_compatibility",
  "severity": "critical",
  "effort": "significant",
  "category": "gap",
  "file": "services/notifications/sender.py",
  "test_file": "tests/unit/notifications/test_sender.py",
  "line_range": [4, 11],
  "title": "NotificationSender tightly coupled to AWS SNS with no environment-agnostic tests",
  "description": "Direct boto3.client('sns') usage with no abstraction layer. Code cannot run in non-AWS environments without modification. Tests make real AWS SNS API calls (no mocking detected), meaning tests fail in local development without AWS credentials. Required env var SNS_TOPIC_ARN has no default or validation, causing cryptic errors when missing.",
  "recommendation": "1. Add abstraction layer: create NotificationService interface with SNSNotificationService and LocalNotificationService implementations. 2. Mock boto3 client in tests using moto or unittest.mock. 3. Add test case for missing SNS_TOPIC_ARN that expects clear error message. 4. Add test case for SNS publish failure (throttling, invalid ARN). 5. Document AWS-specific deployment requirements.",
  "evidence": "Grep found 'import boto3' and 'boto3.client' at lines 1, 5. Test file analysis shows no mock/patch of boto3 (grep 'mock|patch' returned zero matches). Infrastructure detection found terraform/sns.tf (AWS-specific) and docker-compose.yml (local dev), indicating multi-environment deployment.",
  "related_findings": ["env-notifications-002"],
  "metadata": {
    "environments_affected": ["aws", "bare-metal", "gcp", "azure"],
    "signal_type": "cloud_sdk",
    "test_framework": "pytest"
  }
}
```

### Example 3: Missing Graceful Shutdown for Kubernetes

**Source file:** `services/api/server.py`

```python
from flask import Flask

app = Flask(__name__)

@app.route('/health')
def health():
    return {'status': 'healthy'}, 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

**Infrastructure detected:** k8s/deployment.yaml with livenessProbe, Dockerfile

**K8s manifest:** `k8s/deployment.yaml`

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
terminationGracePeriodSeconds: 30
```

**Test file:** `tests/unit/api/test_server.py`

```python
def test_health_endpoint():
    client = app.test_client()
    response = client.get('/health')
    assert response.status_code == 200
    assert response.json['status'] == 'healthy'
```

**Analysis:**
- K8s deployment has terminationGracePeriodSeconds: 30
- No SIGTERM signal handler registered in server code
- Health endpoint tested, but no test for graceful shutdown behavior
- When K8s terminates pod, Flask immediately exits without draining connections

**Finding:**
```json
{
  "id": "env-api-001",
  "skill": "environment-review",
  "partition": "api",
  "language": "python",
  "dimension": "environment_compatibility",
  "severity": "critical",
  "effort": "moderate",
  "category": "gap",
  "file": "services/api/server.py",
  "test_file": "tests/unit/api/test_server.py",
  "line_range": [1, 11],
  "title": "Flask server missing graceful shutdown for K8s pod termination",
  "description": "K8s deployment.yaml sets terminationGracePeriodSeconds: 30 but server has no SIGTERM handler. When K8s terminates the pod (during rollout, scale-down, or node drain), Flask immediately exits without draining in-flight requests, causing 502 errors for clients. Health endpoint exists and is tested, but graceful shutdown behavior is not implemented or tested.",
  "recommendation": "1. Add SIGTERM signal handler that stops accepting new requests and waits for in-flight requests to complete. 2. Add readinessProbe to K8s manifest (separate from livenessProbe) that returns 503 during shutdown. 3. Add test that sends SIGTERM and verifies server completes in-flight requests before exiting. 4. Add test that verifies health endpoint returns 503 after SIGTERM received.",
  "evidence": "Grep for 'signal.signal(signal.SIGTERM' in source returned zero matches. K8s manifest at k8s/deployment.yaml line 12 shows terminationGracePeriodSeconds: 30. Test file has health endpoint test but grep for 'SIGTERM|shutdown|graceful' in tests returned zero matches.",
  "related_findings": [],
  "metadata": {
    "environments_affected": ["kubernetes"],
    "signal_type": "graceful_shutdown",
    "test_framework": "pytest"
  }
}
```

## Troubleshooting

### No Infrastructure Signals Detected

**Problem:** Project has Dockerfile but infrastructure detection returns zero results.

**Solution:**
- Verify find/grep commands work in the project directory (permissions, symlinks)
- Check for non-standard file naming (Dockerfile.production, Dockerfile-dev)
- Expand search patterns to include additional variants
- If truly no infrastructure exists, document this in summary and exit early

### Too Many False Positives

**Problem:** Grep finds environment-sensitive patterns that are actually safe (e.g., hardcoded paths in test fixtures).

**Solution:**
- Refine grep patterns to exclude test directories: `--exclude-dir=tests`
- Check context around matches to determine if they are in test-only code
- Lower severity for patterns found in non-critical code paths
- Document patterns that generate false positives and adjust grep exclusions

### Cloud SDK Mocking Not Recognized

**Problem:** Tests use cloud SDK mocks but are flagged as missing mocks.

**Solution:**
- Expand mock detection patterns to include framework-specific mocks: `moto`, `localstack`, `fake-gcs-server`
- Search for test fixtures that provide pre-configured mock clients
- Check for environment-specific test markers that indicate cloud SDK mocking
- If tests use real cloud services in CI, note this in finding but lower severity

### Multi-Cloud Projects

**Problem:** Project uses AWS and GCP SDKs, but only AWS tests exist.

**Solution:**
- Separate findings by cloud provider: one for AWS coverage, one for GCP gaps
- Check if abstraction layer exists that would make provider-specific tests less critical
- Higher severity for missing tests on the production cloud provider
- Recommend integration tests that validate abstraction layer works with both providers

### Health Checks in Non-K8s Code

**Problem:** Health endpoint exists but project has no K8s manifests.

**Solution:**
- Check for other orchestrators: Docker Swarm, Nomad, AWS ECS task health checks
- If no orchestrator found, health endpoint is informational (lower priority)
- Still validate that health endpoint is tested for correctness
- Graceful shutdown is still valuable even outside K8s (load balancer draining)

### Generated or Vendored Code

**Problem:** Cloud SDK imports found in vendored/generated code that shouldn't be tested.

**Solution:**
- Identify generated code by path patterns: `*_pb2.py`, `vendor/`, `node_modules/`, `.generated.go`
- Skip generated files from environment signal detection
- Document skipped files in findings summary
- Focus analysis on application code that directly uses cloud SDKs
