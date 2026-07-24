# WebView layer

## Components

| Class | Role |
|-------|------|
| `WV` | Custom WebView: settings apply, pull-to-refresh, picking, JS bridges, screenshots |
| `WVClient` | Intercept, ad block, DevTools network proxy, cookies, DNT, errors |
| `WVCClient` | Progress, title/icon, JS dialogs, file chooser, fullscreen |
| `WebViewTabManager` | Tab CRUD, pool, persistence, memory eviction, apply settings |
| `WebViewUrlResolver` | Resolve display URL (canonical / og:url) when WebView URL is opaque |

---

## Tab model

Each tab has:

- Integer **tag**
- `WebViewState`: url, title, loading, favicon, SSL certificate, ad-block blocked request list, restore `Bundle`
- Optionally a live `WV` instance in the pool (may be destroyed under memory pressure and recreated)

Persistence: Room `TabEntity` + `BundleStorage` for WebView saveState.

---

## Request intercept path (`WVClient`)

Order of concerns (simplified):

1. Ad filter (if enabled for URL) — may return empty/blocked response
2. Non-network URLs — pass through
3. Subresources: usually **native WebView** unless “proxy all resources” is on
4. Main-frame GET/HEAD (and optional proxy-all): **OkHttp** fetch → `WebResourceResponse`
5. Cookie bridge WebView ↔ OkHttp
6. Capture SSL peer cert for main frame → `WebViewState`
7. Emit `NetworkRequest` events for DevTools when enabled

**Implication:** when the main document is served via OkHttp, `WebView.certificate` is often null; Page Info must use stored handshake cert or a TLS fetch fallback.

---

## Display URL

`WebView.url` can disagree with the document the user sees (e.g. Google mobile `/goto?url=…`).

Helpers:

- `BrowserConstants.resolveDisplayUrl` / `extractFinalUrl`
- `WebViewUrlResolver.resolveDisplayUrl` (DOM canonical / og:url after load)

Address bar and favicon cache keys should use the **resolved** display URL when available.

---

## Settings application

`WV.applySettings()` reads `AppSettings`.  
`WebViewTabManager.applySettingsToAllWebViews()` runs on startup and whenever `webViewRuntimeConfigChanges` fires.

---

## Screenshots

- Visible / tiled full-page helpers under `webview/`
- Menu action may still have “save file” TODO (gallery intentionally avoided)

---

## Soft input

Activity may use `adjustPan`. Keyboard pans the window; Compose IME insets on the DevTools sheet must be skipped in that mode to avoid the sheet floating mid-screen.

---

## Deep dives (pass 2)

| Topic | Doc |
|-------|-----|
| Display URL / Google `/goto` | [url-display.md](url-display.md) |
| Favicon + Page Info / SSL | [favicon-and-page-info.md](favicon-and-page-info.md) |
| OkHttp vs native intercept | [network-proxy.md](network-proxy.md) |
| Keyboard / adjustPan | [ime-and-keyboard.md](ime-and-keyboard.md) |
