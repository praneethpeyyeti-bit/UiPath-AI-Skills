# Lint Rules Quick Reference

Quick-lookup table of all lint rules from `validate_xaml --lint`. Search by lint number for the fix.

## Auto-Fixable Rules

These violations can be automatically resolved with `validate_xaml --fix`:

| Lint | Description | Auto-Fix Action |
|------|-------------|-----------------|
| 53 | `InteractionMode` on activities that don't support it (NGetText, NCheckState, etc.) | Removes the property |
| 54 | `QueueName=` instead of `QueueType=` on AddQueueItem/GetQueueItem | Renames property to `QueueType` |
| 71 | Double-escaped quotes `&amp;quot;` in VB.NET expressions | Replaces with `""` |
| 83 | Double-bracketed expression `[[...]]` | Replaces with `[...]` |
| 87 | Wrong/missing xmlns prefix on DataTable/DataRow | Adds correct `sd:` prefix |
| 89 | Additional structural fix | Applied automatically |
| 90 | Additional structural fix | Applied automatically |
| 93 | Additional structural fix | Applied automatically |
| 99 | Additional structural fix | Applied automatically |

## Critical — Studio Crash

These prevent the file from opening in Studio:

| Lint | What It Catches | Fix |
|------|----------------|-----|
| 17 | NExtractDataGeneric uses `DataTable=` attribute | Use `ExtractedData="[dt_variable]"` |
| 23 | `.TargetAnchorable>` child element | Use `.Target>` — element name is always `.Target` |
| 28 | Invalid ElementType enum (DataGrid, ComboBox, InputBoxText) | Use `Table`, `DropDown`, `InputBox` |
| 57 | `ReferencesForImplementation` with `x:String` TypeArguments | Use `AssemblyReference` type |
| 73 | Hallucinated NExtractData types/properties | Use `ExtractedData=` only |
| 76 | InvokeWorkflowFile argument type mismatch (BC30512 crash) | Match `x:TypeArguments` to target `x:Property Type=` |
| 87 | Wrong xmlns prefix on DataTable/DataRow | Use `sd:DataTable`, `sd:DataRow` (auto-fixable) |
| 88 | Variable declaration errors in Sequence | Place `<Sequence.Variables>` before child activities |

## Error — Compile/Runtime Failure

| Lint | What It Catches | Fix |
|------|----------------|-----|
| 7 | Throw uses fully-qualified BRE/SysEx | Use `New BusinessRuleException("msg")` short form |
| 20 | AddQueueItem.ItemInformation uses `<x:String>` children | Use `<InArgument>` child elements |
| 30 | NSelectItem has `InteractionMode` | Remove it — NSelectItem doesn't support InteractionMode |
| 31 | ContinueOnError on X-suffix activities | Wrap in TryCatch instead |
| 32 | `Environment.SpecialFolder.Temp` | Use `Path.GetTempPath()` |
| 33 | InvokeCode contains SqlConnection/SqlCommand | Use DatabaseConnect + ExecuteQuery activities |
| 34 | InvokeCode captures screenshot via System.Drawing | Use TakeScreenshot + SaveImage activities |
| 35 | InvokeCode uses File.Delete | Use `DeleteFileX` activity |
| 40 | Wrong enum namespace (`UIAutomation.Enums` vs `UIAutomationNext.Enums`) | Use `UIAutomationNext.Enums` |
| 50 | InvokeWorkflowFile passes undeclared argument key | Check for typos in argument names |
| 51 | `GetQueueItem` in dispatcher's GetTransactionData | Use DataTable row indexing |
| 55 | Out/InOut arguments with empty bindings | Must have `[variable]` binding |
| 56 | Argument direction tag doesn't match key prefix | `io_` → InOutArgument, `out_` → OutArgument |
| 60 | InvokeWorkflowFile missing required io_/out_ arguments | Add missing argument bindings |
| 67 | Variables used but never declared | Add `<Variable>` or `<x:Property>` |
| 71 | Double-escaped quotes in VB.NET expressions | Use `""` inside `[brackets]` (auto-fixable) |
| 79 | Duplicate Arguments on InvokeWorkflowFile | Remove inline `Arguments="..."`, use child element only |
| 80 | NSelectItem with `Item={x:Null}` | Use variable `Item="[strStatus]"` |
| 81 | Undeclared variable in InvokeWorkflowFile Out/InOut in Main.xaml | Declare the variable |
| 83 | Double-bracketed expression `[[...]]` | Use single `[expr]` (auto-fixable) |

## Warning — Best Practice / Architecture / Security

| Lint | What It Catches | Fix |
|------|----------------|-----|
| 26 | Persistence activities in sub-workflows | Move to Main.xaml |
| 27 | InvokeCode creates DataTable AND adds columns | Use Variable Default + AddDataColumn |
| 36 | API/network activities without RetryScope | Wrap in RetryScope (3 retries, 5s) |
| 37 | Hardcoded URLs | Move to Config.xlsx |
| 38 | Browser missing `IsIncognito="True"` | Add `IsIncognito="True"` |
| 41 | FuzzySelector as default search step | Use `SearchSteps="Selector"` |
| 45 | App-specific navigation workflow | Use generic `Browser_NavigateToUrl.xaml` |
| 46 | Generic `uiBrowser` name in orchestrator file | Use app-specific: `uiWebApp` |
| 47 | NApplicationCard `OpenMode` not `Never` in action workflow | Set `OpenMode="Never"` |
| 49 | Browser NApplicationCard with `CloseMode` set | Use `CloseMode="Never"` except in close workflows |
| 58 | Modern UI activities outside NApplicationCard | Wrap in NApplicationCard scope |
| 59 | NApplicationCard attach without `InUiElement` | Add `InUiElement="[uiApp]"` |
| 61 | Config.xlsx key mismatch | Add missing keys to Config.xlsx |
| 62 | Missing log bookends | Add `LogMessage "[START/END] WorkflowName"` |
| 63 | InitAllApplications/CloseAllApplications asymmetry | Match open/close pairs |
| 64 | Login missing Pick/PickBranch validation | Add Pick with success/failure branches |
| 65 | CloseAllApplications contains KillProcess | Move to KillAllProcesses only |
| 66 | Launch missing `OutUiElement` on NApplicationCard | Add `OutUiElement="[out_uiAppName]"` |
| 68 | App_Close invoked from Process.xaml | Move to CloseAllApplications only |
| 69 | Launch has login but no Pick validation | Add Pick branches after login |
| 72 | Separate Login file from Launch | Merge into Launch workflow |
| 74 | InitAllApplications has non-launch activities | Move navigation/extraction to GetTransactionData |
| 75 | Redundant Process wrapper | Put logic in Process.xaml directly |
| 77 | InitAllApplications missing UiElement OutArgument | Add `out_uiXxx` OutArgument per app |
| 78 | UiElement in Config dictionary | Use typed argument chain |
| 82 | Bare `Config(...)` outside Main.xaml | Use `in_Config("Key").ToString` |
| 94 | Missing/empty Object Repository | Generate via `generate_object_repository.py` |
| 95 | Wrong xmlns URL | Use `generate_workflow.py` for correct URLs |
| 97 | `css-selector=` in selector | Prefer `id=`, `aaname=`, `parentid=` |
| 100 | `in_TransactionNumber` in Process.xaml | Use `in_TransactionItem` fields |
| 101 | Circular dependency between workflows | Break the cycle |
| 102 | Orphaned workflow unreachable from entry point | Remove or connect via InvokeWorkflowFile |
| 103 | UI-heavy workflow without TryCatch | Wrap UI block in TryCatch |
| 104 | Hardcoded `C:\Users\...` path | Use Config or InArgument |
| 105 | Tab NClick + NTypeInto without sync | Add 500ms Delay or NCheckAppState |
