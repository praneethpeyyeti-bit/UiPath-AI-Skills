# Code Review Checklist

Comprehensive checklist for reviewing UiPath automation projects. Use this as a systematic walkthrough during Phase 3 (Architecture & Best Practice Review).

## 1. Project Structure

- [ ] Project has modular decomposition — no monolithic Main.xaml with all logic
- [ ] Each workflow file is under 150 lines (A-5)
- [ ] One UI scope per workflow file
- [ ] Workflows organized in subfolders by application: `Workflows/<AppName>/`
- [ ] Utility workflows in `Utils/` folder
- [ ] Entry points correctly declared in `project.json`
- [ ] `fileInfoCollection` includes all test case files (coded projects)

## 2. Dependencies & Packages

- [ ] All required packages present in `project.json` dependencies
- [ ] No unnecessary/unused packages bloating the project
- [ ] Package versions are compatible (no known breaking combinations)
- [ ] For coded workflows: service properties match installed packages (e.g., `excel` requires `UiPath.Excel.Activities`)

## 3. Naming Conventions

### Variables
- [ ] Hungarian notation prefixes: `str_`, `int_`, `dt_`, `bool_`, `dict_`, `list_`
- [ ] Descriptive names (not `var1`, `temp`, `x`)
- [ ] No single-letter variable names except loop counters

### Arguments
- [ ] Direction prefixes: `in_`, `out_`, `io_`
- [ ] Direction prefix matches actual argument direction
- [ ] Descriptive names after the prefix

### Workflows
- [ ] PascalCase file names
- [ ] App-prefixed for app-specific workflows: `AppName_ActionName.xaml`
- [ ] Generic utilities not app-prefixed: `Browser_NavigateToUrl.xaml`

## 4. Error Handling

- [ ] TryCatch around UI automation blocks with 5+ interactions (Lint 103)
- [ ] RetryScope around API/network activities — 3 retries, 5s interval (A-11, Lint 36)
- [ ] Exception: `NetHttpRequest` has built-in retry — do NOT double-wrap
- [ ] No empty Catch blocks (swallowed exceptions)
- [ ] BusinessRuleException vs SystemException used correctly
- [ ] Throw uses short form: `New BusinessRuleException("msg")` not fully-qualified (Lint 7)

## 5. Security

- [ ] No hardcoded credentials in any workflow
- [ ] Credentials retrieved at use site via `GetRobotCredential`, NOT passed as arguments (A-3)
- [ ] Only the Orchestrator asset name (`in_strCredentialAssetName`) is passed between workflows
- [ ] No hardcoded URLs — all URLs from Config.xlsx (A-8, Lint 37)
- [ ] No hardcoded user-specific paths like `C:\Users\...` (Lint 104)
- [ ] Browser set to `IsIncognito="True"` (A-9, Lint 38)

## 6. Logging

- [ ] Log bookends on every workflow: `LogMessage "[START] WorkflowName"` and `LogMessage "[END] WorkflowName"` (A-7, Lint 62)
- [ ] Meaningful log messages at decision points
- [ ] No sensitive data in log messages (passwords, PII)
- [ ] Appropriate log levels (Info for flow, Warn for recoverable issues, Error for failures)

## 7. Configuration

- [ ] Config.xlsx exists and contains all referenced keys (Lint 61)
- [ ] Keys categorized correctly:
  - Settings sheet: Orchestrator queue names, job settings
  - Constants sheet: retry numbers, exception templates
  - Assets sheet: URLs, endpoints, paths
- [ ] No `Config("Key")` references outside Main.xaml — use `in_Config("Key").ToString` in sub-workflows (Lint 82)
- [ ] All environment-specific values externalized to Config

## 8. UI Automation (XAML)

- [ ] Modern UI activities inside `NApplicationCard` scope (Lint 58)
- [ ] `NApplicationCard` uses correct `OpenMode`:
  - Launch workflows: `OpenMode` as needed
  - Action workflows: `OpenMode="Never"` (Lint 47)
- [ ] `CloseMode="Never"` except in App_Close workflows (Lint 49)
- [ ] Attach-mode NApplicationCard has `InUiElement` reference (Lint 59)
- [ ] Launch workflows output `OutUiElement` for the opened instance (Lint 66)
- [ ] Selector strategy: `SearchSteps="Selector"` (strict), not `FuzzySelector` (Lint 41)
- [ ] No `css-selector=` in selectors — prefer `id=`, `aaname=`, `parentid=` (Lint 97)
- [ ] Object Repository present for UI automation projects (Lint 94)
- [ ] One browser instance per web app (A-10)
- [ ] Tab NClick followed by NTypeInto has sync delay (Lint 105)

## 9. Architecture (REFramework)

- [ ] ALL apps opened in `InitAllApplications.xaml` — no launches in Process.xaml (A-1, Lint 74)
- [ ] `InitAllApplications` contains ONLY launch + login — no navigation or extraction (Lint 74)
- [ ] Every app opened in Init has matching close in `CloseAllApplications` (Lint 63)
- [ ] `CloseAllApplications` uses app close, NOT `KillProcess` (Lint 65)
- [ ] `KillProcess` only in `KillAllProcesses.xaml`
- [ ] Persistence activities (`WaitForFormTaskAndResume`, etc.) ONLY in Main.xaml (A-2, Lint 26)
- [ ] `SetTransactionStatus.xaml` is NOT modified (A-4)
- [ ] Navigation is separate from page actions (A-6)
- [ ] No app-specific navigation workflows — use generic `Browser_NavigateToUrl.xaml` (Lint 45)
- [ ] Login merged into Launch workflow, not separate file (Lint 72)
- [ ] Login workflow has Pick/PickBranch validation (Lint 64, 69)
- [ ] UiElement variables passed via typed argument chain, not Config dictionary (Lint 78)
- [ ] No redundant Process wrapper (Lint 75)
- [ ] No circular dependencies between workflows (Lint 101)
- [ ] No orphaned workflows unreachable from entry point (Lint 102)
- [ ] `in_TransactionNumber` not referenced in Process.xaml — use `in_TransactionItem` (Lint 100)
- [ ] Extraction workflows return ALL data — filtering is separate (A-12)

## 10. Data Handling

- [ ] Variables declared before use — no undeclared variables in expressions (Lint 67)
- [ ] `<Sequence.Variables>` placed before child activities, not after (Lint 88)
- [ ] Out/InOut arguments have proper bindings — no empty `[]` or self-closing (Lint 55)
- [ ] Argument direction tags match prefixes: `io_` → InOutArgument, `out_` → OutArgument (Lint 56)
- [ ] InvokeWorkflowFile passes all required io_/out_ arguments (Lint 60)
- [ ] No undeclared variables bound in InvokeWorkflowFile Out/InOut in Main.xaml (Lint 81)
- [ ] No duplicate Arguments on InvokeWorkflowFile (Lint 79)
- [ ] DataTable creation via Variable Default + AddDataColumn, not InvokeCode (Lint 27)

## 11. Expression Language

### VB.NET Projects
- [ ] Expressions use `[brackets]` syntax
- [ ] No double-escaped quotes `&amp;quot;` — use `""` inside brackets (Lint 71)
- [ ] No double-bracketed expressions `[[...]]` — use single `[expr]` (Lint 83)

### C# Expression Projects
- [ ] Expressions use `CSharpValue<T>` / `CSharpReference<T>`

## 12. SAP-Specific (If Applicable)

- [ ] SAP activities inside `NSAPLogon` scope (S-1)
- [ ] Status bar check after every write operation (S-2)
- [ ] Toolbar buttons use `NSAPClickToolbarButton`, not `NClick` (S-3)
- [ ] Table cells use `NSAPTableCellScope` (S-4)
- [ ] No hardcoded SAP values (S-6)

## 13. Coded Workflow-Specific

- [ ] Workflow/test case classes inherit from `CodedWorkflow`
- [ ] `[Workflow]` or `[TestCase]` attribute on `Execute` method
- [ ] One class per file, class name matches file name
- [ ] Namespace matches sanitized project name
- [ ] Entry method is always named `Execute`
- [ ] Coded Source Files (helpers/models) do NOT inherit from `CodedWorkflow`
- [ ] Service properties match installed packages (e.g., `excel` → `UiPath.Excel.Activities`)
