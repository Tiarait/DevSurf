# DevTools — Network

## Dual ingestion

| Path | Entry | Typical use |
|------|-------|-------------|
| OkHttp / WebViewClient | `WVClient.onNetworkRequest` → `ComposeApp` → `addNetworkRequest` | Main frame (always proxied GET/HEAD), optional proxy-all subresources, HTTP/error stubs |
| JS interceptor | `getNetworkInterceptor()` on `onPageStarted` → `receiveNetworkRequest` → wiring | XHR/fetch and scripted hooks |

Architecture detail: [../../architecture/network-proxy.md](../../architecture/network-proxy.md).

---

## `NetworkRequest` fields (summary)

`id`, `timestamp`, `url`, `method`, `status`, `statusText`, `type`, `initiator`, `size`, `duration`, request/response headers, request/response body (+ base64 / truncated flags), `fromCache`, `failed`, `errorMessage`.

Proxy placeholders use **negative** ids; ViewModel generates positive ids for other sources.

---

## Subresource default path

When not proxy-all: WebView loads natively; DevTools may get **metadata-only** rows (`initiator = "webview"`, no status/body). UI can later fill details.

---

## Detail overlay

`NetworkRequestDetailsOverlay`:

- If initiator is webview and status/headers/body missing → `fetchNetworkDetails(..., includeBody=true)` re-GETs via OkHttp
- Body: text-like MIME → string (cap **200_000** chars); else Base64 (cap **200_000** bytes)
- Response highlighting skipped for huge / base64 bodies (UI length guard ~**80_000**)

---

## Settings

- `isDevToolsNetworkEnabled`
- `isDevToolsNetworkProxyAllResources` (default **false** — keep off unless needed)

## Noise filtering

`onReceivedError` may ignore transient `QUIC_PROTOCOL_ERROR` messages so the list does not stick false failures.

## Caps / reset

- 1000 requests per tab in ViewModel
- Clear on navigation when reset setting is on
