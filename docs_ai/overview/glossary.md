# Glossary

| Term | Meaning in DevSurf |
|------|-------------------|
| **WV** | Custom `WebView` subclass (`webview/WV.kt`) |
| **WVClient** | `WebViewClient` — intercept, ad block, network proxy, cookies |
| **WVCClient** | `WebChromeClient` — progress, dialogs, file chooser, icons |
| **WebViewState** | Per-tab Compose/state holder (URL, loading, favicon, SSL cert, blocked URLs) |
| **Tab tag** | Integer id for a tab (`WebView.tag` / Room `TabEntity.tag`) |
| **Home URL** | Local `file:///android_asset/home.html` (with theme/engine params) |
| **Display URL** | URL shown in the address bar after resolution (may differ from `WebView.url`, e.g. Google `/goto`) |
| **DevTools sheet** | Bottom panel: Console / Network / Elements / Js Injector |
| **Eruda** | Third-party in-page console injected via JS |
| **Element picking** | Tap-to-select DOM node for inspect or ad-block rule |
| **Cosmetic filter** | CSS hide rules applied via injected scripts (ad-filter) |
| **Scriptlet** | Small JS snippet from filter lists to break ad scripts |
| **Network proxy** | OkHttp path in `WVClient` for main-frame (and optionally all resources) when DevTools Network is on |
| **Free / Pro** | Product flavors; Pro skips ads and billing UI |
| **Remove ads** | Free-edition in-app purchase to hide settings ads |
| **Overlay** | Full-screen Compose layer (Settings, History, AdBlock screens) |
| **Adjust pan** | `windowSoftInputMode=adjustPan` — window pans with keyboard; DevTools must not double-apply IME insets |

---

## Acronyms

| | |
|--|--|
| IAP | In-app purchase |
| JNI | Java Native Interface (adblock-client) |
| DNT | Do Not Track |
| UA | User-Agent |
| SAF | Storage Access Framework |
| UMP | User Messaging Platform (consent, free module) |
