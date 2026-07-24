# UI architecture (Compose)

## Principles

- One Activity, Compose-only screens.
- Overlays and sheets driven by **ViewModel / router state**.
- Prefer small **coordinator** composables under `ui/compose/screen/app/` for wiring (downloads, picking, DevTools callbacks) so `ComposeApp` stays readable.
- Settings UI categories are built in `rememberSettingsCategories` (`SettingsController.kt`) and should be subscribed **only while Settings overlay is open** (`SettingsOverlaySection`) to avoid dozens of always-on Flow collectors.

---

## Root: `ComposeApp`

Responsibilities:

- Resolve current tab WebView (show error dialog if WebView provider fails)
- Wire DevTools, downloads, context menu, element pick / block
- Apply WebView runtime settings when `AppSettings.webViewRuntimeConfigChanges` emits
- Host blur/scrim, back handling, welcome dialog, billing dialogs entry points

Important: avoid collecting every settings Flow at the root. Use combined Flows for “apply to WebViews” and lazy category builders for Settings UI.

---

## Overlays: `ComposeOverlayHost`

Enum `OverlayScreen`: Settings, History, WebViewSettings, AdBlockFilters, AdBlockCustomFilter, AdBlockFilterRules.

Router: `ComposeAppOverlayRouter` — maps boolean open flags to one active screen + transition state.

Banner ads (free, non-Pro, consent acknowledged) may appear above settings-related overlays.

---

## Browser chrome

| Piece | Role |
|-------|------|
| `TopBar` / `TopBarApp` | Address field, favicon/loader, DevTools, tabs, menu |
| `InputAddress` | Full-screen search/URL when input open |
| `FindInPageBar` | Find in page |
| `BrowserDropdownMenu` + `BrowserMenuHandler` | Menu actions |
| `BrowserBackHandler` | Chrome-like back chain |
| `ModalBottomSheetTabs` | Tab grid |

---

## DevTools UI

`DevToolsBottomSheet` — resizable height, opacity slider, tab row.

Tabs under `ui/compose/devtools/{console,network,elements,jsinjector}/`.

IME: with `adjustPan`, do not add extra IME padding to the sheet (see `DevToolsIme`).

---

## Dialogs

Shown via `AppViewModel` dialog stack (`showDialog` / `dialogs`). Examples: Page Info, Web context menu, confirmation, Remove Ads, custom UA, welcome.

---

## Theme

`ui/theme/` — Material3; follows `themeMode` and system. Blur UI optional (`isUseBlurUI`); default off with scrim when overlays open without blur.

---

## Related files

| File | Role |
|------|------|
| `SettingsController.kt` | Categories / items |
| `BrowserMenuHandler.kt` | Menu → actions |
| `ComposeAppDevToolsWiring.kt` | WebView → DevToolsViewModel |
| `ComposeAppPickingCoordinator.kt` | Inspect / block pick |
| `ComposeAppDownloadCoordinator.kt` | Downloads + permissions messaging |
