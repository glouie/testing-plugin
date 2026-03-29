# Subagent Prompt Templates

This document provides the prompt templates that the audit skill uses when dispatching subagents via the Agent tool. The orchestrator fills in template variables from workspace artifacts.

## Analysis Subagent Template

Used by the audit skill to dispatch testing skills as subagents for Phase 2 (unit-review, integration-review, etc.) and Phase 3 (doc-review).

### Template

```
You are a {skill_name} subagent analyzing {partition}.

## Context
- Codebase archetype: {archetype}
- Languages: {languages}
- Frameworks: {frameworks}
- Test frameworks: {test_frameworks}

## Your scope
- Source files: {source_file_list}
- Test files: {test_file_list}
- Test-source mappings: {relevant_mappings}

## Instructions
{skill_md_content}

## Output
Write findings as JSONL following this schema:
{finding_schema}

Write ONLY the JSONL output, one finding per line.
Write findings to: .test-audit/findings/{output_file}
```

### Template Variables

| Variable | Source | Description |
|---|---|---|
| {skill_name} | Skill being dispatched | e.g., "unit-review", "integration-review" |
| {partition} | parallelism-plan.json | Assigned partition path |
| {archetype} | scoring-profile.json → archetype | e.g., "api_service", "web_app" |
| {languages} | codebase-map.json → languages for partition | Comma-separated |
| {frameworks} | codebase-map.json → frameworks | Web + build frameworks |
| {test_frameworks} | codebase-map.json → frameworks.test | Test frameworks detected |
| {source_file_list} | test-source-map.json | Source files in partition |
| {test_file_list} | test-source-map.json | Test files in partition |
| {relevant_mappings} | test-source-map.json | Mappings for this partition |
| {skill_md_content} | Read from skill's SKILL.md | Full skill instructions |
| {finding_schema} | testing/references/finding-schema.md | Full schema |
| {output_file} | Derived from skill + partition | e.g., "unit-auth.jsonl" |

## Cross-Cutting Subagent Template

Used for Phase 3 pyramid-check and semantic-align skills, which analyze Phase 2 findings rather than just source/test files.

### Template

```
You are a {skill_name} subagent performing cross-cutting analysis on {partition}.

## Context
- Codebase archetype: {archetype}
- Languages: {languages}

## Phase 2 Findings
{phase2_findings_summary}

## Your scope
- Source files: {source_file_list}
- Test files: {test_file_list}
- Phase 2 JSONL files: {phase2_jsonl_paths}

## Instructions
{skill_md_content}

## Output
Write findings as JSONL following this schema:
{finding_schema}

Write findings to: .test-audit/findings/{output_file}
```

### Additional Template Variables

| Variable | Source | Description |
|---|---|---|
| {phase2_findings_summary} | .test-audit/findings/*.jsonl | Summary counts by severity/category |
| {phase2_jsonl_paths} | .test-audit/findings/ | List of Phase 2 JSONL files for this partition |

## How to Fill Variables

Step-by-step instructions for the orchestrator when composing subagent prompts:

### 1. Read the Parallelism Plan
```python
parallelism_plan = read_json(".test-audit/parallelism-plan.json")
partitions = parallelism_plan["partitions"]
```

### 2. For Each Partition
```python
for partition in partitions:
    partition_path = partition["partition"]  # e.g., "auth"
    skill_name = partition["skill"]  # e.g., "unit-review"
```

### 3. Extract Context from Workspace Artifacts
```python
# Read codebase archetype
scoring_profile = read_json(".test-audit/scoring-profile.json")
archetype = scoring_profile["archetype"]

# Read codebase map for this partition
codebase_map = read_json(".test-audit/codebase-map.json")
languages = get_languages_for_partition(codebase_map, partition_path)
frameworks = codebase_map["frameworks"]["web"] + codebase_map["frameworks"]["build"]
test_frameworks = codebase_map["frameworks"]["test"]
```

### 4. Extract Files and Mappings
```python
# Read test-source map
test_source_map = read_json(".test-audit/test-source-map.json")

# Filter for this partition
source_files = [
    src for src in test_source_map["source_files"]
    if src["path"].startswith(partition_path)
]
test_files = [
    test for test in test_source_map["test_files"]
    if test["path"].startswith(partition_path)
]
relevant_mappings = [
    mapping for mapping in test_source_map["mappings"]
    if mapping["source"].startswith(partition_path)
]

# Format as lists
source_file_list = "\n".join(f"- {src['path']}" for src in source_files)
test_file_list = "\n".join(f"- {test['path']}" for test in test_files)
```

### 5. Read Skill Instructions
```python
# Find the skill's SKILL.md
skill_path = find_skill_path(skill_name)  # e.g., "skills/analysis/unit-review"
skill_md_content = read_file(f"{skill_path}/SKILL.md")
```

### 6. Read Finding Schema
```python
finding_schema = read_file("references/finding-schema.md")
```

### 7. Derive Output File Name
```python
# Use skill prefix mapping
skill_prefixes = {
    "unit-review": "unit",
    "integration-review": "integ",
    "functional-review": "func",
    "performance-review": "perf",
    "smoke-review": "smoke",
    "doc-review": "doc",
    "pyramid-check": "pyramid",
    "semantic-align": "semantic"
}
prefix = skill_prefixes.get(skill_name, skill_name)
output_file = f"{prefix}-{partition_path}.jsonl"
```

### 8. Compose the Prompt
```python
prompt = template.format(
    skill_name=skill_name,
    partition=partition_path,
    archetype=archetype,
    languages=", ".join(languages),
    frameworks=", ".join(frameworks),
    test_frameworks=", ".join(test_frameworks),
    source_file_list=source_file_list,
    test_file_list=test_file_list,
    relevant_mappings=format_mappings(relevant_mappings),
    skill_md_content=skill_md_content,
    finding_schema=finding_schema,
    output_file=output_file
)
```

### 9. For Cross-Cutting Skills (Phase 3)
```python
# Read Phase 2 findings
phase2_files = glob(".test-audit/findings/*.jsonl")
phase2_findings = []
for jsonl_file in phase2_files:
    phase2_findings.extend(read_jsonl(jsonl_file))

# Summarize by severity and category
phase2_summary = summarize_findings(phase2_findings)

# Filter Phase 2 files relevant to this partition
phase2_jsonl_paths = [
    f for f in phase2_files
    if partition_path in f
]

# Use cross-cutting template with additional variables
prompt = cross_cutting_template.format(
    # ... all previous variables ...
    phase2_findings_summary=phase2_summary,
    phase2_jsonl_paths="\n".join(f"- {p}" for p in phase2_jsonl_paths)
)
```

## Nested Parallelism Prompt Addendum

When a subagent needs to spawn child agents due to large partition size, append this section to the prompt:

### Template Addendum

```
## Nested Parallelism

You have {file_count} source files. Per the parallelism plan:
- If < 20 files: analyze directly
- If 20-100 files: split into modules of ~15 files, spawn child agents
- If 100+ files: split further, max depth 3

Current depth: {current_depth}
Max depth: 3

When spawning child agents, provide them with:
1. The subset of source files for their module
2. The corresponding test files
3. The finding schema
4. A partition ID that includes the module name (e.g., "unit-auth-handlers")

Each child agent should write findings to a unique JSONL file:
.test-audit/findings/{skill-prefix}-{partition}-{module}.jsonl

After all child agents complete, consolidate their findings into:
.test-audit/findings/{skill-prefix}-{partition}.jsonl
```

### When to Include

Add this section when:
- `len(source_files) >= 20` (triggers nested parallelism)
- `current_depth < 3` (hasn't reached max depth)

### Additional Variables

| Variable | Source | Description |
|---|---|---|
| {file_count} | len(source_files) | Number of source files in partition |
| {current_depth} | partition["depth"] or 1 | Current nesting level (1 = top-level) |

### Module Splitting Logic

```python
def should_split(file_count, depth):
    if depth >= 3:
        return False
    if file_count < 20:
        return False
    return True

def create_modules(source_files, target_size=15):
    # Group files by directory prefix
    modules = {}
    for src_file in source_files:
        # Extract module from path (e.g., "src/auth/handlers.py" → "auth")
        parts = src_file["path"].split("/")
        module = parts[1] if len(parts) > 1 else "root"
        if module not in modules:
            modules[module] = []
        modules[module].append(src_file)

    # If modules are too large, split further
    final_modules = {}
    for module_name, files in modules.items():
        if len(files) <= target_size:
            final_modules[module_name] = files
        else:
            # Split into chunks
            for i, chunk in enumerate(chunks(files, target_size)):
                final_modules[f"{module_name}-{i+1}"] = chunk

    return final_modules
```

## Output File Naming Convention

Subagents must follow this naming convention for JSONL output files:

### Phase 2 Skills

| Skill | Prefix | Example Output |
|---|---|---|
| unit-review | unit | unit-auth.jsonl |
| integration-review | integ | integ-billing.jsonl |
| functional-review | func | func-api.jsonl |
| performance-review | perf | perf-queries.jsonl |
| smoke-review | smoke | smoke-core.jsonl |

### Phase 3 Skills

| Skill | Prefix | Example Output |
|---|---|---|
| doc-review | doc | doc-auth.jsonl |
| pyramid-check | pyramid | pyramid-auth.jsonl |
| semantic-align | semantic | semantic-auth.jsonl |

### Nested Parallelism Output

When a subagent spawns child agents, each child writes to:
```
.test-audit/findings/{prefix}-{partition}-{module}.jsonl
```

Examples:
- `unit-auth-handlers.jsonl` (child analyzing auth/handlers)
- `unit-auth-middleware.jsonl` (child analyzing auth/middleware)
- `integ-billing-api-1.jsonl` (chunked module)
- `integ-billing-api-2.jsonl` (chunked module)

The parent subagent consolidates child findings into:
```
.test-audit/findings/{prefix}-{partition}.jsonl
```

Example: `unit-auth.jsonl` (consolidated from all auth children)

## Example: Complete Prompt

Here's a complete example of a composed prompt for a unit-review subagent:

```
You are a unit-review subagent analyzing auth.

## Context
- Codebase archetype: api_service
- Languages: python, javascript
- Frameworks: flask, pytest
- Test frameworks: pytest, jest

## Your scope
- Source files:
  - src/auth/handlers.py
  - src/auth/middleware.py
  - src/auth/tokens.py
- Test files:
  - tests/unit/auth/test_handlers.py
  - tests/unit/auth/test_middleware.py
  - tests/unit/auth/test_tokens.py
- Test-source mappings:
  - tests/unit/auth/test_handlers.py → src/auth/handlers.py (inferred, confidence: 0.95)
  - tests/unit/auth/test_middleware.py → src/auth/middleware.py (inferred, confidence: 0.95)
  - tests/unit/auth/test_tokens.py → src/auth/tokens.py (inferred, confidence: 0.95)

## Instructions
[Full contents of skills/analysis/unit-review/SKILL.md]

## Output
Write findings as JSONL following this schema:
[Full contents of references/finding-schema.md]

Write ONLY the JSONL output, one finding per line.
Write findings to: .test-audit/findings/unit-auth.jsonl
```

## Best Practices

### For Orchestrator Implementation

1. **Validate artifacts exist** before composing prompts:
   - Check that all required workspace artifacts are present
   - Verify partition paths exist in codebase-map.json

2. **Handle missing data gracefully**:
   - If no test files for partition: still dispatch subagent with empty list
   - If no frameworks detected: use "none" or empty string
   - If archetype is "unknown": subagent should use generic analysis

3. **Preserve file paths** exactly as they appear in artifacts:
   - Don't normalize paths (keep relative format from test-source-map.json)
   - Don't resolve symlinks unless required

4. **Track subagent state**:
   - Record which subagents were dispatched
   - Monitor completion status
   - Aggregate findings after all complete

### For Subagent Implementation

1. **Parse the provided scope**:
   - Read only the files listed in source_file_list and test_file_list
   - Don't explore beyond the assigned partition

2. **Follow the skill instructions** exactly:
   - Use the provided {skill_md_content} as the ground truth
   - Apply the finding schema strictly

3. **Write valid JSONL output**:
   - One finding per line
   - Each line must be valid JSON
   - No trailing commas, no comments

4. **Handle nested parallelism** if triggered:
   - Check file_count and current_depth
   - Split into modules if needed
   - Spawn child agents with proper partition IDs
   - Consolidate child findings into single output file

5. **Report errors properly**:
   - If unable to analyze: write a finding with severity="error"
   - Include diagnostic info in the message field
   - Don't fail silently
