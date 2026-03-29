---
name: audit
description: "Use when running a full test suite audit — orchestrates all testing skills through 4 phases (discovery, analysis, cross-cutting, report) using parallel subagents with adaptive fan-out"
allowed-tools: Bash, Read, Write, Grep, Glob
---

# audit

The **audit** skill is the main entry point for comprehensive test suite audits. It orchestrates all testing skills through a 4-phase workflow, dispatching parallel subagents to maximize throughput while respecting dependencies.

## Prerequisites

| Requirement | Check |
|---|---|
| Agent tool available | For subagent dispatch |
| Bash tool available | For directory setup |
| Read/Write tools available | For data persistence |
| testing skills accessible | All 12 skills in testing plugin |
| Valid git repository | Audit runs on git repos only |

## Workflow Overview

```
🔵 Phase 1: Discovery — discovery/* skills (sequential)
┌─────────────────┐
│ codebase-map    │ → .test-audit/codebase-map.json
└────────┬────────┘
         ↓
┌─────────────────┐
│ test-source-map │ → .test-audit/test-source-map.json
└────────┬────────┘
         ↓
┌─────────────────┐
│ scoring-profile │ → .test-audit/scoring-profile.json
└────────┬────────┘
         ↓
┌─────────────────┐
│ parallelism-plan│ → .test-audit/parallelism-plan.json
└────────┬────────┘
         ↓
    Apply scope
         ↓
🟢 Phase 2: Analysis — analysis/* skills (maximally parallel — ALL dispatch simultaneously)
┌───────────────────────────────────────────────────────────────┐
│  unit-review    integration-review    functional-review       │
│  performance-review    smoke-review    doc-review             │
│  (each may fan out across partitions per parallelism-plan)    │
└───────────────────┬───────────────────────────────────────────┘
                    ↓ all JSONL findings
         .test-audit/findings/
                    ↓
🟡 Phase 3: Cross-Cutting — cross-cutting/* skills (depends on Phase 2 completion)
┌─────────────────┬─────────────────┐
│ pyramid-check   │ semantic-align  │
└────────┬────────┴────────┬────────┘
         ↓                 ↓
    .test-audit/findings/
         ↓
🟣 Phase 4: Orchestration — orchestration/* skills (sequential)
┌─────────────────┐
│ report          │ → .test-audit/report.md
└────────┬────────┘
         ↓
    Present summary
```

## When to Activate

Use this skill when:
- User requests "audit tests", "analyze test suite", "test coverage review"
- User wants comprehensive test quality assessment
- User needs gap analysis across all test categories
- Planning test improvements or refactoring

Do NOT use when:
- User only wants one test category reviewed (use specific review skill)
- User wants to run tests (use test execution tools)
- User wants code coverage metrics only (use coverage tools)

## Behavior

### Step-by-Step Execution

#### Setup
1. Create workspace: `.test-audit/` with `findings/` subdirectory
2. Parse user arguments (extract `path=` if specified)
3. Load checklist and orchestration rules from references/

#### 🔵 Phase 1: Discovery — discovery/* skills (sequential — each step needs previous output)

**Step 1: codebase-map** (discovery/codebase-map)
- Dispatch testing/codebase-map skill
- Input: repository root
- Output: `.test-audit/codebase-map.json`
- Wait for completion before proceeding

**Step 2: test-source-map** (discovery/test-source-map)
- Dispatch testing/test-source-map skill
- Input: codebase-map.json
- Output: `.test-audit/test-source-map.json`
- Wait for completion

**Step 3: scoring-profile** (discovery/scoring-profile)
- Dispatch testing/scoring-profile skill
- Input: codebase-map.json, test-source-map.json
- Output: `.test-audit/scoring-profile.json`
- Wait for completion

**Step 4: parallelism-plan** (discovery/parallelism-plan)
- Dispatch testing/parallelism-plan skill
- Input: codebase-map.json, test-source-map.json
- Output: `.test-audit/parallelism-plan.json`
- Contains partition assignments for each review skill
- Wait for completion

**Step 5: Apply user scope**
- If `path=` argument provided:
  - Filter partitions to only include specified paths
  - Preserve minimum context if strong dependencies exist outside scope
  - Update parallelism-plan with scoped partitions
- If no `path=` argument: use full repo scope

#### 🟢 Phase 2: Analysis — analysis/* skills (maximally parallel — ALL dispatch simultaneously)

Read `.test-audit/parallelism-plan.json` to determine how to dispatch each review skill. The plan specifies:
- Which partitions each skill should analyze
- Fan-out strategy (1 agent per partition, or batched)
- Priority order

**Dispatch all 6 review skills simultaneously:**

1. **unit-review** agents (analysis/unit-review)
   - One agent per partition assigned to unit-review
   - Input: codebase-map, test-source-map, scoring-profile, partition assignment
   - Output: `.test-audit/findings/unit-review-{partition_id}.jsonl`

2. **integration-review** agents (analysis/integration-review)
   - Same pattern as unit-review
   - Output: `.test-audit/findings/integration-review-{partition_id}.jsonl`

3. **functional-review** agents (analysis/functional-review)
   - Same pattern
   - Output: `.test-audit/findings/functional-review-{partition_id}.jsonl`

4. **performance-review** agents (analysis/performance-review)
   - Same pattern
   - Output: `.test-audit/findings/performance-review-{partition_id}.jsonl`

5. **smoke-review** agents (analysis/smoke-review)
   - Same pattern
   - Output: `.test-audit/findings/smoke-review-{partition_id}.jsonl`

6. **doc-review** agents (analysis/doc-review)
   - Same pattern
   - Output: `.test-audit/findings/doc-review-{partition_id}.jsonl`

**Subagent dispatch pattern:**
For each review skill and partition:
```
Agent(
  skill: "testing/{skill_name}",
  inputs: {
    codebase_map: ".test-audit/codebase-map.json",
    test_source_map: ".test-audit/test-source-map.json",
    scoring_profile: ".test-audit/scoring-profile.json",
    partition: partition_spec,
    output_path: ".test-audit/findings/{skill}-{partition}.jsonl"
  }
)
```

**Error handling for Phase 2:**
- If subagent times out: Log warning finding (severity: low, category: gap), continue
- If subagent crashes: Same — log warning, do not block audit
- If partition has no test files: Produce single gap finding
- If partition has no source files: Skip — no findings generated
- Continue dispatching remaining agents regardless of individual failures

**Wait for all Phase 2 agents to complete** before proceeding to Phase 3.

#### 🟡 Phase 3: Cross-Cutting — cross-cutting/* skills (depends on Phase 2 completion)

Once all Phase 2 findings are collected, dispatch cross-cutting skills **simultaneously**:

**Step 13: pyramid-check** (cross-cutting/pyramid-check)
- Dispatch testing/pyramid-check skill
- Input: All Phase 2 JSONL findings from `.test-audit/findings/`
- Output: `.test-audit/findings/pyramid-check.jsonl`
- Analyzes test distribution across pyramid layers

**Step 14: semantic-align** (cross-cutting/semantic-align)
- Dispatch testing/semantic-align skill
- Input: codebase-map, test-source-map, all Phase 2 findings
- Output: `.test-audit/findings/semantic-align.jsonl`
- Checks alignment between code semantics and test coverage

**Wait for both cross-cutting skills to complete** before proceeding to Phase 4.

#### 🟣 Phase 4: Orchestration — orchestration/* skills (sequential)

**Step 16: Generate report** (orchestration/report)
- Dispatch testing/report skill
- Input:
  - All JSONL findings from `.test-audit/findings/`
  - scoring-profile.json
  - codebase-map.json
  - test-source-map.json
- Output: `.test-audit/report.md`
- Aggregates findings, applies scoring, generates comprehensive report

**Step 17: Present summary**
- Read `.test-audit/report.md`
- Extract executive summary section
- Display inline to user with key metrics:
  - Total findings by severity
  - Score breakdown by category
  - Top 5 highest-impact gaps
  - Recommended next actions
- Inform user that full report is at `.test-audit/report.md`

### User Scope Support

When invoked with `path=` argument:
```
audit path=services/auth
audit path=services/auth,services/billing
```

**Behavior:**
1. Phase 1 (codebase-map) still runs on full repo for context
2. Phase 1 (parallelism-plan) generates partitions only for specified paths
3. Phase 2 analysis limited to specified paths
4. If strong dependencies exist outside scope:
   - Include minimum necessary context in codebase-map
   - Note scope boundaries in report
5. Phase 3 and 4 operate on findings from specified paths only

**Path resolution:**
- Paths are relative to repository root
- Support directory paths and file paths
- Support comma-separated list for multiple paths
- Validate paths exist before proceeding

## Examples

### Example 1: Full repository audit
```
User: "Audit our test suite"

Response:
1. Create .test-audit/ workspace
2. Execute Phase 1 (discovery) sequentially
3. Dispatch Phase 2 (6 review skills) in parallel
4. Execute Phase 3 (cross-cutting) after Phase 2 completes
5. Generate report and present summary

Output:
"Test audit complete. Analyzed 1,247 test files across 6 categories.

Key findings:
- 87 gaps (23 high, 41 medium, 23 low)
- 34 quality issues (12 high, 15 medium, 7 low)
- Test pyramid ratio: 60% unit, 30% integration, 10% e2e (healthy)
- Overall score: 7.2/10

Top recommendations:
1. Add error path coverage to AuthService (high impact)
2. Improve integration test isolation (medium impact)
3. Add performance benchmarks for API endpoints (medium impact)

Full report: .test-audit/report.md"
```

### Example 2: Scoped audit
```
User: "Audit tests for services/auth and services/billing"

Response:
1. Create .test-audit/ workspace
2. Execute Phase 1 with scope filter
3. Dispatch Phase 2 for auth and billing partitions only
4. Execute Phase 3 on scoped findings
5. Generate report for specified scope

Output:
"Test audit complete (scope: services/auth, services/billing).
Analyzed 143 test files.

Key findings:
- 12 gaps (3 high, 6 medium, 3 low)
- 8 quality issues (2 high, 4 medium, 2 low)
- Overall score: 8.1/10

Full report: .test-audit/report.md"
```

### Example 3: Handling partial failures
```
Scenario: integration-review agent times out on one partition

Behavior:
1. Log warning finding:
   {
     "category": "gap",
     "severity": "low",
     "file": ".test-audit/parallelism-plan.json",
     "message": "integration-review timed out on partition services/external-api",
     "recommendation": "Re-run audit or manually review this partition"
   }
2. Continue with remaining agents
3. Include timeout warning in final report
4. Report marked as "partial" with note about incomplete coverage
```

## Troubleshooting

| Problem | Solution |
|---|---|
| Phase 1 skill fails | Check skill availability in testing plugin; verify repo is valid git repo |
| Too many parallel agents | Reduce fan-out in parallelism-plan.json; set max_agents parameter |
| Subagent timeout | Increase timeout in orchestration-rules.md; consider smaller partitions |
| JSONL validation fails | Check finding schema in subagent output; drop malformed findings and create meta-finding |
| Out of memory during Phase 2 | Reduce parallel dispatch; process partitions in batches |
| Empty findings directory | Verify Phase 2 agents completed; check for silent failures in agent logs |
| Report generation fails | Verify all required inputs present; check JSONL format validity |
| Path scope not applied | Verify path exists; check path syntax (relative to repo root) |

## References

- [checklist.md](../../../references/checklist.md) — Detailed 17-step execution checklist
- [orchestration-rules.md](../../../references/orchestration-rules.md) — Phase dependencies and error handling
- testing plugin documentation — Individual skill references
