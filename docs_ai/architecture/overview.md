# Architecture overview

## Style

- **Single Activity** (`MainActivity`)
- **Jetpack Compose** UI only (no Fragments)
- **State-based navigation** (booleans / overlay router), not Navigation Compose route graphs
- **Koin** for DI
- **Room** for tabs, history, console history, JS scripts
- **SharedPreferences** via `AppSettings` (+ `StateFlow` mirrors)

---

## Runtime layers

```text
┌─────────────────────────────────────────────┐
│  Compose UI (ComposeApp, overlays, DevTools)│
├─────────────────────────────────────────────┤
│  ViewModels (AppViewModel, DevToolsViewModel)│
├─────────────────────────────────────────────┤
│  Repositories / AppSettings / Billing         │
├─────────────────────────────────────────────┤
│  WebViewTabManager + WV / WVClient / WVCClient│
├─────────────────────────────────────────────┤
│  AdFilter (+ native client) / OkHttp / assets │
└─────────────────────────────────────────────┘
```

---

## Composition root

```text
MainActivity
└── ComposeApp
      ├── Browser chrome (TopBar, FindInPage, back handler)
      ├── WebBrowser (pager of WebViews)
      ├── InputAddress (URL/search overlay)
      ├── DevToolsBottomSheet
      ├── Tab switcher sheet
      ├── ComposeOverlayHost (Settings, History, AdBlock…)
      ├── Dialogs / snackbars / fullscreen video
      └── Coordinators (download, picking, DevTools wiring)
```

Details: [ui-compose.md](ui-compose.md).

---

## Web browsing pipeline

1. User enters URL/search → load via `WV` (extra headers / cache control as needed).
2. `WVClient.shouldInterceptRequest` may block ads or proxy HTTP(S) for DevTools Network.
3. Page lifecycle updates `WebViewState` (URL, loading, title, favicon, SSL).
4. Display URL may be rewritten (`resolveDisplayUrl` / canonical lookup) for Google redirect quirks.
5. History recorded on finish when appropriate.

Details: [webview.md](webview.md), [url-display.md](url-display.md), [network-proxy.md](network-proxy.md), [../features/browsing.md](../features/browsing.md).

---

## DevTools pipeline

1. Settings enable Console / Network / Elements / Injector.
2. JS interceptors and/or OkHttp events push into `DevToolsViewModel` (per tab id).
3. Bottom sheet renders the selected tab; height/opacity persisted.

Details: [../features/devtools/overview.md](../features/devtools/overview.md).

---

## Ad blocking pipeline

```text
shouldInterceptRequest → AdFilter.shouldIntercept → AdBlockClient (JNI)
onPageStarted/Finished → performScript (hiding + scriptlets)
```

Details: [../features/ad-blocking.md](../features/ad-blocking.md), [ad-blocking-pipeline.md](ad-blocking-pipeline.md), [../modules/ad-filter.md](../modules/ad-filter.md).

---

## Persistence

| What | Where |
|------|--------|
| Settings | SharedPreferences (`AppSettings`) |
| Tabs + WebView bundles | Room + file bundles |
| Page / search history | Room |
| Console command history | Room |
| User JS scripts | Room (+ content files as implemented) |

Details: [data-layer.md](data-layer.md).

---

## Cross-cutting concerns

| Concern | Approach |
|---------|----------|
| Memory | LRU-ish unload of inactive WebViews; snackbar warning |
| Locale | App language setting + configuration override |
| Theme | ThemeMode → Material3 |
| Pro vs free | `UtilsPro` / `BuildConfig.IS_PRO` + free module |
| Performance | Cap DevTools lists; lazy Settings Flow collection; blur off by default |

See [STATUS.md](../STATUS.md) for docs coverage. Deep dives: [compose-flows.md](compose-flows.md), [overlay-router.md](overlay-router.md), [diagrams.md](diagrams.md).
