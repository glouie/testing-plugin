---
name: scoring-profile
description: "Use when determining adaptive scorecard weights based on codebase archetype, or when user wants to override default scoring weights"
allowed-tools: Read, Bash
---

# Scoring Profile Skill

Analyzes codebase architecture and determines appropriate test quality scoring weights based on project archetype.
This skill reads the codebase map, detects the project type (API service, web app, library, etc.), and applies
archetype-specific weight profiles to emphasize the most relevant quality dimensions.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read codebase-map.json and scoring-rubric reference | Available by default |
| Bash | Write scoring-profile.json output | Available by default |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Scoring Profile Generation                      │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 1: Read .test-audit/codebase-map.json                         │
│  - Frameworks, languages, project structure                          │
│  - Entry points, API definitions, components                         │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 2: Detect Project Archetype                                   │
│  - API service: REST endpoints, OpenAPI specs, API frameworks        │
│  - Web app: UI templates, frontend + backend components              │
│  - Library/SDK: Package files, public API, documentation             │
│  - Data pipeline: ETL patterns, queues, data processing              │
│  - CLI tool: Command parser, main entry, commands directory          │
│  - Microservices: Multiple services, independent configs             │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 3: Apply Archetype Weight Profile                             │
│  - Look up weights from scoring-rubric.md                            │
│  - Adjust emphasis on relevant dimensions                            │
│  - Generate justification for archetype selection                    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 4: Apply User Overrides (if any)                              │
│  - Custom archetype selection                                        │
│  - Individual dimension weight adjustments                           │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 5: Write .test-audit/scoring-profile.json                     │
│  - Archetype, confidence, justification                              │
│  - Final weights for all 12 dimensions                               │
│  - User overrides metadata                                           │
└─────────────────────────────────────────────────────────────────────┘
```

## When to Activate

Use this skill when:
- User requests "determine scoring profile" or "set up scoring weights"
- Beginning a test audit workflow that requires dimension weighting
- User wants to understand how their project type affects scoring
- User wants to override default weights for specific dimensions
- Switching between different project archetypes for comparison

## Instructions

### 1. Read Codebase Map

Read the codebase architecture analysis:

```bash
cat .test-audit/codebase-map.json
```

Extract key signals:
- **frameworks**: Web frameworks (Flask, Django, Express, Rails), API frameworks (FastAPI, GraphQL)
- **languages**: Primary language and ecosystem
- **structure.endpoints**: REST endpoints, GraphQL resolvers
- **structure.components**: UI components, frontend frameworks
- **structure.entry_points**: CLI entry points, main functions
- **structure.api_specs**: OpenAPI/Swagger definitions
- **structure.services**: Multiple service directories or configs

### 2. Detect Archetype

Apply detection logic based on codebase signals:

#### API Service
**Indicators:**
- API frameworks (FastAPI, Express, Flask with blueprints)
- OpenAPI/Swagger spec files
- REST endpoint definitions (routes, controllers)
- Minimal or no frontend templates
- Database models with serializers

**Example signals:**
```json
{
  "frameworks": ["flask", "sqlalchemy"],
  "structure": {
    "endpoints": ["api/v1/users", "api/v1/products"],
    "api_specs": ["openapi.yaml"],
    "components": []
  }
}
```

#### Web App (Full-Stack)
**Indicators:**
- Frontend framework (React, Vue, Angular) + backend framework
- UI templates or component directories
- Static asset directories (CSS, images)
- Server-side rendering or SPA architecture
- User authentication flows

**Example signals:**
```json
{
  "frameworks": ["react", "express", "webpack"],
  "structure": {
    "components": ["src/components", "src/pages"],
    "endpoints": ["api/auth", "api/data"],
    "assets": ["public/", "static/"]
  }
}
```

#### Library/SDK
**Indicators:**
- Package distribution files (setup.py, package.json, Cargo.toml)
- Public API surface (exported classes, functions)
- Documentation directory (docs/, README with API examples)
- Few or no application endpoints
- Examples or sample code

**Example signals:**
```json
{
  "structure": {
    "entry_points": ["__init__.py", "index.js"],
    "public_api": ["Client", "authenticate", "request"]
  },
  "package_files": ["setup.py", "pyproject.toml"]
}
```

#### Data Pipeline
**Indicators:**
- ETL framework (Airflow, Luigi, Prefect)
- Data processing libraries (pandas, Spark)
- Message queue clients (Kafka, RabbitMQ, SQS)
- Batch job definitions or DAGs
- Data transformation scripts

**Example signals:**
```json
{
  "frameworks": ["apache-airflow", "pandas"],
  "structure": {
    "dags": ["dags/", "workflows/"],
    "jobs": ["etl/", "pipelines/"]
  }
}
```

#### CLI Tool
**Indicators:**
- Command-line parser (argparse, click, commander, clap)
- Main entry point script
- Commands or subcommands directory
- Minimal web/API components
- Configuration file parsing

**Example signals:**
```json
{
  "frameworks": ["click"],
  "structure": {
    "entry_points": ["cli.py", "main.py"],
    "commands": ["commands/", "cli/"]
  }
}
```

#### Microservices
**Indicators:**
- Multiple service directories with independent configs
- Service discovery or API gateway
- Inter-service communication (gRPC, message queues)
- Docker Compose or Kubernetes manifests for multiple services
- Shared libraries across services

**Example signals:**
```json
{
  "structure": {
    "services": ["auth-service/", "user-service/", "payment-service/"],
    "shared": ["shared-lib/", "common/"]
  },
  "deployment": ["docker-compose.yaml", "k8s/"]
}
```

### 3. Apply Weight Profile

Reference the scoring-rubric.md adaptive weight profiles:

| Archetype | Emphasized Dimensions | De-emphasized Dimensions |
|-----------|----------------------|--------------------------|
| **API service** | api_testing (15%), unit_coverage (20%), boundary_testing (15%) | functional_coverage (8%) |
| **Web app** | functional_coverage (20%), integration_coverage (18%) | api_testing (5%) |
| **Library/SDK** | unit_coverage (25%), boundary_testing (15%), doc_alignment (12%) | smoke_coverage (3%) |
| **Data pipeline** | integration_coverage (20%), performance_coverage (18%) | api_testing (3%) |
| **CLI tool** | unit_coverage (22%), functional_coverage (18%), boundary_testing (12%) | api_testing (3%) |
| **Microservices** | integration_coverage (20%), api_testing (15%), smoke_coverage (10%) | functional_coverage (8%) |

**Default weights (used if archetype unclear):**
```json
{
  "unit_coverage": 0.20,
  "integration_coverage": 0.15,
  "functional_coverage": 0.15,
  "performance_coverage": 0.10,
  "smoke_coverage": 0.05,
  "boundary_testing": 0.10,
  "api_testing": 0.05,
  "pyramid_alignment": 0.08,
  "semantic_alignment": 0.07,
  "doc_alignment": 0.05,
  "platform_compatibility": 0.00,
  "environment_compatibility": 0.00
}
```

### 3b. Compatibility Dimension Activation

After determining the base archetype weights, check for signals that warrant enabling the opt-in
compatibility dimensions:

**Platform compatibility signals:**
1. CI config with OS matrix:
   ```bash
   grep -rn -E "(matrix:.*os|runs-on:.*\[)" .github/workflows/*.yml 2>/dev/null
   grep -rn -E "(parallel:.*matrix)" .gitlab-ci.yml 2>/dev/null
   ```
2. Platform-conditional code count:
   ```bash
   grep -rl -E "(sys\.platform|os\.name|process\.platform|runtime\.GOOS|#ifdef _(WIN32|_APPLE__|_linux__))" --include="*.py" --include="*.js" --include="*.go" --include="*.c" --include="*.h" 2>/dev/null | wc -l
   ```
3. Archetype is Library/SDK or CLI tool

**Enable `platform_compatibility` if:** CI OS matrix found OR 3+ files with platform conditionals OR archetype is Library/SDK or CLI tool. Use archetype-specified weight from scoring-rubric.md.

**Environment compatibility signals:**
1. Multiple deployment targets:
   ```bash
   # Count distinct environment types present
   ls Dockerfile* docker-compose*.yml 2>/dev/null     # Container signals
   find . -path "*/k8s/*" -o -path "*/helm/*" 2>/dev/null  # Kubernetes signals
   find . -name "*.tf" -o -name "serverless.yml" -o -name "Pulumi.*" 2>/dev/null  # Cloud IaC signals
   ```
2. Multiple cloud SDK imports:
   ```bash
   grep -rl -E "(import boto3|from google\.cloud|from azure\.|@aws-sdk|@google-cloud|@azure)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" 2>/dev/null
   ```
3. Archetype is Infrastructure/DevOps or Microservices

**Enable `environment_compatibility` if:** 2+ distinct deployment target types found OR 2+ cloud providers detected OR archetype is Infrastructure/DevOps or Microservices. Use archetype-specified weight from scoring-rubric.md.

When enabling opt-in dimensions, redistribute weight proportionally from existing dimensions so total remains 1.0. For example, if enabling `platform_compatibility` at 8% for a Library/SDK, reduce each existing dimension by `existing_weight * 0.08 / (1.0 - 0.00)` to free up 8%.

### 4. Generate Output

Write the scoring profile with archetype metadata:

```bash
cat > .test-audit/scoring-profile.json << 'EOF'
{
  "archetype": "api_service",
  "archetype_confidence": "high",
  "archetype_justification": "Detected Flask framework with REST endpoints in api/ directory, OpenAPI spec present at openapi.yaml, no frontend templates found. Strong signals for API-first architecture.",
  "weights": {
    "unit_coverage": 0.20,
    "integration_coverage": 0.12,
    "functional_coverage": 0.08,
    "performance_coverage": 0.10,
    "smoke_coverage": 0.05,
    "boundary_testing": 0.15,
    "api_testing": 0.15,
    "pyramid_alignment": 0.05,
    "semantic_alignment": 0.05,
    "doc_alignment": 0.05,
    "platform_compatibility": 0.00,
    "environment_compatibility": 0.05
  },
  "user_overrides": null
}
EOF
```

### 5. Handle User Overrides

If user specifies custom weights or archetype:

```bash
# User override example: emphasize performance testing
cat > .test-audit/scoring-profile.json << 'EOF'
{
  "archetype": "api_service",
  "archetype_confidence": "high",
  "archetype_justification": "Detected Flask framework with REST endpoints",
  "weights": {
    "unit_coverage": 0.18,
    "integration_coverage": 0.12,
    "functional_coverage": 0.08,
    "performance_coverage": 0.20,
    "smoke_coverage": 0.05,
    "boundary_testing": 0.12,
    "api_testing": 0.15,
    "pyramid_alignment": 0.03,
    "semantic_alignment": 0.04,
    "doc_alignment": 0.03,
    "platform_compatibility": 0.00,
    "environment_compatibility": 0.00
  },
  "user_overrides": {
    "performance_coverage": 0.20,
    "reason": "User-specified: high-throughput API requires performance emphasis"
  }
}
EOF
```

## Examples

### Example 1: API Service (Default Detection)

**Input codebase-map.json:**
```json
{
  "languages": ["python"],
  "frameworks": ["flask", "sqlalchemy", "pytest"],
  "structure": {
    "endpoints": [
      "app/api/v1/users.py",
      "app/api/v1/products.py",
      "app/api/v1/orders.py"
    ],
    "api_specs": ["docs/openapi.yaml"],
    "components": [],
    "services": []
  }
}
```

**Command:**
```bash
# Read codebase map
cat .test-audit/codebase-map.json

# Analyze and detect archetype
# Detection logic: frameworks contain 'flask', endpoints present, api_specs present, no components
# Result: API service with high confidence

# Write profile
cat > .test-audit/scoring-profile.json << 'EOF'
{
  "archetype": "api_service",
  "archetype_confidence": "high",
  "archetype_justification": "Detected Flask web framework with REST endpoints in app/api/v1/, OpenAPI specification at docs/openapi.yaml, no frontend component directories. Clear API-first service architecture.",
  "weights": {
    "unit_coverage": 0.20,
    "integration_coverage": 0.12,
    "functional_coverage": 0.08,
    "performance_coverage": 0.10,
    "smoke_coverage": 0.05,
    "boundary_testing": 0.15,
    "api_testing": 0.15,
    "pyramid_alignment": 0.05,
    "semantic_alignment": 0.05,
    "doc_alignment": 0.05,
    "platform_compatibility": 0.00,
    "environment_compatibility": 0.05
  },
  "user_overrides": null
}
EOF
```

**Output:**
- Archetype: api_service
- Emphasized: api_testing (15%), boundary_testing (15%), unit_coverage (20%)
- De-emphasized: functional_coverage (8%)
- Opt-in: environment_compatibility (5%) — API service archetype default
- Rationale: API services require strong contract testing and input validation

### Example 2: Library/SDK with User Override

**Input codebase-map.json:**
```json
{
  "languages": ["python"],
  "frameworks": ["pytest"],
  "structure": {
    "entry_points": ["mylib/__init__.py"],
    "public_api": ["Client", "authenticate", "request", "Response"],
    "examples": ["examples/basic.py", "examples/advanced.py"]
  },
  "package_files": ["setup.py", "pyproject.toml", "MANIFEST.in"]
}
```

**Command with override:**
```bash
# User requests emphasis on documentation
cat > .test-audit/scoring-profile.json << 'EOF'
{
  "archetype": "library_sdk",
  "archetype_confidence": "high",
  "archetype_justification": "Detected Python package structure with setup.py and pyproject.toml, public API exports in __init__.py, examples directory present. Typical SDK distribution pattern.",
  "weights": {
    "unit_coverage": 0.25,
    "integration_coverage": 0.10,
    "functional_coverage": 0.08,
    "performance_coverage": 0.08,
    "smoke_coverage": 0.03,
    "boundary_testing": 0.15,
    "api_testing": 0.05,
    "pyramid_alignment": 0.06,
    "semantic_alignment": 0.05,
    "doc_alignment": 0.15,
    "platform_compatibility": 0.08,
    "environment_compatibility": 0.00
  },
  "user_overrides": {
    "doc_alignment": 0.15,
    "reason": "User-specified: public library requires comprehensive API documentation"
  }
}
EOF
```

**Output:**
- Archetype: library_sdk
- Emphasized: unit_coverage (25%), doc_alignment (15% via override), boundary_testing (15%)
- De-emphasized: smoke_coverage (3%)
- Opt-in: platform_compatibility (8%) — Library/SDK archetype default
- Override: Increased doc_alignment from 12% to 15%

### Example 3: Ambiguous Archetype (Microservices + Web App)

**Input codebase-map.json:**
```json
{
  "languages": ["typescript", "python"],
  "frameworks": ["react", "express", "fastapi"],
  "structure": {
    "services": ["frontend/", "api-gateway/", "auth-service/", "data-service/"],
    "components": ["frontend/src/components"],
    "endpoints": ["api-gateway/routes", "auth-service/api", "data-service/api"]
  }
}
```

**Command:**
```bash
cat > .test-audit/scoring-profile.json << 'EOF'
{
  "archetype": "microservices",
  "archetype_confidence": "medium",
  "archetype_justification": "Detected multiple independent services (frontend, api-gateway, auth-service, data-service) with separate frameworks. However, frontend presence suggests hybrid web app + microservices architecture. Prioritizing microservices weights due to predominant backend service structure.",
  "weights": {
    "unit_coverage": 0.15,
    "integration_coverage": 0.20,
    "functional_coverage": 0.08,
    "performance_coverage": 0.10,
    "smoke_coverage": 0.10,
    "boundary_testing": 0.12,
    "api_testing": 0.15,
    "pyramid_alignment": 0.05,
    "semantic_alignment": 0.03,
    "doc_alignment": 0.02,
    "platform_compatibility": 0.00,
    "environment_compatibility": 0.06
  },
  "user_overrides": null
}
EOF
```

**Output:**
- Archetype: microservices (confidence: medium)
- Emphasized: integration_coverage (20%), api_testing (15%), smoke_coverage (10%)
- Opt-in: environment_compatibility (6%) — Microservices archetype default
- Note: Medium confidence due to mixed signals

## Troubleshooting

### Issue: Ambiguous or Mixed Archetype

**Symptoms:**
- Codebase shows characteristics of multiple archetypes
- Frontend + backend + multiple services
- API endpoints + CLI commands + batch jobs

**Solution:**
1. Identify the primary user-facing interface:
   - If majority of code serves HTTP endpoints → API service or web app
   - If primarily consumed as library → library/sdk
   - If command-line focused → CLI tool
2. Use "medium" confidence level
3. Document mixed signals in justification
4. Allow user to override with specific archetype

**Example justification:**
```
"Detected mixed signals: React frontend (web app) + microservices architecture. Prioritizing microservices
due to 4 independent backend services with separate configs. Frontend appears to be a single service
consuming backend APIs. Confidence: medium. Consider user override if web app testing is primary concern."
```

### Issue: Unknown or Novel Archetype

**Symptoms:**
- Frameworks or patterns not matching known archetypes
- Emerging technologies (WASM, edge computing)
- Custom build systems

**Solution:**
1. Fall back to default weights
2. Set confidence to "low"
3. Document unrecognized patterns
4. Recommend user override

**Example output:**
```json
{
  "archetype": "unknown",
  "archetype_confidence": "low",
  "archetype_justification": "Unable to confidently classify project. Detected Rust WASM modules with custom build system. No matching archetype pattern. Using default balanced weights. User override recommended.",
  "weights": { /* default weights */ },
  "user_overrides": null
}
```

### Issue: Codebase Map Not Found

**Symptoms:**
```
cat: .test-audit/codebase-map.json: No such file or directory
```

**Solution:**
1. Run codebase-map skill first:
   ```
   @gskills/testing:codebase-map
   ```
2. Verify .test-audit/ directory exists
3. Check file permissions

### Issue: Weights Don't Sum to 1.0

**Symptoms:**
- Weight total ≠ 1.0 due to rounding or user error

**Solution:**
1. Validate weights sum to 1.0 before writing
2. Adjust largest weight to compensate for rounding
3. Warn user if override weights are invalid

**Example validation:**
```bash
# After computing weights, verify sum
total=$(echo "$weights" | jq '[.[] | values] | add')
if (( $(echo "$total != 1.0" | bc -l) )); then
  echo "Warning: Weights sum to $total, normalizing..."
fi
```

### Issue: Conflicting User Overrides

**Symptoms:**
- User specifies both archetype override and individual weight overrides
- Overrides conflict with each other

**Solution:**
1. Apply archetype profile first
2. Then apply individual weight overrides on top
3. Document override priority in user_overrides field
4. Ensure final weights still sum to 1.0

**Priority order:**
1. Detected archetype weights (baseline)
2. User-specified archetype override (replaces baseline)
3. Individual dimension overrides (fine-tune)

## Related Skills

- **codebase-map** - Prerequisite; generates architecture analysis
- **unit-review**, **integration-review**, etc. - Consume scoring profile weights
- **pyramid-check** - Uses weights to assess test distribution appropriateness
- **platform-review** - Produces findings for opt-in `platform_compatibility` dimension
- **environment-review** - Produces findings for opt-in `environment_compatibility` dimension
