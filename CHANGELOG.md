# Changelog

## 0.2.0 — 2026-03-26

### Changed
- Unified testing-core and testing-orchestrator plugins into single testing plugin
- Updated all skill references from `testing-core:` and `testing-orchestrator:` to `testing:`
- Consolidated 12 analysis skills + 3 orchestrator skills = 15 total skills
- Merged all shared references into single plugin

### Migration
- `testing-core:*` skills are now `testing:*`
- `testing-orchestrator:*` skills are now `testing:*`

## 0.1.0 — 2026-03-25

### Added (from testing-core)
- Initial plugin with 12 analysis skills
- Shared references: finding-schema, scoring-rubric, severity-effort-matrix

### Added (from testing-orchestrator)
- Audit orchestrator and report generator skills
- Improvement loop with iterative gap closing
- Shared references: subagent prompt templates
