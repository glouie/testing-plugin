# Framework Signatures Reference

This document provides detection signatures for identifying frameworks, build systems, and architecture patterns in
codebases. Use these signatures when implementing codebase scanning and analysis tools.

## Web Frameworks

| Framework | File Signatures | Directory Signatures | Config Signatures |
|-----------|----------------|---------------------|-------------------|
| Django | manage.py, wsgi.py, asgi.py | app/models/, app/views/, app/migrations/ | settings.py, DJANGO_SETTINGS_MODULE env var |
| Flask | app.py with Flask import | templates/, static/ | FLASK_APP env var, `from flask import Flask` |
| Express | package.json with express dependency | routes/, middleware/, controllers/ | app.use(), express.Router(), require('express') |
| Spring | pom.xml with spring-boot dependencies | src/main/java, src/test/java | application.properties, @SpringBootApplication |
| FastAPI | main.py with FastAPI import | routers/, models/ | uvicorn in requirements.txt, `from fastapi import FastAPI` |
| Next.js | package.json with next dependency | pages/ or app/, components/ | next.config.js, next.config.mjs |
| Rails | Gemfile with rails gem | app/controllers/, app/models/, app/views/ | config/routes.rb, config/application.rb |
| Nest.js | package.json with @nestjs/core | src/modules/, src/controllers/ | nest-cli.json, main.ts with NestFactory |
| Gin | go.mod with github.com/gin-gonic/gin | - | main.go with gin.Default() or gin.New() |
| Laravel | composer.json with laravel/framework | app/Http/, app/Models/, resources/views/ | artisan, config/app.php |
| ASP.NET Core | *.csproj with Microsoft.AspNetCore | Controllers/, Views/, Models/ | Program.cs, Startup.cs, appsettings.json |
| Phoenix | mix.exs with phoenix dependency | lib/*/controllers/, lib/*/views/ | config/config.exs, endpoint.ex |

## Test Frameworks

| Framework | File Signatures | Patterns | Import/Require Signatures |
|-----------|----------------|----------|---------------------------|
| pytest | conftest.py, pytest.ini, .pytest.ini | test_*.py, *_test.py | import pytest, @pytest.fixture |
| unittest | - | test_*.py files | import unittest, unittest.TestCase |
| Jest | jest.config.js, jest.config.ts | *.test.js, *.spec.js, __tests__/ | describe(, it(, expect(, import from 'jest' |
| Mocha | .mocharc.*, mocha.opts | *.test.js, *.spec.js | describe(, it(, require('mocha') |
| JUnit | - | *Test.java files in src/test/ | @Test, import org.junit.*, @RunWith |
| TestNG | testng.xml | *Test.java files | @Test, import org.testng.* |
| Go testing | *_test.go | Test* functions | import "testing", func Test*(t *testing.T) |
| RSpec | .rspec, spec_helper.rb | *_spec.rb files in spec/ | describe, context, it, expect, RSpec.configure |
| Jasmine | jasmine.json | *.spec.js files | describe(, it(, expect(, require('jasmine') |
| PHPUnit | phpunit.xml, phpunit.xml.dist | *Test.php files in tests/ | use PHPUnit\Framework\TestCase |
| xUnit | - | *.Tests.cs, *Tests.cs | using Xunit, [Fact], [Theory] |
| Cypress | cypress.json, cypress.config.js | cypress/integration/*, cypress/e2e/* | cy.visit(, cy.get(, describe( |
| Playwright | playwright.config.ts | *.spec.ts in tests/ | import { test, expect } from '@playwright/test' |
| Vitest | vitest.config.ts | *.test.ts, *.spec.ts | import { describe, it, expect } from 'vitest' |

## Architecture Patterns

| Pattern | Detection Signals | Key Indicators |
|---------|------------------|----------------|
| MVC | app/controllers/ + app/models/ + app/views/ (or templates/) | Clear separation of concerns into three directories |
| Microservices | Multiple service directories with independent configs/Dockerfiles | services/*, each with own package.json/requirements.txt/go.mod |
| Monorepo | packages/ or apps/ with independent package.json/go.mod | Workspace configuration (package.json workspaces, go.work, lerna.json) |
| CLI | Single main entry point + commands/ or cmd/ directory | main.py/main.go with argparse/cobra, commands/ subdir |
| Serverless | serverless.yml, template.yaml (SAM), functions/ directory | Lambda handlers, function-per-file structure |
| Monolith | Single unified application structure without service separation | Single config file, shared dependencies, no service boundaries |
| Layered | Directories like domain/, application/, infrastructure/ | Clean architecture or hexagonal architecture patterns |
| Plugin-based | plugins/ directory with independent modules | Dynamic loading, plugin manifests, hooks system |
| Event-driven | events/, handlers/, subscribers/ directories | Message queue configs, event bus implementation |

## Build Systems

| System | Primary Signature | Secondary Signatures | Language Association |
|--------|------------------|---------------------|---------------------|
| Make | Makefile | GNUmakefile, makefile | C, C++, multi-language |
| Gradle | build.gradle, build.gradle.kts | settings.gradle, gradlew | Java, Kotlin, Android |
| Maven | pom.xml | .mvn/, mvnw | Java |
| npm | package.json with scripts | package-lock.json, .npmrc | JavaScript, TypeScript |
| yarn | yarn.lock | .yarnrc, package.json | JavaScript, TypeScript |
| pnpm | pnpm-lock.yaml | pnpm-workspace.yaml, .pnpmfile.cjs | JavaScript, TypeScript |
| pip | requirements.txt, setup.py | pyproject.toml, Pipfile, constraints.txt | Python |
| Poetry | pyproject.toml with [tool.poetry] | poetry.lock | Python |
| Cargo | Cargo.toml | Cargo.lock, .cargo/ | Rust |
| Go modules | go.mod | go.sum, go.work | Go |
| Bundler | Gemfile | Gemfile.lock | Ruby |
| Composer | composer.json | composer.lock | PHP |
| Mix | mix.exs | mix.lock | Elixir |
| sbt | build.sbt | project/build.properties | Scala |
| CMake | CMakeLists.txt | cmake/ directory | C, C++ |
| Bazel | BUILD, BUILD.bazel | WORKSPACE, .bazelrc | Multi-language |
| MSBuild | *.csproj, *.vbproj | *.sln, Directory.Build.props | C#, VB.NET |

## CI/CD Configurations

| Platform | Primary Files | Secondary Files |
|----------|--------------|----------------|
| GitHub Actions | .github/workflows/*.yml | .github/workflows/*.yaml |
| GitLab CI | .gitlab-ci.yml | .gitlab/ directory |
| Jenkins | Jenkinsfile | jenkins/ directory |
| CircleCI | .circleci/config.yml | .circleci/ directory |
| Travis CI | .travis.yml | - |
| Azure Pipelines | azure-pipelines.yml | .azure/ directory |
| Bitbucket Pipelines | bitbucket-pipelines.yml | - |
| Drone | .drone.yml | - |
| TeamCity | .teamcity/ directory | teamcity-settings.kts |

## Container and Orchestration

| Technology | File Signatures | Typical Locations |
|-----------|----------------|------------------|
| Docker | Dockerfile | docker-compose.yml, .dockerignore, root or service dirs |
| Kubernetes | *.yaml with kind: Deployment/Service/Pod | k8s/, kubernetes/, manifests/, .kube/ |
| Helm | Chart.yaml | templates/, values.yaml, charts/ |
| docker-compose | docker-compose.yml | docker-compose.override.yml, compose.yaml |
| Nomad | *.nomad | jobs/ directory |
| Terraform | *.tf | terraform.tfvars, .terraform/ |

## Dependency Management Patterns

| Pattern | Detection | Example Files |
|---------|----------|--------------|
| Monorepo workspaces | workspace configuration in root package manager | package.json with "workspaces", go.work |
| Vendoring | Dependencies copied into repo | vendor/, third_party/ directories |
| Lock files | Exact version specifications | package-lock.json, Gemfile.lock, go.sum, poetry.lock |
| Version ranges | Flexible version specs | package.json with ^, ~, requirements.txt with >= |
| Private registries | Custom registry configs | .npmrc with registry=, pip.conf with index-url |

## Usage Guidelines

### Detection Priority

1. **Direct file matches**: Check for exact filename matches first (manage.py, Dockerfile, etc.)
2. **Directory structure**: Look for conventional directory patterns
3. **File content patterns**: Use Grep to search for imports and specific code patterns
4. **Configuration content**: Read package manifests and config files for dependencies

### Multi-framework Detection

Many projects use multiple frameworks:
- Web framework + test framework (Flask + pytest)
- Multiple test frameworks (Jest for unit tests, Cypress for e2e)
- Mixed build tools (npm + Make for different build steps)

Report all detected frameworks rather than choosing one.

### False Positive Mitigation

- Verify framework files are in expected locations (not in node_modules/, venv/, etc.)
- Check for actual usage, not just presence of dependency
- Require multiple signals for high confidence (e.g., both file + directory for web frameworks)

### Language-Specific Considerations

**Python**: Check for both pip (requirements.txt) and Poetry (pyproject.toml)
**JavaScript**: Distinguish between npm, yarn, and pnpm by lock file
**Java**: Differentiate Maven (pom.xml) and Gradle (build.gradle)
**Go**: Look for go.mod (modules) vs older GOPATH structure
