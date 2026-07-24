# DevTools — Console

## Data path

```text
Page console.* 
  → injected interceptor (onPageFinished)
  → AndroidInterface.receiveConsoleMessage (WV)
  → onConsoleMessageCallback
  → ComposeAppDevToolsWiring
  → DevToolsViewModel.addConsoleMessage (per tab)
```

### Injector

- Live script: `DevToolsJsProviderImpl.getConsoleInterceptor()`
- Injected in `WVClient.onPageFinished` when `isDevToolsConsoleEnabled`
- Note: `ConsoleInterceptorJs.kt` holds a similar script shape but is not the provider path used at runtime

### User eval

`ConsoleTab.runJs`:

1. Save command to Room (`ConsoleHistoryRepository`)
2. Echo user command into console list
3. `evaluateJavascript` with `eval` wrapped in try/catch → `console.log` / `console.error`
4. Hide keyboard / clear focus

---

## UI

Package: `ui/compose/devtools/console/`

| Piece | Role |
|-------|------|
| `ConsoleTab` | List + filters + input |
| `ConsoleToolbar` / filters | Errors, Warnings, Info, Logs chips |
| `ConsoleInputBar` | Text + run + history + attach file |
| `ConsoleHistoryDialog` | Recent commands |
| Details overlay | Full message |

### Filters (`ConsoleFilter`)

Default enabled: **Errors + Warnings + Info** (Logs off).  
Rows marked as user input always remain visible.

### History (Room)

- Entity `ConsoleHistoryEntity` (`console_history`)
- DAO keeps recent history with a **1000** trim
- Repository: `saveCommand`, `getRecentHistory`, `clearHistory`

### Attach file

SAF `OpenDocument` → read text → `runJs` with a labeled “run file” log line.

---

## IME

Under `adjustPan`, do not apply `WindowInsets.ime` on the input wrapper (see [../../architecture/ime-and-keyboard.md](../../architecture/ime-and-keyboard.md)).

---

## Caps / reset

- ViewModel list cap 1000
- Optional clear on main-frame navigation (`isDevToolsResetOnNavigation`)
