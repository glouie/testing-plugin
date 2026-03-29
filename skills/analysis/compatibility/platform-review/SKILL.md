---
name: platform-review
description: "Use when reviewing OS platform compatibility test coverage — checks platform conditionals, path handling, shell commands, signal handling, filesystem assumptions, native dependencies, and line endings for cross-platform test gaps"
allowed-tools: Read, Grep, Glob, Bash
---

# Platform Compatibility Review

This skill analyzes platform compatibility test coverage for a given partition of the codebase. It examines source files to identify platform-sensitive code patterns, then verifies whether tests cover the different platform variants (Windows, macOS, Linux). The output is a JSONL file containing findings with severity, effort estimates, and actionable recommendations for improving cross-platform test coverage.

## Prerequisites

| Tool | Purpose | Verify |
|------|---------|--------|
| Read | Read codebase-map.json, test-source-map.json, source files, and test files | Built-in tool |
| Grep | Search for platform signals, conditionals, and test coverage patterns | Built-in tool |
| Glob | Find infrastructure files and source files by pattern | Built-in tool |
| Bash | Execute platform detection commands and CI matrix checks | \`which bash\` |

## Workflow Overview

\`\`\`
┌─────────────────────────────────────────────────────────────────────────────┐
│                   Platform Compatibility Review Process                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Read codebase-map.json        │
                     │  Read test-source-map.json     │
                     │  Extract assigned partition    │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Detect platform context:      │
                     │  - CI OS matrix config?        │
                     │  - Platform conditionals?      │
                     │  - Count platform signals      │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Early exit if zero signals    │
                     │  (produce informational        │
                     │   finding and complete)        │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  For each source file in       │
                     │  partition: grep for platform  │
                     │  signals from platform-        │
                     │  signals.md reference          │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  For each signal found:        │
                     │  check test file for platform  │
                     │  variant coverage              │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Generate findings with        │
                     │  dimension: platform_          │
                     │  compatibility                 │
                     └────────────────────────────────┘
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │  Write findings to             │
                     │  .test-audit/findings/         │
                     │  platform-{partition}.jsonl    │
                     └────────────────────────────────┘
\`\`\`

## When to Activate

- User requests platform compatibility test review or cross-platform test coverage analysis
- Need to identify gaps in platform-variant test coverage
- Looking for untested platform conditionals or path handling code
- Investigating whether tests cover Windows, macOS, and Linux behaviors
- Checking if shell commands and native dependencies have cross-platform tests
- Part of a comprehensive test audit after test-source-map has been generated
- Evaluating cross-platform readiness before multi-OS release
- Project has CI matrix with multiple OS targets or contains platform-conditional code

## Instructions

### 1. Read Context Files

Read the codebase map and test-source mapping to understand the project structure:

\`\`\`bash
cat .test-audit/codebase-map.json
cat .test-audit/test-source-map.json
\`\`\`

Extract your assigned partition from the mappings. Each partition entry includes:
- Source files with their test file associations
- Languages and frameworks detected
- Test framework identification
- Functions and modules already mapped

### 2. Detect Platform Context

Before analyzing individual files, perform a project-level platform signal scan to determine if platform compatibility is relevant:

#### Check CI Configuration for OS Matrix

\`\`\`bash
# GitHub Actions
grep -rn -E "(matrix:.*os|runs-on:.*\[)" .github/workflows/*.yml 2>/dev/null

# GitLab CI
grep -rn -E "(parallel:.*matrix|\.windows|\.macos|\.linux)" .gitlab-ci.yml 2>/dev/null

# CircleCI
grep -rn -E "(macos:|windows:|machine:|docker:)" .circleci/config.yml 2>/dev/null
\`\`\`

#### Count Platform Conditionals

\`\`\`bash
# Quick count of platform-conditional code patterns
grep -rn -c -E "(sys\.platform|os\.name|platform\.system|process\.platform|runtime\.GOOS|#ifdef _(WIN32|__APPLE__|__linux__)|Environment\.OSVersion|RuntimeInformation\.IsOSPlatform|RUBY_PLATFORM|cfg\(target_os)" \
  --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.c" --include="*.cpp" --include="*.h" --include="*.cs" --include="*.rb" --include="*.rs" . 2>/dev/null | \
  awk -F: '\$2 > 0' | wc -l
\`\`\`

#### Early Exit Decision

If ALL of the following are true, produce a single informational finding and exit:
- No CI OS matrix detected
- Fewer than 3 platform-conditional code occurrences
- Codebase archetype is NOT library/SDK or CLI tool (check codebase-map.json)

**Informational finding when no platform signals:**

\`\`\`json
{
  "id": "plat-{partition}-info",
  "skill": "platform-review",
  "partition": "{partition}",
  "language": "n/a",
  "dimension": "platform_compatibility",
  "severity": "low",
  "effort": "quick",
  "category": "gap",
  "file": null,
  "test_file": null,
  "line_range": null,
  "title": "No platform compatibility concerns detected",
  "description": "Project shows no evidence of platform-sensitive code. No CI OS matrix found, no platform conditionals detected in source code, and archetype does not require cross-platform testing.",
  "recommendation": "No action needed unless planning to support multiple operating systems in the future.",
  "evidence": "CI config scan found no OS matrix. Platform conditional grep returned 0 occurrences. Codebase-map.json shows archetype: {archetype}.",
  "related_findings": [],
  "metadata": {
    "platforms_affected": [],
    "signal_type": "none",
    "test_framework": "n/a"
  }
}
\`\`\`

### 3. Analyze Each Source File for Platform Signals

For each source file in your partition, scan for platform-sensitive patterns using the reference guide.

#### Platform Signal Types to Detect

Refer to \`references/platform-signals.md\` for comprehensive grep patterns. Key signal types:

**Platform Conditionals:**
\`\`\`bash
grep -n -E "(sys\.platform|os\.name|platform\.system|process\.platform|runtime\.GOOS|#ifdef _(WIN32|__APPLE__|__linux__)|Environment\.OSVersion|RuntimeInformation\.IsOSPlatform|RUBY_PLATFORM|cfg\(target_os)" source_file
\`\`\`

**Path Handling:**
\`\`\`bash
# Hardcoded platform-specific paths
grep -n -E '("/tmp/|"C:\\\\|"C:/|\\\\tmp\\\\|/var/tmp)' source_file

# Manual path concatenation (risky)
grep -n -E '(\+\s*["\x27]/|/\s*\+\s*["\x27])' source_file
\`\`\`

**Shell Commands:**
\`\`\`bash
# Unix-only shell commands
grep -n -E "(subprocess\.(run|call|Popen)|child_process\.(exec|spawn)|exec\.Command|system\()[[:space:]]*\(?\[?[\"'](bash|sh|grep|sed|awk|chmod|chown)" source_file
\`\`\`

**Signal Handling:**
\`\`\`bash
# Platform-specific signals
grep -n -E "(signal\.SIG(KILL|HUP|USR1|USR2)|os\.kill\(|process\.kill\(|syscall\.(Kill|Signal))" source_file
\`\`\`

**Native Dependencies:**
\`\`\`bash
# Platform-dependent native code
grep -n -E "(ctypes\.(cdll|CDLL)|from cffi|require\('ffi|// #cgo|System\.loadLibrary|[\"']\S+\.(so|dll|dylib)[\"'])" source_file
\`\`\`

**Line Endings:**
\`\`\`bash
# Hardcoded line ending assumptions
grep -n -E "(\\\\r\\\\n|\.replace\([\"']\\\\n[\"']|\.split\([\"']\\\\n[\"'])" source_file
\`\`\`

Record all matches with file path, line numbers, and matched pattern.

### 4. Check Test Coverage for Platform Variants

For each platform signal found in source code, analyze the corresponding test file to verify platform-variant coverage:

#### Look for Platform Mocking in Tests

\`\`\`bash
# Python: monkeypatch, pytest.mark.skipif
grep -n -E "(monkeypatch.*sys\.platform|monkeypatch.*os\.name|@pytest\.mark\.skipif.*sys\.platform|@pytest\.mark\.parametrize.*platform)" test_file

# JavaScript: mock platform
grep -n -E "(jest\.mock.*process\.platform|process\.platform.*=|mockPlatform)" test_file

# Go: build tags for platform-specific tests
grep -n -E "// \+build (windows|linux|darwin)" test_file
\`\`\`

#### Look for Platform Parameterization

\`\`\`bash
# Parametrized tests that test multiple platforms
grep -n -E "(parametrize.*\[.*win32.*linux.*darwin|parametrize.*platform.*\[)" test_file
\`\`\`

#### Look for Platform-Specific Test Files

\`\`\`bash
# Separate test files per platform
ls test_file_windows.* test_file_linux.* test_file_darwin.* 2>/dev/null
\`\`\`

#### Determine Coverage Gap

Compare platforms affected by the signal vs. platforms tested:

- **Critical gap**: Platform conditional code with zero tests for any branch
- **High gap**: Code path tested on one OS only, no tests for other platforms
- **Medium gap**: Multiple platforms tested but not all (e.g., Windows and Linux tested, macOS not)
- **Weakness**: All platforms tested but not with realistic environment simulation

### 5. Generate Findings

For each platform compatibility gap or weakness, create a finding object:

\`\`\`json
{
  "id": "plat-{partition}-{sequence}",
  "skill": "platform-review",
  "partition": "{partition}",
  "language": "{language}",
  "dimension": "platform_compatibility",
  "severity": "critical|high|medium|low",
  "effort": "quick|moderate|significant",
  "category": "gap|weakness",
  "file": "path/to/source.py",
  "test_file": "path/to/test.py or null",
  "line_range": [start, end],
  "title": "One-line summary of platform compatibility gap",
  "description": "Detailed explanation of the platform-sensitive code and missing test coverage across platforms",
  "recommendation": "Specific actionable steps to add platform-variant test coverage",
  "evidence": "Grep patterns matched, platforms detected, test analysis results",
  "related_findings": [],
  "metadata": {
    "platforms_affected": ["windows", "macos", "linux"],
    "signal_type": "platform_conditional|path_handling|shell_command|signal_handling|filesystem|native_dep|line_ending|networking",
    "test_framework": "pytest"
  }
}
\`\`\`

**Severity Guidelines:**

- **critical**: Platform conditional with no test for any branch; code explicitly checks platform but behavior diverges with zero test coverage
- **high**: Platform-specific code path tested on one OS only; native dependency with no cross-platform fallback; shell command hardcoded to Unix-only command
- **medium**: Shell command without cross-platform alternative; filesystem case-sensitivity assumption; path handling with manual string concat
- **low**: Line ending issues; minor portability concerns (temp dir location); Windows-safe code but not explicitly tested on Windows

**Effort Guidelines:**

- **quick** (< 1 hour): Add monkeypatch test for one platform variant; add parametrize decorator with platform values; mock one shell command
- **moderate** (1 hour - 1 day): Write tests for 2-3 platform variants; refactor path handling to use os.path.join and test; add platform-specific test file
- **significant** (> 1 day): Write comprehensive platform test suite; refactor platform conditionals with proper abstraction; set up CI matrix testing

**Category:**

- **gap**: Missing tests entirely (no platform variant coverage)
- **weakness**: Tests exist but are inadequate (only one platform tested, or mocking is unrealistic)

### 6. Write Output

Write all findings to a JSONL file (one JSON object per line):

\`\`\`bash
cat > .test-audit/findings/platform-{partition}.jsonl << 'EOF'
{"id":"plat-auth-001","skill":"platform-review","partition":"auth",...}
{"id":"plat-auth-002","skill":"platform-review","partition":"auth",...}
{"id":"plat-auth-003","skill":"platform-review","partition":"auth",...}
EOF
\`\`\`

Each line must be valid JSON. Do not add commas between lines or wrap in array brackets.

## Examples

### Example 1: Python Platform Conditional Gap

**Source file:** \`utils/paths.py\`

\`\`\`python
import sys
import os

def get_config_dir():
    """Return platform-appropriate config directory."""
    if sys.platform == 'win32':
        return os.path.join(os.environ['APPDATA'], 'myapp')
    elif sys.platform == 'darwin':
        return os.path.expanduser('~/Library/Application Support/myapp')
    else:
        return os.path.expanduser('~/.config/myapp')
\`\`\`

**Test file:** \`tests/test_paths.py\`

\`\`\`python
def test_get_config_dir():
    result = get_config_dir()
    assert result is not None
    assert 'myapp' in result
\`\`\`

**Analysis:**
- Function has 3 platform-specific branches (Windows, macOS, Linux)
- Test only validates current platform (wherever test runs)
- No monkeypatching of sys.platform to test all branches
- Each platform branch uses different environment assumptions

**Finding:**
\`\`\`json
{
  "id": "plat-utils-001",
  "skill": "platform-review",
  "partition": "utils",
  "language": "python",
  "dimension": "platform_compatibility",
  "severity": "critical",
  "effort": "moderate",
  "category": "gap",
  "file": "utils/paths.py",
  "test_file": "tests/test_paths.py",
  "line_range": [4, 11],
  "title": "get_config_dir() platform branches not tested across Windows, macOS, Linux",
  "description": "Function has explicit platform conditionals for Windows (sys.platform == 'win32'), macOS (sys.platform == 'darwin'), and Linux (else clause), but test only validates the current platform where tests run. Each branch uses different path logic and environment variables (APPDATA vs Library vs .config), making cross-platform testing critical.",
  "recommendation": "Use pytest.mark.parametrize to test all platform branches. Monkeypatch sys.platform and os.environ to simulate each OS. Add test cases: test_get_config_dir_windows (monkeypatch sys.platform='win32', set APPDATA), test_get_config_dir_macos (monkeypatch sys.platform='darwin'), test_get_config_dir_linux (monkeypatch sys.platform='linux').",
  "evidence": "Grep found 'sys.platform ==' at lines 5 and 7. Test file has one test case test_get_config_dir() with no monkeypatch or parametrize. No platform-specific assertions found.",
  "related_findings": [],
  "metadata": {
    "platforms_affected": ["windows", "macos", "linux"],
    "signal_type": "platform_conditional",
    "test_framework": "pytest"
  }
}
\`\`\`

### Example 2: Node.js Shell Command Gap

**Source file:** \`src/deploy/runner.js\`

\`\`\`javascript
const { exec } = require('child_process');

async function deployApp(targetDir) {
  return new Promise((resolve, reject) => {
    exec(\`chmod +x \${targetDir}/scripts/*.sh && bash \${targetDir}/scripts/deploy.sh\`,
      (error, stdout, stderr) => {
        if (error) reject(error);
        else resolve(stdout);
      }
    );
  });
}
\`\`\`

**Test file:** \`src/deploy/runner.test.js\`

\`\`\`javascript
describe('deployApp', () => {
  it('executes deployment scripts', async () => {
    jest.spyOn(require('child_process'), 'exec').mockImplementation((cmd, callback) => {
      callback(null, 'success', '');
    });

    const result = await deployApp('/tmp/app');
    expect(result).toBe('success');
  });
});
\`\`\`

**Analysis:**
- Hardcoded Unix shell commands: \`chmod\`, \`bash\`, \`.sh\` scripts
- Will fail on Windows (no bash, no chmod)
- Test mocks exec but doesn't catch cross-platform issue
- No conditional logic for Windows support

**Finding:**
\`\`\`json
{
  "id": "plat-deploy-001",
  "skill": "platform-review",
  "partition": "deploy",
  "language": "javascript",
  "dimension": "platform_compatibility",
  "severity": "high",
  "effort": "moderate",
  "category": "gap",
  "file": "src/deploy/runner.js",
  "test_file": "src/deploy/runner.test.js",
  "line_range": [5, 6],
  "title": "deployApp() uses Unix-only commands without Windows support or test coverage",
  "description": "Function executes hardcoded Unix shell commands (chmod +x, bash) that will fail on Windows. Test mocks child_process.exec but never validates platform compatibility. If project targets Windows, this is a runtime failure waiting to happen.",
  "recommendation": "Add platform detection: if (process.platform === 'win32') use PowerShell or cmd.exe alternative, else use bash. Test both branches: (1) Monkeypatch process.platform='win32' and verify PowerShell command generated, (2) Monkeypatch process.platform='linux' and verify bash command generated. Consider using cross-platform library like execa or shelljs.",
  "evidence": "Grep found 'bash' and 'chmod' at line 5 - Unix-only commands. Test file mocks exec but has no process.platform checks. No conditional logic found in source for Windows.",
  "related_findings": [],
  "metadata": {
    "platforms_affected": ["windows"],
    "signal_type": "shell_command",
    "test_framework": "jest"
  }
}
\`\`\`

### Example 3: Go Path Handling Weakness

**Source file:** \`pkg/storage/file.go\`

\`\`\`go
package storage

import (
	"os"
	"path/filepath"
)

func SaveConfig(name string, data []byte) error {
	// Mix of filepath.Join (good) and hardcoded separator (bad)
	baseDir := filepath.Join(os.Getenv("HOME"), ".config")
	configFile := baseDir + "/" + name + ".json"
	return os.WriteFile(configFile, data, 0644)
}
\`\`\`

**Test file:** \`pkg/storage/file_test.go\`

\`\`\`go
func TestSaveConfig(t *testing.T) {
	t.Setenv("HOME", "/tmp/test")
	err := SaveConfig("app", []byte("{}"))
	if err != nil {
		t.Fatalf("SaveConfig failed: %v", err)
	}

	// Verify file exists
	if _, err := os.Stat("/tmp/test/.config/app.json"); os.IsNotExist(err) {
		t.Fatal("Config file not created")
	}
}
\`\`\`

**Analysis:**
- Uses filepath.Join correctly for base directory
- But then uses hardcoded "/" for final path construction
- Test only runs on Unix (hardcoded /tmp/test path)
- Will break on Windows where "/" should be "\\"

**Finding:**
\`\`\`json
{
  "id": "plat-storage-001",
  "skill": "platform-review",
  "partition": "storage",
  "language": "go",
  "dimension": "platform_compatibility",
  "severity": "medium",
  "effort": "quick",
  "category": "weakness",
  "file": "pkg/storage/file.go",
  "test_file": "pkg/storage/file_test.go",
  "line_range": [10, 11],
  "title": "SaveConfig() mixes filepath.Join with hardcoded path separator",
  "description": "Function correctly uses filepath.Join for base directory but then concatenates path with hardcoded '/' separator (line 11: baseDir + \"/\" + name). This will fail on Windows where backslash is the path separator. Test also uses hardcoded Unix path '/tmp/test', never validating Windows behavior.",
  "recommendation": "Replace manual concatenation with filepath.Join(baseDir, name + \".json\"). Update test to use t.TempDir() instead of hardcoded /tmp/test, and add Windows-specific test case or use CI matrix. Consider adding build tag tests (file_windows_test.go, file_linux_test.go) to validate path handling on each platform.",
  "evidence": "Grep found manual path concatenation with '+' and '\"/\"' at line 11. Test file uses hardcoded '/tmp/test' at line 2, no Windows path testing. filepath.Join used correctly at line 10 but not at line 11.",
  "related_findings": [],
  "metadata": {
    "platforms_affected": ["windows"],
    "signal_type": "path_handling",
    "test_framework": "testing"
  }
}
\`\`\`

## Troubleshooting

### Single-Platform Projects

**Problem:** Project only targets Linux, flagging Windows/macOS gaps as false positives.

**Solution:**
- Check codebase-map.json for declared platforms
- If documentation/README explicitly states "Linux only", lower severity to "low" or skip
- If CI matrix only has Linux, document assumption but still report gaps as "informational"
- Consider: even Linux-only projects may need cross-platform testing for contributors

### Generated Code

**Problem:** Auto-generated protobuf, GraphQL, or vendor code flagged for platform issues.

**Solution:**
- Identify generated files by path patterns: \`*_pb.go\`, \`*.generated.ts\`, \`vendor/\`, \`node_modules/\`
- Skip generated files from analysis
- Note in findings summary that generated code was excluded

### Test Infrastructure vs Application Code

**Problem:** Test helper utilities have platform-specific code but aren't tested themselves.

**Solution:**
- Test utilities that run as part of CI (fixtures, helpers) should be tested if they contain platform logic
- One-off scripts or developer tools can have lower severity for platform gaps
- If test utility breaks on Windows, all tests fail — treat as high severity

### Platform-Specific Test Files Not Found

**Problem:** Tests split across files like \`test_windows.py\`, \`test_posix.py\` but grep doesn't detect them.

**Solution:**
- Look for test file naming patterns: \`*_windows.*\`, \`*_posix.*\`, \`*_linux.*\`, \`*_darwin.*\`
- Check for build tags in Go tests: \`// +build windows\`
- Search for test skip decorators: \`@pytest.mark.skipif(sys.platform != 'win32')\`
- If found, adjust coverage gap severity — partial coverage is better than none

### Cross-Platform Library Not Recognized

**Problem:** Code uses pathlib, os.path, or cross-platform library correctly but flagged as gap.

**Solution:**
- Recognize safe patterns: \`pathlib.Path\`, \`os.path.join\`, \`path.resolve\` in Node.js
- If using safe library AND tests cover edge cases (empty paths, relative paths), no finding needed
- Only flag if manual string concatenation found or edge cases untested
- Update evidence field: "Uses pathlib correctly but tests don't validate Windows paths"

### Docker/Container-Only Project

**Problem:** Project always runs in Linux containers, platform conditionals for development only.

**Solution:**
- If Dockerfile present and no multi-OS CI matrix, assume Linux target
- Platform conditionals for local development (macOS/Windows dev machines) are still worth testing
- Lower severity: local dev code issues are "medium", production container code is "high"
- Recommendation: note that tests should cover both container (Linux) and local dev (macOS/Windows)
