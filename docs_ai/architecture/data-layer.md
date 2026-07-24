# Data layer

## SharedPreferences — `AppSettings`

File name (legacy): `ua.tiar.htmlparser_preferences`.

Pattern: property getter/setter + `MutableStateFlow` / `StateFlow` for UI observation.

Combined Flow example:

- `webViewRuntimeConfigChanges` — emits when any WebView-affecting setting changes (used by `ComposeApp` to re-apply settings without collecting each Flow in UI).

Keys catalog: [../reference/settings-keys.md](../reference/settings-keys.md).

---

## Room — `BrowserDatabase`

Typical entities:

| Entity | Purpose |
|--------|---------|
| `TabEntity` | Open tabs metadata |
| `PageHistoryEntity` | Visited pages |
| `SearchQueryEntity` | Search queries |
| `ConsoleHistoryEntity` | DevTools console commands |
| `JsUserScriptEntity` | JS Injector scripts |

Version and migrations live in `BrowserDatabase.kt`. Schema JSON under `app/schemas/` when export is enabled.

---

## Repositories

- `TabRepository`
- `PageHistoryRepository`
- `SearchQueryRepository`
- `ConsoleHistoryRepository`
- `JsUserScriptRepository`

ViewModels and menu handlers talk to repositories / settings; UI should not touch DAOs directly.

---

## DevTools JS assets / providers

`data/devtools/js/` — Kotlin wrappers and string providers for injected scripts (console interceptor, network hooks, DOM/pick).

`DevToolsJsProvider` is injected into `WV` / clients.

---

## Bundle storage

WebView `saveState` / `restoreState` bundles are persisted per tab tag via `BundleStorage` (files under app storage). Used with Room tab rows for session restore.
