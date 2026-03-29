# Scoring Rubric

This document defines how testing skills compute dimension scores and overall test quality grades.

## Default Dimension Weights

| Dimension | Default Weight | What it measures |
|---|---|---|
| unit_coverage | 20% | Unit test coverage of code paths, functions, branches |
| integration_coverage | 15% | Integration points tested (DB, APIs, services, queues) |
| functional_coverage | 15% | End-to-end user workflows and feature coverage |
| performance_coverage | 10% | Load, latency, throughput, payload size testing |
| smoke_coverage | 5% | Basic health/sanity tests for critical paths |
| boundary_testing | 10% | Input validation, edge cases, error paths, payload limits |
| api_testing | 5% | API contract testing, request/response validation |
| pyramid_alignment | 8% | Tests at the right level, no duplication across levels |
| semantic_alignment | 7% | Test intent matches implementation behavior |
| doc_alignment | 5% | Documentation consistent with tests and implementation |
| platform_compatibility | 0% | OS platform test coverage for platform-sensitive code paths (opt-in) |
| environment_compatibility | 0% | Deployment environment test coverage for environment-sensitive code (opt-in) |

## Adaptive Weight Profiles

Weight profiles can be adjusted based on project archetype to emphasize the most relevant dimensions.

| Archetype | Heavier weights | Lighter weights | platform_compatibility | environment_compatibility |
|---|---|---|---|---|
| API service | api_testing (15%), unit_coverage (20%), boundary_testing (15%) | functional_coverage (8%) | 0% | 5% |
| Web app (full-stack) | functional_coverage (20%), integration_coverage (18%) | api_testing (5%) | 0% | 0% |
| Library/SDK | unit_coverage (25%), boundary_testing (15%), doc_alignment (12%) | smoke_coverage (3%) | 8% | 0% |
| Data pipeline | integration_coverage (20%), performance_coverage (18%) | api_testing (3%) | 0% | 5% |
| CLI tool | unit_coverage (22%), functional_coverage (18%), boundary_testing (12%) | api_testing (3%) | 6% | 0% |
| Microservices | integration_coverage (20%), api_testing (15%), smoke_coverage (10%) | functional_coverage (8%) | 0% | 6% |
| Infrastructure/DevOps | integration_coverage (18%), smoke_coverage (10%) | functional_coverage (5%) | 3% | 8% |

**Opt-in dimensions:** `platform_compatibility` and `environment_compatibility` default to 0%.
When the `scoring-profile` skill detects multi-platform or multi-environment signals (CI OS matrix,
platform conditionals, multiple cloud SDKs, K8s + bare-metal deployment), it enables these dimensions
at the archetype-specified weight. Weight is redistributed proportionally from other dimensions.

## Scoring Formula

### Severity Weights

Each finding has a severity weight used in penalty calculation:
- `critical` = 10
- `high` = 6
- `medium` = 3
- `low` = 1

### Per-Dimension Score (Exponential Decay)

```
penalty_sum = sum(severity_weight for each finding in dimension)
dimension_score = 100 * e^(-penalty_sum / sensitivity)
```

Where `sensitivity` controls how quickly scores decay. Default: **50**.

This produces diminishing returns — the first critical finding drops the score significantly,
but subsequent findings have progressively less impact. The score asymptotically approaches 0
but never floors abruptly.

**Behavior at sensitivity=50:**

| Penalty Sum | Score | What it looks like |
|---|---|---|
| 0 | 100 | No findings |
| 1 | 98 | 1 low finding |
| 3 | 94 | 1 medium finding |
| 6 | 89 | 1 high finding |
| 10 | 82 | 1 critical finding |
| 16 | 73 | 1 critical + 1 high |
| 20 | 67 | 2 criticals |
| 30 | 55 | 3 criticals |
| 50 | 37 | Many high-severity findings |
| 75 | 22 | Pervasive gaps |
| 100+ | < 14 | Near-total absence of testing |

**Tuning sensitivity:** Higher values (e.g., 75) are more lenient — use for dimensions
where many low-severity findings are expected (doc_alignment, semantic_alignment).
Lower values (e.g., 35) are stricter — use for safety-critical dimensions.

The default sensitivity of 50 works well for most dimensions. The report skill may
apply per-dimension sensitivity overrides if specified in the scoring profile.

### Overall Score

```
overall = sum(dimension_score * weight)
```

Where weights are either default or from an adaptive profile.

## Grade Mapping

| Score | Grade | Meaning |
|---|---|---|
| 90-100 | A | Comprehensive test coverage, well-structured |
| 80-89 | B | Good coverage, minor gaps |
| 65-79 | C | Adequate but notable gaps |
| 50-64 | D | Significant coverage issues |
| 35-49 | D- | Major gaps in multiple dimensions |
| 20-34 | F | Critical gaps across most dimensions |
| 0-19 | F- | Near-total absence of testing |

## Example Calculation

Given findings:
- 1 critical in unit_coverage (penalty: 10)
- 2 high in integration_coverage (penalty: 12)
- 1 medium in boundary_testing (penalty: 3)

Dimension scores (sensitivity=50):
- unit_coverage: 100 * e^(-10/50) = 81.9
- integration_coverage: 100 * e^(-12/50) = 78.7
- boundary_testing: 100 * e^(-3/50) = 94.2
- All others: 100

Overall score:
```
(81.9 * 0.20) + (78.7 * 0.15) + (100 * 0.15) + (100 * 0.10) + (100 * 0.05)
+ (94.2 * 0.10) + (100 * 0.05) + (100 * 0.08) + (100 * 0.07) + (100 * 0.05)
= 16.4 + 11.8 + 15 + 10 + 5 + 9.4 + 5 + 8 + 7 + 5
= 92.6 (Grade A)
```

### Score Calibration

The severity weights (10/6/3/1) and sensitivity (50) are calibrated so that:
- A codebase with a few findings per dimension scores A-B
- A codebase with moderate gaps scores C-D
- A codebase with zero tests in major dimensions scores F
- There is always a meaningful difference between "some gaps" and "no tests at all"

| Scenario | Penalty | Decay Score | Interpretation |
|---|---|---|---|
| 1 critical finding | 10 | 82 | One significant gap — still good |
| 2 critical + 3 high | 38 | 47 | Major gaps in this dimension |
| 5 critical + 10 medium | 80 | 20 | Pervasive issues |
| 10 critical + 20 medium | 160 | 4 | Near-total absence — but still non-zero |
