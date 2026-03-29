# Common Test Failure Patterns

Catalog of failure patterns encountered during iterative test improvement, with root causes and fixes. Ordered by frequency.

## Status Indicators

When reporting failures, use these indicators for clarity:

- ✓ PASS — Test/validation passed
- ✗ FAIL — Test/validation failed
- ⚠ WARNING — Non-fatal issue, proceed with caution
- 🔴 CRITICAL — Circuit breaker triggered, loop must stop

These align with the grade color system: 🟢 A/A-, 🟡 B+/B, 🟠 B-/C+, 🔴 C/D/F.

## 0. Environment Detection Failures

**Error (pytest-cov not installed):**
```
unrecognized arguments: --cov
```

**Root cause:** pytest-cov package not installed in the environment, but Gate 2 (coverage proof) requires it.

**Fix:**
```bash
pip install pytest-cov  # or: uv pip install pytest-cov
```

**Prevention:** Step 0 (Environment Detection) checks for pytest-cov and installs it before the improvement loop starts.

---

**Error (package name not found):**
```
Coverage.py warning: No data was collected. (no-data-collected)
```

**Root cause:** Wrong package name passed to `--cov=<package>`. The harness guessed incorrectly or `pyproject.toml` structure is non-standard.

**Fix:**
1. Check `pyproject.toml` for actual package structure
2. Manually inspect project root for directories with `__init__.py`
3. Update `.test-audit/env.json` with correct `source_package` value

**Prevention:** Step 0 detection tries multiple heuristics (hatch config, setuptools config, project name, directory scan) to find the correct package name.

---

**Error (no tests/ directory):**
```
ERROR: file or directory not found: tests/
```

**Root cause:** Project uses a different test directory name (`test/`, `spec/`, etc.) or tests live alongside source code.

**Fix:**
1. Check for alternate test locations: `find . -name "test_*.py" -o -name "*_test.py"`
2. Update `test_command` in `.test-audit/env.json` to point to the correct directory
3. If tests are inline, adjust audit and writer prompts to use correct paths

**Prevention:** Step 0 detection should check if `tests/` exists before proceeding. If not found, search for alternative patterns and ask user to confirm test location.

## 1. NoActiveAppError / LookupError on active_app

**Error:**
```
LookupError: <ContextVar name='active_app' at 0x...>
```
or
```
textual._context.NoActiveAppError
```

**Root cause:** Test constructs a Textual widget (e.g., `ActionList()`, `NoteViewer()`) and calls a method that triggers DOM operations (`update()`, `clear()`, `query()`, `_rebuild()`, `remove()`) without the widget being mounted in a running Textual app.

**Fix options:**
1. **Mock the DOM method:** If testing state logic, mock or skip the DOM call
2. **Test state directly:** Set/read internal attributes without calling methods that rebuild
3. **Use Pilot:** For DOM-dependent code, use Pilot tests (see `textual-testing:test-tui` skill) instead of trying to mock the entire app context

**Example fix:**
```python
# BAD: calls _rebuild() which needs app context
widget = ActionList()
widget.load_groups(groups)  # triggers _rebuild() -> clear() -> active_app.get()

# GOOD: test state directly
widget = ActionList()
widget._groups = groups
assert len(widget._groups) == 1
```

## 2. Pydantic ValidationError: Field required

**Error:**
```
pydantic_core._pydantic_core.ValidationError: 1 validation error for NoteFrontmatter
created
  Field required [type=missing, ...]
```

**Root cause:** Test constructs a Pydantic model without all required fields. Models evolve — a field that was optional may become required.

**Fix:** Always include ALL required fields. For `NoteFrontmatter`:
```python
from datetime import datetime

fm = NoteFrontmatter(
    note_id="test-note",
    source="manual",
    created=datetime(2026, 3, 25),  # REQUIRED
    importance=Importance.STANDARD,
    note_type=NoteType.OTHER,
)
```

**Prevention:** Before writing tests, read the model class to see which fields are required (no default value).

## 3. TypeError: ModalScreen.__init__() got an unexpected keyword argument

**Error:**
```
TypeError: ModalScreen.__init__() got an unexpected keyword argument 'action_id'
```

**Root cause:** Screen constructor uses `**kwargs` which passes unknown args to `ModalScreen.__init__()`. Textual's `ModalScreen` only accepts specific kwargs (`id`, `classes`, `name`).

**Fix:** Check the actual constructor signature in the source code. Common mistakes:

| Screen | Wrong | Correct |
|---|---|---|
| `ActionEditScreen` | `ActionEditScreen(action_id=..., task=...)` | `ActionEditScreen(task=..., owner=..., due=...)` |
| `DelegateScreen` | `DelegateScreen(owners=..., current_owner=...)` | `DelegateScreen(current_owner=..., known_owners=..., task_label=...)` |
| `CommandPaletteScreen` | `CommandPaletteScreen(plugin_registry=...)` | `CommandPaletteScreen(extra_commands=...)` |
| `DueDateScreen` | `DueDateScreen(task=..., due=...)` | `DueDateScreen(current_due=..., task=...)` |

**Prevention:** Always `grep 'def __init__'` on the screen class before writing tests.

## 4. Textual _task Attribute Collision

**Error:**
```
TypeError: '_asyncio.Task' object is not subscriptable
```

**Root cause:** Textual's `MessagePump._task` is an internal `asyncio.Task` assigned during widget mounting. If a screen/widget stores its own data in `self._task`, it gets silently overwritten by Textual's internal `_task` during `super().__init__()` or mounting.

**Fix:** Rename the attribute to something that doesn't collide:
```python
# BAD
self._task = task  # overwritten by Textual's MessagePump._task

# GOOD
self._task_label = task  # no collision
```

**Prevention:** Never use `self._task` in Textual widget/screen subclasses.

## 5. AttributeError: Wrong Method Name

**Error:**
```
AttributeError: 'PluginRegistry' object has no attribute 'get_commands'. Did you mean: 'all_commands'?
```

**Root cause:** Test calls a method name that doesn't exist on the class. Often a guess or outdated API.

**Fix:** Check the actual class definition:
```bash
grep -n 'def ' path/to/module.py
```

**Prevention:** Always read the source before writing test assertions against specific method names.

## 6. TUIState.save() Path Error

**Error:**
```
[Errno 2] No such file or directory: '/path/to/file.json/.tui-state.json'
```

**Root cause:** `TUIState.save()` expects a **directory** path (it appends `/.tui-state.json`), but test passed a file path.

**Fix:**
```python
# BAD
state.save(tmp_path / "state.json")  # tries to create state.json/.tui-state.json

# GOOD
state.save(tmp_path)  # creates tmp_path/.tui-state.json
```

## 7. Infinite Loop in Search Highlight

**Error:** Test hangs indefinitely (no error output).

**Root cause:** `str.find(query, pos)` with empty `query` returns `pos` every time, and `pos += len(query)` with `len("")==0` never advances. Infinite loop.

**Fix:** Guard against empty query:
```python
if not query:
    self._match_count = 0
    return
```

**Prevention:** Always include empty-string boundary tests for search/filter functions.

## 8. Agent Output Token Limit

**Error:**
```
API Error: Claude's response exceeded the 8192 output token maximum.
```

**Root cause:** Agent output includes the Write tool content (the test file) + pytest output + response text. A 50-test file is ~4000-6000 output tokens, leaving almost nothing for the rest. This was the most persistent failure mode in practice — hit 5+ times across loops.

**Fix (immediate):** Check if the file was written before the agent died — the Write tool call often succeeds before the response that triggers the limit. If the file exists and has content, run pytest on it directly. If not, re-dispatch with a smaller scope (≤10 tests) and `PRODUCE NO SUMMARY AT ALL`.

**Fix (structural — prevents recurrence):**
1. **Cap at 20 tests per agent.** If a dimension needs 60 tests, dispatch 3 agents with 20 each to separate files (`test_unit_loop4a.py`, `...loop4b.py`, `...loop4c.py`)
2. **Assign gap ranges, not whole JSONL.** Agent reads only its slice of findings (gaps 1-20, not all 200)
3. **Write to new files, never append.** Appending reads the whole existing file (input tokens) then rewrites it (output tokens) — double penalty
4. **Enforce 1-sentence summary.** Prompt must say `KEEP YOUR FINAL SUMMARY TO EXACTLY 1 SENTENCE`

**Token budget breakdown (8192 limit):**
```
Write tool (20 tests)  ~1500-2500 tokens
Pytest output          ~200-500 tokens
Agent response text    ~100-300 tokens
─────────────────────────────────
Total                  ~1800-3300 tokens  ← safe margin

Write tool (50 tests)  ~4000-6000 tokens
Pytest output          ~500-1000 tokens
Agent response text    ~500-2000 tokens
─────────────────────────────────
Total                  ~5000-9000 tokens  ← frequently exceeds limit
```

**Prevention:** The dispatch step should always chunk: `agents_needed = ceil(target_count / 20)`. This is now codified in the writer-prompt template and SKILL.md dispatch logic.

## 9. Permission Test Failures

**Error:**
```
PermissionError: [Errno 13] Permission denied
```

**Root cause:** Test makes a directory read-only (`chmod 0o444`) but then code tries to read a file inside it. The code's error handler doesn't catch `PermissionError` — only `FileNotFoundError` and `json.JSONDecodeError`.

**Fix options:**
1. Fix the source code to also catch `PermissionError`/`OSError`
2. Adjust the test to only make specific files read-only, not the whole directory
3. Add `try/finally` to restore permissions (important for cleanup)

## 10. Test Fluff (Quality Gate Failures)

**Pattern:** Tests that pass but don't test anything meaningful.

**Examples of fluff:**
```python
# Pure construction — no logic tested
def test_widget_exists():
    w = Widget()
    assert w is not None

# Tautology
def test_true():
    assert True

# State assignment only — no behavior
def test_sets_field():
    obj.x = 5
    assert obj.x == 5  # only if x has no setter logic
```

**Fix:** Tests must exercise actual code paths:
```python
# GOOD: tests actual filtering logic
def test_filter_hides_done():
    widget._hide_done = True
    widget._groups = [open_group, done_group]
    visible = widget._filter_groups(date.today())
    assert len(visible) == 1
    assert visible[0].status == ActionItemStatus.OPEN
```

## 11. Agent Exceeds Test Count Cap

**Error:** Agent writes 35 tests when assigned 20.

**Root cause:** Agents treat "up to N" or "write N+" as a suggestion rather than a hard limit. Soft language like "approximately", "around", "up to" is interpreted as flexible.

**Fix:** Use imperative language in the prompt: "Write EXACTLY N tests" or "Assign EXACTLY N tests per agent (max 20). Not 'up to' — agents treat soft caps as suggestions."

**Prevention:** The validation pipeline should count `def test_*` functions in the output file and compare against the assigned count. If it exceeds the assigned count, flag it in Gate 1.

## 12. Async Mock RuntimeWarning

**Error:**
```
RuntimeWarning: coroutine 'AsyncMock' was never awaited
RuntimeWarning: Enable tracemalloc to get the object allocation traceback
```

**Root cause:** Test uses `MagicMock` to mock an async method. When the code calls `await mocked_method()`, Python warns that the coroutine was never awaited because `MagicMock` returns a regular Mock object, not a coroutine.

**Fix:** Use `AsyncMock` from `unittest.mock` instead:
```python
# BAD: MagicMock for async method
from unittest.mock import MagicMock
service.fetch_data = MagicMock(return_value={"key": "value"})
await service.fetch_data()  # RuntimeWarning: coroutine was never awaited

# GOOD: AsyncMock for async method
from unittest.mock import AsyncMock
service.fetch_data = AsyncMock(return_value={"key": "value"})
await service.fetch_data()  # No warning
```

**Prevention:** Add to UNIVERSAL RULES in writer prompt template: "Use `AsyncMock` (not `MagicMock`) for any async method mock to avoid RuntimeWarning"
