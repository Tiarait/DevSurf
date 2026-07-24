# DevTools — overview (deep)

## Access points

1. Top bar terminal → `DevToolsBottomSheet`
2. Context menu Inspect → Elements + pick (`ComposeAppPickingCoordinator`)
3. Eruda — separate in-page console (not this sheet)

## Wiring map

| Layer | Role |
|-------|------|
| `ComposeAppDevToolsWiring` | Console / Network JS events / DOM tree → `DevToolsViewModel` |
| `ComposeApp` `onNetworkRequest` | OkHttp/WVClient `NetworkRequest` → ViewModel |
| `ComposeAppPickingCoordinator` | Element pick + block-element confirm |
| `ElementsTab` | Pick callbacks, subtree merge, UI |

`ComposeAppDevToolsWiring` does **not** own pick mode.

### Wiring details (`ComposeAppDevToolsWiring`)

When enabled by settings:

- `WV.onConsoleMessageCallback` → classify level → `addConsoleMessage`
- `WV.onNetworkEventCallback` → `parseNetworkRequest` → `addNetworkRequest`
- `WV.onDOMTreeCallback` → `parseDOMNode` → `updateDOMTree`
- On URL change with Elements on: clear DOM; when Elements sheet visible, delay ~800ms then run `getDomTreeSerializer()`

---

## `DevToolsViewModel`

- Per-tab map: console list, network list, DOM root
- Caps: **1000** console messages, **1000** network requests (trim oldest)
- `selectedTab` / `enabledTabs` (from settings combine)
- Height `0.15..0.85`, opacity persisted (`setDevToolsHeight` / `setDevToolsOpacity`)
- Clear on navigation: **ComposeApp** `onMainFrameNavigationStarted` when `isDevToolsResetOnNavigation` → clear console + network + DOM

---

## Tabs

| Tab | Doc |
|-----|-----|
| Console | [console.md](console.md) |
| Network | [network.md](network.md) |
| Elements | [elements.md](elements.md) |
| Js Injector | [js-injector.md](js-injector.md) |

## Sheet UX

- Resizable drag handle, opacity control
- Temporary hide while picking (`isTemporarilyHidden`)
- IME: [../../architecture/ime-and-keyboard.md](../../architecture/ime-and-keyboard.md)

## Related architecture

- [../../architecture/network-proxy.md](../../architecture/network-proxy.md)
- [../../architecture/webview.md](../../architecture/webview.md)
