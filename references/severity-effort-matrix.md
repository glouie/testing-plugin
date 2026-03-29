# Severity and Effort Matrix

This document defines how to categorize findings by severity, effort, and category.

## Severity Definitions

| Severity | Meaning | Examples |
|---|---|---|
| critical | Test contradictions across pyramid levels, completely untested core paths, tests that mask bugs | Unit test asserts success, functional test expects failure for same input; main API endpoint has zero tests |
| high | Missing coverage for important code paths, API endpoints with no tests, missing boundary tests on public inputs | Payment processing function untested; user-facing form accepts any input without validation tests |
| medium | Tests at wrong pyramid level, missing edge cases, incomplete integration coverage | Functional test validates pure string formatting; DB rollback path untested |
| low | Style issues, minor optimization opportunities, redundant tests | Test name doesn't match behavior; same assertion duplicated in unit and integration test |

## Effort Categories

| Effort | Time Range | Description | Examples |
|---|---|---|---|
| quick | < 1 hour | Simple test addition, minor fix | Add missing assertion; parameterize existing test; add boundary input |
| moderate | 1 hour - 1 day | New test file, test infrastructure changes | Write integration test for API endpoint; set up test fixtures for DB tests |
| significant | > 1 day | Major test infrastructure, framework changes | Add performance test framework; build E2E test pipeline; create contract test suite |

## Category Definitions

| Category | Meaning |
|---|---|
| gap | Missing test - source code has no corresponding test |
| contradiction | Conflicting tests - different test levels assert different behavior |
| pyramid_violation | Test at wrong level - e.g., functional test testing pure logic |
| misalignment | Test intent does not match implementation behavior |
| weakness | Test exists but is insufficient (no assertions, dead assertions, incomplete) |
| missing_smoke | Critical path has no smoke/sanity test |
| doc_conflict | Documentation contradicts test behavior or implementation |

## Severity-Effort Decision Matrix

This matrix helps guide finding classification:

| Severity | Category | Typical Effort | Rationale |
|---|---|---|---|
| critical | contradiction | moderate-significant | Requires understanding both tests, fixing root cause |
| critical | gap (core path) | moderate-significant | Core logic untested, may need infrastructure |
| high | gap (important path) | moderate | Straightforward test addition for known code |
| high | missing_smoke | quick-moderate | Simple test, but may need smoke test infrastructure |
| medium | pyramid_violation | quick-moderate | Move/refactor existing test to correct level |
| medium | weakness | quick-moderate | Enhance existing test with better assertions |
| low | misalignment | quick | Rename test or adjust minor assertion |
| low | doc_conflict | quick | Update documentation to match reality |

## Usage Guidelines

When creating findings:

1. **Start with severity** - What is the impact if this issue is not addressed?
2. **Determine category** - What type of problem is this?
3. **Estimate effort** - How long would it take a competent engineer to fix?
4. **Cross-check** - Does the severity-effort combination make sense for the category?

Example:
- A missing unit test for a payment calculation function
- **Severity:** high (important business logic)
- **Category:** gap
- **Effort:** moderate (need to set up test fixtures for payment data)
