# Favicon and Page Info (certificate)

## Favicon pipeline

### Sources

1. **Live tab bitmap** — `WebViewState.observableFavicon` from `WVCClient.onReceivedIcon`
2. **Disk cache** — `Utils.getCashedLogo` → `cacheDir/logos/{domain}.ico` (stored as PNG)

### Write path (`WebBrowser` / `WVCClient`)

| Moment | Action |
|--------|--------|
| `onPageStarted` | `updateFavicon(null)` (and SSL cleared) |
| `onReceivedIcon` | `updateFavicon(icon)`; `cashedLogo` only if `!needsCanonicalLookup(observableUrl)` |
| `onPageFinished` after URL resolve | Re-`cashedLogo` under **resolved** display URL |

### Address bar (`TopBarApp`)

- Prefer live `observableFavicon` when address input is closed
- Else load cache on IO for the icon URL
- While tab loading (`observableIsLoading`) and input closed: favicon/fallback alpha → **0**, show small `CircularProgressIndicator`

### Why this matters

If the icon were cached only under `WebView.url` host (`google.com` during `/goto`) while the bar shows `example.com`, cache lookup fails and the globe placeholder appears. Live state + re-cache under resolved URL fixes that.

---

## Page Info dialog

**Entry:** menu Info → `BrowserMenuHandler.handlePageInfoDialog`

**UI:** `PageInfoDialog` — tabs **Page** / **Certificate**

### Page tab

- Title, URL (prefer display URL from state), host, protocol
- Security summary (HTTPS + cert / expired / not secure)
- JS / cookies / desktop mode
- User-Agent under a **collapsed spoiler** (expand on click)
- No separate “view certificate” button (use Certificate tab)

### Certificate tab

Shows `SslCertificateFormatter.format(certificate)`:

- Issued to / by
- Valid from / until
- SHA-256 fingerprint (via reflective `SslCertificate.getX509Certificate` when available)
- Expired banner when past `validNotAfter`

Unavailable / not HTTPS messages when appropriate.

---

## Certificate acquisition order

Main documents are often loaded through **OkHttp** in `WVClient`, so `webView.certificate` is frequently **null**.

Order used when opening Page Info:

1. `webState.observableSslCertificate` (from OkHttp handshake on main-frame proxy)
2. `webView.certificate`
3. If still null and URL is `https` with a host → `SslCertificateFetcher.fetch(host)` (raw `SSLSocket` + SNI), then store on state

### Capture during load

- `WVClient.notifyMainFrameSslCertificate(response)` after successful OkHttp main-frame call
- Wired in `WebBrowser` → `updateSslCertificate`
- Cleared on `onPageStarted`; may also set from `view.certificate` after finish when present

### Helpers

| Type | Path |
|------|------|
| `SslCertificateFetcher` | `core/utils/SslCertificateFetcher.kt` |
| `SslCertificateFormatter` | `core/utils/SslCertificateFormatter.kt` |

---

## Related

- [url-display.md](url-display.md)
- [network-proxy.md](network-proxy.md)
- [webview.md](webview.md)
