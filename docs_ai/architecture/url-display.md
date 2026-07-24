# URL display resolution

Addresses a common WebView quirk: **`WebView.url` may not match the document the user sees**, so the address bar must show a **display URL**.

## Goals

- Keep the chrome URL readable and shareable
- Avoid flashing opaque Google redirect URLs (`/goto`, `/url`)
- Align favicon cache keys and history with the resolved host when possible

## Components

| Piece | Path |
|-------|------|
| Pattern + query/base64 extract | `core/constants/BrowserConstants.kt` |
| Canonical / `og:url` after load | `webview/WebViewUrlResolver.kt` |
| State field | `WebViewTabManager.WebViewState.updateUrl` |
| Lifecycle skip / finish resolve | `ui/compose/screen/WebBrowser.kt` |

---

## `BrowserConstants`

### Redirect patterns

Treated as redirects (non-exhaustive): Google `url?` / **`goto?`**, `imgres?`, Bing / DDG / Facebook / YouTube redirect shapes.

### `resolveDisplayUrl` / `extractFinalUrl`

1. If URL matches a redirect pattern → try query params (`url`, `u`, `q`, `imgurl`, `uddg`, …)
2. For **`google.com/goto`**: Base64-URL-safe decode of `url` query (protobuf-ish blob), then scan for an embedded `http(s)://` string
3. Otherwise return the original URL

Room persistence also stores `extractFinalUrl` when saving tabs.

---

## `WebViewUrlResolver`

### `needsCanonicalLookup(url)`

True when:

- URL is Google `/goto`, **or**
- URL is a redirect whose `resolveDisplayUrl` still equals the raw string (extraction failed)

While this is true, chrome updates from intermediate navigation callbacks are **skipped** so the bar does not stick on `google.com/goto?...`.

### `resolveDisplayUrl(webView, fallback, onResolved)`

- If no lookup needed → `BrowserConstants.resolveDisplayUrl`
- Else `evaluateJavascript` reads `link[rel=canonical]` or `meta[property="og:url"]`
- Callback with best available string

---

## Lifecycle in `WebBrowser`

| Event | Behavior |
|-------|----------|
| User `loadUrl` | Always `updateUrl` |
| `onPageStarted` / `doUpdateVisitedHistory` / main-frame notify | `updateUrl` **only if** `!needsCanonicalLookup` |
| `onPageFinished` | `WebViewUrlResolver.resolveDisplayUrl` → `updateUrl(resolved)` (+ favicon re-cache, history) |

`WebViewState.updateUrl` always runs the string through `BrowserConstants.resolveDisplayUrl` before writing `observableUrl`.

---

## Address bar UI

`ComposeApp` syncs `textFieldValue` from `observableUrl` when input is closed (via `Utils.clearURL`). Home asset URLs may show a placeholder instead of `file://`.

---

## Gotchas

- Extraction from `/goto` protobuf is best-effort; canonical/og fallback matters
- Do not cache favicons under `google.com` when display URL later becomes another host (see favicon docs)
- Subresource redirects are unrelated; this pipeline is for **main-frame chrome URL**
