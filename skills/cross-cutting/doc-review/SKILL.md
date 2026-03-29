---
name: doc-review
description: "Use when checking documentation consistency with tests and implementation — detects API doc conflicts, stale README instructions, outdated comments, inaccurate docstrings, and changelog inconsistencies"
allowed-tools: Read, Grep, Glob, Bash
---

# Documentation Review

This skill analyzes documentation consistency across the codebase by cross-referencing documentation artifacts (README files, API docs, docstrings, comments, changelogs, config docs) with actual implementation and test assertions. It detects conflicts where documentation contradicts code behavior, identifies stale instructions that no longer work, and flags gaps where documentation is missing or incomplete.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read documentation files, source files, and test files | Built-in Claude Code tool |
| Grep | Search for documented patterns and implementation details | Built-in Claude Code tool |
| Glob | Discover documentation artifacts across the codebase | Built-in Claude Code tool |
| Bash | Execute file operations and language-specific parsers | `which bash` |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Documentation Review Process                           │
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
                     │  Identify documentation:       │
                     │  - README/CONTRIBUTING         │
                     │  - API docs (OpenAPI/Swagger)  │
                     │  - Inline comments/docstrings  │
                     │  - Changelogs                  │
                     │  - Configuration docs          │
                     └────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
        ┌───────────────────────┐         ┌───────────────────────┐
        │  Read documentation   │         │  Read source & tests  │
        │  and extract claims   │         │  to verify claims     │
        └───────────────────────┘         └───────────────────────┘
                    │                                   │
                    └─────────────────┬─────────────────┘
                                      ▼
                     ┌────────────────────────────────┐
                     │  Cross-reference:              │
                     │  - Doc vs implementation       │
                     │  - Doc vs test assertions      │
                     │  - Comments vs actual behavior │
                     │  - Changelog vs code changes   │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Detect conflicts:             │
                     │  - API docs contradict tests   │
                     │  - README steps don't work     │
                     │  - Stale docstrings            │
                     │  - Outdated TODO comments      │
                     │  - Changelog gaps              │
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
                     │   doc-{partition}.jsonl)       │
                     └────────────────────────────────┘
```

## When to Activate

- User requests documentation review, doc consistency check, or doc-code alignment analysis
- Need to verify API documentation matches actual implementation
- Checking if README setup instructions work with current codebase
- Investigating stale comments or outdated docstrings
- Auditing changelog accuracy before a release
- Part of a comprehensive test audit after implementation changes
- Detecting documentation debt that could mislead users or developers
- Before major version releases to ensure documentation accuracy

## Behavior

### 1. Read Partition Assignment

Read the test-source-map to determine which files are assigned to this partition:

```bash
cat .test-audit/test-source-map.json
```

Extract the partition assignment including source files, test files, and any documentation references:
```json
{
  "partition": "api/handlers",
  "source_files": ["api/handlers.py", "api/models.py"],
  "test_files": ["tests/api/test_handlers.py"]
}
```

### 2. Discover Documentation Artifacts

Search for documentation files related to the partition:

#### README and Setup Documentation

```bash
# Find README files
find . -iname "README.md" -o -iname "README.rst" -o -iname "README.txt"

# Find CONTRIBUTING guides
find . -iname "CONTRIBUTING.md" -o -iname "CONTRIBUTING.rst"

# Find setup/installation docs
find . -path "*/docs/*" -iname "*install*.md" -o -iname "*setup*.md" -o -iname "*getting*started*.md"
```

#### API Documentation

```bash
# OpenAPI/Swagger specs
find . -name "openapi.yaml" -o -name "openapi.json" -o -name "swagger.yaml" -o -name "swagger.json"

# API Blueprint
find . -name "*.apib"

# Generated API docs
find . -path "*/docs/api/*" -name "*.md" -o -name "*.html"
```

#### Inline Documentation

```bash
# Source files contain docstrings/JSDoc/Javadoc
# These will be analyzed when reading source files
```

#### Changelogs

```bash
# Find changelog files
find . -iname "CHANGELOG.md" -o -iname "CHANGELOG.rst" -o -iname "HISTORY.md" -o -iname "RELEASES.md"
```

#### Configuration Documentation

```bash
# Find config documentation
find . -path "*/docs/*" -iname "*config*.md" -o -iname "*environment*.md" -o -iname "*settings*.md"

# Find example config files
find . -name "*.example" -o -name "*.sample" -o -name "*.template"
```

### 3. Analyze Documentation Types

For each documentation artifact, extract claims and cross-reference with implementation:

#### README/CONTRIBUTING Documentation

**What to check:**

1. **Setup instructions:** Do the documented installation steps work?
2. **Usage examples:** Do code examples run with the current API?
3. **Dependencies:** Are all dependencies listed in requirements.txt/package.json/go.mod?
4. **Prerequisites:** Are system requirements accurate (Python version, Node version)?
5. **Entry points:** Is the documented command/script correct?

**Analysis approach:**

```bash
# Read README
cat README.md

# Check if documented entry point exists
grep -n "python app.py" README.md
ls -la app.py main.py server.py  # Verify actual entry point

# Check if documented dependencies match
grep -A 10 "## Installation" README.md
diff <(grep -E "^[a-zA-Z]" README.md | sort) <(grep -E "^[a-zA-Z]" requirements.txt | sort)

# Check if usage examples reference real functions
grep -E "from .* import|import .*" README.md | while read import; do
    # Verify each import exists in codebase
done
```

**Finding example:**
```json
{
  "severity": "high",
  "category": "doc_conflict",
  "title": "README setup command references non-existent file",
  "description": "README.md line 23 instructs users to run 'python app.py' but the actual entry point is 'main.py'",
  "recommendation": "Update README.md line 23 to 'python main.py' to match actual project structure",
  "evidence": "README.md:23 shows 'python app.py', but ls shows only main.py exists as entry point",
  "metadata": {"doc_type": "readme"}
}
```

#### API Documentation (OpenAPI/Swagger)

**What to check:**

1. **Endpoints:** Do documented routes match actual route definitions?
2. **Request schemas:** Do documented parameters match function signatures?
3. **Response schemas:** Do documented responses match what tests assert?
4. **Status codes:** Do documented status codes match implementation and test assertions?
5. **Authentication:** Are auth requirements documented correctly?

**Analysis approach:**

```bash
# Read OpenAPI spec
cat docs/openapi.yaml

# Extract documented endpoints
grep "^  /.*:" docs/openapi.yaml

# Compare with actual route definitions (Python Flask example)
grep -r "@app.route\|@router\|@bp.route" api/ services/

# Check documented status codes vs test assertions
# OpenAPI says: "201: Resource created"
# Test file should assert status 201
grep "assert.*status.*201\|expect.*status.*201" tests/api/*.py
```

**Cross-reference with tests:**

```python
# If API doc says:
# POST /users -> 201 Created with user object

# But test asserts:
def test_create_user():
    response = client.post('/users', json={'name': 'test'})
    assert response.status_code == 200  # DOC CONFLICT!
```

**Finding example:**
```json
{
  "severity": "critical",
  "category": "doc_conflict",
  "title": "API documentation status code contradicts test assertion",
  "description": "OpenAPI spec documents POST /users returns 201, but test_create_user() asserts status 200",
  "recommendation": "Fix either the API implementation to return 201 or update OpenAPI spec to document 200. Tests should match reality.",
  "evidence": "openapi.yaml:45 documents '201: Created', tests/api/test_users.py:23 asserts 'status_code == 200'",
  "metadata": {"doc_type": "api_doc", "endpoint": "POST /users"}
}
```

#### Inline Comments and Docstrings

**What to check:**

1. **Function docstrings:** Do parameter descriptions match actual parameters?
2. **Return type docs:** Do documented return types match implementation?
3. **Exception docs:** Do "raises" clauses match actual exceptions and tests?
4. **Algorithm descriptions:** Do comments accurately describe what the code does?
5. **TODO/FIXME comments:** Are they still relevant or is the work completed?

**Analysis approach:**

**Python docstrings:**
```bash
# Extract function signature and docstring
grep -A 20 "^def function_name" source.py

# Check if docstring parameters match actual parameters
# docstring says: "param user_id: User identifier"
# but function signature is: def func(uid):  # MISMATCH
```

**JavaScript JSDoc:**
```bash
# Extract JSDoc and function
grep -B 5 "^function\|^export function" source.js
```

**Check against tests for exception documentation:**
```python
# If docstring says:
"""
Raises:
    ValueError: If input is negative
"""

# Verify test covers this:
grep "ValueError\|pytest.raises" test_file.py
```

**TODO/FIXME audit:**
```bash
# Find all TODO comments
grep -rn "TODO\|FIXME\|XXX\|HACK" --include="*.py" --include="*.js" --include="*.go" --include="*.java"

# Cross-reference with git history and recent changes
# If TODO says "Fix after API v2 release" but API v2 was released 6 months ago, it's stale
```

**Finding examples:**

```json
{
  "severity": "medium",
  "category": "doc_conflict",
  "title": "Docstring parameter name doesn't match function signature",
  "description": "Function validate_user() has parameter 'uid' but docstring documents 'user_id'",
  "recommendation": "Update docstring to use 'uid' to match actual parameter name",
  "evidence": "Line 45 signature: def validate_user(uid, email), line 47 docstring: 'param user_id'",
  "metadata": {"doc_type": "docstring", "function": "validate_user"}
}
```

```json
{
  "severity": "high",
  "category": "gap",
  "title": "Docstring claims function raises ValueError but no test verifies",
  "description": "process_data() docstring says 'Raises ValueError if data is empty' but no test uses pytest.raises(ValueError)",
  "recommendation": "Add test that passes empty data and verifies ValueError is raised",
  "evidence": "Docstring at line 67 documents ValueError, grep found no pytest.raises in test_process_data()",
  "metadata": {"doc_type": "docstring", "exception": "ValueError"}
}
```

```json
{
  "severity": "medium",
  "category": "weakness",
  "title": "Stale TODO comment for completed work",
  "description": "Comment 'TODO: Add authentication after OAuth implementation' but OAuth was implemented 3 months ago (git log)",
  "recommendation": "Remove TODO comment or implement the authentication",
  "evidence": "Line 123 has TODO dated 2025-10, OAuth merged in commit a4f3c21 on 2025-12",
  "metadata": {"doc_type": "comment", "comment_type": "TODO"}
}
```

#### Changelog Documentation

**What to check:**

1. **Version entries:** Do changelog entries match actual code changes?
2. **Breaking changes:** Are breaking changes clearly documented?
3. **Added features:** Does changelog match new functions/endpoints added?
4. **Bug fixes:** Do documented fixes correspond to actual bug fix commits?
5. **Deprecation warnings:** Are deprecated features documented?

**Analysis approach:**

```bash
# Read changelog
cat CHANGELOG.md

# Compare with git log
git log --oneline --since="2024-01-01" | head -20

# Check if breaking changes are documented
# If function signature changed, should be in BREAKING CHANGES section
git diff v1.0.0..v2.0.0 -- "*.py" | grep "^-def\|^+def"

# Cross-reference with test changes
# If changelog says "Fixed login bug", should see test changes
git log --grep="login" --name-only | grep test
```

**Finding example:**
```json
{
  "severity": "high",
  "category": "gap",
  "title": "Breaking change not documented in changelog",
  "description": "Function authenticate() signature changed from (username, password) to (credentials) in v2.0.0 but CHANGELOG has no BREAKING CHANGES section",
  "recommendation": "Add BREAKING CHANGES entry to CHANGELOG.md for v2.0.0 documenting the authenticate() signature change",
  "evidence": "git diff v1.0.0..v2.0.0 shows signature change at line 45, CHANGELOG.md has no breaking changes section",
  "metadata": {"doc_type": "changelog", "version": "v2.0.0"}
}
```

#### Configuration Documentation

**What to check:**

1. **Environment variables:** Are all env vars documented?
2. **Default values:** Do documented defaults match code defaults?
3. **Required vs optional:** Is optionality documented correctly?
4. **Data types:** Are types (string, int, bool) documented correctly?
5. **Example configs:** Do example configs work with current code?

**Analysis approach:**

```bash
# Find environment variable usage in code
grep -r "os.getenv\|process.env\|System.getenv\|ENV\[" --include="*.py" --include="*.js" --include="*.go"

# Extract env var names
grep -rh "os.getenv" | sed "s/.*getenv('\([^']*\)'.*/\1/" | sort -u

# Compare with documented env vars
grep "^[A-Z_]*=" .env.example

# Check if defaults match
# Code: os.getenv('TIMEOUT', '30')
# Docs: TIMEOUT=60  # MISMATCH
```

**Finding example:**
```json
{
  "severity": "high",
  "category": "doc_conflict",
  "title": "Documented default timeout doesn't match code default",
  "description": "Configuration doc says TIMEOUT defaults to 60 but code uses getenv('TIMEOUT', '30')",
  "recommendation": "Update documentation to reflect actual default of 30 seconds or change code default to 60",
  "evidence": "docs/config.md:12 documents 'default: 60', app.py:45 shows os.getenv('TIMEOUT', '30')",
  "metadata": {"doc_type": "config_doc", "setting": "TIMEOUT"}
}
```

### 4. Severity Guidelines

| Severity | Criteria | Examples |
|----------|----------|----------|
| critical | API documentation contradicts test assertions, users will get wrong results following docs | API doc says POST returns 200 but tests assert 201; README install command doesn't work |
| high | README setup instructions are wrong (blocking user onboarding), breaking changes not in changelog, config docs wrong | README says run app.py but file doesn't exist; v2.0 broke API but no BREAKING CHANGES section |
| medium | Stale docstrings, outdated inline comments, TODO for completed work, minor config doc errors | Docstring parameter names don't match; TODO comment for work done 3 months ago |
| low | Minor wording inaccuracies, changelog formatting, missing docs for minor internal features | Typo in comment; changelog doesn't mention internal refactor; edge case not documented |

### 5. Nested Parallelism Strategy

Based on partition size, determine if subagents should be spawned:

| File Count | Strategy | Action |
|------------|----------|--------|
| < 20 files | Direct review | Analyze all files directly, no subagents |
| 20-100 files | Split modules | Group by logical module, spawn child agents per module |
| 100+ files | Recursive split | Split into modules, children may split further (max depth 3) |

**Example for 75 files (split modules):**

```bash
# Group documentation by category
# - README/setup docs -> module_setup
# - API docs -> module_api
# - Source docstrings -> module_source
# - Config docs -> module_config

# Spawn 4 child agents, one per module
```

Ensure unique finding IDs across subagents by including module identifier: `doc-{partition}-{module}-{seq}`

### 6. Write Findings to JSONL

Write each finding to `.test-audit/findings/doc-{partition}.jsonl`:

```bash
cat >> .test-audit/findings/doc-api.jsonl << 'EOF'
{"id":"doc-api-001","skill":"doc-review","partition":"api/handlers","language":"python","dimension":"doc_alignment","severity":"critical","effort":"quick","category":"doc_conflict","file":"docs/openapi.yaml","test_file":"tests/api/test_handlers.py","line_range":[45,52],"title":"API doc status code contradicts test assertion","description":"OpenAPI spec documents POST /users returns 201 Created, but test_create_user() asserts status 200. Users following API docs will expect 201.","recommendation":"Either update API implementation to return 201 (preferred for REST POST semantics) or update OpenAPI spec to document 200. Ensure tests match production behavior.","evidence":"openapi.yaml line 45 specifies '201: User created successfully', test_handlers.py line 89 has 'assert response.status_code == 200'","related_findings":[],"metadata":{"doc_type":"api_doc","endpoint":"POST /users","discrepancy":"status_code"}}
{"id":"doc-api-002","skill":"doc-review","partition":"api/handlers","language":"python","dimension":"doc_alignment","severity":"high","effort":"moderate","category":"gap","title":"Docstring claims function raises ValueError but no test verifies","description":"User.validate() docstring documents 'Raises ValueError if email is invalid' but no test uses pytest.raises(ValueError) to verify this behavior.","recommendation":"Add test_validate_user_invalid_email() that passes invalid email and uses pytest.raises(ValueError). This ensures documented exception behavior is tested.","evidence":"models.py line 67 docstring says 'Raises: ValueError', grep 'pytest.raises.*ValueError' in test_models.py returned no matches","related_findings":[],"metadata":{"doc_type":"docstring","function":"User.validate","exception":"ValueError"}}
EOF
```

Each finding follows the schema:
```json
{
  "id": "doc-{partition}-{sequence}",
  "skill": "doc-review",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "doc_alignment",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "doc_conflict|gap|weakness",
  "file": "path/to/doc/or/source",
  "test_file": "path/to/test or null",
  "line_range": [start, end] or null,
  "title": "One-line summary",
  "description": "What the doc says vs what the code/tests do",
  "recommendation": "Whether to update the doc or the code",
  "evidence": "Doc excerpt vs code/test excerpt showing the conflict",
  "related_findings": [],
  "metadata": {"doc_type": "readme|api_doc|docstring|comment|changelog|config_doc"}
}
```

**Effort Guidelines:**
- **quick** (< 1 hour): Update docstring, fix README typo, update changelog entry
- **moderate** (1 hour - 1 day): Rewrite API docs section, update multiple docstrings, add missing tests
- **significant** (> 1 day): Comprehensive API doc overhaul, document entire undocumented module

**Category:**
- **doc_conflict**: Documentation contradicts implementation or tests
- **gap**: Documentation missing or test coverage missing for documented behavior
- **weakness**: Documentation exists but is incomplete, unclear, or potentially misleading

## Examples

### Example 1: API Documentation Conflict

**OpenAPI spec:** `docs/openapi.yaml`

```yaml
paths:
  /api/users:
    post:
      summary: Create new user
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
```

**Test file:** `tests/api/test_users.py`

```python
def test_create_user():
    response = client.post('/api/users', json={'name': 'Alice'})
    assert response.status_code == 200  # CONFLICT!
    assert 'id' in response.json()
```

**Analysis:**
- OpenAPI spec documents 201 Created
- Test asserts 200 OK
- This is a critical conflict: users following API docs expect 201

**Finding:**
```json
{
  "id": "doc-users-001",
  "skill": "doc-review",
  "partition": "api/users",
  "language": "python",
  "dimension": "doc_alignment",
  "severity": "critical",
  "effort": "quick",
  "category": "doc_conflict",
  "file": "docs/openapi.yaml",
  "test_file": "tests/api/test_users.py",
  "line_range": [12, 18],
  "title": "POST /api/users status code: doc says 201, test asserts 200",
  "description": "OpenAPI specification documents POST /api/users returning 201 Created, but integration test test_create_user() asserts status 200 OK. This creates confusion for API consumers who will expect 201 based on documentation.",
  "recommendation": "Update API implementation to return 201 for POST (follows REST conventions for resource creation). Then update test assertion to expect 201. Alternatively, update OpenAPI spec to document 200, but 201 is preferred for REST semantics.",
  "evidence": "openapi.yaml line 15 specifies '201: User created successfully', test_users.py line 23 asserts 'response.status_code == 200'",
  "related_findings": [],
  "metadata": {
    "doc_type": "api_doc",
    "endpoint": "POST /api/users",
    "expected_status": "201",
    "actual_status": "200"
  }
}
```

### Example 2: README Setup Instructions

**README.md:**

```markdown
## Installation

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the application:
   ```bash
   python app.py
   ```

3. Visit http://localhost:8000
```

**Actual project structure:**

```bash
$ ls
main.py  requirements.txt  api/  tests/
# No app.py exists!

$ grep "if __name__" *.py
main.py:if __name__ == '__main__':
```

**Port configuration in main.py:**

```python
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)  # Port 5000, not 8000!
```

**Analysis:**
- README says run `python app.py` but file doesn't exist
- README says port 8000 but app runs on 5000
- Users cannot follow setup instructions

**Findings:**
```json
{
  "id": "doc-setup-001",
  "skill": "doc-review",
  "partition": "root",
  "language": "python",
  "dimension": "doc_alignment",
  "severity": "high",
  "effort": "quick",
  "category": "doc_conflict",
  "file": "README.md",
  "test_file": null,
  "line_range": [8, 10],
  "title": "README instructs running non-existent app.py file",
  "description": "README.md line 8 tells users to run 'python app.py' but this file doesn't exist. The actual entry point is main.py. New users cannot start the application following documentation.",
  "recommendation": "Update README.md line 8 to 'python main.py'. Add verification step to setup docs that tests these instructions.",
  "evidence": "README.md:8 shows 'python app.py', ls output shows only main.py exists, grep found '__main__' only in main.py",
  "related_findings": ["doc-setup-002"],
  "metadata": {
    "doc_type": "readme",
    "section": "installation",
    "documented_file": "app.py",
    "actual_file": "main.py"
  }
}
```

```json
{
  "id": "doc-setup-002",
  "skill": "doc-review",
  "partition": "root",
  "language": "python",
  "dimension": "doc_alignment",
  "severity": "medium",
  "effort": "quick",
  "category": "doc_conflict",
  "file": "README.md",
  "test_file": null,
  "line_range": [11, 11],
  "title": "README documents wrong port number",
  "description": "README.md says application runs on port 8000, but main.py configures port 5000. Users visiting localhost:8000 will get connection refused.",
  "recommendation": "Update README.md to document port 5000, or change main.py to use port 8000 to match documentation.",
  "evidence": "README.md:11 shows 'localhost:8000', main.py:45 has 'port=5000'",
  "related_findings": ["doc-setup-001"],
  "metadata": {
    "doc_type": "readme",
    "section": "installation",
    "documented_port": "8000",
    "actual_port": "5000"
  }
}
```

### Example 3: Stale Docstring

**Source file:** `services/auth.py`

```python
def authenticate(credentials):
    """
    Authenticate user with username and password.

    Args:
        username (str): User's username
        password (str): User's password

    Returns:
        dict: User session with token

    Raises:
        ValueError: If username or password is missing
        AuthenticationError: If credentials are invalid
    """
    if not credentials or 'email' not in credentials:
        raise ValueError("Email required")

    # ... rest of implementation
```

**Analysis:**
- Docstring documents `username` parameter but function takes `credentials` dict
- Docstring says "username" but implementation uses "email"
- Docstring documents `password` parameter that doesn't exist
- Parameter descriptions are completely wrong

**Test file:** `tests/test_auth.py`

```python
def test_authenticate_no_email():
    with pytest.raises(ValueError, match="Email required"):
        authenticate({'password': 'test'})
```

**Finding:**
```json
{
  "id": "doc-auth-001",
  "skill": "doc-review",
  "partition": "services/auth",
  "language": "python",
  "dimension": "doc_alignment",
  "severity": "medium",
  "effort": "quick",
  "category": "doc_conflict",
  "file": "services/auth.py",
  "test_file": "tests/test_auth.py",
  "line_range": [12, 24],
  "title": "Docstring parameters don't match function signature",
  "description": "authenticate() docstring documents two parameters (username, password) but function actually takes one parameter (credentials dict). Implementation also uses 'email' not 'username'. Docstring is stale from earlier refactoring.",
  "recommendation": "Update docstring to document credentials parameter as dict with email and password keys. Remove separate username/password parameter docs.",
  "evidence": "Line 12 signature: def authenticate(credentials), lines 16-17 document username/password params, line 25 implementation checks 'email' key",
  "related_findings": [],
  "metadata": {
    "doc_type": "docstring",
    "function": "authenticate",
    "documented_params": ["username", "password"],
    "actual_params": ["credentials"]
  }
}
```

## Troubleshooting

### Generated Documentation

**Problem:** Auto-generated docs (Sphinx, JSDoc) may be out of sync with source.

**Solution:**
- Check last generation timestamp
- Compare generated docs with source docstrings
- Recommend regenerating docs as part of CI/CD
- Lower severity if regeneration fixes the issue

### Multiple Documentation Sources

**Problem:** Same concept documented in multiple places (README, wiki, inline comments) with conflicting information.

**Solution:**
- Identify all documentation sources for same feature
- Flag conflicts between different doc sources
- Recommend single source of truth
- Note which source is most authoritative (usually code comments > README > wiki)

### Version-Specific Documentation

**Problem:** Documentation may be correct for one version but not another.

**Solution:**
- Check if docs are versioned (docs/v1.0, docs/v2.0)
- Use git tags to check what was correct at each version
- Flag docs that should be versioned but aren't
- Recommend maintaining version-specific docs for major versions

### Outdated Examples

**Problem:** Code examples in docs use deprecated APIs or old syntax.

**Solution:**
- Extract code blocks from markdown: grep -A 10 "^```python"
- Try to parse/lint extracted code
- Check if imported modules exist
- Check if function calls match current API
- Recommend testing doc examples in CI

### Documentation in Different Languages

**Problem:** Comments in source code are in different languages than main documentation.

**Solution:**
- Note language mixing as weakness (not conflict)
- Focus on technical accuracy over language
- Recommend consistency if multilingual team

### Private vs Public API Documentation

**Problem:** Internal functions with stale docs flagged incorrectly.

**Solution:**
- Focus on public API documentation quality
- Lower severity for private function doc issues
- Note that private APIs still benefit from accurate docs
- Prioritize user-facing documentation fixes
