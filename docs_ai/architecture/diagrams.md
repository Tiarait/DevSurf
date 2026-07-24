# Key flows (diagrams)

Mermaid diagrams for orientation. Details in linked docs.

## Tab + WebView pool

```mermaid
flowchart LR
  UI[Compose chrome] --> TM[WebViewTabManager]
  TM --> State[WebViewState]
  TM --> Pool[WV pool]
  Pool --> WV[WV]
  WV --> Client[WVClient / WVCClient]
  TM --> Room[(Room tabs + bundles)]
```

## Main-frame request (simplified)

```mermaid
flowchart TD
  Req[shouldInterceptRequest] --> Ad{Ad block on for URL?}
  Ad -->|block| Blocked[Blocked response]
  Ad -->|allow| Net{Network URL?}
  Net -->|no| Native1[Native WebView]
  Net -->|yes| Sub{Subresource?}
  Sub -->|yes and not proxy-all| Native2[Native + optional metadata]
  Sub -->|main GET/HEAD or proxy-all| OkHttp[OkHttp]
  OkHttp --> Cert[Capture SSL peer]
  OkHttp --> WRR[WebResourceResponse]
  OkHttp --> NetEvt[NetworkRequest events]
```

## Display URL

```mermaid
sequenceDiagram
  participant WV as WebView
  participant WB as WebBrowser
  participant BC as BrowserConstants
  participant UR as WebViewUrlResolver
  Note over WB: onPageStarted goto → skip updateUrl
  WV->>WB: onPageFinished
  WB->>UR: resolveDisplayUrl
  UR->>WV: canonical / og:url JS
  UR->>WB: resolved
  WB->>BC: updateUrl → resolveDisplayUrl
```

## System back (chrome)

```mermaid
flowchart TD
  Back[System Back] --> Pick{Picking?}
  Pick -->|yes| CancelPick
  Pick -->|no| Find{Find in page?}
  Find -->|yes| CloseFind
  Find -->|no| Input{Address input?}
  Input -->|yes| CloseInput
  Input -->|no| UI{Menu / tabs / DevTools?}
  UI -->|yes| CloseUI
  UI -->|no| Hist{canGoBack?}
  Hist -->|yes| GoBack
  Hist -->|no| Home{On home?}
  Home -->|no| GoHome
  Home -->|yes| Double{2s double-back?}
  Double -->|yes| MoveTaskBack
  Double -->|no| Snackbar
```

## Related

- [webview.md](webview.md)
- [network-proxy.md](network-proxy.md)
- [url-display.md](url-display.md)
- [../qa/gotchas.md](../qa/gotchas.md)
