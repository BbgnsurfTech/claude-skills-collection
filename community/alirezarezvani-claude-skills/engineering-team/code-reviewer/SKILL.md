---
name: code-reviewer
description: "Comprehensive code review skill for TypeScript, JavaScript, Python, Swift, Kotlin, Go. Includes automated code analysis, best practice checking, security scanning, and review checklist generation. Use when reviewing pull requests, providing code feedback, identifying issues, auditing code quality, or enforcing code quality standards."
---

# Code Reviewer

Perform thorough code reviews across TypeScript, JavaScript, Python, Swift, Kotlin, and Go. This skill provides a structured workflow for analyzing diffs, checking code quality, and generating actionable review feedback with severity-rated findings.

## Code Review Workflow

Follow these steps for every code review:

### Step 1: Analyze the Diff

Use the PR Analyzer to scan the changeset for issues across four categories:

```bash
python scripts/pr_analyzer.py --diff path/to/diff.patch
```

**What it checks:**
- **Security**: SQL injection, XSS, hardcoded secrets, insecure deserialization, missing input validation
- **Performance**: N+1 queries, unbounded loops, missing pagination, unnecessary re-renders, blocking I/O on main thread
- **Correctness**: Off-by-one errors, null/undefined access, race conditions, unhandled promise rejections, incorrect type narrowing
- **Style**: Naming conventions per language, dead code, overly complex functions (cyclomatic complexity > 10), missing error handling

**Sample output:**
```
PR Analysis Report
==================
Files changed: 12
Lines added: 347 | Lines removed: 89

Findings (7):
  [CRITICAL] src/api/users.py:42 — SQL injection via string interpolation
    query = f"SELECT * FROM users WHERE name = '{user_input}'"
    → Use parameterized query: cursor.execute("SELECT * FROM users WHERE name = %s", (user_input,))

  [WARNING] src/hooks/useData.ts:18 — Missing dependency in useEffect
    useEffect(() => { fetchData(id) }, [])
    → Add 'id' to dependency array: [id]

  [INFO] src/utils/helpers.go:55 — Exported function missing doc comment
    → Add: // FormatDate formats a time.Time value as YYYY-MM-DD
```

### Step 2: Run Quality Checks

Use the Code Quality Checker to evaluate the changed files against language-specific quality criteria:

```bash
python scripts/code_quality_checker.py path/to/changed/files --verbose
```

**Metrics checked per language:**

| Language | Key Checks |
|----------|-----------|
| Python | Type hints present, docstrings on public functions, no bare `except:`, no mutable default args |
| TypeScript/JS | Strict null checks, no `any` types, proper error boundaries, async/await error handling |
| Go | Error return values checked, context propagation, goroutine leak prevention |
| Swift | Optional unwrapping safety, memory management (weak/unowned), Sendable conformance |
| Kotlin | Null safety usage, coroutine scope management, sealed class exhaustiveness |

**Sample output:**
```
Quality Report: src/services/payment.ts
========================================
Score: 72/100

Issues:
  - 3 functions missing return type annotations
  - 2 catch blocks swallowing errors (empty catch {})
  - 1 function with cyclomatic complexity 14 (threshold: 10)
  - Promise chain at line 88 missing .catch() handler

Passed:
  ✓ No 'any' types found
  ✓ All exports have JSDoc comments
  ✓ Consistent naming conventions
```

### Step 3: Generate the Review Report

Compile all findings into a structured review report:

```bash
python scripts/review_report_generator.py --input analysis_output.json --format markdown
```

**Generated report contains:**
- Executive summary with overall risk assessment (pass / pass with comments / request changes)
- Findings grouped by severity: Critical (must fix), Warning (should fix), Info (consider fixing)
- Each finding includes: file location, code snippet, explanation of the issue, concrete fix suggestion
- Summary statistics: total findings by category, quality score trend if prior reviews exist

## Concrete Review Examples

### Example: SQL Injection (Python) — CRITICAL

**Code under review:**
```python
def get_user(request):
    username = request.GET.get("username")
    query = f"SELECT * FROM users WHERE username = '{username}'"
    cursor.execute(query)
```

**Finding:** Direct string interpolation of user input into SQL query enables SQL injection. An attacker could pass `' OR '1'='1` to dump the entire table.

**Fix:**
```python
def get_user(request):
    username = request.GET.get("username")
    cursor.execute("SELECT * FROM users WHERE username = %s", (username,))
```

### Example: Race Condition (TypeScript) — CRITICAL

**Code under review:**
```typescript
let cache: Map<string, Data> = new Map();

async function getData(key: string): Promise<Data> {
  if (!cache.has(key)) {
    const data = await fetchFromAPI(key);
    cache.set(key, data);
  }
  return cache.get(key)!;
}
```

**Finding:** TOCTOU race condition — two concurrent calls with the same key both see `cache.has(key)` as false and duplicate the fetch. The non-null assertion `!` can also fail if the cache is cleared between `set` and `get`.

**Fix:**
```typescript
const pending = new Map<string, Promise<Data>>();

async function getData(key: string): Promise<Data> {
  if (!pending.has(key)) {
    pending.set(key, fetchFromAPI(key));
  }
  return pending.get(key)!;
}
```

### Example: Missing Error Handling (Go) — WARNING

**Code under review:**
```go
func processFile(path string) {
    file, _ := os.Open(path)
    defer file.Close()
    scanner := bufio.NewScanner(file)
    // ...
}
```

**Finding:** Ignored error return from `os.Open`. If the file does not exist, `file` is nil and `file.Close()` panics.

**Fix:**
```go
func processFile(path string) error {
    file, err := os.Open(path)
    if err != nil {
        return fmt.Errorf("opening %s: %w", path, err)
    }
    defer file.Close()
    scanner := bufio.NewScanner(file)
    // ...
    return nil
}
```

## Reference Documentation

### Code Review Checklist

Detailed per-language review checklist in `references/code_review_checklist.md`:
- Security checks (auth, injection, secrets, CSRF) organized by language
- Performance patterns to verify (caching, query optimization, lazy loading)
- Testing requirements (unit, integration, edge cases to cover)
- Accessibility and internationalization checks for frontend code

### Coding Standards

Language-specific coding standards in `references/coding_standards.md`:
- Naming conventions per language (camelCase for JS/TS, snake_case for Python, PascalCase for Go exports)
- File organization and module structure rules
- Error handling patterns required per language
- Documentation requirements (JSDoc, docstrings, godoc)

### Common Antipatterns

Catalog of antipatterns with detection heuristics in `references/common_antipatterns.md`:
- God objects and functions exceeding single-responsibility
- Premature abstraction and over-engineering patterns
- Common concurrency bugs per language (deadlocks, data races, leaked goroutines)
- Dependency antipatterns (circular imports, version pinning issues)

## Resources

- Review Checklist: `references/code_review_checklist.md`
- Coding Standards: `references/coding_standards.md`
- Antipatterns Catalog: `references/common_antipatterns.md`
- Automation Scripts: `scripts/` directory
