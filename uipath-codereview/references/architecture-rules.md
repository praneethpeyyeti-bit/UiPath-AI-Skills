# Architecture Rules Reference

Consolidated architecture and best-practice rules for UiPath project code review. Rules are sourced from the Ground Rules framework (A-rules, S-rules, P-rules) and common production patterns.

## Architecture Rules (A)

| ID | Severity | Rule | Rationale |
|---|---|---|---|
| A-1 | ERROR | **ALL apps open in InitAllApplications.** Process.xaml and action workflows ONLY attach (`OpenMode="Never"`). They NEVER open or launch apps. | Separates initialization from business logic. Apps stay open across transactions. |
| A-2 | ERROR | **Persistence activities ONLY in Main.xaml.** `WaitForFormTaskAndResume` and `CreateFormTask` are persistence points — they serialize workflow state. Only work in entry-point. Lint 26. | Runtime error in sub-workflows. |
| A-3 | ERROR | **Credentials retrieved at use site, NOT passed as arguments.** `GetRobotCredential` goes inside the workflow that uses credentials. Pass only `in_strCredentialAssetName`. | Security — credentials should never traverse argument boundaries. |
| A-4 | ERROR | **Never modify SetTransactionStatus.xaml.** | Custom logic breaks REFramework's retry/exception handling. |
| A-5 | ERROR | **Modular decomposition.** One UI scope per workflow, max 150 lines per file. Break into `Workflows/<AppName>/` subfolders. | Long workflows are unreadable, untestable, unmaintainable. |
| A-6 | ERROR | **Navigation separate from page actions.** Use generic `Browser_NavigateToUrl.xaml` from Utils/. No app-specific NavigateTo workflows. | Keeps navigation reusable. |
| A-7 | WARN | **Log bookends on every workflow.** First: `LogMessage "[START] WorkflowName"`. Last: `LogMessage "[END] WorkflowName"`. | Essential for production debugging and Orchestrator log analysis. |
| A-8 | WARN | **URLs from Config, never hardcoded.** Store base URL + path in Config.xlsx Assets sheet. | Environment portability — Dev/UAT/Prod use different URLs. |
| A-9 | WARN | **Browser defaults:** `IsIncognito="True"`, `InteractionMode="Simulate"`, `AttachMode="SingleWindow"`. Desktop: no IsIncognito, `Simulate` or `HardwareEvents`, `AttachMode="ByInstance"`. | Incognito kills session on close. Simulate is fastest. |
| A-10 | WARN | **One browser instance per web app.** Distinct UiElement variable per app. Never share tabs. | Tab-sharing causes race conditions. |
| A-11 | WARN | **Wrap API/network activities in RetryScope.** 3 retries, 5s interval. Exception: `NetHttpRequest` has built-in retry. | Transient failures are common. |
| A-12 | WARN | **Extraction returns ALL data — filtering is separate.** `AppName_ExtractData.xaml` outputs raw DataTable. Filtering in caller. | Keeps extraction reusable. |

## SAP-Specific Rules (S)

| ID | Severity | Rule | Rationale |
|---|---|---|---|
| S-1 | ERROR | SAP activities MUST be inside `NSAPLogon` scope. | SAP COM bridge context is scoped to logon session. |
| S-2 | ERROR | Status bar check after EVERY write operation. `NSAPReadStatusbar` → check `MessageType.Equals("E")` → Throw. | SAP errors are silent without status bar validation. |
| S-3 | ERROR | Toolbar buttons use `NSAPClickToolbarButton`, not `NClick`. | Wrong activity silently does nothing. |
| S-4 | ERROR | Table cells use `NSAPTableCellScope`, not direct selectors. | Direct cell selectors break when rows shift. |
| S-5 | WARN | Dynpro numbers are volatile — field names are stable. | Dynpro numbers change with section expand/collapse. |
| S-6 | WARN | NEVER hardcode SAP values. All from arguments or variables. | Reusability and environment portability. |

## PDD Rules (P)

| ID | Severity | Rule | Rationale |
|---|---|---|---|
| P-1 | ERROR | Follow the PDD exactly. Implement specified approach. Propose alternatives separately. | PDD represents stakeholder requirements. |
| P-2 | ERROR | If PDD describes reading items AND processing each → Dispatcher + Performer. | Single-project doesn't scale for transaction-level retry. |
| P-3 | WARN | Technical improvements OK, functional changes NOT OK. | PDD defines WHAT; skill defines HOW. |

## Common Architecture Anti-Patterns

### 1. Monolithic Main.xaml
**Problem:** All business logic in one file. Hundreds of activities, deeply nested.
**Fix:** Decompose into `Workflows/<AppName>/AppName_Action.xaml` files. One UI scope per file. Connect via `InvokeWorkflowFile`.

### 2. Credential Passing
**Problem:** `in_strUsername` and `in_strPassword` passed as workflow arguments.
**Fix:** Pass only `in_strCredentialAssetName`. Call `GetRobotCredential` inside the workflow that uses the credentials.

### 3. Shared Browser Tabs
**Problem:** Multiple web apps share one browser instance via tab switching.
**Fix:** One incognito browser per app. Separate UiElement variables (`uiWebApp1`, `uiWebApp2`).

### 4. Missing Error Recovery
**Problem:** UI automation without TryCatch. Network calls without RetryScope.
**Fix:** TryCatch around UI blocks with 5+ interactions. RetryScope (3 retries, 5s) on network calls.

### 5. Hardcoded Environment Values
**Problem:** URLs, paths, credentials in workflow properties.
**Fix:** All to Config.xlsx. Keys in Assets sheet. Sub-workflows receive via `in_Config("Key").ToString`.

### 6. Init Does Too Much
**Problem:** `InitAllApplications.xaml` contains navigation, extraction, or data processing.
**Fix:** Init = Launch + Login only. Move everything else to `GetTransactionData` or `Process.xaml`.

### 7. Missing Validation After Login
**Problem:** Login click without verification that login succeeded.
**Fix:** Add `Pick` with `PickBranch` — success branch (dashboard element visible) and failure branch (error message visible → Throw).
