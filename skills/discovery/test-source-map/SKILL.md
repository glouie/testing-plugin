---
name: test-source-map
description: "Use when creating bidirectional mappings between test files and source files, identifying orphaned tests, untested sources, and ambiguous mappings"
allowed-tools: Bash, Read, Grep, Glob
---

# Test-Source Mapping

This skill creates a comprehensive bidirectional mapping between test files and source files in a codebase. It analyzes
the test structure to identify which tests cover which source files, detect orphaned tests that no longer map to any
source code, find untested source files, and flag ambiguous test-to-source relationships. The output provides confidence
levels for each mapping based on the detection method used.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Bash | Execute filesystem operations and language-specific parsers | `which bash` |
| Read | Read codebase-map.json input and source/test files | Built-in tool |
| Grep | Search for import statements, function references, and patterns | Built-in tool |
| Glob | Discover test and source files by pattern | Built-in tool |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Test-Source Mapping Process                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Read codebase-map.json input  │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │   For each partition/language  │
                     └────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
        ┌───────────────────────┐         ┌───────────────────────┐
        │  Scan source files    │         │   Scan test files     │
        └───────────────────────┘         └───────────────────────┘
                    │                                   │
                    └─────────────────┬─────────────────┘
                                      ▼
                     ┌────────────────────────────────┐
                     │   Apply 4-Layer Detection:     │
                     │   1. Import Analysis           │
                     │   2. Naming Convention         │
                     │   3. Directory Mirroring       │
                     │   4. Semantic Analysis         │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │     Build mapping structure    │
                     │  (source -> tests with conf.)  │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Flag special cases:           │
                     │  - Orphaned tests              │
                     │  - Untested sources            │
                     │  - Ambiguous mappings          │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Write test-source-map.json    │
                     └────────────────────────────────┘
```

## When to Activate

- User requests test coverage mapping or test-to-source traceability analysis
- Need to identify which tests cover which source files for impact analysis
- Looking for orphaned tests that no longer correspond to any source code
- Need to find untested source files or code without test coverage
- Investigating ambiguous test relationships where one test appears to cover multiple unrelated sources
- Building test documentation or coverage reports that require test-source relationships
- Part of a test audit workflow after codebase-map has been generated

## Instructions

### 1. Read Input Data

Read the codebase map to understand the project structure:

```bash
cat .test-audit/codebase-map.json
```

Extract relevant information:
- Source file locations and structure
- Test file locations and patterns
- Language/framework information per partition
- Directory structure and naming conventions

### 2. Apply Four-Layer Detection

Process each partition and apply detection methods in order of confidence:

#### Layer 1: Import Analysis (High Confidence)

Parse import/require statements to trace direct dependencies:

**Python:**
```bash
grep -E "^(import|from) " tests/test_auth.py
# from services.auth import login, logout
# import services.billing.invoices
```

**JavaScript/TypeScript:**
```bash
grep -E "^(import|require)" tests/auth.test.js
# import { login, logout } from '../src/auth';
# const invoices = require('../services/billing/invoices');
```

**Java:**
```bash
grep -E "^import " tests/AuthTest.java
# import com.example.services.auth.AuthHandler;
```

Map imports to source files by resolving paths and matching against codebase structure.

#### Layer 2: Naming Convention (Medium Confidence)

Match files using language-specific test naming patterns:

- Python: `foo.py` -> `test_foo.py` or `foo_test.py`
- JavaScript: `foo.js` -> `foo.test.js` or `foo.spec.js`
- Java: `Foo.java` -> `FooTest.java` or `TestFoo.java`
- Ruby: `foo.rb` -> `foo_spec.rb` or `test_foo.rb`
- Go: `foo.go` -> `foo_test.go`

Example search:
```bash
# For source file auth/handlers.py, look for:
find tests -name "*handlers*test*.py" -o -name "test_*handlers*.py"
```

#### Layer 3: Directory Mirroring (Medium Confidence)

Check if test directories mirror source structure:

- `src/auth/handlers.py` -> `tests/auth/test_handlers.py`
- `lib/billing/invoices.js` -> `tests/billing/invoices.test.js`
- `services/user/profile.py` -> `tests/unit/user/test_profile.py`

Map directory paths accounting for common prefixes like `unit/`, `integration/`, `e2e/`.

#### Layer 4: Semantic Analysis (Low to Medium Confidence)

Search for function/class names from source in test assertions:

```bash
# For functions in auth/handlers.py: login, refresh_token, logout
grep -l "login\|refresh_token\|logout" tests/**/*.py

# Look for assertion patterns
grep -E "(assert|expect|should).*login" tests/test_auth.py
```

Match test files that reference source function/class names in assertions or test descriptions.

### 3. Build Mapping Structure

For each source file, aggregate all detected test mappings:

```json
{
  "source": "services/auth/handlers.py",
  "tests": [
    {
      "file": "tests/unit/test_auth_handlers.py",
      "confidence": "high",
      "method": "import_analysis",
      "functions_covered": ["login", "refresh_token", "logout"]
    },
    {
      "file": "tests/integration/test_auth_flow.py",
      "confidence": "medium",
      "method": "semantic_analysis",
      "functions_covered": ["login", "logout"]
    },
    {
      "file": "tests/e2e/test_user_journey.py",
      "confidence": "low",
      "method": "semantic_analysis",
      "functions_covered": ["login"]
    }
  ]
}
```

Confidence levels:
- **high**: Import analysis with direct imports
- **medium**: Naming convention or directory mirroring with semantic confirmation
- **low**: Semantic analysis only, or weak naming match

### 4. Identify Special Cases

#### Orphaned Tests

Tests that cannot be mapped to any existing source file:

```json
{
  "file": "tests/test_old_feature.py",
  "reason": "No matching source file found",
  "last_import_attempt": "services/old_feature.py (deleted)"
}
```

Check for:
- Import statements pointing to non-existent files
- Test names matching no source files
- Tests in deprecated directories

#### Untested Sources

Source files with no test coverage:

```json
{
  "file": "services/billing/invoices.py",
  "public_functions": ["create_invoice", "send_reminder", "void_invoice"],
  "lines_of_code": 234,
  "reason": "No test files found matching any detection method"
}
```

Identify public functions/classes using language-specific patterns:
- Python: `def function_name(` (not starting with `_`)
- JavaScript: `export function`, `export class`
- Java: `public class`, `public static`

#### Ambiguous Mappings

Tests that appear to cover multiple unrelated sources:

```json
{
  "test_file": "tests/test_helpers.py",
  "possible_sources": [
    "lib/helpers.py",
    "services/billing/helpers.py",
    "services/auth/helpers.py"
  ],
  "reason": "Generic name, imports from multiple sources",
  "recommendation": "Split test file or add explicit naming"
}
```

Flag as ambiguous when:
- Test imports from 3+ unrelated modules
- Test name is too generic (helpers, utils, common)
- Multiple sources match with equal confidence

### 5. Generate Output

Write the complete mapping to `.test-audit/test-source-map.json`:

```bash
cat > .test-audit/test-source-map.json << 'EOF'
{
  "generated_at": "2026-03-25T14:30:00Z",
  "mappings": [...],
  "orphaned_tests": [...],
  "untested_sources": [...],
  "ambiguous": [...],
  "statistics": {
    "total_source_files": 245,
    "total_test_files": 189,
    "source_with_tests": 201,
    "coverage_percentage": 82.0,
    "high_confidence_mappings": 156,
    "medium_confidence_mappings": 78,
    "low_confidence_mappings": 34
  }
}
EOF
```

### 6. Subagent Spawning (Optional)

For large codebases, spawn subagents per partition:

```bash
# Spawn subagent for Python partition
claude-code-agent --task "Map tests for partition: python_services" \
  --input ".test-audit/codebase-map.json" \
  --output ".test-audit/partitions/python-test-map.json"

# Spawn subagent for JavaScript partition
claude-code-agent --task "Map tests for partition: frontend" \
  --input ".test-audit/codebase-map.json" \
  --output ".test-audit/partitions/frontend-test-map.json"
```

Then merge partition results into final output.

## Examples

### Example 1: Python Project with Pytest

**Input codebase structure:**
```
src/
  auth/
    handlers.py (login, logout, refresh_token)
    models.py (User, Session)
  billing/
    invoices.py (create_invoice, void_invoice)
tests/
  unit/
    auth/
      test_handlers.py
      test_models.py
  integration/
    test_auth_flow.py
```

**Import analysis in test_handlers.py:**
```python
from src.auth.handlers import login, logout, refresh_token

def test_login():
    result = login("user", "pass")
    assert result.success
```

**Resulting mapping:**
```json
{
  "source": "src/auth/handlers.py",
  "tests": [
    {
      "file": "tests/unit/auth/test_handlers.py",
      "confidence": "high",
      "method": "import_analysis",
      "functions_covered": ["login", "logout", "refresh_token"]
    },
    {
      "file": "tests/integration/test_auth_flow.py",
      "confidence": "medium",
      "method": "semantic_analysis",
      "functions_covered": ["login", "logout"]
    }
  ]
}
```

### Example 2: JavaScript with Jest

**Source file:** `src/components/UserProfile.js`

**Test file:** `src/components/UserProfile.test.js`

**Import analysis:**
```javascript
import { UserProfile, formatName, getInitials } from './UserProfile';

describe('UserProfile', () => {
  test('renders user name', () => {
    expect(formatName('John', 'Doe')).toBe('John Doe');
  });
});
```

**Resulting mapping:**
```json
{
  "source": "src/components/UserProfile.js",
  "tests": [
    {
      "file": "src/components/UserProfile.test.js",
      "confidence": "high",
      "method": "import_analysis",
      "functions_covered": ["UserProfile", "formatName", "getInitials"]
    }
  ]
}
```

### Example 3: Orphaned Test Detection

**Test file:** `tests/test_legacy_payment.py`

**Import statement:**
```python
from services.payment.legacy import process_payment  # File deleted
```

**Detection output:**
```json
{
  "orphaned_tests": [
    {
      "file": "tests/test_legacy_payment.py",
      "reason": "Imported source file not found: services/payment/legacy.py",
      "last_modified": "2025-11-12",
      "recommendation": "Remove test or update to use new payment service"
    }
  ]
}
```

### Example 4: Untested Source Detection

**Source file:** `services/reporting/exports.py` with public functions:
```python
def generate_pdf_report(data): ...
def email_report(recipients, report): ...
def schedule_report(cron_expr): ...
```

**No matching tests found by any detection method.**

**Detection output:**
```json
{
  "untested_sources": [
    {
      "file": "services/reporting/exports.py",
      "public_functions": ["generate_pdf_report", "email_report", "schedule_report"],
      "lines_of_code": 187,
      "reason": "No test files found using any detection method",
      "priority": "high"
    }
  ]
}
```

## Troubleshooting

### Dynamic Imports

**Problem:** Runtime imports using `__import__()`, `importlib`, or `require()` are not detected.

**Solution:**
- Parse for dynamic import patterns: `__import__(`, `importlib.import_module(`, `require(`
- Extract string literals passed to dynamic imports
- Add lower confidence flag for dynamic imports
- Document dynamic imports in mapping notes

### Generated Code

**Problem:** Generated code (protobuf, GraphQL schemas) has no direct test files.

**Solution:**
- Identify generated code by path patterns: `*_pb2.py`, `*.generated.js`
- Look for tests of code that imports generated files
- Map generated code to integration tests rather than unit tests
- Mark confidence as "transitive" when mapping through user code

### Third-Party Code Tests

**Problem:** Test files that test third-party libraries or framework behavior, not local code.

**Solution:**
- Check if imports are from external packages (not relative imports)
- Look for package names in import statements: `from requests import`, `import pytest`
- Flag these as "infrastructure_tests" rather than orphaned
- Separate category in output for framework/library validation tests

### Monorepo Test Organization

**Problem:** Monorepo with multiple packages, centralized test directory, unclear test-to-package mapping.

**Solution:**
- Read workspace/package configuration: `package.json`, `pyproject.toml`, `go.mod`
- Build package boundaries from workspace config
- Use package imports to determine which package a test belongs to
- Create per-package mappings and aggregate at monorepo level

### Test Files with No Assertions

**Problem:** Test files that only import source code but don't contain assertions (incomplete tests).

**Solution:**
- Search for assertion keywords: `assert`, `expect`, `should`, `verify`
- Flag tests with imports but no assertions as "incomplete"
- Lower confidence score for semantic analysis if no assertions found
- Report incomplete tests separately from orphaned tests

### Circular Dependencies

**Problem:** Source file A imports B, B imports A, tests import both.

**Solution:**
- Track import chains to detect cycles
- Map test to both files but note circular dependency
- Flag as requiring architectural review
- Use primary class/function name to determine primary mapping

### Generic Test Names

**Problem:** Tests named `test_utils.py`, `test_helpers.py` could map to multiple files.

**Solution:**
- Use import analysis as primary method (highest priority)
- Check directory structure for context
- If still ambiguous, flag and recommend test file split
- Suggest naming convention: `test_auth_helpers.py` instead of `test_helpers.py`

### Language-Specific Patterns

**Problem:** Different languages have different import/test conventions.

**Solution:**
- Maintain language-specific regex patterns for imports
- Use language parsers when available: `ast` for Python, `esprima` for JavaScript
- Configure naming conventions per language in detection layer
- Document supported languages and their detection methods in output metadata
