# UiPath Code Review Skill

A Claude Code skill for reviewing UiPath projects against best practices, workflow analyzer rules, and architecture standards.

## What it does

- Validates `.xaml` and `.cs` workflows against **65+ lint rules**
- Detects architecture violations, security issues, and naming inconsistencies
- Analyzes dependency graphs for orphaned workflows and circular dependencies
- Cross-references Config.xlsx keys with XAML usage
- Auto-fixes deterministic violations (hallucinated properties, wrong xmlns prefixes, etc.)
- Generates structured reports grouped by severity

## Usage

Install as a Claude Code skill, then run:

```
/uipath-codereview
```

Point it at any UiPath project directory containing a `project.json`.

## What it checks

| Category | Examples |
|----------|---------|
| **Compile errors** | Undeclared variables, type mismatches, missing arguments |
| **Hallucinated properties** | `ClickBeforeTyping` instead of `ClickBeforeMode`, `EmptyField` instead of `EmptyFieldMode` |
| **Security** | Hardcoded credentials, passwords in plain text, credential passing anti-patterns |
| **Error handling** | Missing TryCatch around UI blocks, API calls without RetryScope |
| **Naming conventions** | Variable prefixes (`str_`, `int_`, `bool_`), argument directions (`in_`, `out_`, `io_`) |
| **Logging** | Missing log bookends (START/END) |
| **Architecture** | Orphaned workflows, circular dependencies, Object Repository usage |
| **Configuration** | Dead Config.xlsx keys, hardcoded URLs |

## License

MIT
