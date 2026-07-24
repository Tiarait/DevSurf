# Feature: Tabs

## Behavior

- Horizontal pager / swipe between tabs in `WebBrowser`
- Tab switcher grid (`ModalBottomSheetTabs`)
- New tab / close tab
- Persist across process death (Room + bundles)
- Low memory: inactive WebViews may be destroyed; snackbar explains unload

## State per tab

`WebViewTabManager.WebViewState`:

- URL / title / loading
- Favicon bitmap
- SSL certificate (when captured)
- Recent ad-block blocked request URLs (capped list)

DevTools data is also keyed by tab id in `DevToolsViewModel`.

## Implementation pointers

- `WebViewTabManager.kt`
- `TabRepository` / `TabEntity`
- `BundleStorage`
