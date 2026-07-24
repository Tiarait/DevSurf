# Ad blocking pipeline

High-level architecture for EasyList-style blocking in DevSurf. **No exploit recipes** — see [../SECURITY_AND_SHARING.md](../SECURITY_AND_SHARING.md).

## Stack

```text
AppSettings (global + per-host)
        ↓
WVClient.shouldInterceptRequest / performScript
        ↓
AdFilter (Kotlin, :ad-filter)
        ├── Detector (subscription clients + custom)
        ├── ElementHiding / Scriptlet (JS bridges)
        └── AdBlockClient (JNI, :adblock-client)
```

---

## App integration

| When | What |
|------|------|
| Startup | `MainActivity` → `AdFilter.create` (main thread; LiveData) |
| First install | If no installation yet → read `assets/adblock_default_subscriptions.json` → add + download filters |
| WebView create | `WV` → `AdFilter.setupWebView` (JS interfaces) |
| Each request | If `AppSettings.isAdBlockEnabledForUrl` → `shouldIntercept` |
| Page start/finish | If enabled for URL → `performScript` |

App master switch is **`AppSettings.isAdBlockEnabled`** plus **disabled hosts**. Intercept is gated in `WVClient`; scripts also respect AdFilter’s enabled state inside the library.

---

## Request blocking

1. Build request context (URL, document URL, type)
2. Detector asks clients (custom first; exceptions win)
3. Native matcher returns block / allow
4. On block: empty/blocked `WebResourceResponse`; optional UI list of blocked URLs on the tab
5. For some blocked IMAGE/MEDIA/SUBDOCUMENT: extra JS to hide matching nodes in the DOM

---

## Cosmetic filtering (element hiding) + scriptlets

1. `setupWebView` registers JS bridges for ElementHiding and Scriptlet
2. `performScript` injects library JS (including extended CSS support as implemented)
3. Page JS asks Kotlin for selectors / CSS / scriptlets for the document URL
4. Hiding CSS applied; scriptlets run to break known ad scripts

Runs on **page start** and again on **page finish** (late DOM / dynamic content).

---

## Filter download / install

Orchestrated by AdFilter ViewModel + **WorkManager**:

```text
download(id) → DownloadWorker → InstallationWorker
```

Conceptual storage: app private files under a filter data directory (processed binaries + raw cache). Metadata / work ids in AdFilter SharedPreferences. States: enqueued → downloading → installing → success/failed/cancelled.

Remote lists need network connectivity; local file paths may install without.

---

## Custom rules — engineering gap

`Detector` merges custom filter clients **without validating** rule text first. Comment in code: invalid custom rules can **break matching** for the combined set.

**Docs policy:** treat as a backlog item (“validate before merge”). Do **not** document sample broken or malicious rules.

UI editor: `AdBlockCustomFilterScreen`.

---

## Per-site disable

- Pref set: `adBlockDisabledHosts`
- Helper: `isAdBlockEnabledForUrl` / `toggleAdBlockForUrl`
- UI: `AdBlockSiteDialog` (menu “Blocked…”)

---

## UI screens

| Screen | Role |
|--------|------|
| `AdBlockFiltersScreen` | Subscriptions list / manage |
| `AdBlockCustomFilterScreen` | Custom rules text |
| `AdBlockFilterRulesScreen` | Browse rules for one list |
| `AdBlockSiteDialog` | Per-site toggle + blocked requests |

Overlay routing via `ComposeOverlayHost` / `ComposeAppOverlayRouter`.

---

## Related module docs

- [../modules/ad-filter.md](../modules/ad-filter.md)
- [../modules/adblock-client.md](../modules/adblock-client.md)
- [../features/ad-blocking.md](../features/ad-blocking.md)
