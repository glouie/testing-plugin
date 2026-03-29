# Testing Plugin

A testing harness that analyzes your test suite, finds gaps, and automatically writes tests until you reach your target grade.

## What is this?

This plugin audits test coverage across six dimensions (unit, functional, integration, performance, smoke, and cross-cutting quality checks), scores your test suite with a letter grade, and can automatically improve it by dispatching AI agents to write missing tests. Think of it as a test coach that both evaluates your current state and helps you get where you want to be.

## Quick Start

## Design Principles

**Language and framework agnostic.** This plugin works with any language, test framework, or application type. It detects your stack automatically during the Discovery phase.

**No framework-specific content.** Skills in this plugin contain zero framework-specific code patterns or testing recipes. Framework expertise lives in separate companion plugins (e.g., `textual-testing` for Python Textual apps, or future plugins for React, Go, etc.). The harness references these companion plugins when it detects the project needs them.

**Why this matters:** A generic plugin stays useful as your stack evolves. If the testing plugin bundled Textual Pilot patterns, it would be useless for a Go service. By keeping framework knowledge external, the harness can compose the right expertise for any project.

## When to Use This Plugin

| Situation | What to run |
|---|---|
| Understand your test coverage landscape | `testing:audit` |
| Get a scorecard report with letter grades | `testing:report` |
| Automatically improve coverage to a target | `testing:improve target=B+` |
| Check for stale or broken tests | `testing:garbage-collect` |
| Review just one testing dimension | `testing:unit-review`, `testing:integration-review`, etc. |
| Validate quality of generated tests | `testing:validate-tests` |
| Check test pyramid balance | `testing:pyramid-check` |

## Quick Start

Run your first audit in 3 steps:

```bash
# 1. Run a full test audit
testing:audit

# 2. Review the generated report
cat .test-audit/report.md

# 3. Improve to A- grade automatically
testing:improve
```

The harness creates a `.test-audit/` directory with findings, scores, and reports. It works with any language or test framework.

## How It Works

The testing harness operates in four phases, represented by color indicators:

```
INIT
  |
  v
[BLUE] Discovery Phase
  - Map codebase structure and frameworks
  - Identify test-to-source relationships
  - Calculate adaptive scoring weights
  - Plan parallel analysis strategy
  |
  v
[GREEN] Analysis Phase
  - Review unit test coverage
  - Review integration test coverage
  - Review functional/E2E test coverage
  - Review performance test coverage
  - Review smoke test coverage
  (all run in parallel)
  |
  v
[YELLOW] Cross-Cutting Phase
  - Check test pyramid balance
  - Verify test-to-implementation alignment
  - Check docs vs tests consistency
  |
  v
[PURPLE] Orchestration Phase
  - Aggregate findings into JSONL
  - Compute dimension scores
  - Generate scorecard report
  - Assign letter grade

Optional Improvement Loop:
  - Score current state
  - Dispatch parallel test-writing agents
  - Validate test quality (3-gate pipeline)
  - Run full suite
  - Rescore and repeat until target reached
```

When you run `testing:audit`, phases 1-4 run automatically. When you run `testing:improve`, it adds the improvement loop on top.

## Skills Reference

The plugin includes 18 skills organized into 4 groups:

### Discovery Skills (Blue Phase)

| Skill | Description |
|-------|-------------|
| `codebase-map` | Discover codebase structure, languages, and frameworks |
| `test-source-map` | Build bidirectional mapping between tests and source code |
| `scoring-profile` | Calculate adaptive score weights based on codebase type |
| `parallelism-plan` | Determine how many parallel agents to dispatch for analysis |

### Analysis Skills (Green Phase)

| Skill | Description |
|-------|-------------|
| `unit-review` | Review unit test coverage and quality |
| `integration-review` | Review integration test coverage |
| `functional-review` | Review functional and end-to-end test coverage |
| `performance-review` | Review load testing and performance test coverage |
| `smoke-review` | Review smoke and sanity test coverage |
| `platform-review` | Review OS platform compatibility test coverage (opt-in scoring) |
| `environment-review` | Review deployment environment compatibility test coverage (opt-in scoring) |

### Cross-Cutting Skills (Yellow Phase)

| Skill | Description |
|-------|-------------|
| `pyramid-check` | Detect test pyramid violations and suggest push-downs |
| `semantic-align` | Check if test intent matches implementation behavior |
| `doc-review` | Verify documentation consistency with tests and code |
| `validate-tests` | Review generated test quality (Gate 3 in improvement loop) |

### Orchestration Skills (Purple Phase)

| Skill | Description |
|-------|-------------|
| `audit` | Run all discovery, analysis, and cross-cutting skills in sequence |
| `report` | Generate scorecard report from existing findings (can re-run standalone) |
| `improve` | Iteratively improve test suite to target grade with auto-dispatch agents |

## The Improvement Loop

The `improve` skill is the core of the harness. Here's how it works in plain English:

1. **Audit**: First, it analyzes your codebase to find all the test gaps (or reuses an existing audit if you ran one recently).

2. **Score**: It counts how many tests you have vs how many gaps exist, then calculates a score for each dimension using the formula: `100 × tested / (tested + gaps)`. These scores are weighted and combined into an overall grade.

3. **Check Target**: If you've reached your target grade (default: A-, which is 85/100), it stops and reports success. Otherwise, it continues.

4. **Prioritize Gaps**: It figures out which dimensions need the most improvement based on their weight and current score. For example, unit tests might be weighted 22% while smoke tests are only 6%, so fixing unit gaps has bigger impact.

5. **Dispatch Writers**: It launches multiple AI agents in parallel (one per dimension) to write missing tests. Each agent gets assigned up to 20 gaps to cover, reads the existing tests to avoid duplicates, and writes a new test file.

6. **Validate Quality**: Each new test file goes through a 3-gate quality check:
   - **Gate 1 (Mechanical)**: Does every test have real assertions? No syntax errors? Proper naming?
   - **Gate 2 (Coverage)**: Does the test actually execute the code it claims to test?
   - **Gate 3 (Semantic Review)**: An AI reviews the tests and removes "fluff" tests that don't prove anything meaningful.

7. **Run Suite**: After validation, it runs the entire test suite to make sure nothing broke.

8. **Loop**: Go back to step 2 and rescore. Repeat until the target grade is reached or max iterations hit (default: 5 loops).

The loop automatically handles failures, retries with fixes, and stops if something goes systematically wrong (circuit breaker pattern).

## Self-Validation Pipeline

The 3-gate validation system ensures generated tests are high quality:

**Gate 1: Mechanical Validation**
- Checks syntax, imports, and assertion presence
- Uses a Python script to verify tests are well-formed
- Catches issues like missing assertions or duplicate names
- Fast and deterministic

**Gate 2: Coverage Proof**
- Runs pytest with coverage to verify tests hit their targets
- Strictness varies by test level:
  - Unit tests: Must hit the exact function named in the gap finding
  - Integration tests: Must hit the target module
  - Functional/smoke/perf tests: Must execute some source code
- Catches tests that only call constructors without testing behavior

**Gate 3: Semantic Quality Review**
- An AI agent reads each test and asks: "Would I lose confidence if this test were deleted?"
- Removes fluff tests like `assert config is not None`
- Fixes weak tests by adding meaningful assertions
- Attempts to fix Gate 1 or Gate 2 failures by rewriting test logic
- Gives up after 2 fix attempts to avoid infinite loops

Tests must pass all 3 gates or they get flagged and logged. Bad tests naturally depress the score, which may trigger rewrites in the next iteration.

## Color System

The harness uses color indicators to show phase and status:

**Phase Colors:**
- Blue: Discovery (understanding your codebase)
- Green: Analysis (reviewing test coverage)
- Yellow: Cross-Cutting (quality checks)
- Purple: Orchestration (coordinating everything)

**Grade Colors:**
- Green: A, A- (93-85 points) - Excellent coverage
- Yellow: B+, B (84-70 points) - Good coverage
- Orange: B-, C+ (69-55 points) - Acceptable coverage
- Red: C, D, F (54-0 points) - Needs improvement

You'll see these colors in reports and during loop progress updates.

## Configuration

The improve skill accepts optional arguments:

```bash
# Set custom target grade (default: A-)
testing:improve target=B+

# Limit iterations (default: 5)
testing:improve max_loops=3

# Skip audit and reuse existing findings (default: false)
testing:improve skip_audit=true

# Don't auto-commit when done (default: true)
testing:improve commit=false
```

All skills output findings to `.test-audit/findings/` as JSONL files. The scoring profile (dimension weights) is saved to `.test-audit/scoring-profile.json`.

## Usage Examples

**Run a basic audit:**
```bash
testing:audit
```

**Check only unit test coverage:**
```bash
testing:unit-review
```

**Improve tests to B+ grade:**
```bash
testing:improve target=B+
```

**Regenerate report after manual test additions:**
```bash
testing:report
```

**Resume an interrupted improvement loop:**
The improve skill maintains state in `.test-audit/improve-state.json`. If the loop crashes mid-iteration, just run `testing:improve` again and it will resume from where it left off.

**From the gskills marketplace:**
```bash
@gskills/testing:audit
@gskills/testing:improve
```

## FAQ

**Q: How long does an audit take?**
A: For a medium codebase (10-20k lines), expect 5-10 minutes. The harness runs analysis skills in parallel to speed things up.

**Q: Will it modify my source code?**
A: No. It only reads source code and writes test files. It never touches your application code.

**Q: What if the improvement loop gets stuck?**
A: The loop has a circuit breaker that triggers if 3+ agents fail in the same iteration. It will stop and explain what went wrong instead of burning through iterations.

**Q: Can I run individual analysis skills?**
A: Yes. Each skill is independently invokable. For example, `testing:pyramid-check` runs just the test pyramid analysis without a full audit.

**Q: What test frameworks are supported?**
A: The harness is framework-agnostic. It detects pytest, unittest, jest, mocha, rspec, and others automatically. Test writing agents adapt to whatever framework you're using.

**Q: How does scoring work?**
A: Scoring uses a coverage-ratio model: `score = 100 × tested / (tested + gaps)`. Each dimension (unit, functional, etc.) gets its own score, then scores are weighted and combined. The scoring-profile skill determines weights based on your codebase type (CLI app, web service, library, etc.).

**Q: What if I disagree with a finding?**
A: Findings are stored as JSONL in `.test-audit/findings/`. You can edit them (remove invalid gaps) and re-run `testing:report` or `testing:improve skip_audit=true` to work from your modified findings.

## Installation

This plugin is part of the gskills marketplace. It's installed as `@gskills` and available globally.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      testing plugin                         │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ 🔵 Discovery │  │ 🟢 Analysis  │  │ 🟡 Cross-Cutting  │  │
│  │  (4 skills)  │→ │  (7 skills)  │→ │    (3 skills)     │  │
│  │             │  │  parallel    │  │                   │  │
│  │ codebase-map│  │ unit-review  │  │ pyramid-check     │  │
│  │ test-source │  │ integration  │  │ semantic-align    │  │
│  │ scoring     │  │ functional   │  │ doc-review        │  │
│  │ parallelism │  │ performance  │  │                   │  │
│  │             │  │ smoke        │  │                   │  │
│  │             │  │ platform ◇   │  │                   │  │
│  │             │  │ environment ◇│  │                   │  │
│  └─────────────┘  └──────────────┘  └───────────────────┘  │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │           🟣 Orchestration (3 skills)                   ││
│  │  audit → report → improve (loops until target grade)    ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  Companion plugins (external, loaded when needed):          │
│  ┌──────────────────┐  ┌──────────┐  ┌──────────┐         │
│  │textual-testing   │  │ (future) │  │ (future) │         │
│  │  test-tui skill  │  │ react    │  │ go-test  │         │
│  └──────────────────┘  └──────────┘  └──────────┘         │
└─────────────────────────────────────────────────────────────┘
```

◇ = opt-in scoring (0% default weight, enabled when multi-platform/environment signals detected)

The plugin follows a modular design where each skill is independently invokable and can be composed with others for comprehensive analysis. The orchestrator skills coordinate analysis skills through parallel subagents to maximize throughput while respecting dependencies. Skills share common reference schemas to ensure consistency across the analysis pipeline.

## Improvement Loop Flow

```
┌─────────────────────────────────────────────────────┐
│                  testing:improve                     │
│                                                     │
│  Step 0: Environment Detection                      │
│    pytest-cov? package name? warnings? conftest?    │
│    → .test-audit/env.json                           │
│                                                     │
│  Step 1: 🔵 Discovery                               │
│    Map codebase → test-source map → scoring weights │
│                                                     │
│  Step 2: 🟢 Analysis (parallel)                     │
│    unit + integration + functional + perf + smoke   │
│    → .test-audit/findings/*.jsonl                   │
│                                                     │
│  Step 3: 🟡 Cross-Cutting                           │
│    pyramid-check + semantic-align + doc-review      │
│                                                     │
│  Step 4: Score & Grade                              │
│    score = 100 × tested / (tested + gaps)           │
│    Target reached? → YES: commit & done             │
│                   → NO: continue                    │
│                                                     │
│  Step 5: Dispatch Writers (parallel, EXACTLY N each)│
│    Unit agents │ TUI-state agents │ Pilot agents    │
│    (companion plugins loaded per project type)      │
│                                                     │
│  Step 6: Self-Validation Pipeline                   │
│    ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│    │ Gate 1   │→ │ Gate 2   │→ │ Gate 3   │       │
│    │Mechanical│  │Coverage  │  │Agent     │       │
│    │validate  │  │pytest    │  │Review    │       │
│    │.py       │  │--cov     │  │validate- │       │
│    │          │  │          │  │tests     │       │
│    └──────────┘  └──────────┘  └──────────┘       │
│    Fail? → Gate 3 fix attempt → flag if unfixable  │
│                                                     │
│  Step 7: Run Full Suite                             │
│    Failures? → Root Cause Analysis Protocol         │
│                                                     │
│  Step 8: Loop (max 5, or 2 if density > 0.30)      │
│    Update improve-state.json → back to Step 4      │
│                                                     │
│  Circuit breaker: 3+ agent failures → STOP          │
└─────────────────────────────────────────────────────┘
```

---

**Need help?** Run `testing:audit` to see the harness in action. The generated `.test-audit/report.md` includes dimension-specific findings and recommendations.
