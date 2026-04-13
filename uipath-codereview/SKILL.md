---
name: uipath-codereview
description: "[PREVIEW] UiPath project code review — validate .xaml/.cs workflows against 65+ lint rules, architecture rules, best practices. Auto-fix deterministic violations. For building workflows→uipath-rpa."
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion
user-invocable: true
---

# UiPath Code Review

Validate entire UiPath projects against best practices, workflow analyzer rules, and architecture standards. Report violations grouped by severity and optionally auto-fix deterministic issues.

## When to Use This Skill

- User asks to **review** or **audit** a UiPath project
- User wants to **validate** workflows against best practices
- User asks to **check code quality** or **run lint** on a UiPath project
- User wants to **find and fix** violations in XAML or coded workflows
- User asks about **workflow analyzer rules** or **lint rules**
- User wants a **pre-deployment quality gate** check

## Critical Rules

1. **ALWAYS resolve PROJECT_DIR first.** Find `project.json` to establish the project root. If multiple projects exist, ask the user which one.
2. **ALWAYS detect project type** (XAML, Coded, Hybrid) before choosing analysis tools. XAML → `validate_xaml --lint`. Coded → `uip rpa get-errors`. Hybrid → both.
3. **Run full-project validation.** Do not skip files. Analyze every `.xaml` and `.cs` workflow file in the project.
4. **Report findings grouped by severity:** Critical (Studio crash) > Error (compile/runtime) > Warning (best practice). Include lint number, file path, and fix reference for each finding.
5. **Never auto-fix without user confirmation.** Present the list of auto-fixable violations first. Only run `--fix` after the user approves.
6. **Cap manual fix attempts at 5 per file.** After 5 failed fix iterations on a single file, present remaining errors to the user.
7. **Do not modify files during review unless the user requests fixes.** The default mode is report-only.

## Review Workflow

### Phase 1: Project Discovery

```
1. Find project.json to establish {PROJECT_DIR}
2. Read project.json → extract:
   - Project name, expression language (VB.NET or C#)
   - Dependencies (packages and versions)
   - Entry points, fileInfoCollection
3. Detect project type:
   - Glob **/*.xaml (excluding .local/, .objects/) → XAML files
   - Glob **/*.cs (excluding .local/, .codedworkflows/) → Coded files
   - Both present → Hybrid
4. List all workflow files to review
```

### Phase 2: Static Analysis

Run the appropriate validation tools based on project type:

#### XAML Projects

```bash
# Full lint analysis (65+ rules)
python3 {UIPATH_CORE_SCRIPTS}/validate_xaml "{PROJECT_DIR}" --lint --errors-only --output json 2>&1

# Dependency graph analysis (circular dependency detection)
python3 {UIPATH_CORE_SCRIPTS}/validate_xaml "{PROJECT_DIR}" --lint --graph 2>&1

# Config.xlsx key cross-reference
python3 {UIPATH_CORE_SCRIPTS}/validate_xaml "{PROJECT_DIR}" --lint --config-keys 2>&1
```

> **Note:** `{UIPATH_CORE_SCRIPTS}` is the path to the `uipath-core/scripts/` directory. Locate it via:
> `Glob: **/uipath-core/scripts/validate_xaml` under the plugins directory.

#### Coded Projects

```bash
# Studio validation (compile errors, type mismatches)
uip rpa get-errors --project-dir "{PROJECT_DIR}" --output json --use-studio
```

#### Both (XAML and Coded)

```bash
# Studio-level validation for the entire project
uip rpa get-errors --project-dir "{PROJECT_DIR}" --output json --use-studio
```

### Phase 3: Architecture & Best Practice Review

After static analysis, manually review against these categories. Read [review-checklist.md](references/review-checklist.md) for the full checklist.

| Category | What to Check |
|----------|--------------|
| **Project Structure** | Modular decomposition, file count per folder, naming conventions |
| **Dependencies** | Missing packages, outdated versions, unnecessary dependencies |
| **Security** | Hardcoded credentials, hardcoded URLs, credentials passed as arguments |
| **Error Handling** | TryCatch around UI blocks, RetryScope on network calls, validation after write ops |
| **Naming** | Variable prefixes (`str_`, `int_`, `dt_`), argument directions (`in_`, `out_`, `io_`) |
| **Logging** | Log bookends (START/END) on every workflow |
| **UI Automation** | Object Repository usage, selector strategy, app scope lifecycle |
| **Architecture** | InitAllApplications pattern, persistence in Main.xaml only, credential retrieval at use site |
| **Configuration** | Config.xlsx keys match XAML references, no hardcoded environment-specific values |

### Phase 4: Report

Present findings using this format:

```
## Code Review Report: {ProjectName}

**Project:** {ProjectName}
**Type:** XAML / Coded / Hybrid
**Files Reviewed:** {count}
**Expression Language:** VB.NET / C#

### Summary

| Severity | Count |
|----------|-------|
| Critical (Studio crash) | X |
| Error (compile/runtime) | X |
| Warning (best practice) | X |
| **Total** | **X** |

### Critical Issues

| # | Lint | File | Description | Fix Reference |
|---|------|------|-------------|---------------|
| 1 | L-XX | path/file.xaml | Description | Fix: ... |

### Errors

| # | Lint | File | Description | Fix Reference |
|---|------|------|-------------|---------------|
| 1 | L-XX | path/file.xaml | Description | Fix: ... |

### Warnings

| # | Lint | File | Description | Fix Reference |
|---|------|------|-------------|---------------|
| 1 | L-XX | path/file.xaml | Description | Fix: ... |

### Auto-Fixable Violations

The following {N} violations can be automatically fixed:
| Lint | Count | Description |
|------|-------|-------------|
| 53 | X | InteractionMode on unsupported activities |
| 54 | X | QueueName instead of QueueType |
| 71 | X | Double-escaped quotes in expressions |
| 83 | X | Double-bracketed expressions |
| 87 | X | Wrong xmlns prefix on DataTable/DataRow |

**Run auto-fix?** (y/n) — This will modify files in-place.

### Manual Fix Required

| # | File | Issue | Suggested Fix |
|---|------|-------|---------------|
| 1 | path/file.xaml | Description | Step-by-step fix |

### Recommendations

- Bullet list of architectural improvements
- Dependency update suggestions
- Best practice adoption suggestions
```

### Phase 5: Fix (User-Requested)

When the user requests fixes, proceed in this order:

#### Auto-Fix (Deterministic Lints)

```bash
# Dry run first — show what would change
python3 {UIPATH_CORE_SCRIPTS}/validate_xaml "{PROJECT_DIR}" --fix --dry-run 2>&1

# Apply fixes after user confirms
python3 {UIPATH_CORE_SCRIPTS}/validate_xaml "{PROJECT_DIR}" --fix 2>&1
```

Auto-fixable lint rules: 53, 54, 71, 83, 87, 89, 90, 93, 99.

#### Manual Fix (Guided)

For non-auto-fixable issues, fix one at a time following the validation loop:

```
REPEAT (per file, max 5 attempts):
  1. Read the file to understand context
  2. Apply the fix (Edit tool for coded, scripts for XAML)
  3. Re-validate: uip rpa get-errors --file-path "<FILE>" --project-dir "<PROJECT_DIR>" --output json --use-studio
  4. IF 0 errors → next file
  5. IF error persists → try alternate fix
  6. After 5 attempts → report to user, move to next file
```

**Fix priority order:**
1. Critical (Studio crash) — fix these first, they block everything
2. Package errors — missing dependencies prevent other validation
3. Structure errors — namespace, type declaration issues
4. Type errors — argument mismatches, wrong enum values
5. Activity property errors — missing required properties, conflicting properties
6. Best practice warnings — naming, logging, architecture

## Reference Navigation

| Topic | File |
|-------|------|
| Full review checklist | [review-checklist.md](references/review-checklist.md) |
| Lint rules quick reference | [lint-rules-quick-ref.md](references/lint-rules-quick-ref.md) |
| Architecture rules reference | [architecture-rules.md](references/architecture-rules.md) |

## Anti-Patterns

1. **Do NOT auto-fix without showing the user what will change.** Always dry-run first.
2. **Do NOT skip XAML lint analysis** for XAML projects and only rely on `uip rpa get-errors`. The lint tool catches best-practice and architecture violations that Studio validation misses.
3. **Do NOT bundle multiple manual fixes** in one iteration. Fix one thing, re-validate, verify.
4. **Do NOT review only the entry-point file.** Review ALL workflow files in the project.
5. **Do NOT ignore warnings.** Best-practice violations cause production issues even if they compile.
6. **Do NOT modify XAML files with Edit/Write tools.** Use `validate_xaml --fix` for auto-fixable issues, or `modify_framework.py` / `generate_workflow.py` for manual fixes.
