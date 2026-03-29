# Platform Signal Patterns

Grep patterns for detecting platform-sensitive code. Organized by signal type.

## Platform Conditionals

| Language | Pattern | Example |
|---|---|---|
| Python | `sys\.platform` | `if sys.platform == 'win32':` |
| Python | `os\.name` | `if os.name == 'nt':` |
| Python | `platform\.system` | `platform.system() == 'Windows'` |
| JavaScript | `process\.platform` | `if (process.platform === 'win32')` |
| Go | `runtime\.GOOS` | `if runtime.GOOS == "windows"` |
| C/C++ | `#ifdef _WIN32` | `#ifdef _WIN32` |
| C/C++ | `#ifdef __APPLE__` | `#ifdef __APPLE__` |
| C/C++ | `#ifdef __linux__` | `#ifdef __linux__` |
| C# | `Environment\.OSVersion` | `Environment.OSVersion.Platform` |
| C# | `RuntimeInformation\.IsOSPlatform` | `RuntimeInformation.IsOSPlatform(OSPlatform.Windows)` |
| Ruby | `RUBY_PLATFORM` | `if RUBY_PLATFORM =~ /win32/` |
| Rust | `cfg\(target_os` | `#[cfg(target_os = "windows")]` |

**Grep command:**
```bash
grep -rn -E "(sys\.platform|os\.name|platform\.system|process\.platform|runtime\.GOOS|#ifdef _(WIN32|_APPLE__|_linux__)|Environment\.OSVersion|RuntimeInformation\.IsOSPlatform|RUBY_PLATFORM|cfg\(target_os)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.c" --include="*.cpp" --include="*.h" --include="*.cs" --include="*.rb" --include="*.rs"
```

## Path Handling

| Language | Pattern | Risk |
|---|---|---|
| Python | `os\.path\.join` | Safe — but verify callers don't also use string concat |
| Python | `os\.sep` | Awareness of separator — usually safe |
| Any | Hardcoded `"/tmp/"` | Assumes Unix temp location |
| Any | Hardcoded `"C:\\"` or `"C:/"` | Assumes Windows |
| Node.js | `path\.resolve` vs `path\.join` | Check for manual `/` concat |
| Go | `filepath\.Join` vs string concat with `/` | Manual `/` is platform-unsafe |

**Grep command:**
```bash
grep -rn -E '("/tmp/|"C:\\\\|"C:/|\\\\tmp\\\\|/var/tmp)' --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.java" --include="*.cs"
```

## Shell Commands

| Language | Pattern | Risk |
|---|---|---|
| Python | `subprocess\.(run\|call\|Popen)\(.*["'](bash\|sh\|grep\|sed\|awk\|chmod\|chown)` | Unix-only shell commands |
| JavaScript | `child_process\.(exec\|spawn)\(.*["'](bash\|sh)` | Unix-only shell |
| Go | `exec\.Command\(["'](bash\|sh)` | Unix-only shell |
| Ruby | `system\(["'](bash\|sh)` | Unix-only shell |

**Grep command:**
```bash
grep -rn -E "(subprocess\.(run|call|Popen)|child_process\.(exec|spawn)|exec\.Command|system\()[[:space:]]*\(?\[?[\"'](bash|sh|grep|sed|awk|chmod|chown)" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.rb"
```

## Signal Handling

| Language | Pattern | Risk |
|---|---|---|
| Python | `signal\.SIG(KILL\|HUP\|USR1\|USR2)` | Not available on Windows |
| Python | `os\.kill\(` | Behavior differs on Windows |
| JavaScript | `process\.kill\(` | Signal names differ cross-platform |
| Go | `syscall\.(Kill\|Signal)` | Platform-specific signals |

**Grep command:**
```bash
grep -rn -E "(signal\.SIG(KILL|HUP|USR1|USR2)|os\.kill\(|process\.kill\(|syscall\.(Kill|Signal))" --include="*.py" --include="*.js" --include="*.ts" --include="*.go"
```

## Native Dependencies

| Language | Pattern | Risk |
|---|---|---|
| Python | `ctypes\.(cdll\|CDLL)` | Platform-specific shared libraries |
| Python | `cffi` | C FFI — platform-dependent |
| Ruby | `ffi` | C FFI — platform-dependent |
| Node.js | `\.node` native addon | Compiled per-platform |
| Go | `// #cgo` | C interop — platform-dependent |
| Java | `System\.loadLibrary` | JNI — platform-dependent |
| Any | `\.(so\|dll\|dylib)` in source | Hardcoded library extension |

**Grep command:**
```bash
grep -rn -E "(ctypes\.(cdll|CDLL)|from cffi|require\('ffi|// #cgo|System\.loadLibrary|[\"']\S+\.(so|dll|dylib)[\"'])" --include="*.py" --include="*.js" --include="*.ts" --include="*.go" --include="*.java" --include="*.rb"
```

## Line Endings

| Pattern | Risk |
|---|---|
| `open\(.*["']r["']\)` without `newline=` | Text mode may mangle `\r\n` on Windows |
| Hardcoded `\r\n` or `\n` in string operations | Assumes specific line ending |

**Grep command:**
```bash
grep -rn -E "(\\\\r\\\\n|\.replace\([\"']\\\\n[\"']|\.split\([\"']\\\\n[\"'])" --include="*.py" --include="*.js" --include="*.ts"
```

## CI Matrix Detection

Check for multi-OS CI configuration:

```bash
# GitHub Actions
grep -rn -E "(matrix:.*os|runs-on:.*\[)" .github/workflows/*.yml 2>/dev/null
# GitLab CI
grep -rn -E "(parallel:.*matrix|\.windows|\.macos|\.linux)" .gitlab-ci.yml 2>/dev/null
```

## Test Coverage Patterns

When checking if platform variants are tested, look for:

```bash
# Monkeypatched platform in tests
grep -rn -E "(monkeypatch.*sys\.platform|mock.*platform|@pytest\.mark\.skipif.*sys\.platform|platform_skip|skipUnless.*platform)" --include="*test*"
# Parametrized platform tests
grep -rn -E "(parametrize.*platform|parametrize.*os|platform.*fixture)" --include="*test*"
```
