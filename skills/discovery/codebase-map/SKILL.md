---
name: codebase-map
description: "Use when discovering codebase structure, languages, frameworks, and architecture patterns for test audit analysis"
allowed-tools: Bash, Read, Grep, Glob
---

# Codebase Map

This skill scans a target directory and produces a structured JSON map of the codebase. It identifies programming
languages, web frameworks, test frameworks, build systems, architecture patterns, and test directories. The output
supports partition planning for parallel analysis and provides a comprehensive view of the codebase structure.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Bash | Execute file counting and directory scanning commands | `which bash` |
| Read | Read configuration files and package manifests | Built-in Claude Code tool |
| Grep | Search for framework patterns and import statements | `which grep` |
| Glob | Find files matching specific patterns | Built-in Claude Code tool |

## Workflow Overview

```
+-------------+     +----------------+     +-------------------+     +-------------------+
| Scan Files  | --> | Detect         | --> | Detect            | --> | Detect            |
| & Count     |     | Languages      |     | Frameworks        |     | Architecture      |
+-------------+     +----------------+     +-------------------+     +-------------------+
                                                                              |
                                                                              v
+-------------+     +----------------+     +-------------------+     +-------------------+
| Write JSON  | <-- | Suggest        | <-- | Identify Test     | <-- | Analyze Build     |
| Output      |     | Partitions     |     | Directories       |     | Systems           |
+-------------+     +----------------+     +-------------------+     +-------------------+
```

## When to Activate

- User requests a codebase structure analysis or test audit
- Need to understand what languages and frameworks are present in a repository
- Planning parallel test analysis across multiple directories or languages
- Investigating repository architecture patterns (monolith, microservices, monorepo)
- Determining appropriate test frameworks and build systems before analysis
- Need to identify test directories and their organization

## Behavior

### 1. Initial Scan

Use Glob to discover all relevant files in the target directory:
- Source code files (*.py, *.js, *.go, *.java, *.rb, *.ts, etc.)
- Configuration files (package.json, requirements.txt, pom.xml, Gemfile, go.mod, etc.)
- Test files (test_*.py, *_test.go, *.test.js, *_spec.rb, etc.)
- Build files (Makefile, build.gradle, setup.py, Cargo.toml, etc.)

Count files by extension and calculate percentages to determine primary and secondary languages.

### 2. Language Detection

Analyze file extensions to identify languages present:
- Python: .py files
- JavaScript: .js files
- TypeScript: .ts, .tsx files
- Go: .go files
- Java: .java files
- Ruby: .rb files
- C/C++: .c, .cpp, .h, .hpp files
- Rust: .rs files

For each language, record:
- Total file count
- Primary directories where files are located
- Percentage of total codebase

### 3. Framework Detection

**Web Frameworks**: Use Read on key files and Grep for import patterns:
- Django: manage.py, settings.py, wsgi.py, or `import django`
- Flask: app.py with Flask import, or `from flask import`
- Express: package.json with "express" dependency
- Spring: pom.xml with spring-boot, or @SpringBootApplication annotations
- FastAPI: `from fastapi import FastAPI`
- Next.js: package.json with "next" dependency, pages/ or app/ directory
- Rails: Gemfile with "rails", config/routes.rb

**Test Frameworks**: Look for specific files and patterns:
- pytest: conftest.py, pytest.ini, or test_*.py files
- unittest: files with `import unittest`
- Jest: jest.config.*, *.test.js, *.spec.js files
- Mocha: .mocharc.*, files with describe() and it()
- JUnit: @Test annotations, import org.junit
- Go testing: *_test.go files
- RSpec: .rspec, *_spec.rb files

**Build Systems**: Check for build configuration files:
- Make: Makefile present
- Gradle: build.gradle or settings.gradle
- Maven: pom.xml
- npm: package.json with scripts
- pip: requirements.txt, setup.py, or pyproject.toml
- Cargo: Cargo.toml
- Go modules: go.mod

### 4. Architecture Detection

Analyze directory structure and configuration to determine patterns:
- **MVC**: Presence of app/controllers/, app/models/, app/views/ (or templates/)
- **Microservices**: Multiple service directories with independent configs or Dockerfiles
- **Monorepo**: packages/ or apps/ directory with multiple independent projects
- **CLI**: Single entry point with commands/ or cmd/ directory structure
- **Serverless**: serverless.yml, template.yaml, or functions/ directory
- **Monolith**: Single unified application structure

### 5. Test Directory Identification

Use Glob to find common test directory patterns:
- tests/, test/
- spec/, specs/
- __tests__/
- Nested patterns: src/*/tests/, lib/*/test/
- Co-located: files ending in _test, .test, _spec, .spec

Record the full hierarchy of test directories and their nesting level.

### 6. Partition Suggestions

Analyze the codebase to suggest logical partitions for parallel analysis:

**Language-First Strategy**: Use when languages are cleanly separated by directory:
- Partition by top-level language directories
- Each partition contains a single language

**Folder-First Strategy**: Use when directories contain mixed languages:
- Partition by functional modules (services/, components/, packages/)
- Each partition may contain multiple languages

For each partition, record:
- Partition name (relative path)
- Languages present
- Source file count
- Test file count
- Estimated size

Identify mixed-language directories that may need special handling.

### 7. Output Generation

Write the complete analysis to `.test-audit/codebase-map.json` with this structure:

```json
{
  "root": "/absolute/path/to/repo",
  "scan_timestamp": "2026-03-25T14:30:00Z",
  "languages": [
    {
      "name": "python",
      "files": 142,
      "locations": ["src/", "lib/"],
      "percentage": 65
    }
  ],
  "frameworks": {
    "web": ["flask"],
    "test": ["pytest"],
    "build": ["make", "pip"]
  },
  "architecture": "monolith",
  "test_directories": [
    "tests/",
    "tests/unit/",
    "tests/integration/"
  ],
  "partitions": [
    {
      "name": "services/auth",
      "languages": ["python"],
      "source_files": 23,
      "test_files": 15
    }
  ],
  "mixed_language_dirs": [],
  "partition_strategy": "language_first"
}
```

## Examples

### Example 1: Python Flask Monolith

```bash
# Invoke the codebase-map skill on a Flask application
cd /path/to/flask-app
claude-code skill codebase-map
```

Output in `.test-audit/codebase-map.json`:

```json
{
  "root": "/path/to/flask-app",
  "scan_timestamp": "2026-03-25T14:30:00Z",
  "languages": [
    {"name": "python", "files": 87, "locations": ["app/", "lib/"], "percentage": 95},
    {"name": "javascript", "files": 4, "locations": ["static/js/"], "percentage": 5}
  ],
  "frameworks": {
    "web": ["flask"],
    "test": ["pytest"],
    "build": ["pip"]
  },
  "architecture": "monolith",
  "test_directories": ["tests/", "tests/unit/", "tests/integration/"],
  "partitions": [
    {"name": "app/auth", "languages": ["python"], "source_files": 12, "test_files": 8},
    {"name": "app/billing", "languages": ["python"], "source_files": 18, "test_files": 12},
    {"name": "app/reporting", "languages": ["python"], "source_files": 15, "test_files": 7}
  ],
  "mixed_language_dirs": [],
  "partition_strategy": "folder_first"
}
```

### Example 2: Node.js Microservices

```bash
# Scan a microservices repository
cd /path/to/microservices-repo
claude-code skill codebase-map
```

Output:

```json
{
  "root": "/path/to/microservices-repo",
  "scan_timestamp": "2026-03-25T15:45:00Z",
  "languages": [
    {"name": "javascript", "files": 234, "locations": ["services/"], "percentage": 85},
    {"name": "typescript", "files": 41, "locations": ["services/gateway/"], "percentage": 15}
  ],
  "frameworks": {
    "web": ["express"],
    "test": ["jest", "mocha"],
    "build": ["npm"]
  },
  "architecture": "microservices",
  "test_directories": [
    "services/auth/tests/",
    "services/billing/tests/",
    "services/gateway/__tests__/"
  ],
  "partitions": [
    {"name": "services/auth", "languages": ["javascript"], "source_files": 45, "test_files": 32},
    {"name": "services/billing", "languages": ["javascript"], "source_files": 67, "test_files": 28},
    {"name": "services/gateway", "languages": ["typescript"], "source_files": 41, "test_files": 19}
  ],
  "mixed_language_dirs": [],
  "partition_strategy": "folder_first"
}
```

### Example 3: Go Monorepo

```bash
# Analyze a Go monorepo with multiple packages
cd /path/to/go-monorepo
claude-code skill codebase-map
```

Output:

```json
{
  "root": "/path/to/go-monorepo",
  "scan_timestamp": "2026-03-25T16:20:00Z",
  "languages": [
    {"name": "go", "files": 156, "locations": ["cmd/", "pkg/", "internal/"], "percentage": 100}
  ],
  "frameworks": {
    "web": [],
    "test": ["go-testing"],
    "build": ["go-modules"]
  },
  "architecture": "monorepo",
  "test_directories": [],
  "partitions": [
    {"name": "cmd/api", "languages": ["go"], "source_files": 8, "test_files": 6},
    {"name": "cmd/worker", "languages": ["go"], "source_files": 5, "test_files": 4},
    {"name": "pkg/database", "languages": ["go"], "source_files": 23, "test_files": 18},
    {"name": "pkg/messaging", "languages": ["go"], "source_files": 15, "test_files": 12}
  ],
  "mixed_language_dirs": [],
  "partition_strategy": "folder_first"
}
```

## Troubleshooting

### Empty Repository

**Issue**: Repository contains no source code files.

**Solution**: Check if you're in the correct directory. Verify with `ls -la` that files exist. If the repo only
contains documentation or configuration, report this in the output with empty language arrays.

### No Tests Found

**Issue**: Codebase has no identifiable test files or test directories.

**Solution**: Report zero test files in all partitions and empty test_directories array. Include a note in the JSON
under a "warnings" field: `"warnings": ["No test files or test directories detected"]`.

### Very Large Repository

**Issue**: Repository has thousands of files, causing slow scan times.

**Solution**: Use Bash with `find` and file counting commands for efficiency. Process results in batches. Consider
using `wc -l` and `grep -c` for fast counting. Set reasonable depth limits (e.g., 10 levels deep) to avoid infinite
recursion in symlinked directories.

### Only Configuration Files

**Issue**: Directory contains only package.json, requirements.txt, or other config files without source code.

**Solution**: Report the detected frameworks and build systems, but indicate zero source files. This might be a valid
scenario for a configuration-only repository or a freshly initialized project.

### Mixed Test Framework Patterns

**Issue**: Repository uses multiple test frameworks (e.g., both pytest and unittest in Python).

**Solution**: Report all detected test frameworks in the frameworks.test array. Include counts for each framework if
possible. Note this in partition_strategy suggestions.

### Symlinked Directories

**Issue**: Symlinks cause duplicate counting or infinite loops.

**Solution**: Use `find` with `-L` flag cautiously or skip symlinks entirely with `-type f` to only count regular
files. Document skipped symlinks in warnings if they appear to be significant.

### Insufficient Permissions

**Issue**: Cannot read certain directories due to permission errors.

**Solution**: Log directories that cannot be accessed in a warnings array. Continue scanning accessible portions.
Report partial results with a note about inaccessible areas.
