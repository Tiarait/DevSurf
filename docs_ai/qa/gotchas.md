# Engineering gotchas

Known pitfalls for maintainers. **Not** an exploit guide — [../SECURITY_AND_SHARING.md](../SECURITY_AND_SHARING.md).

| Area | Gotcha | Doc |
|------|--------|-----|
| Address bar | Google `/goto` keeps opaque `WebView.url` — skip chrome updates until resolve | [url-display.md](../architecture/url-display.md) |
| Favicon | Cache under display host, not `google.com` during redirect | [favicon-and-page-info.md](../architecture/favicon-and-page-info.md) |
| Certificate | Main frame via OkHttp → `webView.certificate` often null; use handshake / fetcher | [favicon-and-page-info.md](../architecture/favicon-and-page-info.md) |
| Network | Main-frame GET/HEAD proxied even if Network UI off | [network-proxy.md](../architecture/network-proxy.md) |
| Network | Proxy-all hurts performance on media-heavy sites | same |
| IME | `adjustPan` + Compose IME padding = floating DevTools sheet | [ime-and-keyboard.md](../architecture/ime-and-keyboard.md) |
| Settings Flows | Do not collect Settings category Flows at ComposeApp root | [compose-flows.md](../architecture/compose-flows.md) |
| Desktop UA | Desktop mode and custom UA are mutually exclusive | Settings / toast |
| Custom ad rules | Invalid custom filter text can break Detector matching | [ad-blocking-pipeline.md](../architecture/ad-blocking-pipeline.md) |
| Elements | DOM caps (depth/children); deep trees need subtree fetch | [elements.md](../features/devtools/elements.md) |
| DevTools lists | Cap 1000; enable reset-on-navigation to avoid sticky state | DevTools overview |
| WebView missing | Crash/dialog if System WebView disabled | build-and-run |
| Eruda vs DevTools | Separate systems; both can be on | product / settings |

---

## Back handler order (chrome)

Pick → find-in-page → address input → dropdown → tabs sheet → DevTools sheet → `WebView.goBack` → home → double-back `moveTaskToBack`.

Overlays/dialogs register their own `BackHandler` and win when composed/active.

See `BrowserBackHandler.kt`.
