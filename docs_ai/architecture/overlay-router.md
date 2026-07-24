# Overlay router matrix

State-based overlays (not Navigation Compose). Implementation: `ComposeAppOverlayRouter` + `ComposeOverlayHost` + enum `OverlayScreen`.

## Screens

| `OverlayScreen` | Opened from | Back behavior (typical) |
|-----------------|-------------|-------------------------|
| Settings | Menu → Settings | Close overlay |
| History | Menu → History | Close overlay |
| WebViewSettings | Settings → WebView item | Back to Settings |
| AdBlockFilters | Settings → AdBlock filters | Back to Settings |
| AdBlockCustomFilter | Filters → custom | Back to Filters |
| AdBlockFilterRules | Filters → a list’s rules | Back to Filters |

## Priority when multiple flags true

`requestedOverlayScreen` resolution order:

1. History  
2. WebViewSettings  
3. AdBlockFilters  
4. AdBlockCustomFilter  
5. AdBlockFilterRules  
6. Settings  

Only one active content screen is shown. `activeOverlayScreen` is cleared after exit animation completes (`overlayVisibleState` idle + not visible).

## Flags

| Flag | Owner |
|------|--------|
| `isSettingsOpen` / `isHistoryOpen` | `AppViewModel` |
| WebView / AdBlock nested flags | Local state inside `rememberComposeAppOverlayRouter` |
| Filter rules metadata (id/name/url) | Same router |

`isOverlayOpen` = any of the above open.

## Side effects while overlay open

- Tab bottom sheet progress forced to 0
- Optional blur on main column / scrim when blur UI off
- Free build may show AdMob banner on settings-related overlays (consent + not ads-removed)
- Settings notice dialog until acknowledged

## Dialogs vs overlays

Modal dialogs (`viewModel.dialogs`) are a **separate** stack on top; they are not `OverlayScreen` values. Back on a dialog dismisses that dialog first (per dialog `BackHandler`).

## Related

- [ui-compose.md](ui-compose.md)
- [../features/settings.md](../features/settings.md)
- [../features/ad-blocking.md](../features/ad-blocking.md)
