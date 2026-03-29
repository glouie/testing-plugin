---
name: improve
description: "Use when iteratively improving a test suite to reach a target grade — orchestrates audit→score→write→validate→rescore loops with parallel test-writing agents until the target is met"
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, Skill
---

# improve

The **improve** skill is the agentic harness that drives iterative test suite improvement. It loops: audit the codebase, compute scores, dispatch parallel agents to write tests targeting the highest-impact gaps, validate test quality, rescore, and repeat until a target grade is reached.

## Prerequisites

| Requirement | Check |
|---|---|
| testing:audit skill | For audit phase |
| testing:report skill | For scoring/report phase |
| Agent tool available | For parallel test-writing dispatch |
| Bash tool available | For running pytest |
| Valid `.test-audit/` workspace | Created by audit skill |

## When to Activate

Use this skill when:
- User requests "improve tests until grade X", "reach A-", "close test gaps"
- User wants automated test improvement with a target score
- User says "run the improvement loop" or "iterate on test coverage"
- After an audit reveals gaps and user wants them closed

Do NOT use when:
- User only wants an audit (use `audit` skill)
- User only wants a report (use `report` skill)
- User wants to write specific tests manually
- User wants code coverage metrics only

## Color System

This skill uses the same color conventions as the `report` and `audit` skills:

**Phase Colors:**
- 🔵 Discovery — Initial codebase exploration (discovery/ skills)
- 🟢 Analysis — Deep dimension analysis (analysis/ skills)
- 🟡 Cross-Cutting — Multi-dimension checks (cross-cutting/ skills)
- 🟣 Orchestration — Workflow coordination (orchestration/ skills)

**Grade Colors:**
- 🟢 A, A- (93-85)
- 🟡 B+, B (84-70)
- 🟠 B-, C+ (69-55)
- 🔴 C, D, F (54-0)

These colors are used in loop progress output and final reports.

## Scoring Model

Use the **coverage-ratio** model for all scoring:

```
dimension_score = 100 x tested / (tested + gaps)
```

Where:
- `tested` = number of tests covering this dimension
- `gaps` = number of untested items from the audit findings JSONL

**Why not exponential decay?** At max granularity (one finding per untested function), exponential decay penalties can reach 200-400+ per dimension, causing `e^(-400/50) ~ 0` — every dimension scores near-zero regardless of having hundreds of tests. Coverage-ratio scales linearly and remains meaningful at any granularity level.

### Grade Thresholds

| Grade | Min Score |
|---|---|
| A | 93 |
| A- | 85 |
| B+ | 78 |
| B | 70 |
| B- | 63 |
| C+ | 55 |
| C | 48 |

### Dimension Weights

Weights are loaded from `.test-audit/scoring-profile.json`. The scoring-profile skill computes adaptive weights based on the codebase archetype. Typical weights:

```json
{
  "unit_coverage": 0.22,
  "functional_coverage": 0.18,
  "boundary_testing": 0.14,
  "integration_coverage": 0.13,
  "performance_coverage": 0.08,
  "pyramid_alignment": 0.08,
  "smoke_coverage": 0.06,
  "semantic_alignment": 0.06,
  "doc_alignment": 0.03,
  "api_testing": 0.02
}
```

### Overall Score

```
overall = sum(dimension_score[i] * weight[i] for each dimension)
```

## Behavior

### Overview

```
┌─────────────────────────────────────────┐
│            IMPROVEMENT LOOP             │
│                                         │
│  1. 🔵🟢 Audit (or load existing findings)│
│  2. 🟣 Score all dimensions             │
│  3. 🟣 Check: target grade reached?     │
│     ├── YES → commit, report, done      │
│     └── NO  → continue                  │
│  4. 🟣 Compute gap-closing targets      │
│  5. 🟣 Dispatch parallel test writers   │
│  6. 🟣 Validate written tests           │
│  7. 🟣 Run full suite to confirm        │
│  8. Go to step 2                        │
│                                         │
│  Max iterations: 5 (safety limit)       │
└─────────────────────────────────────────┘
```

### Step-by-Step

#### Step 0: Environment Detection

Before running the audit or improvement loop, detect and resolve environment prerequisites to ensure cross-project portability. This step runs once at the start of the improve skill, before anything else.

**Create `.test-audit/env.json` with the following detections:**

##### 1. pytest-cov availability

Check if pytest-cov is installed:
```bash
python -m pytest --co -q --cov=. 2>&1 | head -1
```

If output contains `unrecognized arguments: --cov`, install it:
```bash
pip install pytest-cov  # or: uv pip install pytest-cov
```

**Why:** Gate 2 (coverage proof) depends on pytest-cov. Many projects list it as a dev dependency but don't have it installed.

##### 2. Source package name detection

Read `pyproject.toml` to determine the importable package name for `--cov=<package>`. Check these locations in order:
- `[tool.hatch.build.targets.wheel]` → `packages` list
- `[tool.setuptools.packages.find]` → `where` list
- `[project]` → `name` field (replace hyphens with underscores)
- Fall back to scanning for directories with `__init__.py` in project root (exclude `tests/`, `.test-audit/`, hidden directories)

Store result as `source_package` in env.json.

**Why:** Some projects use `src` layout, others use the package name directly. The harness needs to know what to pass to `--cov=`.

##### 3. pytest warnings baseline

Run pytest to capture baseline warning count:
```bash
python -m pytest tests/ -q --tb=no 2>&1 | grep "warnings"
```

Parse the count and store as `baseline_warnings` in env.json.

**Why:** Warnings can obscure real issues. Knowing the baseline lets the harness detect NEW warnings introduced by generated tests.

##### 4. Shared fixtures detection

Check for `conftest.py` files:
```bash
find tests/ -name "conftest.py"
```

Store the list of paths as `conftest_files` in env.json.

**Why:** Writer agents need to know about shared fixtures to avoid reimplementing them or missing required setup.

##### 5. Proxy module detection

Scan for modules that only re-export from external packages. A proxy module typically:
- Contains only `from external_package import *` or selective re-exports
- Has no functions/classes defined locally
- Used for API convenience, not implementation

Use basic heuristics: check if file is <50 lines and >80% are import statements.

Store paths as `proxy_modules` in env.json.

**Why:** Proxy modules show 0% coverage but don't need tests — they're just re-exports. The harness should exclude them from gap analysis.

##### Output format

Write all detection results to `.test-audit/env.json`:
```json
{
  "source_package": "src",
  "test_command": "python -m pytest tests/",
  "baseline_test_count": 323,
  "baseline_warnings": 57,
  "baseline_coverage_pct": 62,
  "conftest_files": ["tests/conftest.py"],
  "proxy_modules": ["src/core/models.py"],
  "pytest_cov_available": true,
  "python_version": "3.14.3",
  "detected_at": "2026-03-26T17:00:00Z"
}
```

##### Integration with downstream steps

- **Step 1 (Audit/Discovery):** Read `env.json` and use `source_package` for all coverage commands
- **Step 5 (Dispatch Writers):** Pass `conftest_files` info to writer agents so they know about shared fixtures
- **Step 6 (Validate / Gate 2):** Use `source_package` for `--cov=` and exclude `proxy_modules` from gap analysis
- **Scoring:** Exclude proxy modules from gap counts

**Print to user:**
```
🟣 Step 0: Environment Detection
  pytest-cov: ✓ available
  Source package: src
  Baseline: 323 tests, 57 warnings, 62% coverage
  Shared fixtures: tests/conftest.py
  Proxy modules: src/core/models.py (excluded from gaps)
  Environment saved to .test-audit/env.json
```

#### Step 1: Audit (or Reuse)

If `.test-audit/findings/` exists and has recent JSONL files:
- Ask user if they want to re-audit or reuse existing findings
- Default: reuse existing (saves time)

If no findings exist:
- Dispatch `testing:audit` skill
- Wait for completion

#### Step 2: Score All Dimensions

For each dimension:
1. Count `tested` = number of passing tests in that category
2. Count `gaps` = number of lines in `.test-audit/findings/{dimension}-all.jsonl`
3. Compute `score = 100 * tested / (tested + gaps)`
4. Apply weight from scoring-profile

Compute overall weighted score. Determine grade with color indicator.

Write results to `.test-audit/scores.json`:
```json
{
  "overall_score": 80.4,
  "overall_grade": "B+",
  "test_count": 1056,
  "test_runtime_seconds": 68.62,
  "dimension_scores": {
    "unit_coverage": {"score": 83.0, "weight": 0.22, "tested": 391, "gaps": 80},
    ...
  },
  "model": "coverage_ratio",
  "audit_mode": "max_granularity"
}
```

**Print to user:**
```
🟣 Step 2: Scoring complete
  Overall: 80.4/100 (🟡 B+)
  Unit: 83.0 (🟡 B+) | Functional: 76.2 (🟡 B) | Boundary: 68.5 (🟠 B-)
  Total tests: 1056 | Runtime: 68.6s
```

#### Step 3: Check Target

If `overall_score >= target_score`:
- Announce success with color-coded grade
- Proceed to commit and report (Step 9)
- **Print:** `🟣 Target reached! Overall: 87.2/100 (🟢 A-)`

If `iteration >= max_iterations` (default 5):
- Announce diminishing returns
- Report current score and what would be needed
- Suggest manual review of remaining gaps
- **Print:** `🟣 Max iterations reached. Current: 82.3/100 (🟡 B+), need 2.7 more points for A-`

Otherwise: continue to Step 4.
- **Print:** `🟣 Target not reached (current: 80.4, target: 85.0). Starting iteration {N}...`

#### Step 4: Compute Gap-Closing Targets

For each dimension below target, compute how many tests are needed:

```
# Target: raise this dimension's score enough to lift overall to target
needed = gaps * (target_dim_score - current_score) / (100 - target_dim_score)
```

Prioritize dimensions by **weighted impact** = `weight * (target - current)`.

Create a dispatch plan:
- 6 parallel agents (one per major dimension)
- Each agent targets the highest-impact gaps from that dimension's findings JSONL

**Print to user:**
```
🟣 Step 4: Gap-closing targets
  Unit: need 23 tests (weighted impact: 4.8)
  Functional: need 18 tests (weighted impact: 3.6)
  Boundary: need 15 tests (weighted impact: 2.1)
  Integration: need 12 tests (weighted impact: 1.7)
  Performance: need 8 tests (weighted impact: 0.9)
  Smoke: need 5 tests (weighted impact: 0.6)
```

### Test Density Assessment

Before dispatching writers, compute test density to calibrate expectations:

```
test_density = existing_test_count / total_source_statements
```

| Density | Interpretation | Strategy |
|---|---|---|
| < 0.15 | Low — many easy gaps available | Standard dispatch, expect +5-10% per loop |
| 0.15 - 0.30 | Medium — easy gaps mostly taken | Target specific uncovered functions, expect +2-5% per loop |
| > 0.30 | High — remaining gaps are hard | Focus on mock-heavy and Pilot tests, expect +0-2% per loop. Consider recommending manual review earlier (after 2 loops instead of 3). |

Example from validation runs:
- webex-notes: 323 tests / 4531 statements = 0.07 density → Low → gained +16% over 4 loops
- note-core: 1139 tests / 4377 statements = 0.26 density → Medium-High → gained +0% in 1 loop (remaining gaps are DOM-heavy)

Store density in `.test-audit/env.json` as `"test_density": 0.07`.

Use density to adjust:
1. **Max loops**: At density > 0.30, default max_loops to 2 instead of 5
2. **Agent type**: At density > 0.20, bias toward Pilot agents and deep mock agents over simple unit test agents
3. **Target expectations**: Report expected gain range to user before starting the loop

#### Step 5: Dispatch Parallel Test Writers

**Chunking rule: Assign EXACTLY N tests per agent (max 20). Not 'up to' — agents treat soft caps as suggestions.** If a dimension needs more, split into multiple agents with separate output files and gap ranges.

**Group writer agents by TEST TYPE (unit, TUI-state, Pilot), not by scoring dimension.** Unit test agents and TUI test agents need fundamentally different instructions and warnings.

**DOM-heavy module detection:** Before dispatching, scan target modules for Textual DOM usage (compose, mount, update, clear, query methods). Modules where >50% of uncovered lines are in DOM methods should be flagged as 'needs Pilot tests' and dispatched to a Pilot-capable agent, not a unit test agent.

```
agents_needed = ceil(target_count / 20)
chunk_size = ceil(target_count / agents_needed)

# Example: dimension needs 55 tests
# agents_needed = ceil(55/20) = 3
# chunk_size = ceil(55/3) = 19
# Agent A: gaps 1-19  → test_unit_loop4a.py
# Agent B: gaps 20-38 → test_unit_loop4b.py
# Agent C: gaps 39-55 → test_unit_loop4c.py
```

Each agent:

1. Reads its assigned slice of the dimension's findings JSONL (gap range, not the whole file)
2. Reads existing test files to avoid duplicates
3. Writes new tests to its unique output file (never appends to existing files)
4. Writes state update to `.test-audit/improve-state.json` after completing
5. Runs pytest on its file to verify all pass
6. Fixes any failures

**Agent prompt template:** See [references/writer-prompt.md](../../../references/writer-prompt.md)

> **Design rule:** The testing plugin is framework-agnostic. Framework-specific test patterns (Pilot API, React Testing Library, Go table tests, etc.) live in companion plugins. When dispatching specialized agents, reference the appropriate companion plugin — do NOT add framework-specific patterns to this skill.

**Critical instructions for agents:**
- Include ALL required model fields (e.g., Pydantic `created` datetime)
- Do NOT call Textual widget methods outside app context (`update()`, `clear()`, `query()`, `_rebuild()` → `NoActiveAppError`)
- Screen constructor signatures must match actual source code
- Use `tmp_path` for file-based tests
- Each agent writes to a unique file — never append to shared files
- For async methods, use `AsyncMock` instead of `MagicMock` to avoid 'coroutine never awaited' RuntimeWarning
- KEEP SUMMARY TO EXACTLY 1 SENTENCE (prevents output token limit)

**Pilot agent skill reference:** When dispatching Pilot agents (for DOM-heavy module testing), instruct them to use the `textual-testing:test-tui` skill for Pilot API patterns. The skill provides: `run_test()` patterns, keyboard/mouse simulation via `pilot.press()`/`pilot.click()`, screen transition testing, widget query assertions, and fixture templates for Textual apps. Add `textual-testing:test-tui` to the Pilot agent's skill context.

**Why chunking matters:** Agent output is capped at `CLAUDE_CODE_MAX_OUTPUT_TOKENS` (default 8192 tokens). A Write tool call for a 50-test file consumes ~4000-6000 output tokens, leaving almost nothing for the agent's response and pytest output. At 20 tests per file (~1500-2500 tokens), agents stay safely within limits.

**Print to user (before dispatch):**
```
🟣 Step 5: Dispatching 8 agents
  Unit (2 agents): test_unit_loop4a.py (19 tests, gaps 1-19), test_unit_loop4b.py (18 tests, gaps 20-37)
  Functional (1 agent): test_functional_loop4.py (18 tests, gaps 1-18)
  Boundary (1 agent): test_boundary_loop4.py (15 tests, gaps 1-15)
  Integration (1 agent): test_integration_loop4.py (12 tests, gaps 1-12)
  Performance (1 agent): test_performance_loop4.py (8 tests, gaps 1-8)
  Smoke (1 agent): test_smoke_loop4.py (5 tests, gaps 1-5)
```

**Print to user (during and after):**
```
🟣 Agent 1/8 (unit_a) dispatched...
🟣 Agent 1/8 (unit_a) complete: 19 tests written, all pass
🟣 Agent 2/8 (unit_b) dispatched...
🟣 Agent 2/8 (unit_b) complete: 18 tests written, all pass
...
🟣 Step 5: All 8 agents complete. Total: 95 new tests.
```

#### Step 6: Self-Validation Pipeline

After each writer agent completes, run a 3-gate validation pipeline to verify test quality. This replaces the basic validation with a structured mechanical and coverage-based approach.

**Pipeline Flow:**

```
Writer Agent → Gate 1 (mechanical) → Gate 2 (coverage) → Gate 3 (agent review) → Accept
```

Gates run sequentially on each test file immediately after the writer agent completes.

##### Gate 1: Mechanical Validation

**Reference:** [validation-script.md](../../../references/validation-script.md)

**Setup:** At loop start (before Step 5), generate `.test-audit/validate.py` by extracting the Python script from `validation-script.md`.

**Command:**
```bash
python .test-audit/validate.py <test_file> --test-dir tests/
```

**Checks:**
1. Import verification (syntax valid)
2. Assertion presence (every `test_*` has ≥1 real assertion)
3. No duplicate test names
4. Naming convention (pattern detection + enforcement)
5. File size sanity (not empty, not >500 lines)

**Output:** JSON with pass/fail per check. Exit code 0 = pass, 1 = fail.

**On Failure:** Pass failure report to Gate 3.

##### Gate 2: Coverage Proof

**Reference:** [coverage-validation.md](../../../references/coverage-validation.md)

**Command:**
```bash
python -m pytest <test_file> \
  --cov=<source_package> \
  --cov-report=json:.test-audit/coverage-loop{N}-<dimension>-<chunk>.json \
  --cov-report=term-missing \
  -q
```

**IMPORTANT:** Gate 2 must specify coverage output path explicitly: `--cov-report=json:.test-audit/coverage-loop{N}.json`. Do NOT rely on default output location.

**Validation by Test Level:**

| Level | Strictness | Validation |
|---|---|---|
| Unit | Strict | Must hit specific function named in JSONL finding |
| Integration | Medium | Must hit target module referenced in finding |
| Functional/Perf/Smoke | Loose | Coverage delta > 0 on any source module |

**How to Validate:**

For **Unit tests:**
1. Parse finding JSONL entries for the gap range assigned to this agent
2. For each finding, extract file path and function name
3. Parse source file with `ast` to get function line range
4. Check coverage JSON → `executed_lines` must overlap with function lines
5. If any function not hit: **FAIL**

For **Integration tests:**
1. Parse findings → extract target module paths
2. Check coverage JSON → each module must have `covered_lines > 0`
3. If any module has 0 coverage: **FAIL**

For **Functional/Performance/Smoke tests:**
1. Check coverage JSON → `totals.covered_lines > 0`
2. If 0: **FAIL** (tests don't execute any source code)

**On Failure:** Generate coverage failure report (which functions/modules not hit), pass to Gate 3.

##### Gate 3: Agent Review and Fix

**Skill:** `testing:validate-tests` (being built separately)

**When to Invoke:**
- Gate 1 fails: pass test file + mechanical validation report
- Gate 2 fails: pass test file + coverage report + findings JSONL entries

**Agent Task:**
1. Read failure report
2. Identify specific issues (missing assertions, uncovered functions)
3. Fix test file (add assertions, adjust test logic to hit uncovered code)
4. Re-run Gates 1 and 2
5. If still fail after 2 attempts: flag and continue

**On Persistent Failure:** Log to `.test-audit/validation-failures.jsonl`, continue loop. Bad tests naturally depress score, will be caught in rescoring.

##### Validation Workflow Example

```
Writer Agent (unit_a) completes tests/tui/test_unit_loop4a.py (20 tests)
  ↓
Gate 1: Run validate.py
  ├─→ PASS (all checks OK) → proceed to Gate 2
  └─→ FAIL (3 tests lack real assertions)
      ↓ pass to Gate 3
      testing:validate-tests fixes → re-run Gate 1 → PASS → proceed to Gate 2
      ↓
Gate 2: Run coverage validation
  ├─→ PASS (all 20 functions executed) → accept tests
  └─→ FAIL (5 functions not hit)
      ↓ pass to Gate 3 with coverage report
      testing:validate-tests fixes test logic → re-run Gate 2 → PASS → accept
      ↓
Tests accepted, agent marked complete
```

##### Failure Handling

**Never re-dispatch writer agents for validation failures.** The 3-gate pipeline fixes issues in place.

**If Gate 3 can't fix after 2 attempts:**
1. Log to `.test-audit/validation-failures.jsonl`:
   ```json
   {
     "file": "tests/tui/test_unit_loop4a.py",
     "agent": "unit_a",
     "iteration": 4,
     "gate": "coverage",
     "reason": "5 functions not hit despite 2 fix attempts",
     "findings": ["note_core.services.note_service.create_note", ...]
   }
   ```
2. Continue loop (don't block on validation failures)
3. Bad tests depress score in Step 2 rescore
4. Flagged tests may be rewritten in next iteration if dimension score is still low

##### Print to User

**After each agent completes:**
```
🟣 Agent 1/9 (unit_a): dispatched...
🟣 Agent 1/9 (unit_a): complete, validating...
  Gate 1 (mechanical): ✓ PASS
  Gate 2 (coverage): ✓ PASS (20/20 functions hit)
🟣 Agent 1/9 (unit_a): ✓ PASS (20 tests written, all valid)
```

**If Gate 3 invoked:**
```
🟣 Agent 2/9 (functional_a): complete, validating...
  Gate 1 (mechanical): ✗ FAIL (5 tests lack assertions)
  Gate 3 (agent fix): attempting...
  Gate 1 (retry): ✓ PASS
  Gate 2 (coverage): ✓ PASS (18/18 modules hit)
🟣 Agent 2/9 (functional_a): ✓ PASS (18 tests written, fixed by Gate 3)
```

**If persistent failure:**
```
🟣 Agent 3/9 (boundary): complete, validating...
  Gate 1 (mechanical): ✓ PASS
  Gate 2 (coverage): ✗ FAIL (3 functions not hit)
  Gate 3 (agent fix): attempting...
  Gate 2 (retry): ✗ FAIL (still 2 functions not hit)
  Gate 3 (agent fix): attempting again...
  Gate 2 (retry): ✗ FAIL (still 2 functions not hit)
🟣 Agent 3/9 (boundary): ⚠ FLAGGED (15 tests written, 2 functions uncovered, logged)
```

#### Step 7: Run Full Suite

```bash
python -m pytest tests/ -q --tb=short
```

All tests must pass. If failures:

**DO NOT RETRY BLINDLY.** Instead:
1. Read the error output
2. Identify the root cause (see [references/common-failures.md](../../../references/common-failures.md))
3. Fix the specific issue
4. Re-run only the affected file to confirm
5. Then re-run full suite

**Print to user:**
```
🟣 Step 7: Running full test suite
  python -m pytest tests/ -q --tb=short
  ........................ [100%]
  1151 passed in 72.4s
  Full suite: ✓ PASS
```

#### Step 8: Loop

Go back to Step 2 (rescore).

#### Step 9: Report and Commit

When target is reached:
1. Run final full test suite with timing
2. Report stats: test count, runtime, per-dimension scores, grade with color
3. Commit on feature branch (never directly to main)
4. Merge to main with `--no-ff`

**Print to user:**
```
🟣 Step 9: Target reached!

Final Score: 87.2/100 (🟢 A-)
Total Tests: 1231
Runtime: 72.4s

Dimension Breakdown:
  Unit: 88.3 (🟢 A-)    | 485 tests, 62 gaps
  Functional: 85.1 (🟢 A-) | 312 tests, 55 gaps
  Boundary: 86.2 (🟢 A-)   | 189 tests, 30 gaps
  Integration: 82.4 (🟡 B+) | 158 tests, 34 gaps
  Performance: 78.9 (🟡 B+) | 58 tests, 15 gaps
  Smoke: 92.1 (🟢 A)       | 29 tests, 2 gaps

Committing tests to feature branch: feat/test-improvement-loop4
```

### Resuming an Interrupted Loop

If the improvement loop is interrupted mid-iteration (connection lost, timeout, crash), you can resume from where it left off instead of starting over.

**State File Convention:**

The improve skill maintains `.test-audit/improve-state.json` to track progress:

```json
{
  "iteration": 4,
  "target_score": 85.0,
  "last_overall_score": 80.4,
  "dispatched_dimensions": ["unit", "functional", "boundary", "integration", "performance", "smoke"],
  "completed_agents": [
    {"dimension": "unit", "chunk": "a", "file": "tests/tui/test_unit_loop4a.py", "test_count": 19},
    {"dimension": "unit", "chunk": "b", "file": "tests/tui/test_unit_loop4b.py", "test_count": 18},
    {"dimension": "functional", "chunk": null, "file": "tests/tui/test_functional_loop4.py", "test_count": 18}
  ],
  "pending_agents": [
    {"dimension": "boundary", "chunk": null, "file": "tests/test_boundary_loop4.py", "gaps": "1-15"},
    {"dimension": "integration", "chunk": null, "file": "tests/test_integration_loop4.py", "gaps": "1-12"},
    {"dimension": "performance", "chunk": null, "file": "tests/test_performance_loop4.py", "gaps": "1-8"},
    {"dimension": "smoke", "chunk": null, "file": "tests/tui/test_smoke_loop4.py", "gaps": "1-5"}
  ],
  "last_updated": "2026-03-26T10:45:32Z"
}
```

**How to Resume:**

1. **Check if state file exists:** `cat .test-audit/improve-state.json`
2. **Determine current iteration:** Read `iteration` field
3. **Check completed agents:** List test files that match the pattern `test_*_loop{N}*.py`
4. **Verify which agents finished:** Run pytest on each completed file to confirm all pass
5. **Resume from pending agents:** Dispatch only the agents in `pending_agents` list
6. **After all agents complete:** Remove pending agents from state, proceed to Step 6 (validation)
7. **At step transitions:** Update state file with current progress

**State File Updates:**

- **Step 4 (compute targets):** Write `dispatched_dimensions` and `pending_agents`
- **After each agent completes:** Move agent from `pending_agents` to `completed_agents`
- **Step 2 (rescore):** Update `iteration`, `last_overall_score`, clear `pending_agents`
- **Step 9 (complete):** Delete state file (loop finished)

**Example Resume Scenario:**

```
User: "The loop crashed after 3 agents completed. Can you resume?"

1. Read `.test-audit/improve-state.json` → iteration 4, 3 completed, 5 pending
2. Verify completed files exist:
   - tests/tui/test_unit_loop4a.py (19 tests) ✓
   - tests/tui/test_unit_loop4b.py (18 tests) ✓
   - tests/tui/test_functional_loop4.py (18 tests) ✓
3. Run pytest on completed files → all pass ✓
4. Dispatch 5 pending agents (boundary, integration, performance, smoke x2)
5. Continue from Step 6 (validation)
```

### Error Handling

#### Quick Reference Table

| Problem | Response |
|---|---|
| Agent hits output token limit | Check if file was written (it often is); if not, re-dispatch with smaller chunk (≤10 tests) |
| Tests hang (Pilot tests) | Kill after 120s, identify which test, add timeout or fix |
| NoActiveAppError in tests | Test calls widget method outside app context — mock or use Pilot |
| Pydantic ValidationError | Missing required field (usually `created`) — add to test data |
| ModalScreen.__init__ TypeError | Wrong kwargs passed to screen constructor — check actual signature |
| Diminishing returns | After 3+ loops, each loop's gain decreases — consider manual review |

#### Decision Tree: What to Do When an Agent Fails

```
Agent failed
  ├─→ Output token limit exceeded?
  │    ├─→ File exists and has content? → Run pytest on it
  │    │    ├─→ All pass? → Mark agent complete, continue
  │    │    └─→ Failures? → Fix failures, then continue
  │    └─→ File doesn't exist? → Re-dispatch with chunk ≤ 10, PRODUCE NO SUMMARY
  │
  ├─→ Tests failed (pytest errors)?
  │    ├─→ Read error output
  │    ├─→ Identify root cause (see common-failures.md)
  │    ├─→ Fix the specific issue
  │    ├─→ Re-run just that file to confirm fix
  │    └─→ Update state, continue
  │
  ├─→ Import error / module not found?
  │    ├─→ Agent wrote tests for code that doesn't exist
  │    ├─→ Review findings JSONL — is the gap valid?
  │    └─→ If gap is stale, skip; if valid, fix import
  │
  ├─→ Agent crashed / timeout?
  │    ├─→ Check state file for last completed step
  │    ├─→ Check if partial file was written
  │    └─→ Re-dispatch with same parameters
  │
  └─→ 3+ agents failed in this iteration?
       └─→ CIRCUIT BREAKER TRIGGERED (see below)
```

#### Circuit Breaker Pattern

If **3 or more agents fail in the same iteration**, STOP the loop immediately instead of continuing. This indicates a systematic problem that won't be fixed by dispatching more agents.

**Trigger conditions:**
- 3+ agents hit output token limit (chunking strategy is wrong)
- 3+ agents produce failing tests (prompt template needs revision)
- 3+ agents crash or timeout (environment issue or findings are invalid)

**When triggered:**
1. **STOP dispatching remaining agents**
2. **Write circuit breaker report to `.test-audit/circuit-breaker.log`:**
   ```
   Circuit breaker triggered at iteration {N}
   Failure count: {M} agents
   Failures:
     - Agent unit_a: output token limit (file exists, 19 tests, 2 failures)
     - Agent functional: pytest failure (NoActiveAppError in 3 tests)
     - Agent boundary: output token limit (file does not exist)

   Diagnosis: Output token limit hit by 2/3 failed agents
   Recommended fix: Reduce chunk size from 20 to 15
   ```
3. **Report to user:**
   ```
   🔴 Circuit breaker triggered: 3 agents failed in iteration 4

   This indicates a systematic problem. Loop stopped to prevent wasted work.

   See .test-audit/circuit-breaker.log for details.

   Recommended action:
     - Review failed agent outputs
     - Adjust chunking strategy or prompt template
     - Resume loop after fix
   ```
4. **DO NOT continue to next iteration**
5. **User must acknowledge and fix before resuming**

**Common circuit breaker scenarios:**

| Failure Pattern | Diagnosis | Fix |
|---|---|---|
| 3+ output token limit | Chunk size too large | Reduce chunk from 20→15 or 15→10 |
| 3+ NoActiveAppError | Agents writing widget tests incorrectly | Revise prompt: emphasize state-only testing |
| 3+ import errors | Findings JSONL has stale gaps | Re-run audit with fresh code scan |
| 3+ timeout | Tests hang (likely Pilot) | Add pytest timeout, identify hanging tests |

#### NEVER Do These

1. **NEVER re-dispatch an agent with the same prompt if it failed** — diagnose the failure first
2. **NEVER skip validation to save time** — fluff tests waste more time later
3. **NEVER increase chunk size above 20 to reduce agent count** — this CAUSES token limit failures
4. **NEVER continue past 3 agent failures in one iteration** — circuit breaker must stop the loop
5. **NEVER retry pytest hoping it passes** — if it failed twice with the same error, there's a bug

#### Root Cause Analysis Protocol

When tests fail, follow this protocol BEFORE retrying:

1. **Read the actual error output** — not just "N failed"
2. **Identify the error class** — is it a test bug, source bug, or environment issue?
3. **Trace to root cause** — which line, which API, which assumption is wrong?
4. **Fix the specific issue** — don't rewrite the whole test
5. **Verify the fix** — run just that test file
6. **Then run full suite** — only after the fix is confirmed

**Never** re-run the same failing command hoping it will pass. If the same test fails twice with the same error, the test has a bug.

### Loop Progress Output

At each step of the loop, print clear progress indicators so the user can follow what's happening. Use phase colors (🟣 for orchestration) and grade colors where appropriate.

#### Full Iteration Example Output

```
═══════════════════════════════════════════════════════════
Iteration 4: Target 85.0 (A-), Current 80.4 (🟡 B+)
═══════════════════════════════════════════════════════════

🟣 Step 2: Scoring all dimensions...
  Reading test results from pytest...
  Counting gaps from findings JSONL files...
  Computing dimension scores...
  Overall: 80.4/100 (🟡 B+)
  Dimension breakdown:
    Unit: 83.0 (🟡 B+) | 391 tested, 80 gaps
    Functional: 76.2 (🟡 B) | 285 tested, 90 gaps
    Boundary: 68.5 (🟠 B-) | 158 tested, 72 gaps
    Integration: 75.3 (🟡 B) | 134 tested, 44 gaps
    Performance: 71.2 (🟡 B) | 52 tested, 21 gaps
    Smoke: 88.9 (🟢 A-) | 24 tested, 3 gaps
  Total tests: 1044 | Runtime: 68.2s

🟣 Step 3: Checking target...
  Target: 85.0 (A-) | Current: 80.4 (B+)
  Need 4.6 more points. Continuing...

🟣 Step 4: Computing gap-closing targets...
  Analyzing weighted impact per dimension...
  Prioritized targets:
    1. Unit: need 23 tests (weighted impact: 4.8, current 83.0 → target 90.0)
    2. Functional: need 28 tests (weighted impact: 3.6, current 76.2 → target 88.0)
    3. Boundary: need 18 tests (weighted impact: 2.1, current 68.5 → target 85.0)
    4. Integration: need 12 tests (weighted impact: 1.7, current 75.3 → target 85.0)
    5. Performance: need 8 tests (weighted impact: 0.9, current 71.2 → target 82.0)
    6. Smoke: need 3 tests (weighted impact: 0.4, current 88.9 → target 95.0)
  Total: 92 tests across 6 dimensions

🟣 Step 5: Dispatching 9 parallel agents...
  Chunking strategy: max 20 tests per agent
  Dispatch plan:
    Unit (2 agents):
      - Agent unit_a: gaps 1-20 → tests/tui/test_unit_loop4a.py (20 tests)
      - Agent unit_b: gaps 21-23 → tests/tui/test_unit_loop4b.py (3 tests)
    Functional (2 agents):
      - Agent functional_a: gaps 1-20 → tests/tui/test_functional_loop4a.py (20 tests)
      - Agent functional_b: gaps 21-28 → tests/tui/test_functional_loop4b.py (8 tests)
    Boundary (1 agent):
      - Agent boundary: gaps 1-18 → tests/test_boundary_loop4.py (18 tests)
    Integration (1 agent):
      - Agent integration: gaps 1-12 → tests/test_integration_loop4.py (12 tests)
    Performance (1 agent):
      - Agent performance: gaps 1-8 → tests/test_performance_loop4.py (8 tests)
    Smoke (1 agent):
      - Agent smoke: gaps 1-3 → tests/tui/test_smoke_loop4.py (3 tests)

  🟣 Agent 1/9 (unit_a): dispatched...
  🟣 Agent 1/9 (unit_a): complete ✓ (20 tests written, all pass, 2.3s)
  🟣 Agent 2/9 (unit_b): dispatched...
  🟣 Agent 2/9 (unit_b): complete ✓ (3 tests written, all pass, 0.8s)
  🟣 Agent 3/9 (functional_a): dispatched...
  🟣 Agent 3/9 (functional_a): complete ✓ (20 tests written, all pass, 4.1s)
  🟣 Agent 4/9 (functional_b): dispatched...
  🟣 Agent 4/9 (functional_b): complete ✓ (8 tests written, all pass, 1.9s)
  🟣 Agent 5/9 (boundary): dispatched...
  🟣 Agent 5/9 (boundary): complete ✓ (18 tests written, all pass, 1.2s)
  🟣 Agent 6/9 (integration): dispatched...
  🟣 Agent 6/9 (integration): complete ✓ (12 tests written, all pass, 2.8s)
  🟣 Agent 7/9 (performance): dispatched...
  🟣 Agent 7/9 (performance): complete ✓ (8 tests written, all pass, 3.5s)
  🟣 Agent 8/9 (smoke): dispatched...
  🟣 Agent 8/9 (smoke): complete ✓ (3 tests written, all pass, 0.9s)

  All agents complete!
  Total: 92 new tests in 17.5s

🟣 Step 6: Validating test quality...
  Checking for fluff assertions (assert True, assert 1==1)... 0 found ✓
  Checking for trivial tests (no method calls)... 0 found ✓
  Running pytest on all new files... all pass ✓
  Validation: PASS

🟣 Step 7: Running full test suite...
  python -m pytest tests/ -q --tb=short
  ......................................................... [100%]
  1136 passed in 72.8s
  Full suite: PASS ✓

🟣 Step 8: Looping back to rescore...

═══════════════════════════════════════════════════════════
End of Iteration 4
═══════════════════════════════════════════════════════════
```

#### Condensed Progress (Optional)

For less verbose output, use a condensed format:

```
🟣 Iteration 4 | Current: 80.4 (🟡 B+) → Target: 85.0 (A-) | Need: +4.6 pts
🟣 Dispatching 9 agents | 92 tests total
  [████████████████████] 9/9 complete | +92 tests | 17.5s
🟣 Validation: ✓ | Full suite: 1136 passed in 72.8s
```

Use condensed format when:
- User requests quiet mode
- Running in CI/automation
- Output log is getting too long (>5 iterations)

Use full format when:
- Interactive user session
- First 3 iterations (user wants to see what's happening)
- Debugging or troubleshooting

## Arguments

| Argument | Default | Description |
|---|---|---|
| `target` | `A-` (85) | Target grade to reach |
| `max_loops` | `5` | Maximum improvement iterations |
| `skip_audit` | `false` | Reuse existing findings without re-auditing |
| `commit` | `true` | Auto-commit tests on feature branch when target reached |

## Examples

### Example 1: Default usage
```
User: "Improve tests until A-"

1. Load existing findings (or run audit)
2. Score: 55.1 (C+)
3. Loop 1: dispatch 6 agents → +234 tests → 69.0 (B-)
4. Loop 2: dispatch 6 agents → +217 tests → 75.9 (B)
5. Loop 3: dispatch 6 agents → +235 tests → 80.4 (B+)
6. Loop 4: dispatch 6 agents → +175 tests → 87.2 (A-)
7. Target reached! Commit and report.

Final: 1231 tests, 72s runtime, A- grade
```

### Example 2: With custom target
```
User: "Get tests to B+ grade"

improve target=B+
```

### Example 3: Skip audit
```
User: "I already ran the audit, just improve"

improve skip_audit=true
```

## Troubleshooting

| Problem | Solution |
|---|---|
| Score plateaus | Remaining gaps may need manual review; some untested functions may be unreachable |
| Agents write fluff tests | Validation gate catches these; re-dispatch with stricter prompt |
| Token limit on agents | Chunk was too large; check if file exists, re-dispatch remainder with ≤10 tests |
| Tests hang | Identify which test via `--timeout=30`; likely a Pilot test waiting for event |
| Score goes DOWN after adding tests | Bug in scoring — verify test counts match, re-count from pytest |

## References

- [writer-prompt.md](../../../references/writer-prompt.md) — Agent prompt template for test writers
- [common-failures.md](../../../references/common-failures.md) — Common test failure patterns and fixes
- [scoring-model.md](../../../references/scoring-model.md) — Coverage-ratio scoring math and rationale
