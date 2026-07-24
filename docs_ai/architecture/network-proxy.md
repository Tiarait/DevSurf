# Network proxy path (`WVClient`)

How DevSurf obtains HTTP(S) responses for the main document and (optionally) subresources, and how that feeds DevTools Network + SSL.

## Settings

| Setting | Default | Effect |
|---------|---------|--------|
| `isDevToolsNetworkEnabled` | true | Emit richer network events; inject JS interceptor on page start |
| `isDevToolsNetworkProxyAllResources` | false | Also proxy subresources through OkHttp (slower) |

**Important:** main-frame **GET/HEAD** still go through OkHttp even when Network DevTools is off (proxy is used for document fetch / cookie bridge / Eruda HTML injection path). Network UI events are gated separately where noted.

---

## Decision tree (`shouldInterceptRequest`)

Simplified:

```text
Ad block enabled for URL?
  yes → AdFilter.shouldIntercept (may block)
Not network URL?
  yes → return null (native)
Subresource AND NOT (network enabled AND proxy-all)?
  yes → return null (native); optional metadata-only NetworkRequest
Sec-Fetch-Dest == "empty"?
  yes → return null (avoid breaking XHR/fetch cookies/CORS)
Method not GET/HEAD?
  yes → return null (optional stub event for main frame)
Else → OkHttp execute → WebResourceResponse
```

Companion `OkHttpClient`: follow redirects + SSL redirects.

---

## OkHttp path details

- Forward WebView request headers (skip hop-by-hop, Host, Content-Length; skip Accept-Encoding so OkHttp handles gzip)
- Cookie bridge: CookieManager → request; Set-Cookie → CookieManager (including prior responses on redirect chain)
- Global custom headers from settings override duplicates
- Build `WebResourceResponse` with status, headers, streaming body
- Optional Eruda injection into HTML main frame when `isErudaInject`
- Capture response body for DevTools up to caps

### Caps

- `MAX_BODY_BYTES = 200_000`
- `MAX_BODY_CHARS = 200_000`
- Very large HTML (&gt; ~2MB) special-cased to avoid huge rewrite memory

### Event ids

Proxy placeholders use **negative** ids (`proxyEventIdCounter`) to avoid colliding with positive ViewModel ids.

---

## SSL

On main-frame OkHttp success: peer `X509Certificate` from `response.handshake` → `SslCertificate` → `onMainFrameSslCertificate`.

Because the document bytes never came from WebView’s TLS stack, `WebView.certificate` is often null. See [favicon-and-page-info.md](favicon-and-page-info.md).

---

## Two Network data channels

| Channel | Source | Typical content |
|---------|--------|-----------------|
| OkHttp / WVClient | `onNetworkRequest` | Status, headers, optional body, duration |
| JS interceptor | `onNetworkEventCallback` → parse JSON | XHR/fetch and other hooks |

Subresource native path may emit metadata-only rows (`initiator = "webview"`) for later merge / detail fetch.

Detail overlay can **re-GET** via OkHttp when body/headers missing (`fetchNetworkDetails`), with the same size caps.

---

## Trade-offs

| Pros | Cons |
|------|------|
| Consistent body/header capture for main frame | `WebView.certificate` empty |
| Cookie bridging keeps sessions mostly working | Extra latency vs pure WebView |
| Optional proxy-all for full waterfall | Can queue/slow images & scripts |

Prefer keeping **proxy-all off** unless debugging asset loads.
