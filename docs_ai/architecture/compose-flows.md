# Compose Flow subscriptions (performance)

## Problem (historical)

`ComposeApp` used to collect **many** `AppSettings` Flows at the root (~20+ for WebView prefs) plus `rememberSettingsCategories` collected **~24** more even when Settings was closed. Every toggle could recompose a large tree.

## Current strategy

### Always-on at root (justified)

Keep collecting only what the **browser chrome / wiring** needs while browsing:

| Collection | Why |
|------------|-----|
| `openBottomSheet`, `isInputOpened` | Chrome / sheets |
| DevTools enable flags (console/network/elements) | Wiring + context menu inspect |
| `isWelcomeAccepted` | Gate welcome |
| `dialogs`, `fullView` | Dialog stack / fullscreen |
| Tab index / WebView state | Current page |

Exact list drifts — prefer reading `ComposeApp.kt` over duplicating every line here.

### WebView settings apply (no per-key UI collect)

```text
LaunchedEffect(settings) {
  applySettingsToAllWebViews() once
  settings.webViewRuntimeConfigChanges.collectLatest {
    applySettingsToAllWebViews()
  }
}
```

`webViewRuntimeConfigChanges` is a **combined** Flow in `AppSettings` over JS/UA/cookies/zoom/…  
Root does **not** need `collectAsState` on each of those for apply-to-WebView.

### Settings UI (lazy)

`rememberSettingsCategories` runs inside **`SettingsOverlaySection`**, mounted only when the Settings overlay is active.

Closing Settings drops those collectors.

WebView advanced screen still collects its own Flows **while that screen is open** — fine.

---

## Rules for new work

1. Do not add Settings-only Flows to `ComposeApp` root.
2. If a setting must update live WebViews, add it to `webViewRuntimeConfigChanges` (and `WV.applySettings`).
3. Prefer collecting inside the screen/dialog that displays the value.
4. Prefer `collectAsStateWithLifecycle` for overlay screens when introducing new collectors (optional improvement).

---

## Related

- [ui-compose.md](ui-compose.md)
- [../development/adding-settings.md](../development/adding-settings.md)
- [../reference/settings-keys.md](../reference/settings-keys.md)
