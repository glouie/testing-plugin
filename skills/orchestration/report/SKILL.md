---
name: report
description: "Use when generating or regenerating a test audit report from JSONL findings — produces Markdown scorecard with adaptive scoring, prioritized recommendations, and dimensional breakdowns"
allowed-tools: Read, Write, Bash, Grep
---

# Test Audit Report Generator

Generates comprehensive test audit reports from JSONL findings with adaptive scoring, dimensional analysis, and prioritized recommendations. Produces a professional Markdown scorecard with executive summary, detailed findings, and actionable recommendations.

## Color System

The report uses color-coded indicators for grades and phases to enhance readability:

### Grade Colors

| Grade Range | Color | Indicator |
|---|---|---|
| A, A- | Green | 🟢 |
| B+, B | Yellow | 🟡 |
| B-, C+ | Orange | 🟠 |
| C, D, F | Red | 🔴 |

Grade colors appear in:
- Overall grade display in executive summary
- Each dimension's grade in the scorecard table
- Grade references throughout the report

### Phase Colors

| Phase | Group | Color Indicator |
|---|---|---|
| Discovery | discovery/ | 🔵 |
| Analysis | analysis/ | 🟢 |
| Cross-Cutting | cross-cutting/ | 🟡 |
| Orchestration | orchestration/ | 🟣 |

Phase colors appear as prefixes to section headers corresponding to the 4-phase skill hierarchy.

## Prerequisites

| Requirement | Description | Location |
|---|---|---|
| Findings files | JSONL finding objects from analysis | `.test-audit/findings/*.jsonl` |
| Scoring profile | Archetype detection and dimension weights | `.test-audit/scoring-profile.json` |
| Valid schema | Findings must conform to expected schema | Each JSONL line validates independently |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Report Generation Flow                        │
└─────────────────────────────────────────────────────────────────┘

  Read Findings          Parse & Validate       Read Scoring Profile
  ─────────────         ─────────────────       ────────────────────
  *.jsonl files    →    JSON objects per   →    archetype + weights
  (all dimensions)      line validation         (adaptive by type)
                                                          │
                                                          ↓
  ┌─────────────────────────────────────────────────────────────────┐
  │                     Compute Dimension Scores                     │
  │                                                                   │
  │  For each dimension:                                             │
  │    penalty = sum(severity_weights for findings)                  │
  │    score = 100 * e^(-penalty / sensitivity)                     │
  │                                                                   │
  │  Severity weights:                                               │
  │    critical = 10,  high = 6,  medium = 3,  low = 1              │
  │  Default sensitivity: 50                                         │
  └─────────────────────────────────────────────────────────────────┘
                              │
                              ↓
  ┌─────────────────────────────────────────────────────────────────┐
  │                     Compute Overall Score                        │
  │                                                                   │
  │  overall = sum(dimension_score * weight)                        │
  │                                                                   │
  │  Assign grade:                                                   │
  │    90-100 → A    80-89 → B    65-79 → C                         │
  │    50-64  → D    0-49  → F                                      │
  └─────────────────────────────────────────────────────────────────┘
                              │
                              ↓
  ┌─────────────────────────────────────────────────────────────────┐
  │                   Prioritize Recommendations                     │
  │                                                                   │
  │  Sort by impact-to-effort ratio:                                │
  │    impact = severity weight (critical=25, high=15, etc)         │
  │    effort = effort estimate (quick=1, moderate=3, significant=5)│
  │    ratio = impact / effort (higher = more priority)             │
  │                                                                   │
  │  Calculate score impact: potential improvement if fixed         │
  └─────────────────────────────────────────────────────────────────┘
                              │
                              ↓
  ┌─────────────────────────────────────────────────────────────────┐
  │                      Generate Report                             │
  │                                                                   │
  │  Write: .test-audit/report.md                                   │
  │    - Executive summary with overall grade                        │
  │    - Dimensional scorecard                                       │
  │    - Findings grouped by dimension and severity                  │
  │    - Pyramid analysis                                            │
  │    - Test-source mapping summary                                 │
  │    - Prioritized recommendations table                           │
  └─────────────────────────────────────────────────────────────────┘
                              │
                              ↓
                    Present inline summary
                    to user with key metrics
```

## When to Activate

Use this skill when:

1. **Post-analysis report generation** — After running analysis skills, generate the comprehensive test audit report
2. **Report regeneration** — Re-run on existing JSONL findings to update report formatting or recalculate scores
3. **Filtered reports** — Generate focused reports for specific dimensions, severities, or partitions
4. **Score impact analysis** — Show how fixing specific findings would improve overall scores
5. **Executive summaries** — Produce high-level scorecards for stakeholders

## Behavior

### 1. Read and Parse Findings

Read all finding files from `.test-audit/findings/*.jsonl`. Each file contains one or more lines, where each line is a complete JSON object representing a single finding.

**Expected schema per finding:**
```json
{
  "dimension": "unit_coverage|integration_coverage|e2e_coverage|test_quality|pyramid_adherence|test_source_mapping|documentation_alignment",
  "severity": "critical|high|medium|low",
  "title": "Brief description of the issue",
  "description": "Detailed explanation with context",
  "location": {
    "file": "relative/path/to/file",
    "line": 42,
    "context": "Optional code snippet or identifier"
  },
  "recommendation": "What to do to fix this",
  "effort": "quick|moderate|significant",
  "metadata": {
    "dimension-specific fields": "varies by dimension"
  }
}
```

**Parsing rules:**
- Each line is parsed independently
- Malformed JSON lines are logged as warnings and skipped
- Missing required fields (dimension, severity, title) invalidate the finding
- Optional fields gracefully default to empty/null
- Collect all valid findings into a unified list

### 2. Read Scoring Profile

Read `.test-audit/scoring-profile.json` to understand adaptive weighting:

```json
{
  "archetype": "backend-api|frontend-spa|fullstack|microservices|library|monolith",
  "dimensions": {
    "unit_coverage": {"weight": 0.25, "enabled": true},
    "integration_coverage": {"weight": 0.20, "enabled": true},
    "e2e_coverage": {"weight": 0.10, "enabled": true},
    "test_quality": {"weight": 0.20, "enabled": true},
    "pyramid_adherence": {"weight": 0.10, "enabled": true},
    "test_source_mapping": {"weight": 0.10, "enabled": true},
    "documentation_alignment": {"weight": 0.05, "enabled": true}
  },
  "overrides": {
    "user_weights": {}
  }
}
```

**Profile usage:**
- Use dimension weights for overall score calculation
- Respect `enabled: false` flags (skip disabled dimensions)
- Apply user weight overrides if present
- Reference archetype in report header

### 3. Compute Dimension Scores

For each dimension with findings, calculate a dimension score using exponential decay:

**Formula:**
```
penalty_sum = sum(severity_weight for each finding in dimension)
dimension_score = 100 * e^(-penalty_sum / sensitivity)
```

**Severity weights:**
- `critical`: 10 per finding
- `high`: 6 per finding
- `medium`: 3 per finding
- `low`: 1 per finding

**Default sensitivity:** 50 (higher = more lenient, lower = stricter)

The exponential decay produces diminishing returns — the first critical finding drops the score
significantly, but subsequent findings have progressively less impact. The score approaches 0
asymptotically but never floors abruptly.

**Example:**
```
Dimension: unit_coverage
Findings: 2 critical, 3 high, 5 medium, 10 low

Penalty calculation:
  critical: 2 × 10 = 20
  high:     3 × 6  = 18
  medium:   5 × 3  = 15
  low:      10 × 1 = 10
  Total penalty: 63

Score: 100 * e^(-63/50) = 100 * 0.284 = 28.4
```

This gives a score of 28.4 — low but non-zero, correctly reflecting "many issues across all
severities" while still distinguishing it from "no tests at all" (which would score ~4).

**Dimensions with no findings** receive a score of 100.

### 4. Compute Overall Score

Weight dimension scores by their profile weights and sum:

**Formula:**
```
overall_score = sum(dimension_score × dimension_weight)
```

**Example:**
```
unit_coverage:        60 × 0.25 = 15.0
integration_coverage: 75 × 0.20 = 15.0
e2e_coverage:         90 × 0.10 = 9.0
test_quality:         70 × 0.20 = 14.0
pyramid_adherence:    80 × 0.10 = 8.0
test_source_mapping:  85 × 0.10 = 8.5
documentation:        95 × 0.05 = 4.75

Overall score: 74.25 (rounded to 74)
```

### 5. Assign Grades

Map scores to letter grades using this scale:

| Score Range | Grade | Color Indicator |
|---|---|---|
| 90-100 | A | 🟢 |
| 80-89 | B | 🟡 |
| 65-79 | C | 🟠 |
| 50-64 | D | 🔴 |
| 0-49 | F | 🔴 |

Both dimension scores and overall scores receive grades with color indicators.

### 6. Prioritize Recommendations

Sort all findings by impact-to-effort ratio to identify high-value fixes:

**Ratio calculation:**
```
impact_weight = {critical: 25, high: 15, medium: 8, low: 3}
effort_weight = {quick: 1, moderate: 3, significant: 5}

ratio = impact_weight[severity] / effort_weight[effort]
```

**Examples:**
- Critical + quick:       25 / 1 = 25.0 (highest priority)
- High + quick:           15 / 1 = 15.0
- Critical + moderate:    25 / 3 = 8.33
- Medium + quick:         8 / 1 = 8.0
- High + moderate:        15 / 3 = 5.0
- Critical + significant: 25 / 5 = 5.0
- Medium + moderate:      8 / 3 = 2.67
- Low + quick:            3 / 1 = 3.0

Sort findings by ratio (descending). This produces a recommendations table showing the most impactful fixes first.

### 7. Calculate Score Impact Estimates

For each finding in the recommendations table, estimate the potential score improvement if that finding were fixed:

**Calculation:**
1. Compute current dimension score (with finding)
2. Recompute dimension score (without finding's penalty)
3. Delta = new_score - current_score
4. Weight delta by dimension weight for overall impact

**Example:**
```
Finding: critical issue in unit_coverage dimension
Current unit_coverage score: 50
Without this finding: 50 + 25 = 75 (removed 25-point penalty)
Dimension weight: 0.25

Score impact = (75 - 50) × 0.25 = 6.25 points

Report shows: "+6.3" in score impact column
```

### 8. Generate Report Markdown

Write `.test-audit/report.md` using the report template from `references/report-template.md`.

**Template rendering:**
- Replace all `{variable}` placeholders with computed values
- Format tables with proper alignment
- Group findings by dimension and severity
- Include empty state messages for sections with no findings
- Generate timestamp in ISO 8601 format
- Include all dimensional breakdowns

**Key sections:**
1. **Executive Summary**: Overall grade, total findings by severity
2. **Scorecard Table**: Dimension-by-dimension scores and grades
3. **Codebase Overview**: Languages, frameworks, architecture, partitions
4. **Findings by Dimension**: Detailed finding lists grouped by dimension and severity
5. **Pyramid Analysis**: Test distribution across pyramid levels
6. **Test-Source Mapping Summary**: Orphaned tests, untested sources, ambiguous mappings
7. **Documentation Alignment**: Doc coverage gaps
8. **Recommendations Summary**: Prioritized table sorted by impact-to-effort ratio

### 9. Present Inline Summary

After writing the report file, output a concise summary to the user:

**Summary format:**
```
Test Audit Report Generated
===========================

Overall Score: 74/100 (Grade: 🟠 C)
Report: .test-audit/report.md

Top Critical Findings:
  1. [unit_coverage] 15 source files with no test coverage
  2. [test_quality] 8 test files with no assertions
  3. [pyramid_adherence] E2E tests outnumber unit tests 3:1

Recommendations: See prioritized table in report for highest-impact fixes.
```

Include:
- Overall score and grade
- Path to generated report
- Top 3 critical findings (by dimension)
- Brief call-to-action

### 10. Standalone Capability

This skill can run independently on existing findings without re-running analysis:

**Use cases:**
- Regenerate report after manual JSONL edits
- Update report format with new template
- Recalculate scores after profile weight changes
- Generate multiple filtered views of the same findings

No dependency on analysis skills being run first — only requires valid `.test-audit/findings/*.jsonl` and `.test-audit/scoring-profile.json`.

### 11. Partial Report Support

Support optional arguments for focused reporting:

**Argument: `dimension`**
```
dimension=unit_coverage
```
Only include findings from the specified dimension. Useful for deep-diving into a single area.

**Argument: `severity`**
```
severity=critical,high
```
Only include findings at or above the specified threshold. Useful for executive summaries focusing on critical issues.

**Argument: `partition`**
```
partition=services/auth
```
Only include findings within the specified codebase partition. Useful for modular codebases where teams own specific directories.

**Combined example:**
```
dimension=test_quality severity=critical partition=services/payment
```
Generates a report for critical test quality issues in the payment service only.

**Behavior:**
- Filtered reports still show full scorecard but note the filter scope
- Recommendations table only includes findings matching filters
- Score calculations reflect the full dataset (not filtered subset) to maintain consistency

## Examples

### Example 1: Generate Full Report

**Scenario:** Analysis has completed, and findings exist for all dimensions.

**Action:**
```
Read .test-audit/findings/*.jsonl
Parse 247 findings across 7 dimensions
Read .test-audit/scoring-profile.json
Compute dimension scores
Compute overall score: 68/100 (Grade: C)
Generate .test-audit/report.md
```

**Output summary:**
```
Test Audit Report Generated
===========================

Overall Score: 68/100 (Grade: 🟠 C)
Report: .test-audit/report.md

Top Critical Findings:
  1. [unit_coverage] 23 source files with <50% coverage
  2. [test_quality] 12 test files with no assertions
  3. [pyramid_adherence] Inverted pyramid (500 E2E, 200 integration, 150 unit)

Recommendations: 15 quick wins identified — see prioritized table for details.
```

### Example 2: Regenerate Report After Profile Change

**Scenario:** User manually adjusted dimension weights in scoring profile.

**Action:**
```
Read existing findings (no re-analysis needed)
Read updated .test-audit/scoring-profile.json
  - unit_coverage weight changed: 0.25 → 0.35
  - e2e_coverage weight changed: 0.10 → 0.05
Recalculate overall score: 68 → 64 (grade C → D)
Regenerate report
```

**Output summary:**
```
Test Audit Report Regenerated
==============================

Overall Score: 64/100 (Grade: 🔴 D)
(Previous: 68/100, Grade: 🟠 C)

Weights updated — unit coverage now has greater impact.
Report: .test-audit/report.md
```

### Example 3: Generate Filtered Report

**Scenario:** Focus on critical issues in a specific service.

**Action:**
```
dimension=test_quality severity=critical partition=services/auth
Filter findings: 247 total → 8 matching
Generate focused report
```

**Output summary:**
```
Test Audit Report Generated (Filtered)
=======================================

Scope: test_quality dimension, critical severity, services/auth partition
Matching Findings: 8

Overall Score: 68/100 (Grade: 🟠 C — full codebase)
Filtered Recommendations: 8 critical test quality issues in auth service

Report: .test-audit/report.md
```

## Troubleshooting

### Issue: "No findings files found"

**Cause:** `.test-audit/findings/` directory is empty or doesn't exist.

**Resolution:**
1. Run analysis skills first to generate findings
2. Verify findings were written to `.test-audit/findings/*.jsonl`
3. Check file permissions on findings directory

### Issue: "Scoring profile missing"

**Cause:** `.test-audit/scoring-profile.json` doesn't exist.

**Resolution:**
1. Run `init` skill to bootstrap `.test-audit/` structure
2. Or run `archetype` skill to generate scoring profile
3. Verify JSON is valid (no syntax errors)

### Issue: "Malformed JSON in findings file"

**Cause:** One or more lines in a `.jsonl` file have invalid JSON syntax.

**Resolution:**
1. Check analysis skill logs for errors during finding writes
2. Manually inspect `.jsonl` files for malformed lines
3. Remove or fix malformed lines
4. Re-run report generation

### Issue: "Dimension scores all show 0"

**Cause:** Extremely high number of findings, or all findings are critical severity.

**Resolution:**
1. This is accurate scoring — penalty sum exceeds 100 points
2. Review findings to ensure they're not duplicates
3. Consider filtering report to focus on specific areas
4. Prioritize top recommendations to start improving scores

### Issue: "Overall score doesn't match manual calculation"

**Cause:** Likely using wrong dimension weights or missing enabled flag.

**Resolution:**
1. Verify dimension weights in `.test-audit/scoring-profile.json`
2. Check that weights sum to 1.0 (100%)
3. Ensure disabled dimensions (enabled: false) aren't included in calculation
4. Check for user weight overrides in profile

### Issue: "Recommendations table missing score impact"

**Cause:** Score impact calculation failed or was skipped.

**Resolution:**
1. Verify findings have valid severity and effort fields
2. Check that dimension weights are properly loaded
3. Re-run report generation with fresh findings
4. Inspect template rendering logic for errors

### Issue: "Report formatting broken"

**Cause:** Template variable substitution failed or malformed Markdown.

**Resolution:**
1. Check `references/report-template.md` for syntax errors
2. Verify all template variables have corresponding data
3. Inspect generated `.test-audit/report.md` for partial rendering
4. Review skill logs for template rendering errors
