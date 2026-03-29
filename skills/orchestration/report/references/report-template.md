# Test Audit Report

**Generated:** `{timestamp}`
**Codebase:** `{repo_path}`
**Archetype:** `{archetype}`
**Scope:** `{scope}`

---

## Executive Summary

**Overall Score:** `{overall_score}`/100 (**Grade: {grade_indicator} {grade}**)

**Total Findings:** `{total_count}` (Critical: `{critical_count}`, High: `{high_count}`, Medium: `{medium_count}`, Low: `{low_count}`)

---

## Scorecard

| Dimension | Weight | Score | Grade | Findings |
|---|---|---|---|---|
{dimension_rows}

**Rendering Instructions:**
- For each enabled dimension in scoring profile, generate a row:
  - `{dimension_name}`: Human-readable name (e.g., "Unit Coverage", "Test Quality")
  - `{weight}`: Dimension weight × 100 (e.g., 0.25 → 25%)
  - `{score}`: Computed dimension score (0-100)
  - `{grade}`: Letter grade with color indicator (e.g., "🟢 A", "🟡 B", "🟠 C", "🔴 D", "🔴 F")
  - `{finding_count}`: Number of findings in this dimension
- Sort rows by weight (descending)
- If a dimension has no findings, show score as 100 and finding count as 0
- Grade color mapping: A/A- → 🟢, B+/B → 🟡, B-/C+ → 🟠, C/D/F → 🔴

---

## Codebase Overview

### Languages
{languages_summary}

**Rendering Instructions:**
- List detected languages with file counts and percentages
- Example: "Python (342 files, 68%), JavaScript (98 files, 19%), Shell (65 files, 13%)"
- If no language data available, show: "Language detection not run — see init skill"

### Frameworks
{frameworks_summary}

**Rendering Instructions:**
- List detected testing frameworks by type
- Example: "Unit: pytest, Jest | Integration: pytest-django | E2E: Playwright, Cypress"
- If no framework data available, show: "Framework detection not run — see init skill"

### Architecture
{architecture_summary}

**Rendering Instructions:**
- Show archetype with brief description
- Example: "Backend API — REST services with database layer, minimal frontend"
- Include rationale for archetype selection if available in scoring profile

### Partitions
{partition_summary}

**Rendering Instructions:**
- List detected partitions with source/test file counts
- Example: "services/auth (42 source, 38 test), services/payment (67 source, 54 test)"
- If no partitions detected, show: "No logical partitions detected — treating as single codebase"

### Test-Source Mapping Coverage
{mapping_coverage}

**Rendering Instructions:**
- Show percentage of source files with associated tests
- Example: "156 of 203 source files (77%) have associated test files"
- If mapping not run, show: "Mapping analysis not run — see test-source-mapping skill"

---

## Findings by Dimension

{dimension_sections}

**Rendering Instructions for Each Dimension:**

### {phase_indicator} {dimension_name} ({score}/100 — {grade_indicator} {grade})

**Overview:** `{dimension_description}`

**Phase Indicators:**
- Discovery skills (discovery/): 🔵
- Analysis skills (analysis/): 🟢
- Cross-cutting skills (cross-cutting/): 🟡
- Orchestration skills (orchestration/): 🟣

#### Critical Findings

{critical_findings_list}

#### High Findings

{high_findings_list}

#### Medium Findings

{medium_findings_list}

#### Low Findings

{low_findings_list}

**Finding Format:**
```markdown
- **{title}** [`{location.file}`:{location.line}]
  - **Description:** {description}
  - **Recommendation:** {recommendation}
  - **Effort:** {effort}
  {metadata_fields}
```

**Empty State:**
- If no findings at a severity level, show: "_No {severity} findings_"
- If dimension has no findings at all, show: "_No findings — dimension score: 100 (A)_"

**Metadata Rendering:**
- Display dimension-specific metadata fields as indented bullet points
- Example for unit_coverage:
  - Coverage: 23%
  - Uncovered lines: 145
  - Missing tests: UserService.authenticate(), UserService.validate()

---

## Pyramid Analysis

{pyramid_findings}

**Rendering Instructions:**

### Test Distribution

```
      /\
     /E2E\       {e2e_count} tests ({e2e_percentage}%)
    /------\
   /  INT   \    {integration_count} tests ({integration_percentage}%)
  /----------\
 /    UNIT    \  {unit_count} tests ({unit_percentage}%)
/--------------\
```

**Ideal Ratio:** 70% unit, 20% integration, 10% E2E

**Current Ratio:** `{unit_percentage}`% unit, `{integration_percentage}`% integration, `{e2e_percentage}`% E2E

**Assessment:**
- If unit > 60%, integration 20-30%, E2E < 15%: "Healthy pyramid distribution"
- If E2E > unit: "Inverted pyramid — excessive reliance on slow E2E tests"
- If integration > unit: "Top-heavy pyramid — consider adding more unit tests"
- If unit > 90%: "Unit-heavy pyramid — may lack integration coverage"

**Pyramid Violations:**
{pyramid_violation_list}

**Empty State:**
- If no pyramid analysis findings, show: "_Pyramid distribution analysis not run — see pyramid-adherence skill_"

---

## Test-Source Mapping Summary

{orphaned_tests}

### Orphaned Tests
**Definition:** Test files with no clear source file association

{orphaned_test_list}

**Rendering Instructions:**
- List test files that couldn't be mapped to source files
- Format: `- tests/orphaned_spec.js (no matching source file found)`
- If none: "_No orphaned tests detected_"

---

{untested_sources}

### Untested Sources
**Definition:** Source files with no associated test files

{untested_source_list}

**Rendering Instructions:**
- List source files with no test coverage
- Format: `- src/services/abandoned.py (no test file found)`
- If none: "_All source files have associated test files_"

---

{ambiguous_mappings}

### Ambiguous Mappings
**Definition:** Source files with multiple potential test files (unclear relationship)

{ambiguous_mapping_list}

**Rendering Instructions:**
- List source files with 2+ possible test matches
- Format: `- src/utils.py → [tests/test_utils.py, tests/utils_spec.py, tests/unit/utils_test.py]`
- If none: "_No ambiguous mappings detected_"

---

## Documentation Alignment

{doc_findings}

**Rendering Instructions:**

### Test Documentation Coverage
- **Total test files:** `{total_test_files}`
- **Documented:** `{documented_test_files}` (`{doc_percentage}`%)
- **Undocumented:** `{undocumented_test_files}`

### Documentation Quality Issues

{doc_quality_findings}

**Finding Format:**
- **{title}** [`{location.file}`]
  - {description}
  - Recommendation: {recommendation}

**Empty State:**
- If no documentation findings: "_Documentation alignment analysis not run — see documentation-alignment skill_"

---

## Recommendations Summary

Top fixes prioritized by impact-to-effort ratio:

| Priority | Finding | Dimension | Severity | Effort | Score Impact |
|---|---|---|---|---|---|
{recommendation_rows}

**Rendering Instructions:**
- Sort findings by impact-to-effort ratio (descending)
- `{rank}`: Sequential number (1, 2, 3, ...)
- `{title}`: Brief finding title (truncate to 60 chars if needed)
- `{dimension}`: Dimension name (abbreviated if needed: "Unit Cov", "Test Qual")
- `{severity}`: Badge-style formatting (e.g., `🔴 Critical`, `🟠 High`, `🟡 Medium`, `🟢 Low`)
- `{effort}`: Quick / Moderate / Significant
- `{score_delta}`: "+X.X" format showing potential overall score improvement

**Impact-to-Effort Ratio Calculation:**
```
impact = {critical: 25, high: 15, medium: 8, low: 3}
effort = {quick: 1, moderate: 3, significant: 5}
ratio = impact / effort
```

**Score Impact Calculation:**
```
1. Current dimension score (with finding)
2. Projected dimension score (without finding's penalty)
3. Delta = (projected - current) × dimension_weight
```

**Example Row:**
```
| 1 | 15 source files with no test coverage | Unit Cov | 🔴 Critical | Quick | +9.4 |
```

**Empty State:**
- If no findings to recommend: "_No findings — codebase has excellent test health!_"

**Limit:** Show top 20 recommendations. If more exist, add footer:
```
_Showing top 20 of {total_recommendation_count} recommendations. See findings sections above for complete list._
```

---

## Appendix: Scoring Methodology

### Dimension Score Calculation

Each dimension starts at 100 points. Findings apply penalties:

| Severity | Penalty per Finding |
|---|---|
| Critical | -25 points |
| High | -15 points |
| Medium | -8 points |
| Low | -3 points |

**Formula:** `dimension_score = max(0, 100 - penalty_sum)`

**Example:**
```
Unit Coverage Dimension:
  2 critical × 25 = -50
  3 high     × 15 = -45
  5 medium   × 8  = -40
  10 low     × 3  = -30
  Total penalty: -165

Score: max(0, 100 - 165) = 0/100 (F)
```

### Overall Score Calculation

Dimension scores are weighted by archetype-specific weights and summed:

**Formula:** `overall_score = sum(dimension_score × dimension_weight)`

**Example:**
```
unit_coverage (60)        × 0.25 = 15.0
integration_coverage (75) × 0.20 = 15.0
e2e_coverage (90)         × 0.10 = 9.0
test_quality (70)         × 0.20 = 14.0
pyramid_adherence (80)    × 0.10 = 8.0
test_source_mapping (85)  × 0.10 = 8.5
documentation (95)        × 0.05 = 4.75

Overall: 74.25 → 74/100 (C)
```

### Grading Scale

| Score Range | Grade | Color Indicator |
|---|---|---|
| 90-100 | A | 🟢 |
| 80-89 | B | 🟡 |
| 65-79 | C | 🟠 |
| 50-64 | D | 🔴 |
| 0-49 | F | 🔴 |

---

## Next Steps

1. **Review Critical Findings:** Address all critical severity issues first — these have the largest score impact.

2. **Prioritize Quick Wins:** The recommendations table identifies high-impact, low-effort fixes. Start here for rapid improvement.

3. **Track Progress:** Re-run the report periodically to track improvements over time. Commit reports to git for historical comparison.

4. **Customize Weights:** If dimension weights don't reflect your team's priorities, edit `.test-audit/scoring-profile.json` and regenerate the report.

5. **Dive Deep:** Use filtered reports (`dimension=X`, `severity=Y`) to focus on specific areas during sprint planning.

---

**Report generated by testing plugin** | [Documentation](../SKILL.md)
