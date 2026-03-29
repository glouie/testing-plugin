# Orchestration Rules

This document defines the rules for coordinating the audit workflow, including phase dependencies, subagent dispatch patterns, error handling, and parallelism strategies.

## Phase Dependency Rules

### 🔵 Phase 1: Discovery — discovery/* skills (Sequential)

**Dependency Chain:**
```
codebase-map → test-source-map → scoring-profile → parallelism-plan → apply scope
```

**Skills in this phase:**
- discovery/codebase-map — Maps repository structure and dependencies
- discovery/test-source-map — Identifies and categorizes all test files
- discovery/scoring-profile — Determines adaptive scoring weights
- discovery/parallelism-plan — Creates partition strategy for parallel execution

**Rules:**
- Each step MUST complete before next step begins
- Each step MUST produce valid output before proceeding
- If any step fails, abort audit with clear error message
- Exception: scoring-profile failure → use default profile, log warning

**Why Sequential:**
- test-source-map needs codebase structure from codebase-map
- scoring-profile needs both maps to determine weights
- parallelism-plan needs both maps to create partitions
- Scope application needs parallelism-plan to filter

---

### 🟢 Phase 2: Analysis — analysis/* skills (Maximally Parallel)

**Skills in this phase:**
- analysis/unit-review — Reviews unit test coverage and quality
- analysis/integration-review — Reviews integration test patterns
- analysis/functional-review — Reviews functional and E2E test coverage
- analysis/performance-review — Reviews performance and load test coverage
- analysis/smoke-review — Reviews smoke and sanity test patterns
- analysis/doc-review — Reviews documentation and test documentation alignment

**Dependency Rules:**
- Phase 2 depends on Phase 1 completion
- Phase 2 does NOT depend on Phase 3 or 4
- All 6 review skills dispatch simultaneously
- Each review skill may fan out across multiple partitions
- NO dependencies between review skills (unit-review doesn't need integration-review, etc.)
- NO dependencies between partitions (partition A doesn't need partition B)

**Parallelism Strategy:**
```
Phase 1 Complete
       ↓
  ┌────┴────┬────────┬────────┬────────┬────────┐
  │         │        │        │        │        │
unit-r  integ-r  func-r  perf-r  smoke-r  doc-r
  │         │        │        │        │        │
 P1 P2     P1 P2    P1 P2    P1 P2    P1 P2    P1 P2
  │         │        │        │        │        │
  └────┬────┴────────┴────────┴────────┴────────┘
       ↓
Phase 2 Complete → Proceed to Phase 3
```

**Rules:**
- Dispatch all agents at once — do not wait between dispatches
- Track agent handles for later collection
- Wait for ALL agents to complete or timeout before Phase 3
- Individual agent failures do NOT block other agents

**Why Maximally Parallel:**
- Review skills are independent — no shared state
- Partitions are independent — no cross-partition analysis needed
- Maximum throughput for large codebases
- Failures isolated to individual agents

---

### 🟡 Phase 3: Cross-Cutting — cross-cutting/* skills (Parallel, Depends on Phase 2)

**Skills in this phase:**
- cross-cutting/pyramid-check — Validates test pyramid distribution and ratios
- cross-cutting/semantic-align — Checks semantic alignment between code and tests

**Dependency Rules:**
- Phase 3 depends on Phase 2 completion (needs all review findings)
- Phase 3 does NOT depend on Phase 4
- pyramid-check and semantic-align dispatch simultaneously
- NO dependency between pyramid-check and semantic-align

**Parallelism Strategy:**
```
Phase 2 Complete
       ↓
  ┌────┴────┐
  │         │
pyramid  semantic
 check    align
  │         │
  └────┬────┘
       ↓
Phase 3 Complete → Proceed to Phase 4
```

**Rules:**
- Wait for ALL Phase 2 agents before dispatching Phase 3
- Dispatch both Phase 3 skills simultaneously
- Wait for BOTH Phase 3 skills before Phase 4
- Individual skill failures do NOT block the other skill

**Why Depends on Phase 2:**
- pyramid-check analyzes distribution of findings from review skills
- semantic-align uses review findings to check alignment patterns

---

### 🟣 Phase 4: Orchestration — orchestration/* skills (Sequential, Depends on Phase 3)

**Skills in this phase:**
- orchestration/report — Aggregates all findings into comprehensive scorecard report
- orchestration/audit — (This skill) Coordinates the entire workflow

**Dependency Rules:**
- Phase 4 depends on Phase 3 completion (needs all findings including cross-cutting)
- Phase 4 is sequential: report generation → summary presentation

**Rules:**
- Wait for Phase 3 completion before dispatching report skill
- report skill must complete before presenting summary
- If report fails, attempt manual summary generation

**Why Sequential:**
- report needs ALL findings (Phase 2 + Phase 3)
- Summary needs report to be complete

---

## Subagent Dispatch Patterns

### Using the Agent Tool

**Basic Dispatch Pattern:**
```
Agent(
  skill: "testing/{skill_name}",
  inputs: {
    "argument1": "value1",
    "argument2": "value2"
  }
)
```

**For Review Skills (Phase 2):**
```
Agent(
  skill: "testing/unit-review",
  inputs: {
    "codebase_map": ".test-audit/codebase-map.json",
    "test_source_map": ".test-audit/test-source-map.json",
    "scoring_profile": ".test-audit/scoring-profile.json",
    "partition": {
      "id": "partition-001",
      "paths": ["services/auth/", "services/users/"],
      "source_files": ["services/auth/auth.py", "services/users/user.py"],
      "test_files": ["tests/unit/test_auth.py", "tests/unit/test_user.py"]
    },
    "output_path": ".test-audit/findings/unit-review-partition-001.jsonl"
  }
)
```

**For Cross-Cutting Skills (Phase 3):**
```
Agent(
  skill: "testing/pyramid-check",
  inputs: {
    "findings_dir": ".test-audit/findings/",
    "test_source_map": ".test-audit/test-source-map.json",
    "output_path": ".test-audit/findings/pyramid-check.jsonl"
  }
)
```

**For Report Skill (Phase 4):**
```
Agent(
  skill: "testing/report",
  inputs: {
    "findings_dir": ".test-audit/findings/",
    "scoring_profile": ".test-audit/scoring-profile.json",
    "codebase_map": ".test-audit/codebase-map.json",
    "test_source_map": ".test-audit/test-source-map.json",
    "scope": "services/auth,services/billing",  // if scoped
    "output_path": ".test-audit/report.md"
  }
)
```

---

### Fan-Out Strategy

**Reading parallelism-plan.json:**
```json
{
  "partitions": [
    {
      "id": "partition-001",
      "paths": ["services/auth/"],
      "source_files": [...],
      "test_files": [...],
      "estimated_time_sec": 45
    },
    {
      "id": "partition-002",
      "paths": ["services/billing/"],
      "source_files": [...],
      "test_files": [...],
      "estimated_time_sec": 60
    }
  ],
  "assignments": {
    "unit-review": ["partition-001", "partition-002"],
    "integration-review": ["partition-001", "partition-002"],
    "functional-review": ["partition-002"],
    "performance-review": ["partition-001"],
    "smoke-review": ["partition-001", "partition-002"],
    "doc-review": ["partition-001", "partition-002"]
  },
  "strategy": "one-agent-per-partition",
  "max_parallel": 12
}
```

**Dispatch Logic:**
```
for skill in ["unit-review", "integration-review", "functional-review",
              "performance-review", "smoke-review", "doc-review"]:

  partition_ids = parallelism_plan["assignments"][skill]

  for partition_id in partition_ids:
    partition = find_partition_by_id(partition_id)

    dispatch Agent(
      skill: f"testing/{skill}",
      inputs: {
        codebase_map: "...",
        test_source_map: "...",
        scoring_profile: "...",
        partition: partition,
        output_path: f".test-audit/findings/{skill}-{partition_id}.jsonl"
      }
    )
```

**Strategy Options:**
- `one-agent-per-partition`: Dispatch one agent for each partition (default)
- `batched`: Batch multiple small partitions into single agent call
- `adaptive`: Start with one agent per partition, batch if too many

**Max Parallel Limit:**
- If `max_parallel` specified in plan, limit concurrent agents
- Dispatch in waves if total agents exceeds limit
- Default max_parallel: 20 agents

---

## JSONL Collection and Merging

### Finding Schema

Each finding must conform to this schema:

```json
{
  "category": "gap|quality|meta",
  "severity": "high|medium|low",
  "file": "path/to/file",
  "line": 123,
  "message": "Human-readable description",
  "recommendation": "Suggested fix or action",
  "impact_score": 8.5,
  "metadata": {
    "skill": "unit-review",
    "partition": "partition-001",
    "test_type": "unit",
    "custom_key": "custom_value"
  }
}
```

**Required Fields:**
- `category`: gap (missing test), quality (test issue), meta (audit issue)
- `severity`: high, medium, or low
- `file`: File path relative to repo root
- `message`: Description of finding

**Optional Fields:**
- `line`: Line number in file
- `recommendation`: Suggested action
- `impact_score`: Numeric score (0-10) for prioritization
- `metadata`: Arbitrary key-value pairs

---

### Collection Process

**After Each Subagent:**
1. Agent writes findings to `.test-audit/findings/{skill}-{partition}.jsonl`
2. Each line in JSONL file is one JSON finding object
3. Orchestrator does NOT read findings during Phase 2 — only collects after all complete

**After Phase 2 Complete:**
1. List all JSONL files in `.test-audit/findings/`
2. Validate each file:
   - Check valid JSONL format (one JSON per line)
   - Validate each finding against schema
   - Drop malformed findings, create meta-finding for each dropped
3. Count findings by category and severity
4. Log summary stats

**After Phase 3 Complete:**
1. Verify pyramid-check.jsonl and semantic-align.jsonl exist
2. Validate same as Phase 2
3. Update summary stats

**No Merging Required:**
- Phase 4 report skill reads all JSONL files directly
- No need to merge into single file
- Keep separate files for traceability

---

## Error Handling Table

| Scenario | Behavior | Rationale |
|---|---|---|
| **Phase 1 skill fails** | Abort audit, report error to user | Cannot proceed without discovery outputs |
| **Phase 1 output invalid** | Abort audit, report schema error | Subsequent phases depend on valid data |
| **scoring-profile fails** | Use default profile, log warning, continue | Scoring less accurate but audit can proceed |
| **Subagent times out** | Log warning finding (severity: low, category: gap), continue | Timeout indicates complexity or issues, but should not block audit |
| **Subagent crashes** | Same as timeout — log warning, continue | Crash isolated to single partition, other work valid |
| **Partition has no test files** | Agent produces single gap finding: "No tests found for {partition}" | Expected outcome — indicates gap in coverage |
| **Partition has no source files** | Skip partition — no findings generated | Nothing to test, no issue |
| **Schema validation fails** | Drop malformed finding, create meta-finding: "Malformed finding dropped from {skill}-{partition}" | Preserve valid findings, alert to quality issue |
| **JSONL file corrupt** | Drop entire file, create meta-finding: "Corrupt output from {skill}-{partition}" | Cannot parse, safer to discard than guess |
| **Phase 3 skill fails** | Log warning, continue with Phase 2 findings only | Cross-cutting findings valuable but not essential |
| **Report skill fails** | Generate manual summary from raw findings, log error | User needs results even if report formatting fails |
| **Out of memory** | Reduce max_parallel, retry Phase 2 in smaller batches | Too many concurrent agents, scale back |
| **Disk full** | Abort audit, report error to user | Cannot write findings, must resolve |
| **Path scope invalid** | Abort audit, report error: "Path {path} not found" | User error, cannot proceed with invalid scope |
| **Path scope empty** | Abort audit, report: "No files in scope {path}" | No work to do, inform user |

---

### Warning Finding Format

When creating warning findings for timeouts/crashes:

```json
{
  "category": "gap",
  "severity": "low",
  "file": ".test-audit/parallelism-plan.json",
  "message": "unit-review timed out on partition-003 (services/external-api/)",
  "recommendation": "Re-run audit or manually review this partition. Timeout may indicate complexity or performance issues.",
  "impact_score": 3.0,
  "metadata": {
    "skill": "unit-review",
    "partition": "partition-003",
    "issue": "timeout"
  }
}
```

**Write to:** `.test-audit/findings/meta-warnings.jsonl`

---

### Meta-Finding Format

When creating meta-findings for schema validation failures:

```json
{
  "category": "meta",
  "severity": "low",
  "file": ".test-audit/findings/unit-review-partition-005.jsonl",
  "line": 42,
  "message": "Malformed finding dropped: missing required field 'category'",
  "recommendation": "Review unit-review skill output quality. May indicate bug in skill.",
  "impact_score": 2.0,
  "metadata": {
    "skill": "unit-review",
    "partition": "partition-005",
    "issue": "schema_validation"
  }
}
```

**Write to:** `.test-audit/findings/meta-schema-errors.jsonl`

---

## User Scope Handling

### Scope Argument Parsing

**Format:** `path=dir1,dir2,file1`

**Examples:**
- `audit path=services/auth`
- `audit path=services/auth,services/billing`
- `audit path=services/auth/auth.py`

**Parsing Rules:**
1. Split on comma
2. Strip whitespace
3. Resolve relative to repository root
4. Validate each path exists
5. Support both directories and individual files

---

### Applying Scope to Parallelism Plan

**Original parallelism-plan.json:**
```json
{
  "partitions": [
    {"id": "partition-001", "paths": ["services/auth/"]},
    {"id": "partition-002", "paths": ["services/billing/"]},
    {"id": "partition-003", "paths": ["services/external-api/"]}
  ],
  "assignments": {
    "unit-review": ["partition-001", "partition-002", "partition-003"]
  }
}
```

**User scope:** `path=services/auth,services/billing`

**Filtered plan:**
```json
{
  "partitions": [
    {"id": "partition-001", "paths": ["services/auth/"]},
    {"id": "partition-002", "paths": ["services/billing/"]}
  ],
  "assignments": {
    "unit-review": ["partition-001", "partition-002"]
  }
}
```

**Filter Logic:**
```
for each partition in parallelism_plan["partitions"]:
  partition_paths = partition["paths"]

  overlaps_scope = any(
    scope_path in partition_path or partition_path in scope_path
    for scope_path in user_scope_paths
    for partition_path in partition_paths
  )

  if overlaps_scope:
    keep partition
  else:
    remove partition
```

---

### Dependency Awareness

**Check for dependencies outside scope:**

1. Read codebase-map.json dependency graph
2. For each source file in scope, check if it imports/depends on files outside scope
3. If strong dependencies exist:
   - Include dependency files in codebase-map context (read-only)
   - Do NOT analyze dependencies (no findings generated)
   - Note in report: "Scope includes dependencies on X files outside scope"

**Example:**
- Scope: `services/auth`
- auth.py imports `services/shared/crypto.py`
- Include crypto.py in codebase-map for context
- Do NOT run review skills on crypto.py
- Note in report: "auth depends on services/shared (not analyzed)"

**Strong dependency definition:**
- Direct import/require statement
- Base class inheritance
- Shared data model
- API contract dependency

**Weak dependency (ignore):**
- Utility function calls
- Logging libraries
- Configuration files

---

## Nested Parallelism Rules

### Max Depth: 3

**Depth 1: audit skill (orchestrator)**
- Dispatches Phase 1 skills sequentially
- Dispatches Phase 2 skills in parallel
- Dispatches Phase 3 skills in parallel
- Dispatches Phase 4 skill

**Depth 2: review skills (Phase 2)**
- Each review skill may dispatch multiple partition agents
- Partitions analyzed in parallel

**Depth 3: partition agents (if needed)**
- Individual partition agent may NOT dispatch further subagents
- Must complete analysis in single agent context

**Enforcement:**
- audit skill tracks depth = 1
- Pass `max_depth=2` to Phase 2 agents
- Phase 2 agents know they cannot dispatch further

---

### Parallelism Budget

**Total concurrent agents:**
- Orchestrator: 1
- Phase 2 review skills: 6
- Phase 2 partitions per skill: varies (per parallelism-plan)
- Phase 3 skills: 2

**Example:**
- parallelism-plan specifies 3 partitions per skill
- Phase 2: 6 skills × 3 partitions = 18 concurrent agents
- Phase 3: 2 concurrent agents
- Peak: 18 agents (Phase 2)

**Limit:**
- Default max: 20 concurrent agents
- If plan exceeds max, batch partitions:
  - Dispatch first 20 agents
  - Wait for any to complete
  - Dispatch next batch
  - Repeat until all dispatched

---

## Performance Considerations

### Large Codebases

**Indicators:**
- \>10,000 source files
- \>5,000 test files
- \>100 partitions

**Optimizations:**
1. Increase partition size (fewer, larger partitions)
2. Reduce max_parallel to avoid memory pressure
3. Run scoped audits (path=) for subsystems
4. Consider batched strategy in parallelism-plan

---

### Small Codebases

**Indicators:**
- <500 source files
- <200 test files
- <5 partitions

**Optimizations:**
1. Use single partition (no fan-out)
2. May still benefit from parallel review skills
3. Lower parallelism-plan max_parallel to 6

---

### Memory Management

**Subagent memory:**
- Each agent loads codebase-map, test-source-map in memory
- Large codebases may cause memory pressure

**Mitigation:**
1. parallelism-plan skill should estimate memory per agent
2. Adjust max_parallel based on available memory
3. If OOM errors, reduce max_parallel and retry

---

## Troubleshooting Reference

### Audit Hangs During Phase 2

**Symptoms:**
- Phase 2 agents dispatched but never complete
- No error messages

**Diagnosis:**
1. Check agent timeout settings (default 2 min per agent)
2. Check if specific partition is very large
3. Check for infinite loops in review skills

**Resolution:**
- Increase timeout for large partitions
- Split large partitions in parallelism-plan
- Add timeout handling to review skills

---

### Findings Quality Issues

**Symptoms:**
- Many schema validation failures
- Findings missing required fields
- Recommendations unclear

**Diagnosis:**
1. Check which review skill is producing bad findings
2. Review skill's finding generation logic

**Resolution:**
- Fix review skill to conform to schema
- Add validation in review skill before writing
- Update schema if requirements changed

---

### Report Generation Slow

**Symptoms:**
- Phase 4 takes very long (>5 min)
- Report skill appears hung

**Diagnosis:**
1. Check total number of findings (if >10,000, may be slow)
2. Check if report skill is doing expensive analysis

**Resolution:**
- Optimize report skill aggregation logic
- Consider sampling for very large finding sets
- Cache intermediate results in report skill

---

### Scoped Audit Misses Dependencies

**Symptoms:**
- Findings reference files outside scope
- Dependency errors in test execution

**Diagnosis:**
1. Check if dependency detection working in codebase-map
2. Check if dependencies properly included in context

**Resolution:**
- Improve dependency graph in codebase-map
- Explicitly include known dependencies in scope
- Document scope limitations in report

---

## Summary

**Key Rules:**
1. Phase 1 is sequential — each step needs previous output
2. Phase 2 is maximally parallel — all skills and partitions dispatch simultaneously
3. Phase 3 depends on Phase 2 — cross-cutting needs review findings
4. Phase 4 depends on Phase 3 — report needs all findings
5. Individual failures do NOT block audit — log warnings and continue
6. All findings conform to JSONL schema — validate and drop malformed
7. User scope filters partitions but preserves dependency context
8. Max depth 3 for nested parallelism — partition agents are leaf nodes
