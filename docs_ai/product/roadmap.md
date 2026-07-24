# Roadmap (public)

High-level product backlog for DevSurf. Status may lag the live app slightly.

## Done (selected)

- Built-in DevTools (Console, Network, Elements, Js Injector)
- Ad blocker with filter lists + per-site controls + block element
- Multi-tab persistence, history, Eruda, desktop mode / custom UA
- Page Info with certificate details
- Chrome-like system Back behavior
- Performance hygiene (blur off by default, capped DevTools lists, leaner Settings subscriptions)

## Planned / ideas

| Item | Notes |
|------|--------|
| Save screenshot as a file | Preview exists; file export (Downloads / SAF) planned |
| QR share / send tab to desktop | Share URL via QR or system share |
| Bookmarks | Local bookmarks UI |
| Storage inspector | Cookies / localStorage in DevTools |
| Local overrides | Per-domain CSS/JS resource overrides |
| HAR / cURL export | From Network tab |
| WebSocket inspector | Extend Network |
| Custom UA profiles | Saved presets, quick switch |
| Stronger custom-rule validation | Avoid broken custom filters breaking the matcher |

## Not planned as cloud features

- Account sync of tabs/history through a DevSurf server (privacy stance: local-first)

## Cancelled / by design

- Embedding CodeMirror as the primary large HTML editor (reverted)
- Saving screenshots primarily to the gallery (prefer file/SAF to reduce permissions)
