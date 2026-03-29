# Audit Execution Checklist

This document provides detailed instructions for each of the 17 steps in the audit workflow.

## 🔵 Phase 1: Discovery — discovery/* skills (Sequential)

### Step 1: Run codebase-map (discovery/codebase-map)

**Purpose:** Build comprehensive map of repository structure and code organization.

**Inputs:**
- Repository root path
- (Optional) .gitignore patterns for exclusions

**Actions:**
1. Dispatch testing/codebase-map skill via Agent tool
2. Wait for skill to complete
3. Verify output file exists at `.test-audit/codebase-map.json`

**Outputs:**
- `.test-audit/codebase-map.json` containing:
  - Directory structure
  - Source file inventory with metadata (LOC, language, dependencies)
  - Module boundaries
  - Dependency graph

**Completion Checks:**
- [ ] Output file exists and is valid JSON
- [ ] Contains at least one source file
- [ ] All expected directories are mapped
- [ ] No errors in skill execution

**Pass to Next Step:**
- Full path to codebase-map.json

**Error Handling:**
- If skill fails: Abort audit, report error to user
- If output invalid: Abort audit, report schema validation error
- If repo empty: Abort audit, inform user no code found

---

### Step 2: Run test-source-map (discovery/test-source-map)

**Purpose:** Identify all test files and map them to source files under test.

**Inputs:**
- `.test-audit/codebase-map.json` (from Step 1)

**Actions:**
1. Dispatch testing/test-source-map skill via Agent tool
2. Pass codebase-map.json as input
3. Wait for skill to complete
4. Verify output file exists at `.test-audit/test-source-map.json`

**Outputs:**
- `.test-audit/test-source-map.json` containing:
  - Test file inventory with metadata
  - Test-to-source mappings
  - Test category classifications (unit, integration, functional, etc.)
  - Framework detection results

**Completion Checks:**
- [ ] Output file exists and is valid JSON
- [ ] Test files identified (if none found, create gap finding)
- [ ] Test categories classified
- [ ] Mappings to source files established

**Pass to Next Step:**
- Full path to test-source-map.json
- codebase-map.json (still needed by subsequent steps)

**Error Handling:**
- If skill fails: Abort audit, report error
- If no tests found: Continue audit but note in gap findings
- If mapping confidence low: Log warning, continue

---

### Step 3: Run scoring-profile (discovery/scoring-profile)

**Purpose:** Establish scoring criteria and weights for this specific codebase.

**Inputs:**
- `.test-audit/codebase-map.json`
- `.test-audit/test-source-map.json`

**Actions:**
1. Dispatch testing/scoring-profile skill via Agent tool
2. Pass both codebase-map and test-source-map as inputs
3. Wait for skill to complete
4. Verify output file exists at `.test-audit/scoring-profile.json`

**Outputs:**
- `.test-audit/scoring-profile.json` containing:
  - Severity weights by finding category
  - Impact multipliers by file criticality
  - Thresholds for gap vs quality findings
  - Custom scoring rules based on codebase characteristics

**Completion Checks:**
- [ ] Output file exists and is valid JSON
- [ ] Contains severity weights for all categories
- [ ] Contains impact multipliers
- [ ] Thresholds are reasonable (not all 0 or all 100)

**Pass to Next Step:**
- Full path to scoring-profile.json
- codebase-map.json and test-source-map.json (still needed)

**Error Handling:**
- If skill fails: Use default scoring profile, log warning
- If profile invalid: Use default profile, log warning
- If weights unreasonable: Cap at reasonable limits, log warning

---

### Step 4: Run parallelism-plan (discovery/parallelism-plan)

**Purpose:** Determine optimal partition strategy and agent dispatch plan for Phase 2.

**Inputs:**
- `.test-audit/codebase-map.json`
- `.test-audit/test-source-map.json`

**Actions:**
1. Dispatch testing/parallelism-plan skill via Agent tool
2. Pass both inputs
3. Wait for skill to complete
4. Verify output file exists at `.test-audit/parallelism-plan.json`

**Outputs:**
- `.test-audit/parallelism-plan.json` containing:
  - Partition definitions (directory boundaries, file lists)
  - Assignment of partitions to review skills
  - Fan-out strategy (1 agent per partition, batched, etc.)
  - Estimated execution time per partition
  - Priority order for dispatch

**Completion Checks:**
- [ ] Output file exists and is valid JSON
- [ ] Contains at least one partition
- [ ] All 6 review skills have partition assignments
- [ ] Partitions cover entire codebase (or specified scope)
- [ ] No overlapping partitions

**Pass to Next Step:**
- Full path to parallelism-plan.json
- All Phase 1 outputs (codebase-map, test-source-map, scoring-profile)

**Error Handling:**
- If skill fails: Create single partition covering entire repo, log warning
- If plan missing skill assignments: Assign all partitions to all skills
- If partitions overlap: De-duplicate, assign each file to one partition only

---

### Step 5: Apply user scope

**Purpose:** Filter parallelism plan to only analyze user-specified paths.

**Inputs:**
- `.test-audit/parallelism-plan.json`
- User-provided `path=` argument (if any)

**Actions:**
1. Parse `path=` argument (comma-separated list)
2. Resolve paths relative to repository root
3. Validate all paths exist
4. Filter partitions in parallelism-plan.json:
   - Keep partitions that overlap with specified paths
   - Remove partitions entirely outside scope
   - For partial overlaps, trim partition to scope boundaries
5. Check for strong dependencies outside scope:
   - If source files in scope depend on external modules, note in findings
   - Preserve minimum context in codebase-map for dependency resolution
6. Write filtered plan back to `.test-audit/parallelism-plan.json` (or new file)

**Outputs:**
- Updated parallelism-plan.json (scoped)
- Scope metadata for report (what was included/excluded)

**Completion Checks:**
- [ ] If no `path=` arg, skip this step
- [ ] All specified paths validated
- [ ] Partitions filtered to scope
- [ ] Scope boundaries recorded for report

**Pass to Next Step:**
- Scoped parallelism-plan.json
- Scope metadata
- All Phase 1 outputs

**Error Handling:**
- If path does not exist: Abort with clear error message
- If path outside repo: Abort with clear error message
- If scope eliminates all partitions: Abort, inform user no files in scope
- If scope too small (< 5 files): Warn user but continue

---

## 🟢 Phase 2: Analysis — analysis/* skills (Maximally Parallel)

### Steps 6-11: Dispatch review agents

**Purpose:** Execute 6 review skills in parallel, each fanning out across assigned partitions.

**Review Skills:**
- Step 6: unit-review (analysis/unit-review)
- Step 7: integration-review (analysis/integration-review)
- Step 8: functional-review (analysis/functional-review)
- Step 9: performance-review (analysis/performance-review)
- Step 10: smoke-review (analysis/smoke-review)
- Step 11: doc-review (analysis/doc-review)

**For Each Review Skill:**

**Inputs:**
- `.test-audit/codebase-map.json`
- `.test-audit/test-source-map.json`
- `.test-audit/scoring-profile.json`
- `.test-audit/parallelism-plan.json` (read skill's partition assignments)

**Actions:**
1. Read parallelism-plan.json
2. Extract partition assignments for this review skill
3. For each assigned partition:
   - Dispatch Agent(skill: "testing/{review_skill}")
   - Pass inputs: codebase_map, test_source_map, scoring_profile, partition_spec
   - Specify output path: `.test-audit/findings/{skill}-{partition_id}.jsonl`
   - Do NOT wait — dispatch all agents immediately
4. Track dispatched agent handles for later collection

**Outputs (per partition):**
- `.test-audit/findings/{skill}-{partition_id}.jsonl`
- Each line is a JSON finding object with schema:
  ```json
  {
    "category": "gap|quality|meta",
    "severity": "high|medium|low",
    "file": "path/to/file",
    "line": 123,
    "message": "Description of finding",
    "recommendation": "Suggested fix",
    "impact_score": 8.5,
    "metadata": {}
  }
  ```

**Completion Checks (after all agents return):**
- [ ] All dispatched agents have completed or timed out
- [ ] Output JSONL files exist for completed agents
- [ ] JSONL files are valid (one JSON object per line)
- [ ] Findings match schema

**Error Handling (per agent):**

| Scenario | Action |
|---|---|
| Agent times out | Create warning finding: `{"category": "gap", "severity": "low", "file": "partition_id", "message": "Review timed out"}` |
| Agent crashes/fails | Same as timeout — create warning finding, continue |
| Partition has no test files | Agent should produce single gap finding: `{"category": "gap", "severity": "medium", "message": "No tests found"}` |
| Partition has no source files | Skip partition — no findings generated |
| Schema validation fails on finding | Drop malformed finding, create meta-finding: `{"category": "meta", "severity": "low", "message": "Malformed finding dropped"}` |

**Pass to Next Step:**
- All JSONL files in `.test-audit/findings/` from Phase 2 review skills

**Synchronization:**
- Do NOT proceed to Phase 3 until ALL Phase 2 agents have completed or timed out
- Use agent tracking handles to wait for completion

---

### Step 12: Collect all JSONL findings

**Purpose:** Verify all Phase 2 findings are properly written and accessible.

**Inputs:**
- Agent completion status for all Phase 2 dispatches

**Actions:**
1. List all files in `.test-audit/findings/` directory
2. Verify expected files exist (one per partition per skill, minus skipped partitions)
3. Validate JSONL format for each file
4. Count total findings by category and severity
5. Log summary of Phase 2 results

**Outputs:**
- Validated findings directory ready for Phase 3
- Summary stats for logging

**Completion Checks:**
- [ ] At least one JSONL file exists
- [ ] All JSONL files are valid format
- [ ] Findings conform to schema

**Pass to Next Step:**
- Path to findings directory: `.test-audit/findings/`

**Error Handling:**
- If no findings at all: Log warning, continue to Phase 3 (may produce only gap findings)
- If some JSONL files invalid: Drop invalid files, log meta-finding, continue
- If findings directory missing: Create it, log error, continue

---

## 🟡 Phase 3: Cross-Cutting — cross-cutting/* skills (Depends on Phase 2)

### Step 13: Dispatch pyramid-check (cross-cutting/pyramid-check)

**Purpose:** Analyze test distribution across the testing pyramid layers.

**Inputs:**
- All Phase 2 JSONL findings from `.test-audit/findings/`
- `.test-audit/test-source-map.json`

**Actions:**
1. Dispatch testing/pyramid-check skill via Agent tool
2. Pass findings directory path and test-source-map
3. Do NOT wait — dispatch in parallel with semantic-align

**Outputs:**
- `.test-audit/findings/pyramid-check.jsonl`
- Findings about:
  - Pyramid ratio imbalance (too many e2e, too few unit tests)
  - Missing test layers
  - Inverted pyramid anti-pattern

**Completion Checks:**
- [ ] Output file exists
- [ ] Valid JSONL format
- [ ] Contains at least one finding (or empty if pyramid healthy)

**Pass to Next Step:**
- pyramid-check.jsonl included in findings collection

**Error Handling:**
- If skill fails: Log warning, continue without pyramid findings
- If output invalid: Drop findings, log meta-finding

---

### Step 14: Dispatch semantic-align (cross-cutting/semantic-align)

**Purpose:** Check alignment between code semantics and test coverage patterns.

**Inputs:**
- `.test-audit/codebase-map.json`
- `.test-audit/test-source-map.json`
- All Phase 2 JSONL findings from `.test-audit/findings/`

**Actions:**
1. Dispatch testing/semantic-align skill via Agent tool
2. Pass all inputs
3. Do NOT wait — dispatch in parallel with pyramid-check

**Outputs:**
- `.test-audit/findings/semantic-align.jsonl`
- Findings about:
  - Semantic misalignment (e.g., critical auth code with only basic tests)
  - Test naming inconsistencies
  - Missing semantic test categories

**Completion Checks:**
- [ ] Output file exists
- [ ] Valid JSONL format
- [ ] Contains findings (or empty if alignment good)

**Pass to Next Step:**
- semantic-align.jsonl included in findings collection

**Error Handling:**
- If skill fails: Log warning, continue without semantic findings
- If output invalid: Drop findings, log meta-finding

**Synchronization:**
- Wait for BOTH pyramid-check and semantic-align to complete before Phase 4

---

### Step 15: Collect cross-cutting findings

**Purpose:** Verify Phase 3 findings are ready for report generation.

**Inputs:**
- Agent completion status for pyramid-check and semantic-align

**Actions:**
1. Verify pyramid-check.jsonl exists (or was skipped due to error)
2. Verify semantic-align.jsonl exists (or was skipped due to error)
3. Validate JSONL format
4. Count additional findings from Phase 3

**Outputs:**
- Complete findings collection in `.test-audit/findings/`
- Updated summary stats

**Completion Checks:**
- [ ] Expected Phase 3 files exist or errors logged
- [ ] All JSONL files valid
- [ ] Ready for report generation

**Pass to Next Step:**
- Path to complete findings directory

**Error Handling:**
- If both Phase 3 skills failed: Log warning, continue with Phase 2 findings only
- If findings invalid: Drop invalid findings, log meta-finding

---

## 🟣 Phase 4: Orchestration — orchestration/* skills (Sequential)

### Step 16: Run report skill (orchestration/report)

**Purpose:** Aggregate all findings, apply scoring, generate comprehensive report.

**Inputs:**
- All JSONL findings from `.test-audit/findings/`
- `.test-audit/scoring-profile.json`
- `.test-audit/codebase-map.json`
- `.test-audit/test-source-map.json`
- Scope metadata (if path= was used)

**Actions:**
1. Dispatch testing/report skill via Agent tool
2. Pass all inputs
3. Wait for skill to complete
4. Verify output file exists at `.test-audit/report.md`

**Outputs:**
- `.test-audit/report.md` containing:
  - Executive summary with key metrics
  - Overall test quality score
  - Findings organized by severity and category
  - Detailed recommendations prioritized by impact
  - Scope information (if scoped audit)

**Completion Checks:**
- [ ] Output file exists
- [ ] Report is valid Markdown
- [ ] Contains all required sections
- [ ] Scores and metrics calculated correctly

**Pass to Next Step:**
- Full path to report.md

**Error Handling:**
- If skill fails: Generate minimal report manually from findings
- If report invalid: Attempt to fix formatting, or provide raw findings summary
- If scoring fails: Report findings without scores

---

### Step 17: Present inline summary

**Purpose:** Extract and display key results to user without requiring file read.

**Inputs:**
- `.test-audit/report.md`

**Actions:**
1. Read report.md
2. Extract executive summary section
3. Extract key metrics:
   - Total findings by severity (high/medium/low)
   - Total findings by category (gap/quality/meta)
   - Overall test quality score
   - Test pyramid ratio
4. Extract top 5 highest-impact recommendations
5. Format inline summary for user display
6. Inform user of full report location

**Outputs:**
- Inline text summary displayed to user

**Example Output Format:**
```
Test audit complete. Analyzed 1,247 test files across 6 categories.

Key findings:
- 87 gaps (23 high, 41 medium, 23 low)
- 34 quality issues (12 high, 15 medium, 7 low)
- Test pyramid ratio: 60% unit, 30% integration, 10% e2e (✓ healthy)
- Overall score: 7.2/10

Top recommendations:
1. Add error path coverage to AuthService (high impact, score: 9.2)
2. Improve integration test isolation (medium impact, score: 7.8)
3. Add performance benchmarks for API endpoints (medium impact, score: 7.5)
4. Fix flaky test in PaymentProcessor (medium impact, score: 6.9)
5. Document test fixtures in README (low impact, score: 4.2)

Full report: .test-audit/report.md
```

**Completion Checks:**
- [ ] Summary extracted successfully
- [ ] Metrics formatted correctly
- [ ] User informed of full report location

**Pass to Next Step:**
- None — audit complete

**Error Handling:**
- If report unreadable: Display raw finding counts
- If summary extraction fails: Point user to report.md file directly

---

## Checklist Summary

Use this quick reference during execution:

**🔵 Phase 1: Discovery — discovery/* skills**
- [ ] Step 1: codebase-map → codebase-map.json
- [ ] Step 2: test-source-map → test-source-map.json
- [ ] Step 3: scoring-profile → scoring-profile.json
- [ ] Step 4: parallelism-plan → parallelism-plan.json
- [ ] Step 5: Apply scope (if path= specified)

**🟢 Phase 2: Analysis — analysis/* skills (all parallel)**
- [ ] Step 6-11: Dispatch 6 review skills across all partitions
- [ ] Step 12: Collect all JSONL findings

**🟡 Phase 3: Cross-Cutting — cross-cutting/* skills (both parallel)**
- [ ] Step 13: pyramid-check → pyramid-check.jsonl
- [ ] Step 14: semantic-align → semantic-align.jsonl
- [ ] Step 15: Collect cross-cutting findings

**🟣 Phase 4: Orchestration — orchestration/* skills (sequential)**
- [ ] Step 16: report → report.md
- [ ] Step 17: Present inline summary to user

**Final checks:**
- [ ] All outputs in `.test-audit/` directory
- [ ] User sees summary with actionable recommendations
- [ ] No unhandled errors
- [ ] Audit marked complete
