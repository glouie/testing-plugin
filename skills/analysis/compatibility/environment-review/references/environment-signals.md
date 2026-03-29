# Environment Signal Patterns

Grep patterns for detecting deployment-environment-sensitive code. Organized by signal type.

## Infrastructure File Detection

Before scanning source files, detect which environments the project targets:

```bash
# Container signals
find . -name "Dockerfile*" -o -name "docker-compose*.yml" -o -name ".dockerignore" 2>/dev/null
# Kubernetes signals
find . -name "*.yaml" -path "*/k8s/*" -o -name "*.yaml" -path "*/helm/*" -o -name "*.yaml" -path "*/deploy/*" 2>/dev/null
# Cloud IaC signals
find . -name "*.tf" -o -name "serverless.yml" -o -name "template.yaml" -o -name "Pulumi.*" 2>/dev/null
```

## Hardcoded Paths

| Pattern | Risk | Environments Affected |
|---|---|---|
| `"/etc/"` | Config location assumption | Containers (read-only), serverless |
| `"/var/run/"` | Runtime directory assumption | Containers, K8s |
| `"/var/lib/"` | Data directory assumption | Ephemeral containers |
| `"/tmp/"` with writes | Temp space assumption | Serverless (limited), K8s (ephemeral) |
| `"/proc/"` | Linux-specific procfs | Non-Linux containers, VMs |
| `"/sys/"` | Linux sysfs | Non-Linux environments |

**Grep command:**
```bash
grep -rn -E '(open|write|mkdir|Path)\(.*["'"'"'](/etc/|/var/run/|/var/lib/|/proc/|/sys/)' --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.java" --include="*.rb"
```

## Cloud SDK Coupling

| Language | Pattern | Provider |
|---|---|---|
| Python | `import boto3` or `from boto3` | AWS |
| Python | `from google\.cloud` | GCP |
| Python | `from azure\.` | Azure |
| JavaScript | `@aws-sdk/` | AWS |
| JavaScript | `@google-cloud/` | GCP |
| JavaScript | `@azure/` | Azure |
| Go | `"github.com/aws/aws-sdk-go` | AWS |
| Go | `"cloud.google.com/go` | GCP |
| Go | `"github.com/Azure/azure-sdk` | Azure |

**Grep command:**
```bash
grep -rn -E "(import boto3|from boto3|from google\.cloud|from azure\.|require\([\"']@aws-sdk|require\([\"']@google-cloud|require\([\"']@azure|\"github\.com/aws/aws-sdk|\"cloud\.google\.com/go|\"github\.com/Azure/azure-sdk)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go"
```

## Instance Metadata

| Pattern | Provider |
|---|---|
| `169\.254\.169\.254` | AWS / GCP / Azure IMDS |
| `metadata\.google\.internal` | GCP |
| `instance-identity/document` | AWS |

**Grep command:**
```bash
grep -rn -E "(169\.254\.169\.254|metadata\.google\.internal|instance-identity/document)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.java" --include="*.rb"
```

## Kubernetes Service Discovery

| Pattern | Risk |
|---|---|
| `svc\.cluster\.local` | K8s DNS — fails outside K8s |
| `_SERVICE_HOST` env var pattern | K8s injected env vars |
| `_SERVICE_PORT` env var pattern | K8s injected env vars |
| `KUBERNETES_SERVICE_HOST` | Assumes running in K8s pod |

**Grep command:**
```bash
grep -rn -E "(svc\.cluster\.local|_SERVICE_HOST|_SERVICE_PORT|KUBERNETES_SERVICE_HOST)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.java" --include="*.rb"
```

## Container Assumptions

| Pattern | Risk |
|---|---|
| `os\.getpid\(\) == 1` or PID 1 checks | Container init process assumption |
| `/proc/self/cgroup` | Container detection via cgroups |
| `cgroup` reads | Resource limit detection |
| `/.dockerenv` | Docker-specific detection |

**Grep command:**
```bash
grep -rn -E "(getpid\(\).*==.*1|/proc/self/cgroup|\.dockerenv|cgroup)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go"
```

## Environment Variables

Look for required env vars without defaults or validation:

```bash
# Env var reads without defaults
grep -rn -E "os\.(environ\[|getenv\()[\"'][A-Z_]+[\"']\]?\s*$" --include="*.py"
grep -rn -E "process\.env\.[A-Z_]+[^|?:]" --include="*.js" --include="*.ts"
grep -rn -E "os\.Getenv\([\"'][A-Z_]+[\"']\)" --include="*.go"
```

## Resource Constraints

| Pattern | Risk |
|---|---|
| Hardcoded pool sizes (e.g., `pool_size=20`) | May exceed K8s/serverless limits |
| Hardcoded memory values (e.g., `max_memory=1024`) | May exceed container limits |
| Hardcoded timeout values | May be too long/short for environment |
| Hardcoded connection limits | May not match environment capacity |

**Grep command:**
```bash
grep -rn -E "(pool_size|max_connections|max_workers|thread_pool|POOL_SIZE)\s*=\s*[0-9]+" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.java"
```

## Health Checks

When K8s manifests are present, check for health endpoints:

```bash
# Look for health/ready endpoints in source
grep -rn -E "(/health|/ready|/livez|/readyz|/healthz|/ping)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go"
# Look for health probes in K8s manifests
grep -rn -E "(livenessProbe|readinessProbe|startupProbe)" k8s/ helm/ deploy/ 2>/dev/null
```

## Graceful Shutdown

| Language | Pattern | What to look for |
|---|---|---|
| Python | `signal\.signal\(signal\.SIGTERM` | SIGTERM handler registered |
| Python | `atexit\.register` | Cleanup on exit |
| JavaScript | `process\.on\(["']SIGTERM` | SIGTERM handler |
| Go | `signal\.Notify.*syscall\.SIGTERM` | SIGTERM listener |
| Java | `Runtime.*addShutdownHook` | JVM shutdown hook |

**Grep command:**
```bash
grep -rn -E "(signal\.signal\(signal\.SIGTERM|atexit\.register|process\.on\([\"']SIGTERM|signal\.Notify.*SIGTERM|addShutdownHook)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.java"
```

## Test Coverage Patterns

When checking if environment variants are tested, look for:

```bash
# Mocked env vars in tests
grep -rn -E "(monkeypatch.*environ|mock.*env|os\.environ.*test|process\.env.*mock|t\.Setenv)" --include="*test*"
# Environment-specific test markers
grep -rn -E "(skipIf.*docker|skipUnless.*k8s|requires_docker|requires_k8s)" --include="*test*"
# Filesystem mock/tmp usage
grep -rn -E "(tmp_path|tmpdir|tempfile|mock_open|fakefs)" --include="*test*"
```
