# Scoring Model: Coverage Ratio

## The Model

```
dimension_score = 100 * tested / (tested + gaps)
overall_score = sum(dimension_score[i] * weight[i])
```

## Why Coverage Ratio

### Problem with Exponential Decay

The original scoring model used exponential decay:

```
score = 100 * e^(-total_penalty / sensitivity)
```

Where `total_penalty = sum(severity_weight * count)` and `sensitivity = 50`.

This works fine at **coarse granularity** (10-30 findings per dimension). But at **max granularity** (one finding per untested function), penalty counts reach 200-400+:

```
e^(-400/50) = e^(-8) ~ 0.00034 ~ 0.034%
```

Every dimension scores near-zero regardless of having hundreds of passing tests. The model breaks because exponential decay is designed for "penalty accumulation" not "coverage measurement."

### Why Coverage Ratio Works

Coverage ratio treats the problem as what it is: measuring how much of the codebase is tested.

- **Linear scaling**: Adding 10 tests to a dimension with 100 tested and 50 gaps raises the score from 66.7 to 68.8 — predictable, proportional gain
- **Bounded [0, 100]**: Can never exceed 100 or go negative
- **Granularity-independent**: Works the same whether you have 10 or 1000 findings
- **Diminishing returns built in**: The asymptotic approach to 100 naturally models the difficulty of closing the last few gaps

### Mathematical Properties

```
# Score range: [0, 100]
# At tested=0: score = 0
# At gaps=0: score = 100
# Derivative: d(score)/d(tested) = 100 * gaps / (tested + gaps)^2
#   → adding tests gives decreasing returns as tested grows
```

## Dimension Weights

Weights come from `.test-audit/scoring-profile.json`, computed by the scoring-profile skill based on codebase archetype.

For a CLI/TUI Tool with Library Foundation:

| Dimension | Weight | Rationale |
|---|---|---|
| unit_coverage | 0.22 | Both UI components and core logic need unit tests |
| functional_coverage | 0.18 | End-to-end user workflows are primary quality signal |
| boundary_testing | 0.14 | Input validation and error handling critical for CLI tools |
| integration_coverage | 0.13 | Module interactions matter but less than individual correctness |
| performance_coverage | 0.08 | TUI responsiveness matters but is secondary |
| pyramid_alignment | 0.08 | Healthy test distribution indicates maintainability |
| smoke_coverage | 0.06 | Basic "does not crash" coverage |
| semantic_alignment | 0.06 | Tests should match code semantics |
| doc_alignment | 0.03 | Documentation accuracy |
| api_testing | 0.02 | De-emphasized for non-service applications |

## Grade Thresholds

| Grade | Min Score | Color | Interpretation |
|---|---|---|---|
| 🟢 A | 93 | Green | Exceptional — nearly complete coverage across all dimensions |
| 🟢 A- | 85 | Green | Strong — well-tested with minor gaps |
| 🟡 B+ | 78 | Yellow | Good — solid coverage with some dimensions lagging |
| 🟡 B | 70 | Yellow | Adequate — most critical paths covered |
| 🟠 B- | 63 | Orange | Fair — noticeable gaps in several dimensions |
| 🟠 C+ | 55 | Orange | Needs work — significant gaps |
| 🔴 C | 48 | Red | Poor — many untested areas |
| 🔴 D | 35 | Red | Very poor — most areas untested |
| 🔴 F | 0 | Red | Failing — minimal or no test coverage |

**Color System:** These colors match the conventions in the `report` and `audit` skills for consistency across all testing orchestration tools.

## Computing New Tests Needed

To raise overall score from `current` to `target`:

```
For each dimension below target:
  needed_score = target_dim_score  (e.g., 85 for all dimensions to reach A-)
  current_score = 100 * tested / (tested + gaps)

  Solving for new_tests:
  target = 100 * (tested + new_tests) / (tested + new_tests + gaps)
  new_tests = gaps * target / (100 - target) - tested

  But we also need to account for weight.

  Prioritize by: weight * (target_score - current_score)
  This gives "weighted impact" — how much this dimension contributes to overall.
```

## Max Granularity Auditing

The improve loop requires **max granularity** findings: one finding per untested function, boundary condition, or user interaction. This is critical because:

1. **Precision targeting**: Agents know exactly which functions to test
2. **Accurate scoring**: Score reflects true coverage, not module-level approximation
3. **No double-counting**: Each gap maps to one testable unit

Coarse findings like "no tests for module X" are ambiguous — how many tests does that need? 5? 50? Max granularity removes this ambiguity.

## Diminishing Returns

Real-world observation from webex-notes validation run (4 loops, 62% → 78% coverage):

```
Loop 1: +8% (easy gaps, unit tests)
  - Low-hanging fruit: untested pure functions, simple utilities
  - Unit tests are fastest to write and most likely to pass first try
  - High agent success rate (~90%)

Loop 2: +4% (medium gaps, state tests)
  - Harder gaps: widget state management, screen transitions
  - More mocking required, more edge cases
  - Moderate agent success rate (~75%)

Loop 3: +3% (harder gaps, mock-heavy tests)
  - Difficult gaps: error handling, boundary conditions, integration points
  - Heavy mocking, complex setup, more likely to hit NoActiveAppError
  - Lower agent success rate (~60%)

Loop 4: +1% (low-hanging fruit hunting)
  - Remaining gaps are often unreachable code, defensive branches, or require Pilot tests
  - Agents struggle to write meaningful tests
  - Token limit failures increase (agents write more complex tests trying to hit coverage)
  - Lowest agent success rate (~40%)
```

**Pattern:** Each loop's coverage gain is roughly half of the previous loop. This is natural — the easiest gaps get closed first, leaving progressively harder ones.

**Recommendation:** After 3 loops with <3% gain per loop, suggest manual review of remaining gaps instead of another automated loop. Reasons:

1. **Low ROI**: Agent time and compute cost increases while coverage gain decreases
2. **Quality degradation**: Agents resort to fluff tests trying to hit unreachable code
3. **Human insight needed**: Remaining gaps often need architectural decisions (e.g., "is this branch reachable?", "should we add Pilot tests?", "is this defensive code worth testing?")

**When to stop:**
- If gain < 2% for 2 consecutive loops → recommend manual review
- If overall score ≥ 85% (A-) → diminishing returns not a concern (target met)
- If circuit breaker triggers → stop immediately (systematic problem)

## Test Density

Test density (tests / source statements) is a leading indicator of how much automated improvement is feasible. Low density (<0.15) projects have the most headroom. High density (>0.30) projects need specialized agents (Pilot, deep mock) to make progress.
