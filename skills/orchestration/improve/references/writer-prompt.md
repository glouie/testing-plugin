# Test Writer Agent Prompt Template

Template used by the improve skill when dispatching parallel test-writing agents.

## Template

```
You're in {project_root}. Write {target_count}+ NEW {dimension} tests to close gaps identified in the audit.

**Step 0 (Pre-flight):** Before writing tests, verify you can import the modules you're testing:
  - Read the findings to see which modules/functions are being tested
  - Try importing the module: `from {module} import {function}`
  - If import fails, STOP and report the error — don't write tests for non-existent code

**Step 1:** Read `.test-audit/findings/{findings_file}` — ONLY read lines {gap_offset} to {gap_end} (your assigned chunk).
  - DO NOT read findings outside your assigned range
  - DO NOT try to address gaps from other agents' chunks

**Step 2:** Read existing test files to avoid duplicates: {existing_test_files}

**Step 3:** Write ALL tests into: {output_file}

**Step 4:** After writing tests, update state file `.test-audit/improve-state.json`:
  - Move your agent from `pending_agents` to `completed_agents`
  - Include: dimension, chunk, file path, test count
  - This enables loop resumability if interrupted

RULES:
{dimension_specific_rules}

UNIVERSAL RULES:
- Each test must target a specific gap from the findings file
- Each test must have at least one meaningful assertion (not assert True)
- For Pydantic models, include ALL required fields (especially `created: datetime`)
- Do NOT call Textual widget methods outside app context (update, clear, query, _rebuild)
- Screen constructors — check actual __init__ signature before using
- Use `AsyncMock` (not `MagicMock`) for any async method mock to avoid RuntimeWarning
- Follow the EXACT test count assigned — this is a hard limit, not a suggestion
- Run `python -m pytest {output_file} -q --tb=short` to verify ALL pass
- Fix failures immediately — read the error, diagnose root cause, then fix
- Update state file after tests pass (Step 4 above)
- KEEP YOUR FINAL SUMMARY TO EXACTLY 1 SENTENCE
```

## Token Limit Mitigation

Agent output is capped at `CLAUDE_CODE_MAX_OUTPUT_TOKENS` (default 8192). A single Write tool call for a large test file can consume 3000-5000 tokens, and pytest output adds more. To stay under the limit:

### Strategy 1: Cap Tests Per Agent (primary)

**Never assign more than 20 tests to a single agent.** If a dimension needs 60 tests, dispatch 3 agents with 20 each, writing to separate files (e.g., `test_unit_loop4a.py`, `test_unit_loop4b.py`, `test_unit_loop4c.py`).

Chunking formula:
```
agents_needed = ceil(target_count / 20)
chunk_size = ceil(target_count / agents_needed)
```

### Strategy 2: Assign Gap Ranges

Each agent gets a slice of the findings JSONL, not the whole file:
```
Agent 1: gaps 1-20   → test_unit_loop4a.py
Agent 2: gaps 21-40  → test_unit_loop4b.py
Agent 3: gaps 41-60  → test_unit_loop4c.py
```

This prevents agents from reading 200+ gaps and trying to address them all.

### Strategy 3: Enforce Minimal Output

The prompt template includes `KEEP YOUR FINAL SUMMARY TO EXACTLY 1 SENTENCE`. This is critical — agents that write reflections, explanations, or detailed summaries waste tokens.

### Strategy 4: Prefer New Files Over Append

For dimensions that previously appended (boundary, performance, smoke), switch to unique files per loop+chunk:
```
tests/test_boundary_loop4a.py  (not appending to test_boundary.py)
```

Appending requires reading the entire existing file first (consumes input tokens) and writing the entire file back (consumes output tokens). Fresh files are cheaper on both ends.

### When Token Limit Is Still Hit

If an agent fails with the token limit despite chunking:
1. Check if the file was written before the agent died (the Write happens before the summary)
2. If the file exists and has content, run pytest on it — it may be complete
3. If not, re-dispatch with a smaller chunk (10 tests max) and `PRODUCE NO SUMMARY AT ALL — JUST WRITE THE FILE AND RUN PYTEST`

## Template Variables

| Variable | Source | Description |
|---|---|---|
| {project_root} | Current directory | Absolute path to project |
| {target_count} | Gap-closing computation | Minimum tests to write |
| {dimension} | Scoring dimension | e.g., "unit", "functional", "boundary" |
| {findings_file} | Findings directory | e.g., "unit-all.jsonl" |
| {existing_test_files} | Test directory listing | Comma-separated paths |
| {output_file} | Derived from dimension + loop | e.g., "tests/tui/test_unit_loop4.py" |
| {dimension_specific_rules} | See below | Rules specific to this dimension |

## Test Type Groups

Writer agents are grouped by test type, not just scoring dimension. This ensures agents receive appropriate instructions and avoid anti-patterns.

### Unit agents
**Purpose:** Pure logic, mocked dependencies, no Textual imports
- Test pure functions, utilities, data transformations
- Mock all external dependencies (services, APIs, file I/O)
- Verify return values, state changes, exception handling
- Never instantiate Textual widgets or screens
- Never import from `textual.*` unless mocking

### TUI-state agents
**Purpose:** Textual screens/widgets tested via state/attributes, DOM calls mocked
- Test widget/screen state management without rendering
- Access internal attributes directly (e.g., `widget._groups`, `screen._current_filter`)
- Mock or skip DOM methods (update, clear, query, _rebuild, compose)
- Focus on business logic within Textual components
- Never call methods that require active app context

### Pilot agents
**Purpose:** Async tests using app.run_test(), full rendering, for DOM-heavy code
- Use `@pytest.mark.asyncio` on every test
- Wrap in `async with app.run_test(size=(80,24))` pattern
- Test full user workflows: key presses, screen transitions, modal interactions
- Create minimal test fixtures with tmp_path for file-based tests
- For DOM-heavy modules (>50% uncovered lines in compose/mount/update/query methods)

## Dimension-Specific Rules

> **Note:** The test type groups below describe agent ROLES, not framework-specific patterns. Framework patterns come from companion plugins loaded into the agent's context (e.g., `textual-testing:test-tui` for Pilot agents testing Textual apps).

### Unit Tests
```
- Test pure logic, state changes, return values — not rendering
- Avoid DOM operations (update, clear, query) on unmounted widgets
- Use direct attribute access to verify state changes
- Test helper functions, utilities, data transformations
```

### Functional Tests (Pilot)
```
- @pytest.mark.asyncio on every test
- Use app.run_test(size=(80,24)) pattern
- Create minimal test vaults with tmp_path
- Valid frontmatter MUST include created: field
- Focus on user workflows: keybindings, screen transitions, modal interactions

PILOT AGENT SKILL CONTEXT:
- Load `textual-testing:test-tui` skill for Pilot API reference
- Use `app.run_test(size=(80,24))` pattern for headless testing
- Use `await pilot.press()` / `await pilot.click()` for interaction
- Assert via `app.query_one("#widget-id")` after interactions
- Create minimal test vaults with `tmp_path` for file-dependent screens
- Set timeout on Pilot tests: `@pytest.mark.timeout(30)`
```

### Boundary Tests
```
- Focus on: empty inputs, max values, unicode, special chars, None handling
- Off-by-one errors, type coercion, format edge cases
- Do NOT call Textual widget methods outside app context
```

### Integration Tests
```
- Exercise MULTIPLE modules working together
- Use tmp_path for file-based tests with realistic markdown note files
- Test data flow between modules, roundtrip operations, error propagation
```

### Performance Tests
```
- Use time.perf_counter() to measure execution time
- Set reasonable thresholds (not too tight — CI variance)
- Focus on: batch operations, large data sets, algorithmic complexity
```

### Smoke Tests
```
- Verify basic "does not crash" behavior
- Imports, instantiation, minimal Pilot runs
- Use @pytest.mark.asyncio for Pilot-based smoke tests
```

## Output File Naming Convention

Each agent writes to a unique file. The naming scheme uses loop number + chunk letter to prevent conflicts between parallel agents:

| Dimension | Single chunk | Multiple chunks |
|---|---|---|
| Unit | `tests/tui/test_unit_loop{N}.py` | `tests/tui/test_unit_loop{N}a.py`, `...loop{N}b.py` |
| Functional | `tests/tui/test_functional_loop{N}.py` | `tests/tui/test_functional_loop{N}a.py`, `...loop{N}b.py` |
| Boundary | `tests/test_boundary_loop{N}.py` | `tests/test_boundary_loop{N}a.py`, `...loop{N}b.py` |
| Integration | `tests/test_integration_loop{N}.py` | `tests/test_integration_loop{N}a.py`, `...loop{N}b.py` |
| Performance | `tests/test_performance_loop{N}.py` | `tests/test_performance_loop{N}a.py`, `...loop{N}b.py` |
| Smoke | `tests/tui/test_smoke_loop{N}.py` | `tests/tui/test_smoke_loop{N}a.py`, `...loop{N}b.py` |

**Important:** Always write to new files. Never append to existing test files — this avoids reading large files (input tokens) and rewriting them (output tokens), both of which push agents toward the token limit.

## Quality Validation

After agents complete, validate with this checklist:

1. **No assert True / assert 1==1**: `grep -r "assert True" {output_file}`
2. **Has meaningful assertions**: Each test calls at least one method on the object under test
3. **No duplicates**: Test names are unique, test logic is distinct
4. **All pass**: `python -m pytest {output_file} -q --tb=short` returns 0
5. **Deterministic**: No use of `random` or `time.time()` in assertions
